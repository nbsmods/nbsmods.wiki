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
  "dependencies": ["nbsoffline"]
}
```

`main.js`:

```js
const store = NBS.storage("com.example.kills", { battles: 0 });

NBS.events.onReady(() => {
  NBS.ui.addHomeButton({
    text: `BATTLES ${store.get("battles")}`,
    onClick() {
      NBS.ui.floater(`You have played ${store.get("battles")} battles`);
    },
  });
});

NBS.events.on("battleEnd", () => {
  store.set("battles", store.get("battles") + 1);
});
```

The file lives under the game data directory in `modstorage/com.example.kills.json` and is
safe to ship; it is created on first use.

## Chat command that shows your stats

```js
NBS.events.onReady(() => {
  NBS.chat.command("mystats", {
    usage: "/mystats",
    description: "show your offline stats",
    run() {
      const user = NBS.home.user;
      return {
        text: `Trophies ${NBS.home.helper.getTrophies()} | Coins ${user.coins} | Gems ${user.gems}`,
      };
    },
  });
});
```

## Damage-doubling brawler

Use the internal character name from `NBS.data.rows("characters")`. In v70 Shelly is
`ShotgunGirl`.

```js
NBS.battle.brawler("ShotgunGirl", {
  onDealDamage(event) {
    event.damage *= 2;
  },
});
```

## A custom mode

The full kill-race example, including `replaceWinConditions` and launching the battle, is in
[Game modes](Game-Modes).

## More patterns

- [Battle hooks](Battle-Hooks) – damage, skills, deaths, custom win conditions.
- [UI](UI) – home buttons, popups, attached buttons.
- [Game data](Game-Data) – CSV rows, stats, Global IDs.
- [Engine API](Engine-API) – reach the classes behind the wrappers.
