# Getting started

A Luna mod is a directory containing a `manifest.json` and an entrypoint. The Luna loader
discovers mods at startup, resolves their dependencies and evaluates each entrypoint as a
JavaScript **ES module**. NBS Offline installs the `NBS` API before normal gameplay, so a
mod that depends on `nbsoffline` can use it immediately.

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
  "dependencies": ["nbsoffline"]
}
```

`main.js`:

```js
NBS.events.onReady(() => {
  NBS.ui.floater("Hello from com.example.hello");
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

## Loading and dependencies

- Every mod is evaluated once, in dependency order. All runtime mods share one global
  environment, so `globalThis.NBS` is visible to later mods.
- `NBS` is installed by the `nbsoffline` mod. A mod that uses `NBS` should declare:

  ```json
  "dependencies": ["nbsoffline"]
  ```

  Without that dependency the loader is free to evaluate your mod before `NBS` exists.
- Mods can import each other by package name:

  ```js
  import { helper } from "com.example.core";
  ```

  The other package must be installed and listed in `dependencies` (or
  `optionalDependencies`).
- The dependency string may carry a version range: `"com.example.core@^1.2.0"`.
  See [Mod manifest](Mod-Manifest) for the range grammar.
- A cycle in required dependencies prevents the mods from loading.

## API version check

The stable surface is versioned:

```js
if (!globalThis.NBS || NBS.apiVersion !== 1) {
  throw new Error("this mod needs the NBS API version 1");
}
```

`NBS.version` is the NBS Offline build version (for example `2.0.0`), not the API version.

## Logging and errors

Use `console.info`, `console.warn` and `console.error`. On Android the output goes to
logcat (Frida gadget output); the PC and web ports print it to their console.

A mod that throws while loading is listed with an error in the Mods menu / logs and is not
activated. Errors thrown later inside API callbacks are handled differently:

- event listeners registered with `NBS.events.on` are wrapped: one bad listener is logged
  and does not stop the others;
- battle hooks are wrapped too;
- **`NBS.events.onUpdate` callbacks are not wrapped** – an exception there interrupts the
  game's own update pass. Catch your own errors in an update loop.

## Next steps

- [Mod manifest](Mod-Manifest) – all fields and version rules.
- [Events](Events) – wait for the right moment to run code.
- [Examples](Examples) – complete mods using the API.
