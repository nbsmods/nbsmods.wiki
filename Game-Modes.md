# Game modes

NBS can register and launch custom modes. A custom mode reuses an existing map/game-mode
layout (the **base GMV**) and supplies its own rules, duration and win condition. It does not
add a card to the home-screen event list – the mode is launched by the mod, normally from a
home button or a chat command.

```js
import { Battle, HomeButtons } from "nbsoffline";
import { GameEvents, UI } from "laser";
```

There is no separate engine API object. If a mode needs game classes beyond `Battle`, import
them directly from `"laser"` (for example `LogicBattleModeServer`, `BattleMode`,
`MessageManager`).

## Registering a mode

```js
const off = Battle.registerMode({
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
    UI.floater("KILL RACE - first to 10 kills");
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

`Battle.registerMode` returns an unregister function. `Battle.modes()` returns every
registered definition. Registering again with the same `id` replaces the previous
definition.

### Definition fields

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | string | Unique mode id used by `Battle.start`. Required, non-empty. |
| `name` | string | Display name, for your own UI. |
| `baseGmv` | number | Game mode variation whose map/team layout is reused. Defaults to `0` (Gem Grab). |
| `baseLocation` | number | Location Global ID for the map. Defaults to the first event with `baseGmv`. |
| `durationSeconds` | number | Overrides the battle duration (seconds, converted to ticks at 20 Hz). |
| `replaceWinConditions` | boolean | Skip the base mode's own win checks. Your `checkWinner` becomes the only win condition. |

The hook fields are the same as `Battle.onMode()`: `onSetup`, `onStart`, `onTick`,
`onKill`, `checkWinner`, `onEnd`. See [Battle hooks](Battle-Hooks).

`onSetup` is the only hook that runs before the battle spawns characters and objectives.
Use it to change `server.battleTicks` / `server.totalTicks` or other fields that setup reads.

### What the base GMV still controls

A custom mode inherits from `baseGmv`:

- map and spawn points (from `baseLocation`),
- team count and team size,
- mode flags such as `IsSoloMode`, poison, overtime, carryables,
- default respawn and round rules.

The `Battle` helpers do not wrap overrides for those. The raw `LogicBattleModeServer`,
`LogicGameModeUtil` and other game classes are exported by `"laser"`, and the server's
fields are readable/writable from mode hooks, but that is advanced and not guaranteed to
stay stable across game updates.

## Launching a mode

```js
Battle.start({
  mode: "com.example.killrace",
  brawler: "ShotgunGirl",   // character CSV name, optional
  skin: 29000000,           // skin Global ID, optional
});
```

`Battle.start(options)`:

| Option | Meaning |
| --- | --- |
| `mode` | A registered mode id. Its base GMV/location/duration/rules are used. |
| `gmv` | Base GMV when not using a registered mode. |
| `location` | Location Global ID. Defaults to the mode's base location or the first event with the chosen GMV. |
| `brawler` | Character name or `LogicCharacterData`. Defaults to the selected brawler. |
| `skin` | Skin Global ID. |
| `modifiers` | Event modifier ids. |

It returns the `BattleMode` wrapper and throws if a battle is already running, if a mode or
brawler name is unknown, or if the GMV/location has no game data. `Battle.start` should be
called after assets have loaded (for example after `GameEvents.onReady`).

You can launch an unmodified mode too:

```js
Battle.start({ gmv: 0, location: 15000007 });
```

`Battle.stop()` ends the current battle (a draw/forfeit result, no trophy change) and returns
whether a battle was running.

A mode needs somewhere to start from. The usual pattern is:

```js
GameEvents.onReady(() => {
  HomeButtons.add({
    text: "KILL RACE",
    onClick() {
      Battle.start({ mode: "com.example.killrace" });
    },
  });
});
```

## Example: kill race

This is a complete mode module. It reuses Gem Grab, removes the gem/timer win conditions,
runs for two minutes and ends when a team reaches 10 kills. If time runs out, the team with
more kills wins; a tie is a draw.

```js
import { Battle } from "nbsoffline";
import { UI } from "laser";

const scores = new Map();
const LIMIT = 10;

Battle.registerMode({
  id: "com.example.killrace",
  name: "Kill Race",
  baseGmv: 0,
  baseLocation: 15000007,
  durationSeconds: 120,
  replaceWinConditions: true,

  onStart(server) {
    scores.set(server, new Map());
    UI.floater("KILL RACE - first to 10 kills");
  },

  onKill(victim, killer, server) {
    if (!killer || killer.teamIdx == victim.teamIdx) return;
    const teams = scores.get(server);
    if (!teams) return;
    const kills = (teams.get(killer.teamIdx) ?? 0) + 1;
    teams.set(killer.teamIdx, kills);
    UI.floater(`Team ${killer.teamIdx + 1}: ${kills}`);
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
something calls `Battle.setWinner(team, server)`.

Returning `2` for a draw works for a two-team base because only `0` and `1` are real teams;
check the mode's behaviour if you use a base with more teams.

## Limitations that remain

- **No home-screen mode card.** `Battle.start` launches from code; there is no API to add
  an event or matchmaking slot.
- **No team/layout override in `Battle`.** Team count, team size, spawns and mode flags come
  from `baseGmv`. Raw `LogicBattleModeServer`/`LogicGameModeUtil` fields can be inspected
  or changed from hooks, but there is no supported wrapper.
- **No HUD API.** Custom scores/timers need `UI.floater`, `UI.popup`/`UIScreen` from
  `"laser"`, or custom movie clips; the game's scoreboard is not writable through `Battle`.
- **Base GMV data is still loaded from CSV.** A custom mode cannot add a new
  `game_mode_variations` row.
- **`replaceWinConditions` removes the timer too.** Your `checkWinner`/`onTick` must end the
  battle.
- **The mode is not saved.** Register it again on every game start (mods load at startup).

For game classes behind the helpers, see the [Laser API](Laser-API).
