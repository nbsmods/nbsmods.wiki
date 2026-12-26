# NBS Offline modding

NBS Offline is an offline Brawl Stars client that loads **Luna mods**. Built-in
functionality is split into Luna packages, and mods use those packages through ordinary ES
module imports.

There is **no `NBS` global** and there is no `NBS.engine` escape hatch. The game classes,
data tables, UI helpers and events are exported by the `laser` package; the offline
backend helpers are exported by `nbsoffline`; debug-menu helpers are exported by
`debugmenu`.

```js
import { GameEvents, UI } from "laser";

GameEvents.onReady(() => {
  UI.floater("Hello from my mod");
});
```

## Packages

| Package | Import from | What it provides |
| --- | --- | --- |
| `laser` | `"laser"` | The game and modding API: `GameEvents`, game classes, `LogicDataTables`, UI classes, `ModStorage`, `ChatCommands`, `Logger`, and more. |
| `nbsoffline` | `"nbsoffline"` | Offline helpers: `Battle`, `Buttons`, `HomeButtons`, `UserData`, `UserDataHelper`, `BrawlPass`, `EventManager`. |
| `debugmenu` | `"debugmenu"` | Debug-menu classes: `Debug`, `DebugMenu`, `DebugHud`, `DebugButton`, `DebugMenuCategory`. |
| `modloader` | (no public exports) | The in-game Mods menu and mod loader UI. |

All packages use **named exports only**. Add the packages you import to your
`manifest.json` `dependencies` so they are loaded first:

```json
"dependencies": ["laser", "nbsoffline"]
```

`nbsoffline` depends on `laser`, `debugmenu` and `modloader`, so installing it also loads
the rest of the built-in stack. Declare `"debugmenu"` explicitly if you import from it.

## Start here

| Page | What it covers |
| --- | --- |
| [Getting started](Getting-Started) | The smallest working mod, where mods live, imports, logging and errors |
| [Mod manifest](Mod-Manifest) | Every `manifest.json` field, version ranges and archive layout |
| [Events](Events) | `GameEvents`, `onReady`, per-frame updates and battle transitions |
| [Battle hooks](Battle-Hooks) | Brawler hooks, damage/skill hooks, mode hooks and battle helpers |
| [Game modes](Game-Modes) | Registering and launching custom modes, plus the limits |
| [Laser API](Laser-API) | The public `laser` package: game objects, data, UI, player and message classes |
| [UI](UI) | Floaters, popups, home buttons, attached buttons and screen APIs |
| [Game data](Game-Data) | CSV tables, `LogicData` lookups, typed data classes and Global IDs |
| [Player and home](Player-and-Home) | `UserData`, `UserDataHelper`, `BrawlPass` and refreshing home |
| [Storage, chat and debug](Storage-Chat-Debug) | `ModStorage`, `ChatCommands` and debug-menu entries |
| [Examples](Examples) | Complete small mods you can copy |
| [Troubleshooting](Troubleshooting) | Why a mod does not appear or fails to load |

## A five-line mod

`manifest.json`:

```json
{
  "name": "com.example.hello",
  "version": "1.0.0",
  "entrypoint": "main.js",
  "dependencies": ["laser"]
}
```

`main.js`:

```js
import { GameEvents, UI } from "laser";

GameEvents.onReady(() => {
  UI.floater("Hello from my mod");
});
```

That is a complete, loadable mod: no compiler and no build step. See
[Getting started](Getting-Started) for where to put it.

## What you need

- A working NBS Offline installation.
- A text editor. Mods are plain JavaScript ES modules; the Luna loader accepts `.js` and
  `.mjs` entrypoints directly.
- The packages you import listed in `dependencies` (normally `laser` and, for offline
  helpers, `nbsoffline`).

Sealed `.luna` containers are produced by the project build (`lunac`) with the Luna engine
key and the target APK's signing certificate. Community mods should use plain `.js`.

## Conventions in these pages

- `import { Name } from "laser"` / `"nbsoffline"` / `"debugmenu"` is how symbols are
  brought into a mod.
- Names such as `LogicCharacterServer` refer to the game classes exported by `"laser"`;
  they are not globals.
- "Unsubscribe" means the call returns a function that removes the listener or hook when
  called.

Bugs in the game or API belong in the
[issue tracker](https://github.com/nbsmods/nbs-issue-tracker), not on this wiki.
