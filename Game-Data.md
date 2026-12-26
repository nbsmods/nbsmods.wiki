# Game data

The game reads most of its configuration from CSV tables (`csv_logic/*.csv`). The `laser`
package exposes those tables (`CSVTable`, `CSVRow`), the typed `LogicData` wrappers the
game uses, and `LogicDataTables` for name/id lookups. There is no `NBS.data` object.

```js
import {
  GameEvents,
  LogicDataTables,
  LogicData,
  CSVTable,
  CSVRow,
  GlobalID,
  ResourceManager,
  StringTable,
} from "laser";
```

**Everything here requires loaded assets.** Call it from `GameEvents.onReady` (or later);
otherwise the game data is not loaded yet.

## Table names and paths

`LogicDataTables.getDataByName` / `findDataByName` take a **table id** (see below) and a
row name from that table. Raw CSV files are loaded by file path through `ResourceManager`:

```js
const table = ResourceManager.getCSV("csv_logic/characters.csv").getTable();
```

Use the full `csv_logic/<name>.csv` path. The returned `CSVTable` is the raw table.

## Lookups with `LogicDataTables`

### By name and table id

```js
const shelly = LogicDataTables.getDataByName("ShotgunGirl", 16);
if (!shelly.isNull) {
  console.info(shelly.name, shelly.getIntegerValue("Hitpoints"));
}

const maybeColt = LogicDataTables.findDataByName("Gunslinger", 16);
if (maybeColt) console.info("found", maybeColt.name);
```

| Call | Returns |
| --- | --- |
| `LogicDataTables.getDataByName(name, tableId)` | `LogicData`; when the row does not exist it logs an error and returns a null wrapper (`isNull === true`). |
| `LogicDataTables.findDataByName(name, tableId)` | The same wrapper, or `null` when it is null (logs the missing row as well). |
| `LogicDataTables.getDataById(globalId)` | `LogicData`; **throws** `No game data for global ID …` when the pointer is null. |
| `LogicDataTables.getGameModeVariationData(gmv)` | Cached `LogicGameModeUtil` with `gmv` set. |
| `LogicDataTables.getComponents(names)` | Resolves a `;`-separated list of component names to `LogicCharacterComponentData[]` (table 113). |
| `LogicDataTables.getTable(id)` | `LogicDataTable` wrapper around a game data table. |
| `LogicDataTables.getTableByName(name)` | Native pointer to a named table. |
| `LogicDataTables.getTableRow(table, index)` | Native row pointer. |
| `LogicDataTables.clearCache()` | Clears the data and CSV caches (call after a reload or a CSV patch). |
| `LogicDataTables.globals` | Native pointer to the globals table. |
| `LogicDataTables.goldData`, `blingData`, `heroLvlUpMaterialData` | Resource `LogicData` rows used for currency/XP. |

### Table ids

`getDataById` picks the wrapper class from the Global ID class id; `getDataByName` uses the
table id you pass. Registered ids:

| Id | Data |
| --- | --- |
| `6` | projectiles (`LogicProjectileData`) |
| `15` | locations (`LogicLocationData`) |
| `16` | characters (`LogicCharacterData`) |
| `17` | area effects (`LogicAreaEffectData`) |
| `18` | items (`LogicItemData`) |
| `20` | skills (`LogicSkillData`) |
| `23` | cards (`LogicCardData`) |
| `27` | tiles (`LogicTileData`) |
| `29`, `44` | skins (`LogicSkinData`) |
| `41`, `47` | themes (`LogicThemeData`) |
| `48` | game mode variations (`LogicGameModeUtil`, usually via `getGameModeVariationData`) |
| `50` | accessories/gadgets (`LogicAccessoryData`) |
| `60` | carryables (`LogicCarryableData`) |
| `62` | gear boosts (`LogicGearBoostData`) |
| `87`, `117` | status effects (`LogicStatusEffectData`) |
| `108` | traits (`LogicTraitData`) |
| `113` | character components (`LogicCharacterComponentData`) |
| `150` | area effect logic rows (`LogicAreaEffectData`) |

Other class ids return the base `LogicData` wrapper (for example emotes use table `52`,
sprays `68`, player thumbnails `28`, name colors `43`, titles `76`, player frames `85`).
Check the CSV column names and read them with `getValue` / `getIntegerValue` /
`getBooleanValue` when there is no typed getter.

## Reading a `LogicData`

| Call | Returns |
| --- | --- |
| `data.name` | Row name (internal CSV name). |
| `data.globalID` | Packed Global ID (`classID * 1000000 + instanceID`). |
| `data.row` | The underlying `CSVRow`. |
| `data.ptr` | Native pointer. |
| `data.isNull` | `true` for a missing/null row. |
| `data.getValue(column, index = 0)` | string |
| `data.getIntegerValue(column, index = 0)` | number |
| `data.getBooleanValue(column, index = 0)` | boolean |
| `data.getArraySize(column)` | Number of array entries in the column. |
| `data.hasBooleanAttribute(attribute)` | Checks the `BooleanAttributes` column. |
| `data.getNamedValue(name, fallback?)` | Looks a name up in `ValueNames`/`Values`. |

```js
const shelly = LogicDataTables.getDataByName("ShotgunGirl", 16);
if (!shelly.isNull) {
  const tid = shelly.getValue("TID");
  console.info(StringTable.getString(tid).contents, shelly.getIntegerValue("Hitpoints"));
}
```

Values are memoized per `LogicData` instance. If you patch a CSV at runtime, read through a
fresh `CSVTable` row or call `LogicDataTables.clearCache()` and re-fetch the data.

## Typed data classes

These extend `LogicData` and add getters for common columns:

- `LogicCharacterData` – `speed`, `hitpoints`, `weaponSkill`, `ultimateSkill`,
  `overchargedUltimateSkill`, `defaultSkin`, `isHero`, `isObjective`, `isCarryable`,
  `traits`, `areaEffect`, `statusEffect`, `spawnedPet`, `altPet`, projectile/attack fields
  and character-specific flags. Static `LogicCharacterData.empty`.
- `LogicSkillData` – `behaviorType`, `equipType`, `cooldown`, `castingTime`,
  `activeTime`, `castingRange`, `damage`, `spread`, `attackPattern` (numeric),
  `projectiles`, `projectileNames`, `firstProjectile`, `maxCharge`, etc.
- `LogicProjectileData` – `speed`, `radius`, `travelType`, `piercesCharacters`,
  `piercesEnvironment`, `spawnAreaEffectObject`, `isBouncing`, `isBeam`, etc.
- `LogicAreaEffectData` – `logic`, `effectType`, `damage`, `radius`, `timeMs`,
  `statusEffectSelf` / `Ally` / `Enemy`, `statusEffectTickInterval`, `snapToTile`,
  `destroyEnvironment`, `lifeStealPercent`, `chainAreaEffect`, `childAreaEffect`, etc.
- `LogicCardData` – `value`…`value6`, `getCardValue(n)`, `skill`, `cardType`, `target`,
  `metaType`, `areaEffect`, `statusEffect`, `areaEffects`, `projectiles`, `traits`,
  `components`, buddy helpers.
- `LogicGearBoostData` – `modifierValue`, `rarity`, `extraHerosAvailableTo`,
  `heroDeprecated`, `logicType`.
- `LogicAccessoryData` – `accessoryType`, `cooldown`, `chargeCount`, `areaEffect`,
  `petAreaEffect`, `skill`, `shieldPercent`, `activeTicks`, `customProjectile`, ...
- `LogicItemData`, `LogicLocationData`, `LogicSkinData`, `LogicThemeData`,
  `LogicTileData`, `LogicTraitData`, `LogicStatusEffectData`, `LogicCarryableData`,
  `LogicCharacterComponentData`, `LogicConditionData`, `LogicActionData`,
  `LogicRandomRewardContainerData`.

Use `LogicDataTables.findDataByName<LogicCharacterData>(name, 16)` (TypeScript generic) or
cast when you need a typed result.

`LogicGameModeUtil` (returned by `getGameModeVariationData`) exposes `gmv`, `playerCount`,
`battleTicks`, `teamSize`, `teamCount`, `respawnSeconds`, `numberOfRounds`,
`isGemGrab`, `isSoloMode`, `isDuoMode`, `isTrioMode`, `isKnockout`,
`isSoloShowdown`, `hasOvertime`, `maxScore`, and many flag getters.

## Raw CSV tables

```js
const table = ResourceManager.getCSV("csv_logic/characters.csv").getTable();

for (let i = 0; i < table.getRowCount(); i++) {
  const row = table.getRowAt(i);
  if (row.getBooleanValue("Disabled")) continue;
  console.info(row.getName().contents, row.getIntegerValue("Hitpoints"));
}
```

### `CSVTable`

- `getRowCount()`, `getRowAt(index)` → `CSVRow`
- `getRow(name)` → `CSVRow | null`
- `getColumnIndexByName(name)` → column index (`-1` if missing)
- `getColumnCount()`, `getColumnType(index)` (`-1` unknown, `0` string, `1` int, `2` bool)
- `static clearCache()`

### `CSVRow`

- `getName()` → `SCString` (use `.contents`)
- `getValue(column, index = 0)` → string
- `getIntegerValue(column, index = 0)` → number
- `getBooleanValue(column, index = 0)` → boolean
- `getArraySize(column)` → number
- `getValueAt(columnIndex, index = 0)` → `SCString`
- `getIntegerValueAt(columnIndex, index = 0)` → number
- `getBooleanValueAt(columnIndex, index = 0)` → boolean
- `getArraySizeAt(columnIndex)` → number
- `table` → the `CSVTable`, `dataTable` → `LogicDataTable`

Array columns use the `index` argument. Index `0` is the scalar/first value.

## Global IDs and strings

```js
const id = GlobalID.createGlobalID(16, 0); // class 16 (character), instance 0
GlobalID.getClassID(id);                   // 16
GlobalID.getInstanceID(id);                // 0

const data = LogicDataTables.getDataById(id); // throws if the row does not exist
```

`StringTable.getString(tid)` returns an `SCString`; use `.contents` for the string. For a
character, `data.getValue("TID")` is the localization key.

## Examples

### Find every character whose Rarity is Legendary

```js
import { GameEvents, ResourceManager } from "laser";

GameEvents.onReady(() => {
  const table = ResourceManager.getCSV("csv_logic/characters.csv").getTable();
  const names = [];
  for (let i = 0; i < table.getRowCount(); i++) {
    const row = table.getRowAt(i);
    if (row.getValue("Rarity") == "Legendary") names.push(row.getName().contents);
  }
  console.info(names);
});
```

### Check a column before reading it

```js
import { GameEvents, ResourceManager } from "laser";

GameEvents.onReady(() => {
  const table = ResourceManager.getCSV("csv_logic/characters.csv").getTable();
  const column = table.getColumnIndexByName("MyModFlag");
  if (column < 0) {
    console.info("this build has no MyModFlag column");
    return;
  }
  for (let i = 0; i < table.getRowCount(); i++) {
    const row = table.getRowAt(i);
    if (row.getBooleanValue("MyModFlag")) console.info(row.getName().contents);
  }
});
```

### Compare CSV and typed data

```js
import { GameEvents, LogicDataTables, ResourceManager } from "laser";

GameEvents.onReady(() => {
  const row = ResourceManager.getCSV("csv_logic/characters.csv").getTable().getRow("ShotgunGirl");
  const data = LogicDataTables.getDataByName("ShotgunGirl", 16);
  if (row && !data.isNull) console.info(row.getIntegerValue("Hitpoints"), data.getIntegerValue("Hitpoints"));
});
```

## Notes

- Table and data caches are cleared on a game reload. Do not hold `CSVTable` or `LogicData`
  objects across a reload; re-read them after `onReady` fires again.
- Character names are the internal CSV names, not localized display names. They change
  between game versions: in v70 Shelly is `ShotgunGirl` and Colt is `Gunslinger`. Always
  confirm with the CSV table; use `StringTable.getString(data.getValue("TID")).contents` to
  show a localized name.
- `getDataById` throws for unknown IDs (for example saved cosmetics after an update). Use
  `try`/`catch` or `getDataByName`/`findDataByName` when the id may be stale.
