# Getting started

A Luna mod is a directory containing a `manifest.json` and an entrypoint. The Luna loader
discovers mods at startup, resolves their dependencies and evaluates each entrypoint as a
JavaScript **ES module**.

NBS Offline is itself shipped as Luna packages (`laser`, `nbsoffline`, `debugmenu`,
`modloader`). There is no global `NBS` object: import the symbols you need from those
packages.

## The smallest mod

Create a folder with two files:

```text
com.example.hello/
  manifest.json
  main.js
```

`manifest.json`:

```json
{
  "name": "com.example.hello",
  "displayName": "Hello",
  "description": "Shows a message when the game is ready.",
  "version": "1.0.0",
  "author": "you",
  "entrypoint": "main.js",
  "dependencies": ["laser"]
}
```

`main.js`:

```js
import { GameEvents, UI } from "laser";

GameEvents.onReady(() => {
  UI.floater("Hello from com.example.hello");
});
```

`name` is the package name used by dependencies and imports. Keep it equal to the folder
name. It may contain letters, digits, `.`, `_`, `-` and `+`, must not start with `.`, and
may not be `luna` (that name belongs to the loader API).

## Where mods live

The loader reads mods from the app's `luna/mods` directory:

| Platform | Directory |
| --- | --- |
| Android | `/storage/emulated/<user>/Android/data/<package>/files/luna/mods/` |
| PC / web port | the same `files/luna/mods` path under the app's data directory |

The game package is the one NBS Offline runs as; on Android `<user>` is usually `0`.

Three ways to install:

1. **Copy the directory** into `files/luna/mods/<name>/`, then restart the game.
2. **Install a zip** from the in-game Mods menu (Android). The archive must contain
   `manifest.json` at its root, or inside exactly one wrapping folder.
3. **Import through the mod loader UI** where the host offers an import action.

A mod is loaded once at startup. Adding files while the game runs does not load them;
restart after installing.

The loader creates a `.disabled` marker inside a mod directory when the mod is disabled in
the UI. Removing the marker (or enabling the mod in the UI) enables it again.

## Loading and dependencies

- Every mod is evaluated once, in dependency order. All runtime mods share one global
  environment.
- Import symbols from the built-in packages:

  ```js
  import { GameEvents, LogicDataTables, UI, ModStorage } from "laser";
  import { Battle, Buttons, HomeButtons, UserData } from "nbsoffline";
  import { DebugMenu } from "debugmenu";
  ```

  Add each package you import to `dependencies`:

  ```json
  "dependencies": ["laser", "nbsoffline"]
  ```

  `nbsoffline` depends on `laser`, `debugmenu` and `modloader`, so those are loaded before
  it. Declare `"debugmenu"` as well if you import from it.
- Mods can import each other by package name. A package's ES module exports are its public
  API:

  ```js
  // in com.example.core/main.js
  export function helper() {
    return 42;
  }
  ```

  ```js
  // in com.example.app/main.js
  import { helper } from "com.example.core";
  ```

  The other package must be installed and listed in `dependencies` (or
  `optionalDependencies`).
- The dependency string may carry a version range: `"com.example.core@^1.2.0"`.
  See [Mod manifest](Mod-Manifest) for the range grammar.
- A cycle in required dependencies prevents the mods from loading.
- Subpath imports such as `"laser/battle/..."` are not resolved. Import from the package
  name only.

## Version checks

There is no `NBS.apiVersion` or `NBS.version` global. Use manifest dependency ranges
instead:

```json
{
  "dependencies": ["luna@^1.1", "laser", "nbsoffline@^2.0.0"]
}
```

- `luna` is a synthetic package that checks the Luna loader API version (currently
  `1.1.0`). You cannot create a mod named `luna`.
- `laser` carries the game build version (currently `70.820.1-21`).
- `nbsoffline`, `debugmenu` and `modloader` currently use version `2.0.0`.

## Logging and errors

Use `console.info`, `console.warn` and `console.error`. On Android the output goes to
logcat (Frida gadget output); the PC and web ports print it to their console. `Logger`
from `laser` is available as well (`Logger.info`, `Logger.warn`, `Logger.error`, ...).

A mod that throws while loading is listed with an error in the Mods menu / logs and is not
activated. Errors thrown later inside API callbacks are handled differently:

- event listeners registered with `GameEvents.on` / `once` are wrapped: one bad listener is
  logged and does not stop the others;
- battle hooks and `UI.onMovieClip` callbacks are wrapped too;
- **`GameEvents.onUpdate` callbacks and `GameEvents.onReady` callbacks are not wrapped** –
  an exception there interrupts the game's update pass. Catch your own errors in a loop
  or ready callback.

## Sealed mods (`.luna`)

The project ships built-in mods as sealed `.luna` containers. A container is QuickJS
bytecode encrypted with a key derived from the target APK's signing certificate, a device
identifier and a per-gadget engine key. Building one requires the Luna toolchain
(`lunac.py`) and the engine key held by the NBS build; it is not a community distribution
format.

For your own mods, use `"entrypoint": "main.js"` (or `.mjs`). The loader evaluates plain
source directly and the rest of the mod behaves identically. The default entrypoint is
`main.luna`, so a plain JavaScript mod **must** set `entrypoint` explicitly.

## Next steps

- [Mod manifest](Mod-Manifest) – all fields and version rules.
- [Events](Events) – wait for the right moment to run code.
- [Examples](Examples) – complete mods using the packages.
