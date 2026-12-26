# Troubleshooting

## The mod is not in the Mods menu

- `manifest.json` must have a valid `name` and a `version`.
- The directory name should equal `name`.
- If you installed a zip, `manifest.json` must be at the archive root or inside exactly one
  wrapping folder.
- Check that the mod was not disabled: the Mods menu (or a `.disabled` file in the mod
  directory) can disable a mod.
- Restart the game. Mods are discovered at startup.

## `NBS is not defined` / old `NBS.*` snippets

There is no global `NBS` object anymore, and there is no `NBS.engine`. Old examples that
use `NBS.events`, `NBS.ui`, `NBS.battle`, `NBS.data`, `NBS.home`, `NBS.storage`, `NBS.chat`
or `NBS.debug` do not work. Import the classes from the packages instead:

| Old object | Current API |
| --- | --- |
| `NBS.events` | `GameEvents` from `"laser"` |
| `NBS.battle` | `Battle` from `"nbsoffline"` (`onBrawler`, `onBrawlersWith`, `onEveryCharacter`, `onMode`, ...) |
| `NBS.ui` | `UI` from `"laser"`; `Buttons` / `HomeButtons` from `"nbsoffline"` |
| `NBS.data` | `LogicDataTables`, `LogicData`, `CSVTable` from `"laser"` |
| `NBS.home` | `UserData`, `UserDataHelper`, `BrawlPass` from `"nbsoffline"`; `HomeMode` from `"laser"` |
| `NBS.storage` | `ModStorage.open` from `"laser"` |
| `NBS.chat` | `ChatCommands.register` from `"laser"` |
| `NBS.debug` | `DebugMenu.addGameButton` from `"debugmenu"` |
| `NBS.laser` / `NBS.engine` | named imports from `"laser"` (no engine object) |
| `NBS.apiVersion` / `NBS.version` | manifest dependency ranges; `luna` checks the loader API |

## `missing dependency`, `cannot resolve imports`, or `is not registered`

- Add every package you import to `dependencies` in `manifest.json`, for example
  `"dependencies": ["laser", "nbsoffline"]`.
- Use package names, not paths: `import { Battle } from "nbsoffline"` works;
  subpath imports such as `"laser/battle/..."` are not resolved.
- Check for typos in package names and in another mod's package name. A dependency cycle
  prevents both mods from loading.
- When a version is required, the error shows the selected version and the requirement
  that failed; adjust the range or update the dependency.

## `unknown brawler "..."` or `unknown mode "..."`

`Battle.start` looks up `brawler` by internal CSV name (`characters.csv`) and `mode` by the
id passed to `Battle.registerMode`. Character names are not display names: in v70 Shelly
is `ShotgunGirl`, Colt is `Gunslinger`. Read the CSV table rows (see [Game data](Game-Data))
and use one of those names, or register the mode before calling `Battle.start`.

## `No game data for global ID ...`

`LogicDataTables.getDataById` throws when an id has no row (for example a saved cosmetic
removed by a game update, or an invalid GMV/location). Use `getDataByName` /
`findDataByName` with a table id, validate ids before passing them to `Battle.start`, or
wrap the lookup in `try`/`catch`. Also make sure the call runs after
`GameEvents.onReady`; data tables are not loaded during early boot.

## Data is missing or fields are empty before loading

CSV tables and `LogicData` are not available until assets are loaded. Wrap data calls in
`GameEvents.onReady(() => { ... })`, and re-read data after a reload (do not keep old
`LogicData` or `CSVTable` wrappers).

## A custom mode never ends

If you registered it with `replaceWinConditions: true`, the game's own timer and win checks
are skipped. End it yourself:

```js
checkWinner(server) {
  if (server.ticksGone > server.totalTicks) return 0;
  return null;
}
```

or call `Battle.setWinner(team, server)`. Returning `null` does not end the battle.

## `Battle.start` throws

- A battle is already running: `Battle.current()` is non-null. Call `Battle.stop()` or wait
  for it to end.
- `gmv`/`location` is not valid for the current game version: use a registered mode and its
  `baseGmv`/`baseLocation`, or check the ids in game data.
- The call was made before `onReady`; game data and the player must be loaded.
- If you passed `mode`, it must be registered already; if you passed `brawler` as a string,
  the CSV name must exist.

## A button does not appear

- `HomeButtons.add` / `Buttons.create` default to `sc/ui.sc` / `popover_button_blue`.
  Pass `scFile` + `exportName` for a different clip.
- For `Buttons.attach`, the `parent` is an SC export name. The hook only runs when that clip
  is constructed, so the screen must be opened after the hook is registered. `child` is a
  dot path from the clip (for example `"content.row"`).
- For `UI.screen(name).onReady`, the screen name must match the exported clip name. Screen
  discovery currently supports Android ARM64 only; other platforms throw
  `UI discovery currently supports Android ARM64 only`.
- `text` only appears if the clip has one of the known text fields (`txt`, `text`, `label`,
  `title_txt`, `name_txt`, `button_txt`) for `Buttons`/`HomeButtons`; otherwise the native
  button text is used.
- `UI.movieClip` and `Buttons.create` return/throw when the clip is missing; check
  `clip.isNull` and `ResourceManager.isLoaded(scFile)` / `UI.loadSc(path)`.

## An update callback breaks the game

`GameEvents.onUpdate` callbacks and `GameEvents.onReady` callbacks are not wrapped in
`try`/`catch`. Wrap risky code yourself so one error does not interrupt the game update.

## A debug-menu button does nothing or crashes

`DebugMenu.addGameButton` callbacks are native button listeners with no error wrapper. Wrap
risky code in `try`/`catch` and show an error with `UI.floater` if needed. Also note that
the debug menu may not exist until after login/assets load; `addGameButton` handles this by
registering a creation callback.

## Sealed `.luna` fails to load

A sealed container is bound to the target APK certificate, device, package name and engine
key. Use a `.js`/`.mjs` entrypoint for community mods and set `entrypoint` in the manifest
(the default is `main.luna`). See [Getting started](Getting-Started).

## Errors after a game update

Internal class names, CSV columns and native offsets change with the game version. Prefer
the helpers in `nbsoffline` and the documented classes in `laser`; avoid hard-coding
internal fields or offsets. Re-check character names and CSV columns against the new build.

## Logs

Use `console.info` / `console.error`, or `Logger` from `laser` (`Logger.info`,
`Logger.warn`, `Logger.error`). On Android they go to logcat; on PC check the launcher log.
Set `Logger.WRITE_TO_FILE = true` to also write to `log.txt` in the app data directory.
Errors from `Battle.start` include a stack trace in the same output.
