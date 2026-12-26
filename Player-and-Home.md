# Player and home

Player state lives in `UserData`, a class with static fields exported by `nbsoffline`. It
is the offline profile: currency, brawlers, cosmetics, maps, ranked state and the Brawl
Pass. It is local data; there is no server to sync with.

```js
import { UserData, UserDataHelper, BrawlPass, EventManager } from "nbsoffline";
import { GameEvents, HomeMode, MessageManager, GlobalID } from "laser";
```

## The profile: `UserData`

| Field | Meaning |
| --- | --- |
| `playerName` | Profile name (`SCString`; read `.contents`). |
| `userId` | Account id (`LogicLong`). |
| `accountId` | Active profile account id, or `null`. |
| `coins`, `gems`, `blings` | Currency balances. |
| `brawlers` | `Brawler[]` – owned brawlers and their trophy/power data. |
| `skins` | `Skin[]` – available skin records. |
| `selectedBrawlers` | Character ids for the current loadout. |
| `selectedSkins`, `skinRandomizer`, `currentRandomSkins` | Skin selections. |
| `maps` | Custom maps. |
| `rankedElo`, `rankedHighestElo` | Ranked rating. |
| `fame` | Fame resource from the Brawl Pass. |
| `thumbnail`, `nameColor`, `thumbnail1`, `thumbnail2`, `battleCardEmote`, `title`, `playerFrame` | Cosmetic selections. |
| `frameLevels`, `frameLevel` | Player frame levels. |
| `profileBrawler` | Favourite brawler id for the profile, or `-1`. |
| `brawlPass` | The current `BrawlPassState`. |
| `quests` | The current `QuestState`. |
| `debugOptions` | Debug/theme/fps settings. |
| `replays` | Saved replay records. |
| `hasSeenBetaDialog` | Beta dialog flag. |

Each `Brawler` has:

- `character` – `LogicCharacterData`
- `name`, `cardID`, `skinID`, `setup` (`LogicHeroSetup`)
- `data` – profile record with `trophies`, `highestTrophies`, `powerLevel`,
  `powerPoints`, `state`, `masteryPoints`, `masteryClaimed`, `winstreak`,
  `highestWinstreak`, `unlocked`, `accessories` / `accessoryIdx`, `starpowers` /
  `starpowerIdx`, `overcharge`, `bonusSkill`, buddy cards, `gears`, `gear1`, `gear2`

Changes are in memory. Call `UserData.write()` to write the active profile to disk:

```js
UserData.coins += 500;
UserData.setName("My Name");
UserData.write();
```

Other `UserData` methods:

- `setName(value)` – changes the name and renames the active profile.
- `read()` / `write()` – load/save the active profile JSON.
- `load()` – called by the offline server during login; reloads profiles and user data.
- `reset()` – resets the active profile to default state and writes it.
- `createProfile(name, "offline", start)` – creates and activates a profile; `start` is
  `"scratch"` or `"maxed"`.
- `syncBrawlers()` – adds new CSV brawlers, fixes accessories and applies selected skins.
- `applySelectedSkins()`, `deriveSelectedSkins()`, `setBrawlerSkin(brawler, skinID)`,
  `getSkinCharacterID(skinID)`
- `limitReplays()` – keeps at most `UserData.MAX_REPLAYS` (30) replay files.

### Refreshing the home screen

Call `HomeMode.refresh()` from `laser` after changing something the home UI should redraw
immediately. It does nothing unless the game is in state 4 (home):

```js
import { HomeMode } from "laser";
import { UserData } from "nbsoffline";

UserData.coins += 500;
UserData.write();
HomeMode.refresh();
```

For trophy-only changes, `MessageManager.instance.syncHomeTrophies()` updates the live
avatar/daily data and notifies the home screen without rebuilding everything. It also does
nothing outside the home state.

## Helper: `UserDataHelper`

`UserDataHelper` is a static helper class exported by `nbsoffline`:

- `getTrophies()`, `getHighestTrophies()`
- `getBrawlerById(id)` – accepts a character Global ID (`16000000 + id`) or an instance id;
  returns `Brawler | null`
- `createDummyBrawler(brawlerId = 16000000, skinId = 29000000)`
- `getDefaultEmotes(character)`, `getDefaultSprays()`
- `getAllSkinIds()`, `getAllCosmeticIds()` → `{ globalId, characterId }[]`
- `getRankedRanks()`, `getRankedRankForElo(elo)`, `getRankedRank()`
- `isRankedLocation(name)`, `getRankedLocations()`
- `addRankedElo(delta)`, `awardRankedResult(won)` (`RANKED_WIN_ELO = 100`,
  `RANKED_LOSS_ELO = 60`)
- `getMapById(id)`, `deleteMapById(id)`, `getNextFreeMapId()`,
  `battlePlayerMapFromId(id)`
- `getBattleReplays()`, `readReplay(uuid)`,
  `writeReplay(battle, gameType, trophyChange, uuid)`

```js
import { UI } from "laser";
import { UserDataHelper } from "nbsoffline";

UI.floater(`Trophies: ${UserDataHelper.getTrophies()}`);
```

## Brawl Pass: `BrawlPass`

`BrawlPass` wraps the offline Brawl Pass and its persisted `UserData.brawlPass` state
(`state` getter; season `49`).

```js
import { BrawlPass } from "nbsoffline";

BrawlPass.addTiers(5);
BrawlPass.maxTiers();
BrawlPass.setTokens(1200);
BrawlPass.setPremium(true);
BrawlPass.setPlus(true);
BrawlPass.giveStarrDrop(0);
BrawlPass.giveRandomStarrDrop();
BrawlPass.giveChaosDrop(0);
BrawlPass.giveMegaBox();
BrawlPass.giveResource("coins", 1000);
```

`BrawlPass.giveResource(name, count)` accepts `coins`, `gems`, `credits`, `powerPoints`,
`bling`, `resourceKeys`, `brawlerKeys`, `skinKeys` and `buddyKeys`.

Other methods: `awardBattleTokens(won)` (150 win / 60 loss), `grantQuestTokens(amount)`,
`claim(track, season, index)` (tracks: `9` premium, `10` free, `12` plus),
`claimRandomReward()`, `purchaseVaultProduct(product)`, `buyTier(season)`, `reset()`
(clears tokens and claims), `apply(data)` / `applyResources(setCommodityCount)`, `fame`.

## Events

Use `GameEvents` from `laser`:

```js
import { GameEvents } from "laser";

const offHome = GameEvents.on("homeData", (home, avatar) => {
  // the offline server sent fresh home data
});

const offProfile = GameEvents.on("playerProfile", (profile) => {
  // a player profile was opened
});
```

Both return an unsubscribe function. See [Events](Events) for all events.

## Event slots: `EventManager`

`EventManager` from `nbsoffline` builds the home-screen event list:

- `EventManager.EVENT_TOTAL` – number of slots (`130`).
- `EventManager.EVENTS` – array of `EventData` (`EventData` from `laser`), including the
  ranked slot when supported. Each has `slot`, `location` (`LogicLocationData`) and `gmv`
  (`LogicGameModeUtil`).
- `EventManager.eventDataFromSlot(slot)` – finds an event by slot, or `null`.

```js
import { EventManager } from "nbsoffline";

const event = EventManager.eventDataFromSlot(1);
if (event) console.info(event.slot, event.location.name, event.gmv.name);
```

## Example: grant a daily bonus

```js
import { GameEvents, HomeMode, ModStorage, UI } from "laser";
import { UserData } from "nbsoffline";

const store = ModStorage.open("com.example.daily", { day: "" });

GameEvents.onReady(() => {
  const today = new Date().toISOString().slice(0, 10);
  if (store.get("day") == today) return;

  store.set("day", today);
  UserData.coins += 100;
  UserData.write();
  HomeMode.refresh();
  UI.floater("Daily bonus: 100 coins");
});
```

## Notes

- `UserData.write()` writes the whole profile; avoid calling it every frame.
- `HomeMode.refresh()` and `MessageManager.instance.syncHomeTrophies()` do nothing outside
  the home screen. Guard with `GameStateManager.instance.isState(4)` from `laser` if needed.
- Brawler trophies live on `UserData.brawlers[i].data`; use
  `UserDataHelper.getTrophies()` for totals.
- Profile and home data are reloaded after a game reload; re-read them on `onReady`.
