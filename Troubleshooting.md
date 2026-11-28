# Troubleshooting

## The mod is not in the Mods menu

- `manifest.json` must have a valid `name` and a `version`.
- The directory name should equal `name`.
- If you installed a zip, `manifest.json` must be at the archive root or inside exactly one
  wrapping folder.
- Restart the game. Mods are discovered at startup.

## `NBS is undefined`

The mod loaded before `nbsoffline` installed the API. Add:

```json
"dependencies": ["nbsoffline"]
```

and make sure `nbsoffline` is enabled.

## `unknown brawler "..."`

Character names are internal CSV names, not display names. In v70 Shelly is
`ShotgunGirl`, Colt is `Gunslinger`. Run:

```js
NBS.data.rows("characters")
```

and use one of those names.

## `… is not loaded yet, use NBS.events.onReady`

CSV tables and game data are not available during early boot. Wrap the call in
`NBS.events.onReady(() => { ... })`, and re-read data after a reload.

## A custom mode never ends

If you registered it with `replaceWinConditions: true`, the game's own timer and win checks
are skipped. End it yourself:

```js
checkWinner(server) {
  if (server.ticksGone > server.totalTicks) return 0;
  return null;
}
```

or call `NBS.battle.setWinner(team, server)`.

## `NBS.battle.start` throws

- A battle is already running. Call `NBS.battle.stop()` or wait for it to end.
- `gmv`/`location` is not valid for the current game version. Use a registered mode and its
  `baseGmv`/`baseLocation`, or check the value in the game data.
- The call was made before `onReady`; the game data and player must be loaded.

## A button does not appear

- `NBS.ui.addHomeButton` / `createButton` default to `sc/ui.sc` / `popover_button_blue`.
  Pass `scFile` + `exportName` for a different clip.
- For `NBS.ui.addButton`, the `parent` is an SC export name. The hook only runs when that
  clip is constructed, so the screen must be opened after the hook is registered.
- `text` only appears if the clip has one of the known text fields (`txt`, `text`, `label`,
  `title_txt`, `name_txt`, `button_txt`).

## Sealed `.luna` fails to load

A sealed container is bound to the target APK certificate, device and engine key. Use a
`.js`/`.mjs` entrypoint for community mods. See [Getting started](Getting-Started).

## Errors after a game update

Internal class names, CSV columns and offsets change with the game version. Prefer the
stable `NBS` helpers; if you use [NBS.engine](Engine-API), re-check offsets and field names
against the new build.

## Logs

Use `console.info` / `console.error`. On Android they go to logcat; on PC check the launcher
log. Errors from `NBS.battle.start` include a stack trace in the same output.
