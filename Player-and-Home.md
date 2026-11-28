# Player and home

`NBS.home` is the offline profile: currency, brawlers, cosmetics, maps, ranked state and the
Brawl Pass. It is local data; there is no server to sync with.

## The profile

`NBS.home.user` is the live `UserData` object. Useful fields:

| Field | Meaning |
| --- | --- |
| `name` | Profile name (`SCString`; read `.contents`). |
| `coins`, `gems`, `blings` | Currency balances. |
| `brawlers` | `Brawler[]` – owned brawlers and their trophy/power data. |
| `selectedBrawlers` | Three character ids for the current loadout. |
| `selectedSkins` | Skin ids for the selected brawlers. |
| `maps` | Custom maps. |
| `rankedElo`, `rankedHighestElo` | Ranked rating. |
| `thumbnail`, `nameColor`, `title`, `playerFrame` | Cosmetic selections. |
| `brawlPass` | The current Brawl Pass state object. |

Changes are in memory. Call `NBS.home.save()` to write them to disk:

```js
const user = NBS.home.user;
user.coins += 500;
user.setName("My Name");
NBS.home.save();
```

`NBS.home.refresh()` re-sends the home data when you are on the home screen; use it after
changing something the UI should redraw immediately.

## Helper

`NBS.home.helper` is `UserDataHelper`:

- `getTrophies()`, `getHighestTrophies()`
- `getBrawlerById(globalId)`
- `createDummyBrawler(characterId?, skinId?)`
- `getMapById(id)`, `getNextFreeMapId()`, `deleteMapById(id)`
- `getRankedRank()`, `getRankedRankForElo(elo)`, `isRankedLocation(name)`
- `getAllSkinIds()`, `getAllCosmeticIds()`

```js
NBS.ui.floater(`Trophies: ${NBS.home.helper.getTrophies()}`);
```

## Brawl Pass

`NBS.home.brawlPass` wraps the offline Brawl Pass:

```js
const pass = NBS.home.brawlPass;

pass.addTiers(5);
pass.maxTiers();
pass.setTokens(1200);
pass.setPremium(true);
pass.setPlus(true);
pass.giveStarrDrop(0);
pass.giveRandomStarrDrop();
pass.giveChaosDrop(0);
pass.giveMegaBox();
pass.giveResource("coins", 1000);
```

`object.giveResource(name, count)` accepts `coins`, `gems`, `credits`, `powerPoints`, `bling`,
`resourceKeys`, `brawlerKeys`, `skinKeys` and `buddyKeys`.

`reset()` clears tokens/claims; `state` is the raw `BrawlPassState`.

## Events

```js
NBS.home.onHomeData((home, avatar) => {
  // the offline server sent fresh home data
});

NBS.home.onProfile((profile) => {
  // a player profile was opened
});
```

Both return an unsubscribe function. `NBS.events.on("homeData", ...)` and
`NBS.events.on("playerProfile", ...)` are equivalent.

## Example: grant a daily bonus

```js
const store = NBS.storage("com.example.daily", { day: "" });

NBS.events.onReady(() => {
  const today = new Date().toISOString().slice(0, 10);
  if (store.get("day") == today) return;

  store.set("day", today);
  NBS.home.user.coins += 100;
  NBS.home.save();
  NBS.home.refresh();
  NBS.ui.floater("Daily bonus: 100 coins");
});
```

## Notes

- `save()` writes the whole profile; avoid calling it every frame.
- `refresh()` does nothing outside the home screen. Guard with `NBS.engine.stateId` if you
  need to know.
- Brawler trophies live on `user.brawlers[i].data`; use `helper.getTrophies()` for totals.
- Profile and home data are replaced after a game reload; re-read them on `onReady`.
