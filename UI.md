# UI

There is no `NBS.ui` object. The UI surface is split between:

- `UI`, `UIScreen`, `UIElement`, `MovieClip`, `TextField`, `GameButton`, ... from `"laser"`
- `Buttons` and `HomeButtons` from `"nbsoffline"`

```js
import { UI, MovieClip, GameButton, TextField, ResourceManager } from "laser";
import { Buttons, HomeButtons } from "nbsoffline";
```

All UI work must run on the game thread, normally after `GameEvents.onReady` – the
resource manager and the stage do not exist before that.

## Messages and popups

### `UI.floater(text)`

Shows the game's floating text at the default position.

```js
UI.floater("Hello");
```

### `UI.confirm(title, body, onConfirm, yes = "OK", no = "Cancel")`

Shows a two-button question popup. `onConfirm` runs only when the yes button is pressed;
the no button just closes it.

```js
UI.confirm("Reset?", "This clears your counter.", () => {
  store.set("value", 0);
});
```

### `UI.text(tid)`

Resolves a game string ID via `StringTable.getString(tid)` and returns its `.contents`.

```js
const label = UI.text("TID_HOME_BUTTON_PLAY");
```

## Movie clips and SC files

The game's UI is built from `.sc` files and exported movie clips. Two resource roots are
used:

- a path that starts with `/` is loaded through `LunaAssets` (a real file path, e.g. an
  asset shipped in your mod),
- anything else (such as `sc/ui.sc`) goes through the game's `ResourceManager`.

### `UI.loadSc(path)`

Loads an SC file from a Luna asset path so its exports can be requested. Returns `true`
when the file is loaded (or was already loaded), `false` when the file is missing.

### `UI.movieClip(scFile, exportName)`

Returns a `MovieClip` from `ResourceManager` (or `LunaAssets` when `scFile` starts with
`/`). Check `clip.isNull` when the export may be missing.

```js
const clip = UI.movieClip("sc/ui.sc", "button_blue");
```

### `UI.onMovieClip(exportName, callback)`

Calls `callback(clip, exportName)` whenever a movie clip with that export name is
constructed. Returns an unsubscribe function. This is how you inject something into a
screen that is rebuilt often.

```js
const stop = UI.onMovieClip("settings_popup", (clip) => {
  // clip is the newly created MovieClip
});
```

Pass `"*"` as `exportName` to receive every constructed clip; the `exportName` argument
tells you which one it is.

## Screens collected by name: `UI.screen(name)`

`UI.screen(name).onReady(callback)` watches game screens/movie clips by name and calls
`callback(screen)` with a `UIScreen`.

- `name` is the exported clip name, for example a popup or screen export.
- It returns an unsubscribe function.
- If a matching screen is already active, the callback is called immediately.
- Callbacks are wrapped: an exception is logged and does not break the UI hook.

This screen discovery currently supports **Android ARM64 only**; calling `UI.screen` on
another platform throws `UI discovery currently supports Android ARM64 only`.

```js
const stop = UI.screen("player_profile_popup").onReady((screen) => {
  screen.addButton({
    text: "COPY NAME",
    x: 100,
    y: 200,
    onClick() {
      UI.floater("clicked");
    },
  });
});
```

## `UIScreen` and `UIElement`

### `UIScreen`

- `root` – the root `UIElement`
- `find(name)` – searches the whole tree for a named element (returns `UIElement | null`)
- `scrollArea` / `scrollBar` – first scroll area / scroll bar element, or `null`
- `onUpdate(callback)` – calls `callback(dt)` every frame while the screen lives; returns
  an unsubscribe function. Callback errors are logged.
- `disposed` – whether the underlying screen was destroyed
- `onDispose(callback)` – runs when the screen is destroyed
- `addButton(options)` → `UIElement`
- `addScrollArea(options)` → scroll area element

`UIScreen.addButton(options)` options:

| Option | Meaning |
| --- | --- |
| `text` | Button label (required). |
| `x`, `y` | Position inside the parent (defaults to `0, 0`). |
| `scale` | Scale factor (defaults to `1`). |
| `file` | SC file, defaults to `"sc/ui.sc"`. |
| `exportName` | Clip export, defaults to `"popover_button_blue"`. |
| `parent` | `UIElement` to add the button to (defaults to the screen root). |
| `onClick` | Called when the button is pressed. Errors are logged. |

It uses `ResourceManager` for the clip (so it expects a game SC path, not a `/` Luna asset
path) and throws if the button movie clip is not found.

`UIScreen.addScrollArea(options)` options: `x`, `y`, `width`, `height` (positive),
`direction?` (`"horizontal"`, `"vertical"`, `"both"`, `"none"`), `parent?`. The returned
element has `direction`, `content` (the inner `UIElement`) and `refresh()`.

### `UIElement`

A wrapper around a live `DisplayObject`/`Sprite`/`TextField`.

- `native` – the underlying display object wrapper
- `name` – instance name where known
- `x`, `y`, `width`, `height`, `visible`, `scale` (get/set)
- `text` (setter) – changes text when the element is a text field; otherwise throws
  `UI element is not a text field`
- `children` – direct child elements
- `walk()` – generator over this element and all descendants
- `find(name)` – searches by name / child field / text field name
- `scrollArea`, `scrollBar`
- `setXY(x, y)`, `add(child: UIElement)`

### `UI.viewport`

Returns `{ width, height }` in the game's coordinate space, adjusted for the stage safe
margins.

### `UI.popup(options)`

Shows a `GenericPopup` and returns a tracked `UIScreen`.

| Option | Meaning |
| --- | --- |
| `exportName` | Clip export, defaults to `"screen_area"`. |
| `file` | SC file, defaults to `"sc/ui.sc"`. |
| `title` | Optional title written to the popup's `title_txt` field. |

### `UI.grid(items, options)`

Positions an array of `UIElement`s in a grid:

```js
UI.grid(elements, {
  direction: "vertical", // or "horizontal"
  lanes: 3,
  cellWidth: 120,
  cellHeight: 90,
  gap: 8,
});
```

`lanes` must be a positive integer and cell sizes must be positive.

## Home-screen buttons

### `HomeButtons.add(options)`

Adds a button to the home screen below the club/friends buttons. Returns an unsubscribe
function that removes it. Works with `GameEvents.onReady`.

```ts
interface HomeButtonOptions {
  onClick: () => void;
  scFile?: string;      // defaults to "sc/ui.sc"
  exportName?: string;  // defaults to "popover_button_blue"
  text?: string;        // label, if the clip has a known text field
  x?: number;           // explicit position; set both x and y
  y?: number;
}
```

```js
import { GameEvents, UI } from "laser";
import { HomeButtons } from "nbsoffline";

GameEvents.onReady(() => {
  HomeButtons.add({
    text: "COUNTER",
    onClick() {
      UI.floater("You pressed the button");
    },
  });
});
```

If `scFile`/`exportName` are omitted, the button uses the game's
`sc/ui.sc` / `popover_button_blue` clip. The label is applied to the first text field named
`txt`, `text`, `label`, `title_txt`, `name_txt` or `button_txt`; if no such field exists,
the button's native text is set instead. Buttons are recreated when the home page is
rebuilt and are hidden/shown with the club button. Setting only `x` or only `y` falls
back to the default stack position.

## Buttons on existing clips

### `Buttons.attach(options)`

Attaches a button to every movie clip with the given export name, including future
instances. Returns a detach function that stops the hook and hides the created buttons.

```ts
interface AttachOptions extends ButtonOptions {
  parent: string;                                  // SC export name
  child?: string;                                  // dot path inside the clip, e.g. "content.button_row"
  match?: (clip: MovieClip) => boolean;            // filter instances
}
```

```js
const detach = Buttons.attach({
  parent: "player_profile_popup",
  child: "content",
  text: "COPY NAME",
  onClick() {
    UI.floater("copied");
  },
});
```

The hook fires when the parent clip is constructed. Use `match` when the same export is used
for several dialogs and you only want one of them.

### Standalone buttons

| Call | Purpose |
| --- | --- |
| `Buttons.create(options)` | Build a `GameButton` from an SC export and return it. Throws if the clip is missing. |
| `Buttons.add(parent, options)` | Same, then `parent.addChild(button)`. Returns the `GameButton`. |
| `Buttons.wrap(clip, onClick)` | Wrap an existing `MovieClip` in a clickable `GameButton`, preserving its position. |

```ts
interface ButtonClipOptions {
  scFile?: string;      // defaults to "sc/ui.sc"
  exportName?: string;  // defaults to "popover_button_blue"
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
const button = Buttons.create({
  text: "TEST",
  x: 40,
  y: 300,
  onClick: () => UI.floater("clicked"),
});

someSprite.addChild(button);
```

`Buttons` accepts a `/`-prefixed `scFile` through `LunaAssets`; otherwise it uses
`ResourceManager`.

## Home page object

### `UI.onHomePage(callback)`

Calls `callback(page)` whenever the home page is constructed. `page` is the `HomePage`
instance with its `clubButton`, `friendsButton`, `supercellIdButton` and
`getButton(name)` members. Returns an unsubscribe function.

```js
UI.onHomePage((page) => {
  console.info("home built");
});
```

## Game UI classes from `laser`

### `MovieClip`

- `getTextFieldByName(name)` → `TextField` (check `.isNull`)
- `getChildByName(name)` → `MovieClip`
- `childAt(index)` → `MovieClip`
- `stop()`, `play()`, `gotoAndStop(frame)`, `stopped`, `totalFrames`, `childCount`,
  `stopAll(frame?)`
- `setChildVisible(name, visible)`
- `setText(field, text)` – `text` must be an `SCString`
- `static isLoaded(file)`, `static getCSV(file)` → `{ getTable() }`

### `Sprite` and `DisplayObject`

- `Sprite.addChild(child)`, `addChildAt(child, index)`, `removeChild(child)`,
  `removeChildAt(index)`, `replaceChild(oldChild, newChild)`, `parent`
- `DisplayObject`: `x`, `y`, `width`, `height`, `visible`, `alpha`, `scaleX`, `scaleY`,
  `shearX`, `shearY`, `setXY(x, y)`, `setPixelSnappedXY(x, y)`, `hide()`, `show()`,
  `index`, `isNull`, `isMovieClip`, `equals(other)`

### `TextField`

- `text` – getter returns an `SCString`, setter accepts a string or `SCString`
- `fontSize`, `colorsEnabled`

### `GameButton` and `IButtonListener`

- `movieClip` (get/set), `buttonListener` (set an `IButtonListener`),
  `interactive`
- `text = new SCString("label")`
- `setText(text: SCString, verticallyCentered)`, `setTextAt(field, text: SCString)`
- `GameButton.replaceClip(parent, name, listener)` – turns a placeholder clip into a button
- `new IButtonListener((listenerPtr, buttonPtr) => { ... })`; call `dispose()` when done

### `GUI`, popups and dialogs

- `GUI.instance.showFloaterTextAtDefaultPos(text, a3?, color?)`
- `GUI.instance.showPopup(popupPtr, center?, allowDuplicateType?, animateIn?)`
- `GUI.instance.layer` – root UI `Sprite`
- `GUI.setValueWithIcon(icon, textField, value, fallback?)`
- `new GenericPopup(exportName?, scFile?, screenHeader?)`; `popup.close()`
- `new QuestionPopup(title, body, yes, no, onConfirm).show()`
- `PopupBase.close()`

### Resources, stage and misc

- `ResourceManager.getMovieClip(scFile, exportName)`, `ResourceManager.isLoaded(file)`,
  `ResourceManager.getCSV(file)` → `{ getTable() }`
- `Stage.instance.addChild(child)`, `removeChild(child)`, `safeMarginLeft/Right/Top/Bottom`,
  `pointSize`, `unk1`/`unk2` (stage size), `objectsAt(x, y)`, `mouseWheel(notches, x, y)`
- `Screen.width`, `Screen.height`
- `MovieClipHelper.setTextFieldVerticallyCentered(textField)`,
  `MovieClipHelper.setTextAndScaleIfNecessary(textField, text, a3, a4)`
- `NativeDialog.show(title, description, buttonNeutral, listener, buttonPositive?, buttonNegative?)`
  with `NativeDialog.BUTTON_POSITIVE`, `BUTTON_NEUTRAL`, `BUTTON_NEGATIVE`
- `Keyboard.isDown(keyCode)`, `Keyboard.on(listener)`, `Keyboard.onPress(keyCode, callback)`
  (PC runtime keyboard input)
- `TextInput` – low-level text-entry overlay (`TextInput.refresh()`, `forget()`, `destruct()`)

## Practical notes

- Do not cache `MovieClip` references across screens; use `UI.onMovieClip`,
  `UI.screen(...).onReady` or `UI.onHomePage` and attach when a fresh clip exists.
- Keep the unsubscribe/detach function for every hook and button you register.
- Adding a button twice creates two buttons.
- The game's own button clips expect a listener; `Buttons` and `UIScreen.addButton` set that
  up for you.
- SC paths are engine resources. Test a path with `UI.loadSc(path)` / `ResourceManager.isLoaded(path)`
  if you only want to know whether it exists.
- `UIElement` methods throw `UI screen has been destroyed` if the screen was disposed while
  you still hold an element.
