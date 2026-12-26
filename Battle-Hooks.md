# Battle hooks

`Battle` from the `nbsoffline` package lets a mod attach behavior to a brawler, to every
brawler matching a CSV column, to every character, and to game modes. Hooks run inside the
battle simulation, so they see the same events the game does and can modify or cancel them.

```js
import { Battle } from "nbsoffline";
```

Character names are internal CSV names and change between game versions: in v70 Shelly is
`ShotgunGirl`, Colt is `Gunslinger`. Inspect `characters.csv` rows (or
`LogicDataTables` from `laser`) before hard-coding a name.

## Attaching behavior

| Call | Applies to |
| --- | --- |
| `Battle.onBrawler(name, behavior)` | Characters whose internal CSV name is `name` (for example `"ShotgunGirl"`). |
| `Battle.onBrawlersWith(column, match, behavior)` | Characters whose character CSV row matches `match` on `column`. |
| `Battle.onEveryCharacter(behavior)` | Every character, including bots, pets and summons. |
| `Battle.onMode(key, behavior)` | A game mode: `key` is a GMV number, a mode name, or `"*"`. |

All four return an unsubscribe function. Behaviors can be registered and removed at any
time; the battle picks them up on its next event.

```js
const off = Battle.onBrawler("ShotgunGirl", {
  onDealDamage(event) {
    event.damage *= 2;
  },
});

// later
off();
```

### Matching a CSV column

`onBrawlersWith` checks the **character data row** (`LogicData`) and matches the column
value at index 0:

| `match` | Matches when |
| --- | --- |
| omitted / `undefined` | the value is not empty, not `"0"` and not `"false"` |
| `true` / `false` | the value is (not) `"true"`, case-insensitive |
| string / number | the value equals `String(match)` |
| function | `match(value, data)` returns true |

```js
// Every brawler whose Rarity column is "Legendary"
Battle.onBrawlersWith("Rarity", "Legendary", {
  onSpawn(character) {
    console.info(`${character.data.name} spawned`);
  },
});

// Every brawler with a non-zero custom stat
Battle.onBrawlersWith("MyCustomColumn", undefined, behavior);
```

The column must exist in `csv_logic/characters.csv`; an unknown column matches nothing
(the CSV lookup returns an empty string).

### Mode keys

`Battle.onMode` accepts:

- a numeric GMV (`server.gmv`),
- a mode name (`server.gmvData.name`, for example `"GemGrab"`),
- `"*"` for every mode.

More than one behavior can match a battle; all of them run. For characters the order is:
behaviors registered for the exact name, then column rules, then `onEveryCharacter`
behaviors; each group runs in registration order. For modes the order is: the registered
mode definition (from `Battle.registerMode`), numeric GMV behaviors, mode-name behaviors,
then `"*"` behaviors.

## Character behavior

```ts
interface CharacterBehavior {
  onSpawn?(character): void;
  onTick?(character): void;
  onSkill?(event): void;
  onDamaged?(event): void;
  onDealDamage?(event): void;
  onDeath?(character, killer): void;
}
```

| Hook | When | Can change |
| --- | --- | --- |
| `onSpawn` | On the character's first simulation tick after it is added (components are set up first). | – |
| `onTick` | Once per simulation tick for that character (20 per second). | Character state |
| `onSkill` | A skill is about to be used. | `event.cancel` |
| `onDealDamage` | This character is the attacker in a damage event, before the target's `onDamaged`. | `event.damage`, `event.cancel` |
| `onDamaged` | This character is about to take damage. | `event.damage`, `event.cancel` |
| `onDeath` | This character died. | – |

### Damage event

```ts
interface DamageEvent {
  target: LogicCharacterServer;
  attacker: LogicCharacterServer | null;
  damage: number;
  source: LogicData | null;   // projectile/area/skill data, when known
  cancel: boolean;
}
```

Order for one hit:

```text
attacker.onDealDamage → target.onDamaged → game applies the final damage
```

- Set `event.cancel = true` to block the hit entirely.
- Change `event.damage` to scale it. The value is floored after the hooks run.
- A `damage` of `0` is passed through; the game ignores non-positive damage as appropriate.

`Battle.damage()` also goes through these hooks, so a hook can see (and block) damage
caused by another mod.

### Skill event

```ts
interface SkillEvent {
  character: LogicCharacterServer;
  type: number;
  x: number;
  y: number;
  cancel: boolean;
}
```

Set `event.cancel = true` in `onSkill` to stop the skill from firing.

### Character fields

The character is a `LogicCharacterServer` exported by `laser`. Useful members:

| Member | Meaning |
| --- | --- |
| `data` | `LogicCharacterData` from `characters.csv` (`data.name`, stat getters). |
| `teamIdx` | Team number (0-based). |
| `pos` | `LogicVector2` with `x`/`y` world coordinates. |
| `hitpoints`, `maxHitpoints` | Current and maximum health. |
| `player` | Owning `LogicPlayer`, or `null` for pets/summons. |
| `summoner` | The character that summoned this one, if any. |
| `server` | The owning `LogicBattleModeServer`. |
| `globalId` | Runtime Global ID of this character instance. |
| `isAlive()` | Alive check. |

## Mode behavior

```ts
interface ModeBehavior {
  onSetup?(server): void;
  onStart?(server): void;
  onTick?(server): void;
  onKill?(victim, killer, server): void;
  checkWinner?(server): number | null | undefined;
  onEnd?(server): void;
}
```

| Hook | When | Notes |
| --- | --- | --- |
| `onSetup` | During `BattleMode.setup()`, before characters, objectives and spawns are created. | Runs for every matching mode behavior, including the registered mode definition and `"*"` hooks. |
| `onStart` | The battle starts. | Same moment as the `battleStart` event. |
| `onTick` | Every simulation tick. | Runs for the whole battle, not per character. |
| `onKill` | A character dies. | Fires for every death, including bots and pets. |
| `checkWinner` | The game asks whether the battle is over (polled every tick after the intro). | Return a team index (0-based) to end the battle, or `null`/`undefined` to keep playing. Returning `null` does **not** disable the hosted mode's own win condition. |
| `onEnd` | The battle is ending. | Runs before the `battleEnd` event. |

`checkWinner` is consulted repeatedly. The first behavior that returns a non-negative team
index wins; if none do, the vanilla win condition still applies (unless the battle's
`replaceWinConditions` flag is set by a mode definition). To end the battle immediately
from anywhere else, call `Battle.setWinner(team, server)`.

Because the vanilla check still runs for normal modes, a custom win condition **adds** an
ending; it does not replace the hosted mode's own rules. A mode registered with
`replaceWinConditions: true` is the exception: its `checkWinner` is the only win condition.
See [Game modes](Game-Modes).

Example – first team to 10 kills:

```js
import { Battle } from "nbsoffline";

const scores = new Map();

Battle.onMode("*", {
  onStart(server) {
    scores.set(server, []);
  },
  onKill(victim, killer, server) {
    if (!killer) return;
    const teams = scores.get(server);
    if (!teams) return;
    teams[killer.teamIdx] = (teams[killer.teamIdx] ?? 0) + 1;
  },
  checkWinner(server) {
    const teams = scores.get(server) ?? [];
    for (let team = 0; team < teams.length; team++) {
      if (teams[team] >= 10) return team;
    }
    return null;
  },
  onEnd(server) {
    scores.delete(server);
  },
});
```

## Helpers

### `Battle.current()`

Returns the current `LogicBattleModeServer`, or `null` outside a battle.

### Character lists

| Call | Returns |
| --- | --- |
| `Battle.characters(server?)` | All `LogicCharacterServer` objects in the battle. |
| `Battle.heroes(server?)` | Characters with a `player` (real players and bots). |
| `Battle.localHero(server?)` | The hero controlled by the local player, or `null`. |

### Actions

| Call | Effect |
| --- | --- |
| `Battle.damage(target, amount, attacker?)` | Deal direct damage through `causeDamage`. Hooks and shields apply. |
| `Battle.heal(target, amount, healer?)` | Heal the target. |
| `Battle.applyStatus(target, statusEffects, source?)` | Apply status effects by name, separated with `;` (for example `"Slow;Poison"`). |
| `Battle.spawnAreaEffect(name, x, y, owner, damage?)` | Create and trigger the named area effect (data table `17`). |
| `Battle.shootProjectile(name, owner, x, y, damage, range?)` | Fire the named projectile from `owner` toward `(x, y)`. |
| `Battle.summon(name, owner, x?, y?)` | Summon a character by name next to `owner` (data table `16`). |
| `Battle.setWinner(team, server?)` | Set the winning team (0-based) if the battle has no winner yet. The game ends the battle on its next update. |

`spawnAreaEffect`, `shootProjectile` and `summon` throw when the name does not exist in the
corresponding data table (`area_effects.csv`, `projectiles.csv`, `characters.csv`) or
return `null` when the game refuses to create the object.

### Useful server fields

| Member | Meaning |
| --- | --- |
| `gmv` | Game mode variation number. |
| `gmvData` | Mode data (`LogicGameModeUtil`): `name`, `battleTicks`, `teamCount`, `teamSize`, … |
| `modeId` | Registered mode id for custom modes, or `""`. |
| `location` | Location Global ID. |
| `objects` | All game objects (`LogicGameObject[]`). |
| `players` | `LogicPlayer[]`. |
| `ticksGone` | Ticks since the battle started (20 per second). |
| `battleTicks` | Total ticks for this mode. |
| `totalTicks` | `battleTicks` plus the intro ticks. |
| `winningTeam` | `-1` while the battle is running. |
| `teamAlive` | Alive count per team. |
| `replaceWinConditions` | Whether vanilla win checks are skipped. |
| `objMan`, `tileMap` | Object manager and tile map (`LogicGameObjectManagerServer`, tile map object). |

## Rules of thumb

- Keep hooks fast. `onTick` runs 20 times per second per character and per battle; a
  blocking or allocating loop will drop frames.
- Hooks run on the game thread. Do not block on network or disk work; cache what you need.
- Each behavior is wrapped in `try`/`catch`: a throwing hook is logged and skipped, but it
  still costs the frame. Fix errors instead of relying on the wrapper.
- Do not store references to a character after `onDeath` or `battleEnd`; the server tears
  those objects down.
- Several mods can register behavior for the same character or mode. All of them run; there
  is no priority system, only registration order (with the grouping described above).
