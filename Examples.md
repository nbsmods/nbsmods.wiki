# Examples

Complete, small mods. Each one is a `manifest.json` plus a `main.js`; see
[Getting started](Getting-Started) for where to put them.

## Persistent kill counter

Counts battles in a per-mod JSON file and shows the total from a home button.

`manifest.json`:

```json
{
  "name": "com.example.kills",
  "version": "1.0.0",
  "entrypoint": "main.js",
  "dependencies": ["laser", "nbsoffline"]
}
```

`main.js`:

```js
import { GameEvents, ModStorage, UI } from "laser";
import { HomeButtons } from "nbsoffline";

const store = ModStorage.open("com.example.kills", { battles: 0 });

GameEvents.onReady(() => {
  HomeButtons.add({
    text: "KILL COUNTER",
    onClick() {
      UI.floater(`You have played ${store.get("battles")} battles`);
    },
  });
});

GameEvents.on("battleEnd", () => {
  store.set("battles", store.get("battles") + 1);
});
```

The file lives under the game data directory in `modstorage/com.example.kills.json` and is
safe to ship; it is created on first use. `store.set` saves immediately.

## Chat command that shows your stats

`manifest.json`:

```json
{
  "name": "com.example.stats",
  "version": "1.0.0",
  "entrypoint": "main.js",
  "dependencies": ["laser", "nbsoffline"]
}
```

`main.js`:

```js
import { ChatCommands, GameEvents } from "laser";
import { UserData, UserDataHelper } from "nbsoffline";

GameEvents.onReady(() => {
  ChatCommands.register("mystats", {
    usage: "/mystats",
    description: "show your offline stats",
    run() {
      return {
        text:
          `Trophies ${UserDataHelper.getTrophies()} | ` +
          `Coins ${UserData.coins} | Gems ${UserData.gems}`,
      };
    },
  });
});
```

## Damage-doubling brawler

`manifest.json`:

```json
{
  "name": "com.example.double",
  "version": "1.0.0",
  "entrypoint": "main.js",
  "dependencies": ["nbsoffline"]
}
```

`main.js`:

```js
import { Battle } from "nbsoffline";

Battle.onBrawler("ShotgunGirl", {
  onDealDamage(event) {
    event.damage *= 2;
  },
});
```

Use the internal character name from `characters.csv` (see [Game data](Game-Data)). In v70
Shelly is `ShotgunGirl`. Battle hooks can be registered at module load; they apply to
battles started later.

## A custom mode

The full kill-race example, including `replaceWinConditions` and launching the battle, is in
[Game modes](Game-Modes).

## More patterns

- [Battle hooks](Battle-Hooks) – damage, skills, deaths, custom win conditions.
- [UI](UI) – home buttons, popups, attached buttons and screen hooks.
- [Game data](Game-Data) – CSV rows, stats, Global IDs.
- [Laser API](Laser-API) – the game classes behind the helpers.
