# Storage, chat and debug

Three small APIs for mod state and in-game entry points.

## Per-mod storage

`NBS.storage(name, defaults?)` returns a JSON-backed store for one mod. The name may contain
letters, digits, `.`, `_` and `-`; it is used as the file name, so keep it stable across
versions.

```js
const store = NBS.storage("com.example.counter", { battles: 0 });

const battles = store.get("battles");
store.set("battles", battles + 1);
store.save();
```

- `get(key)` returns the current value.
- `set(key, value)` updates and saves immediately.
- `save()` writes the whole object.
- `data` is the plain object.
- Defaults are merged with the stored JSON on open.
- Corrupt JSON is ignored (defaults are used) and a warning is logged.

Use one store per mod, and do not store game data that can be re-read from the profile.

## Chat commands

`NBS.chat.command(name, command)` registers a `/name` command and returns an unsubscribe
function. Registering the same name twice throws.

```js
NBS.events.onReady(() => {
  NBS.chat.command("mystats", {
    usage: "/mystats",
    description: "show offline stats",
    aliases: ["stats"],
    run(args, io) {
      const user = NBS.home.user;
      return {
        text: `Trophies ${NBS.home.helper.getTrophies()} | Coins ${user.coins} | Gems ${user.gems}`,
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
| `aliases` | Optional extra names. |
| `trophiesOnly` | After `apply`, sync trophies instead of refreshing the whole home. |
| `run(args, io)` | Receives the arguments after the command name and an IO object. |

Return value:

```js
{
  text: "message to reply with", // optional
  apply: () => { /* change state */ }, // optional
}
```

When `apply` is present, the game runs it, saves the user profile, and refreshes the home
screen. `io` provides:

- `reply(text)`
- `refreshHome()`
- `syncHomeTrophies()`
- `selectedCharacterId()` – currently selected brawler, or `null`
- `inBattle`

Commands can be registered at any time; `onReady` is the safe place.

## Debug menu buttons

`NBS.debug.addButton(category, label, callback)` adds an entry to the game's debug menu:

```js
NBS.debug.addButton("My Mod", "Add 100 coins", () => {
  NBS.home.user.coins += 100;
  NBS.home.save();
  NBS.ui.floater("+100 coins");
});
```

- The category is created on first use.
- The callback is wrapped: an exception is shown as a floater instead of breaking the menu.
- Register once; calling `addButton` again adds another entry.

## Example: a command with a switch

```js
const store = NBS.storage("com.example.godmode", { enabled: false });

NBS.chat.command("nbsgod", {
  usage: "/nbsgod",
  description: "toggle damage immunity",
  run(args, io) {
    const enabled = !store.get("enabled");
    store.set("enabled", enabled);
    return {
      text: enabled ? "God mode enabled" : "God mode disabled",
      apply: () => {
        // the mode itself is implemented with NBS.battle hooks
      },
    };
  },
});

NBS.battle.everyCharacter({
  onDamaged(event) {
    if (store.get("enabled") && event.target.player && !event.target.player.isBot) {
      event.cancel = true;
    }
  },
});
```
