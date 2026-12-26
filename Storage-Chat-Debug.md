# Storage, chat and debug

Three small APIs for mod state and in-game entry points. They are imported from `laser`
(storage and chat) and `debugmenu` (debug menu).

## Per-mod storage: `ModStorage`

`ModStorage` from `laser` returns a JSON-backed store for one mod. The name may contain
letters, digits, `.`, `_` and `-`; it is used as the file name, so keep it stable across
versions.

```js
import { ModStorage } from "laser";

const store = ModStorage.open("com.example.counter", { battles: 0 });

const battles = store.get("battles");
store.set("battles", battles + 1);
```

- `ModStorage.open(name, defaults?)` – opens (or creates) `modstorage/<name>.json` in the
  app data directory. Stored JSON is merged over `defaults`.
- `get(key)` – returns the current value.
- `set(key, value)` – updates the object and **saves immediately**.
- `save()` – writes the whole object atomically (temporary file + rename).
- `data` – the plain object.
- `path` – full path of the JSON file.

An invalid name throws `Invalid storage name "..."`. Corrupt JSON is ignored (defaults are
used) and a warning is logged. Use one store per mod, and do not store game data that can
be re-read from the profile.

## Chat commands: `ChatCommands`

`ChatCommands.register(name, command)` from `laser` registers a `/name` command and returns
an unsubscribe function. Command names are case-insensitive. Registering a name that
already exists throws `Chat command /name already exists`; this includes the built-in
commands (`help`, `stats`, `trophies`, `settrophies`, `power`, `winstreak`, `coins`, `gems`,
`bling`, `elo`, `bptokens`, `name`, `unlockall`, `maxall`, `leaderboard`, `reset`) and
their aliases.

```js
import { ChatCommands, GameEvents, UI } from "laser";
import { UserData, UserDataHelper } from "nbsoffline";

GameEvents.onReady(() => {
  ChatCommands.register("mystats", {
    usage: "/mystats",
    description: "show offline stats",
    aliases: ["stats2"],
    run(args, io) {
      return {
        text:
          `Trophies ${UserDataHelper.getTrophies()} | Coins ${UserData.coins} | ` +
          `Gems ${UserData.gems}`,
      };
    },
  });
});
```

`Command` fields:

| Field | Meaning |
| --- | --- |
| `usage` | Shown by `/help`. |
| `description` | Shown by `/help <command>`. |
| `aliases` | Optional extra names (without the leading `/`). |
| `trophiesOnly` | After `apply`, sync home trophies instead of refreshing the whole home. |
| `run(args, io)` | Receives the arguments after the command name and an IO object. Must return `{ text, apply? }`. |

`run` return value:

```js
{
  text: "message to reply with", // required by the interface; empty string sends nothing
  apply: () => { /* change state */ }, // optional
}
```

When `apply` is present, the game runs it, saves the user data (`UserData.write()`), and
then refreshes the home screen (or syncs trophies when `trophiesOnly` is set and you are
not in battle). `io` provides:

- `reply(text)`
- `refreshHome()`
- `syncHomeTrophies()`
- `selectedCharacterId()` – currently selected brawler id, or `null`
- `inBattle` – boolean

Exceptions thrown by `run` are caught and replied as `Command failed: ...`. Commands can
be registered at any time; `onReady` is the safe place.

## Debug menu: `DebugMenu`

`DebugMenu` from the `debugmenu` package adds entries to the game's debug menu.

```js
import { DebugMenu } from "debugmenu";
import { HomeMode, UI } from "laser";
import { UserData } from "nbsoffline";

DebugMenu.addGameButton("My Mod", "Add 100 coins", () => {
  try {
    UserData.coins += 100;
    UserData.write();
    HomeMode.refresh();
    UI.floater("+100 coins");
  } catch (e) {
    UI.floater(`Failed: ${e}`);
  }
});
```

- `DebugMenu.addGameButton(category, label, onClick)` registers a button under a category
  name. The category is created on first use.
- The label is looked up as `TID_DEBUG_BUTTON_<label>` in the game's string table; if that
  entry does not exist, the literal label is shown. The category name likewise falls back
  to the literal string.
- The callback is a native button listener and is **not** wrapped in a safe error handler;
  guard risky code with `try`/`catch` yourself.
- Registering again adds another entry. The debug menu is rebuilt after a reload, and the
  registered entries are recreated automatically.
- `DebugMenu.addGameButton` can be called during mod evaluation (it registers a callback
  for when the menu is created); UI calls inside `onClick` happen only after a click.

### `Debug`, `DebugHud` and the menu instance

```js
import { Debug } from "debugmenu";

Debug.onCreate((menu, hud) => {
  hud.showMessages = true; // show Logger/console messages in the HUD
  hud.showFps = true;
  hud.showTps = true;
  hud.showMspt = true;
});
```

- `Debug.onCreate(callback)` calls `callback(menu, hud)` when the debug menu/HUD is created
  (and immediately if it already exists).
- `Debug.zoom` – get/set zoom (clamped to `0.5`–`2.0`); `Debug.DEFAULT_ZOOM`,
  `Debug.hasZoomOverride`.
- `Debug.debugMenu`, `Debug.debugButton`, `Debug.debugHud` – live instances (access after
  `onCreate`).
- `DebugHud` – `showMessages`, `showFps`, `showTps`, `showMspt`, `addMessage(line, type)`,
  `clear()`; `Logger.onLog` feeds it.
- `menu.createDebugMenuButton(id, categoryId?, callback?)` – low-level button creation
  using a numeric category enum. Prefer `DebugMenu.addGameButton` unless you need a
  specific built-in category.
- `DebugHud`/`DebugMenu` also expose `DebugButton` and `DebugMenuCategory` classes for
  advanced UI work.

## Example: a command with a switch

```js
import { ChatCommands, GameEvents, ModStorage } from "laser";
import { Battle } from "nbsoffline";

const store = ModStorage.open("com.example.godmode", { enabled: false });

GameEvents.onReady(() => {
  ChatCommands.register("nbsgod", {
    usage: "/nbsgod",
    description: "toggle damage immunity",
    run(args, io) {
      const enabled = !store.get("enabled");
      store.set("enabled", enabled);
      return {
        text: enabled ? "God mode enabled" : "God mode disabled",
      };
    },
  });
});

Battle.onEveryCharacter({
  onDamaged(event) {
    if (store.get("enabled") && event.target.player && !event.target.player.isBot) {
      event.cancel = true;
    }
  },
});
```
