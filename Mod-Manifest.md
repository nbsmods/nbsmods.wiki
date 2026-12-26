# Mod manifest

Every mod has a `manifest.json`. The Luna loader reads it before evaluating anything; the
NBS mod loader also uses some fields to display the mod and to check for updates.

## Loader fields

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `name` | string | yes | Package name. Also used as the directory name. See the naming rules below. |
| `version` | string | yes | Dotted numeric version with an optional prerelease, e.g. `1.4.2` or `2.0.0-beta.3`. |
| `author` | string | no | Free-form author text. |
| `entrypoint` | string | no | Module file relative to the mod directory. Defaults to `main.luna`. Must end in `.luna`, `.js` or `.mjs`. |
| `dependencies` | string[] | no | Required packages, optionally with a range: `"name"` or `"name@range"`. |
| `optionalDependencies` | string[] | no | Soft dependencies: used for load order when present, never fail the mod. |
| `conflicts` | string[] | no | Packages that must not be selected. `breaks` is accepted as an alias. |
| `loadBefore` | string[] | no | Package names to evaluate before this mod when they are present. |
| `loadAfter` | string[] | no | Package names to evaluate after this mod when they are present. |
| `icon` | string | no | Icon file relative to the mod directory. Must not be absolute or contain `..`. |

Package names may contain letters, digits, `.`, `_`, `-` and `+`; they must not start with
`.` and may not be `luna`. Maximum length is 127 characters. The entrypoint path must stay
inside the package: no leading `/`, no `\`, no empty segments and no `.`/`..` components.
Lists may contain at most 64 entries and `manifest.json` must be at most 1 MiB.

## Display and update fields

These are read by NBS's mod loader and update UI. They are optional but make a mod look
right in the Mods menu.

| Field | Type | Meaning |
| --- | --- | --- |
| `displayName` | string | Name shown instead of `name`. |
| `description` | string | Description shown in the mod card. |
| `localized` | object | Per-field translations: `{ "displayName": { "EN": "...", "DE": "..." }, "description": { ... }, "author": { ... } }`. Each field may be a string or a language map; references fall back to `EN`, then to the first value. |
| `updateUrl` | string | `https://` URL used by the update checker. |
| `assetOnly` | boolean | Marks a package that only carries assets; the UI treats it differently. |
| `files` | string[] | Extra files that belong to the package (asset packs, patches). |
| `contentSha` | string | Content revision used by the hosted updater. |
| `runtime` | object | Native runtime payload used by built-in packages (gadget / PC runtime). Not needed by normal mods. |
| `nativeLibraries` | object | Native library paths, as used by the built-in game package. Not needed by normal mods. |

An `assetOnly` package still needs an entrypoint file; the converter generates a no-op
`main.js`.

## Version ranges

A dependency without a range means "any installed copy". With a range, these forms are
supported (space-separated terms must all match, `||` separates alternatives):

| Range | Matches |
| --- | --- |
| `1.2.3` | exactly `1.2.3` |
| `=1.2.3` | exactly `1.2.3` |
| `1.2` or `1.2.x` | `[1.2.0, 1.3.0)` |
| `1` or `1.x` | `[1.0.0, 2.0.0)` |
| `*` | any version |
| `>1.2.2` | above `1.2.2` |
| `>=1.2.2` | `1.2.2` and above |
| `<2.0.0` | below `2.0.0` |
| `<=2.0.0` | at most `2.0.0` |
| `~1.2.3` | `[1.2.3, 1.3.0)` |
| `^1.2.3` | `[1.2.3, 2.0.0)` |
| `^0.2.3` | `[0.2.3, 0.3.0)` |
| `^0.0.3` | `[0.0.3, 0.0.4)` |

Prereleases are only accepted when the range itself names one for the same core version
(`^1.2.3-beta` accepts `1.2.3-rc`), or when the dependency omits a range / uses `*`.

A dependency on the synthetic package `luna` checks the Luna loader API version. The
current loader API is `1.1.0`, so `"luna@^1.1"` is a valid guard. You cannot create a mod
named `luna`.

## Entrypoints

| Extension | Behaviour |
| --- | --- |
| `.js`, `.mjs` | Read as source and compiled as an ES module. No build step; use this for community mods. |
| `.luna` | Sealed QuickJS bytecode container, decrypted with binding data. Built by the project toolchain only. |

The file is evaluated as a module, so top-level `import` and `export` work. Luna resolves
imports by package name: `import { LogicDataTables } from "laser"` and
`import { Battle } from "nbsoffline"` load those built-in packages, and
`import x from "com.example.core"` loads another mod's exports.

The default entrypoint is `main.luna`; if you use plain JavaScript, set `entrypoint`
explicitly.

## Archive layout

The Mods menu installer accepts a `.zip`:

```text
hello.zip
  manifest.json
  main.js
  icon.png
```

or with a single wrapping directory:

```text
hello.zip
  hello/
    manifest.json
    main.js
    icon.png
```

More than one wrapping level, or `manifest.json` missing from either place, is rejected.
The installer requires `name` and `version`, refuses to replace built-in mods, and writes
the package under its manifest `name`.

## Example

```json
{
  "name": "com.example.counter",
  "displayName": "Battle Counter",
  "description": "Counts battles and shows the total on the home screen.",
  "version": "1.2.0",
  "author": "you",
  "icon": "icon.png",
  "entrypoint": "main.js",
  "dependencies": ["laser", "nbsoffline"],
  "optionalDependencies": ["debugmenu"],
  "localized": {
    "displayName": { "EN": "Battle Counter", "DE": "Kampfzähler" },
    "description": { "EN": "Counts battles.", "DE": "Zählt Kämpfe." }
  }
}
```

`icon.png` is optional; when it is missing the Mods menu uses a placeholder.
