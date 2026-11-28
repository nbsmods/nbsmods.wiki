# Game modes

NBS can register and launch custom modes. A custom mode reuses an existing map/game-mode
layout (the **base GMV**) and supplies its own rules, duration and win condition. It does not
add a card to the home-screen event list – the mode is launched by the mod, normally from a
home button or a chat command.

The full engine is also available through [NBS.engine](Engine-API) if a mode needs to reach
past this API.

## Registering a mode

```js
const off = NBS.battle.registerMode({
  id: "com.example.killrace",
  name: "Kill Race",
  baseGmv: 0,                // Gem Grab layout
  baseLocation: 15000007,    // the default Gem Grab map
  durationSeconds: 120,
  replaceWinConditions: true,

  onSetup(server) {
    // Runs before characters and objectives are spawned.
  },
  onStart(server) {
    NBS.ui.floater("KILL RACE - first to 10 kills");
  },
  onKill(victim, killer, server) {
    if (!killer || killer.teamIdx == victim.teamIdx) return;
    // update custom score
  },
  checkWinner(server) {
    // return a 0-based team index, or null
    return null;
  },
  onEnd(server) {
    // clean up
  },
});
```

`registerMode` returns an unregister function. `NBS.battle.modes()` returns every
registered definition.

### Definition fields

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | string | Unique mode id used by `NBS.battle.start`. Required. |
| `name` | string | Display name, for your own UI. |
| `baseGmv` | number | Game mode variation whose map/team layout is reused. Defaults to `0` (Gem Grab). |
| `baseLocation` | number | Location Global ID for the map. Defaults to the first event with `baseGmv`. |
| `durationSeconds` | number | Overrides the battle duration. |
| `replaceWinConditions` | boolean | Skip the base mode's own win checks. Your `checkWinner` becomes the only win condition. |

The hook fields are the same as `NBS.battle.mode()`: `onSetup`, `onStart`, `onTick`,
`onKill`, `checkWinner`, `onEnd`. See [Battle hooks](Battle-Hooks).

`onSetup` is the only hook that runs before the battle spawns characters and objectives.
Use it to change `server.battleTicks` / `server.totalTicks` or other fields that setup reads.

### What the base GMV still controls

A custom mode inherits from `baseGmv`:

- map and spawn points (from `baseLocation`),
- team count and team size,
- mode flags such as `IsSoloMode`, poison, overtime, carryables,
- default respawn and round rules.

The API does not currently expose overrides for those. A mod that needs a different team
layout can use `NBS.engine` to reach the server and classes directly, but that is advanced
and unsupported.

## Launching a mode

```js
NBS.battle.start({
  mode: "com.example.killrace",
  brawler: "ShotgunGirl",   // character CSV name, optional
  skin: 29000000,      // skin Global ID, optional
});
```

`NBS.battle.start(options)`:

| Option | Meaning |
| --- | --- |
| `mode` | A registered mode id. Its base GMV/location/duration/rules are used. |
| `gmv` | Base GMV when not using a registered mode. |
| `location` | Location Global ID. Defaults to the first event with the chosen GMV. |
| `brawler` | Character name or `LogicCharacterData`. Defaults to the selected brawler. |
| `skin` | Skin Global ID. |
| `modifiers` | Event modifier ids. |

It returns the `BattleMode` wrapper and throws if a battle is already running.

You can launch an unmodified mode too:

```js
NBS.battle.start({ gmv: 0, location: 15000007 });
```

`NBS.battle.stop()` ends the current battle (a draw/forfeit result, no trophy change).

A mode needs somewhere to start from. The usual pattern is:

```js
NBS.events.onReady(() => {
  NBS.ui.addHomeButton({
    text: "KILL RACE",
    onClick() {
      NBS.battle.start({ mode: "com.example.killrace" });
    },
  });
});
```

## Example: kill race

This is a complete mode module. It reuses Gem Grab, removes the gem/timer win conditions,
runs for two minutes and ends when a team reaches 10 kills. If time runs out, the team with
more kills wins; a tie is a draw.

```js
const scores = new Map();
const LIMIT = 10;

NBS.battle.registerMode({
  id: "com.example.killrace",
  name: "Kill Race",
  baseGmv: 0,
  baseLocation: 15000007,
  durationSeconds: 120,
  replaceWinConditions: true,

  onStart(server) {
    scores.set(server, new Map());
    NBS.ui.floater("KILL RACE - first to 10 kills");
  },

  onKill(victim, killer, server) {
    if (!killer || killer.teamIdx == victim.teamIdx) return;
    const teams = scores.get(server);
    if (!teams) return;
    const kills = (teams.get(killer.teamIdx) ?? 0) + 1;
    teams.set(killer.teamIdx, kills);
    NBS.ui.floater(`Team ${killer.teamIdx + 1}: ${kills}`);
  },

  checkWinner(server) {
    const teams = scores.get(server);
    if (!teams) return null;

    for (const [team, kills] of teams) {
      if (kills >= LIMIT) return team;
    }

    if (server.ticksGone > server.totalTicks) {
      const ranked = [...teams.entries()].sort((a, b) => b[1] - a[1]);
      if (ranked.length > 0 && ranked[0][1] != (ranked[1]?.[1] ?? -1)) return ranked[0][0];
      return 2; // draw: use a team index that is not a real team
    }

    return null;
  },

  onEnd(server) {
    scores.delete(server);
  },
});
```

`replaceWinConditions: true` is what stops Gem Grab's own 10-gem and timer checks from
ending the battle. With it, the battle only ends when `checkWinner` returns a team or
something calls `NBS.battle.setWinner(team, server)`.

Returning `2` for a draw works for a two-team base because only `0` and `1` are real teams;
check the mode's behaviour if you use a base with more teams.

## Limitations that remain

- **No home-screen mode card.** `start()` launches from code; there is no API to add an event
  or matchmaking slot.
- **No team/layout override.** Team count, team size, spawns and mode flags come from
  `baseGmv`. Use `NBS.engine` for experiments, but there is no supported override.
- **No HUD API.** Custom scores/timers need `NBS.ui` floaters or custom movie clips; the
  game's scoreboard is not writable through this API.
- **Base GMV data is still loaded from CSV.** A custom mode cannot add a new
  `game_mode_variations` row.
- **`replaceWinConditions` removes the timer too.** Your `checkWinner`/`onTick` must end the
  battle.
- **The mode is not saved.** Register it again on every game start (mods load at startup).

For anything outside this surface, use [NBS.engine](Engine-API): it exposes the live
classes, including `BattleMode`, `LogicBattleModeServer`, `MessageManager` and the
`Logic*` data wrappers.
