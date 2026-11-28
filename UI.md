# UI

`NBS.ui` covers the small things a mod needs on screen: floaters, confirmation popups,
text IDs, home-screen buttons and buttons attached to existing movie clips.

All UI work must run on the game thread, normally after `NBS.events.onReady` – the resource
manager and the stage do not exist before that.

## Messages and popups

### `NBS.ui.floater(text)`

Shows the game's floating text at the default position.

```js
NBS.ui.floater("Hello");
```

### `NBS.ui.confirm(title, body, onConfirm, yes = "OK", no = "Cancel")`

Shows a two-button question popup. `onConfirm` runs only when the yes button is pressed;
the no button just closes it.

```js
NBS.ui.confirm("Reset?", "This clears your counter.", () => {
  counter.set("value", 0);
});
```

### `NBS.ui.text(tid)`

Resolves a game string ID and returns its text. Returns an empty string for unknown IDs.

```js
const label = NBS.ui.text("TID_HOME_BUTTON_PLAY");
```

## Movie clips and SC files

The game's UI is built from `.sc` files and exported movie clips. Two resource roots are
used:

- a path that starts with `/` is loaded through `LunaAssets` (Luna asset paths),
- anything else goes through the game's `ResourceManager`.

### `NBS.ui.loadSc(path)`

Loads an SC file so its exports can be requested. Returns `true` when the file is loaded
(or was already loaded), `false` when it is missing.

### `NBS.ui.movieClip(scFile, exportName)`

Returns a `MovieClip` and throws if the file or export does not exist.

```js
const clip = NBS.ui.movieClip("sc/ui.sc", "button_blue");
```

### `NBS.ui.onMovieClip(exportName, callback)`

Calls `callback(clip, exportName)` whenever a movie clip with that export name is
constructed. Returns an unsubscribe function. This is how you inject a button into a
screen that is rebuilt often.

```js
const stop = NBS.ui.onMovieClip("settings_popup", (clip) => {
  // clip is the newly created MovieClip
});
```

## Home-screen buttons

### `NBS.ui.addHomeButton(options)`

Adds a button to the home screen, below the club/friends buttons. Returns an unsubscribe
function that removes it.

```ts
interface HomeButtonOptions {
  onClick: () => void;
  scFile?: string;      // defaults to "sc/ui.sc"
  exportName?: string;  // defaults to "popover_button_blue"
  text?: string;        // label, if the clip has a known text field
  x?: number;           // explicit position; omit to use the default stack
  y?: number;
}
```

```js
NBS.events.onReady(() => {
  NBS.ui.addHomeButton({
    text: "COUNTER",
    onClick() {
      NBS.ui.floater("You pressed the button");
    },
  });
});
```

If `scFile`/`exportName` are omitted, the button uses the game's
`sc/ui.sc` / `popover_button_blue` clip. The label is applied to the first text field named
`txt`, `text`, `label`, `title_txt`, `name_txt` or `button_txt`.

## Buttons in existing screens

### `NBS.ui.addButton(options)`

Attaches a button to every movie clip with the given export name, including future
instances. Returns a detach function.

```ts
interface AttachOptions extends ButtonOptions {
  parent: string;                                  // SC export name
  child?: string;                                  // dot path inside the clip, e.g. "content.button_row"
  match?: (clip: MovieClip) => boolean;            // filter instances
}
```

```js
const detach = NBS.ui.addButton({
  parent: "player_profile_popup",
  child: "content",
  text: "COPY NAME",
  onClick() {
    NBS.ui.floater("copied");
  },
});
```

The hook fires when the parent clip is constructed. Use `match` when the same export is used
for several dialogs and you only want one of them.

### Standalone buttons

| Call | Purpose |
| --- | --- |
| `NBS.ui.createButton(options)` | Build a `GameButton` from an SC export and return it. Throws if the clip is missing. |
| `NBS.ui.addButtonTo(parent, options)` | Same, then `parent.addChild(button)`. |
| `NBS.ui.makeButton(clip, onClick)` | Wrap an existing `MovieClip` in a clickable `GameButton`. |

```ts
interface ButtonClipOptions {
  scFile?: string;
  exportName?: string;
  text?: string;
}

interface ButtonOptions extends ButtonClipOptions {
  onClick: () => void;
  x?: number;
  y?: number;
  scale?: number;
}
```

```js
const button = NBS.ui.createButton({
  text: "TEST",
  x: 40,
  y: 300,
  onClick: () => NBS.ui.floater("clicked"),
});

someSprite.addChild(button);
```

## Home page object

### `NBS.ui.onHomePage(callback)`

Calls `callback(page)` whenever the home page is constructed. `page` is the `HomePage`
instance with its `clubButton`, `friendsButton` and other fields. Returns an unsubscribe
function.

```js
NBS.ui.onHomePage((page) => {
  console.info("home built");
});
```

## Practical notes

- Do not cache `MovieClip` references across screens; use `onMovieClip` and attach when a
  fresh clip exists.
- `text` only works when the clip contains one of the known text fields. A clip without a
  label simply shows no text.
- Adding a button twice creates two buttons. Keep the unsubscribe function and call it when
  your mod is disabled.
- The game's own button clips expect a listener; `NBS.ui.makeButton` and `createButton` set
  that up for you.
- SC paths are engine resources. Test a path with `NBS.ui.loadSc(path)` first if you only
  want to know whether it exists.
