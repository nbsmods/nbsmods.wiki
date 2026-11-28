# Engine API

`NBS.engine` is the escape hatch for everything the curated API does not wrap. It exposes
the live classes, data wrappers, native helpers and current state that the NBS mod itself
uses. `NBS.internal` is an alias.

Treat this as **advanced and unstable**: class names, fields and offsets follow the game
version, and a mistake can crash the process just like it would in the mod itself.

```js
const { GameMain, LogicDataTables, server } = NBS.engine;
```

## The laser package

The `laser` mod is the game/modding API. `NBS.laser` exposes the **supported** subset of it;
the class and method reference is in [Laser API](Laser-API).

```js
const { LogicCharacterServer, LogicDataTables } = NBS.laser;

LogicCharacterServer; // class
LogicDataTables.getDataByName("...", 16);
```

`NBS.laser` is `null` if the loader cannot provide the package (for example before the
`laser` mod is loaded). It has **named exports only** – there is no default export. If you
prefer imports, a mod that depends on `laser` can do:

```js
import { LogicCharacterServer } from "laser";
```

Subpath imports such as `"laser/battle/..."` are not resolved by the Luna module loader.
Use `NBS.laser` (or `NBS.engine`) instead.

Classes that are not part of the supported surface are only in `NBS.engine`. When a class
is in both, they are the same class.

## What it contains

### Core / state

| Name | What it is |
| --- | --- |
| `GameMain` | Game lifecycle, frame callbacks, reload hooks, asset loading. |
| `MessageManager` | Offline server message handling and the current `BattleMode`. |
| `Messaging` | Native message factory. |
| `GameStateManager` | Current game state (`stateId`, 4 = home). |
| `HomeMode`, `HomeScreen`, `HomePage` | Home-state and home-UI classes. |
| `BattleScreen`, `BattleMode` | Battle UI and the battle wrapper. |
| `LogicBattleModeServer` | The battle simulation server. |
| `OfflineServer`, `LoadingScreen`, `LobbyInfo` | NBS boot, loading and lobby overlays. |

### Game data

`LogicData`, `LogicDataTables`, `LogicGameModeUtil`, `LogicCharacterData`,
`LogicProjectileData`, `LogicAreaEffectData`, `GlobalID`, `StringTable`, `ResourceManager`,
`CSVTable`, `CSVRow`, `LogicClientHome`, `LogicClientAvatar`, `PlayerProfile`.

### Battle objects

`LogicCharacterServer`, `LogicProjectileServer`, `LogicAreaEffectServer`,
`LogicGameObjectFactory`, `LogicPlayer`, `LogicHeroSetup`, `PlayerEntry`, `BattleEndMessage`,
`LogicCommandManager`, `LogicCommand`.

### Player and home

`UserData`, `UserDataHelper`, `BrawlPass`, `Brawler`, `EventManager`, `EventData`,
`LogicPlayerMap`, `LanPlay`, `ModOptions`, `LogicVersion`.

### UI and platform

`GUI`, `MovieClip`, `Sprite`, `GameButton`, `CombatHUD`, `TextInput`, `SoundManager`,
`FramerateManager`.

### Primitives and native

`ByteStream`, `SCString`, `LogicLong`, `LogicArrayList`, `LogicVector2`, `Libg`, `Libc`,
`Vfs`, `Apk`, `LunaAssets`.

## Live state

These getters always return the current object:

| Getter | Returns |
| --- | --- |
| `NBS.engine.messageManager` | The `MessageManager` singleton. |
| `NBS.engine.stateManager` | The `GameStateManager` singleton. |
| `NBS.engine.stateId` | Current game state id. |
| `NBS.engine.homeMode` | Current home mode, or `null`. |
| `NBS.engine.battle` | Current `BattleMode`, or `null`. |
| `NBS.engine.server` | Current `LogicBattleModeServer`, or `null`. |
| `NBS.engine.messageFactory` | The native message factory. |

`NBS.engine.createMessage(type)` creates a message by numeric type, the same call the
offline server uses.

## What you can do with it

### Reach a class from a live object

Every instance keeps its prototype, so you can get a class without importing it:

```js
const server = NBS.engine.server;
const player = server.players[0];
const Character = player.brawlers[0].constructor;
```

Prefer the named class (`NBS.engine.LogicCharacterServer`) when it is available.

### Read or change internal state

```js
NBS.events.on("battleStart", (server) => {
  server.battleTicks = 20 * 60;
  server.totalTicks = server.battleTicks + 182;
  NBS.engine.LogicDataTables.clearCache();
});
```

### Call native functions

Frida's globals are available to every Luna mod: `NativeFunction`, `Memory`, `Module`,
`Interceptor`, `Process`, `File`, `Thread`, `Java` (on Android). Combine them with `Libg`:

```js
const fn = new NativeFunction(NBS.engine.Libg.offset(0x917240, 0x5FC5D8), "void",
  ["pointer", "pointer", "float", "int"]);
```

`Libg.offset(android, ios)` resolves the right address for the running platform.

### Send a native message

```js
const message = NBS.engine.createMessage(20559);
message.gmv = 0;
message.location = 15000007;
message.encode();
NBS.engine.messageManager.receiveOfflineMessage(message);
```

Only use this when the curated API does not cover the case. Starting a battle through the
message flow is easier with `NBS.battle.start()`; see [Game modes](Game-Modes).

## Cautions

- The API is not sandboxed. `NBS.engine` can corrupt game state or crash the process.
- Classes are version-specific. An offset or field that works on one game version may not
  exist on another.
- Do not hold references across a reload (`GameMain.onReload`); re-acquire them.
- Native memory allocated from a mod is not garbage-collected. Free it with `Libc.free` if
  you allocate per-frame.
- Changes to live `LogicData` caches need `LogicDataTables.clearCache()` (or a reload) to be
  picked up.

If a feature is useful enough to belong in the normal API, add a stable wrapper to the
public surface instead of shipping raw engine calls in a mod.
