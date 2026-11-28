# NBS Offline modding

NBS Offline is an offline Brawl Stars client that can load **Luna mods**. The `nbsoffline`
mod installs a JavaScript API, available as the global `NBS`, which other mods can use to
change gameplay, add UI, read game data, persist settings and register chat commands.

These pages document the mod format and the `NBS` API for **NBS Offline 2.0.x**
(`NBS.apiVersion == 1`). The API is installed by the `nbsoffline` mod at startup.

## Start here

| Page | What it covers |
| --- | --- |
| [Getting started](Getting-Started) | The smallest working mod, where mods live, how they are loaded and installed |
| [Mod manifest](Mod-Manifest) | Every `manifest.json` field, version ranges and archive layout |
| [Events](Events) | Game lifecycle events, `onReady` and per-frame updates |
| [Battle hooks](Battle-Hooks) | Brawler and game-mode behaviors, damage/skill hooks and battle helpers |
| [Game modes](Game-Modes) | Registering and launching custom modes, plus the limits |
| [Laser API](Laser-API) | The supported game classes: battle objects, data, UI, player |
| [Engine API](Engine-API) | `NBS.engine`: live classes, native helpers and the full escape hatch |
| [UI](UI) | Floaters, popups, home-screen buttons and attaching buttons to existing screens |
| [Game data](Game-Data) | CSV tables, `LogicData` lookups, `where` queries and Global IDs |
| [Player and home](Player-and-Home) | Coins, gems, brawler state, Brawl Pass helpers and home refresh |
| [Storage, chat and debug](Storage-Chat-Debug) | Per-mod JSON storage, chat commands and debug-menu entries |
| [Examples](Examples) | Complete small mods you can copy |
| [Troubleshooting](Troubleshooting) | Why a mod does not appear or fails to load |

## A five-line mod

`manifest.json`:

```json
{
  "name": "com.example.hello",
  "version": "1.0.0",
  "entrypoint": "main.js",
  "dependencies": ["nbsoffline"]
}
```

`main.js`:

```js
NBS.events.onReady(() => {
  NBS.ui.floater("Hello from my mod");
});
```

That is a complete, loadable mod: no compiler and no build step. See
[Getting started](Getting-Started) for where to put it.

## What you need

- A working NBS Offline installation.
- A text editor. Mods are plain JavaScript ES modules; the Luna loader accepts `.js` and
  `.mjs` entrypoints directly.
- A dependency on `nbsoffline` if you use the `NBS` API. It is installed by that mod at
  startup, and dependencies are evaluated first.

Sealed `.luna` containers are produced by the project build (`lunac`) with the Luna engine
key and the target APK's signing certificate. Community mods should use plain `.js`.

## Conventions in these pages

- `NBS` always means the global `NBS` object.
- Names such as `LogicCharacterServer` refer to the game classes exposed by the API; you do
  not import them to use the helpers documented here.
- "Unsubscribe" means the call returns a function that removes the listener or hook when
  called.

Bugs in the game or API belong in the
[issue tracker](https://github.com/nbsmods/nbs-issue-tracker), not on this wiki.
