# Game data

The game reads most of its configuration from CSV tables (`csv_logic/*.csv`). `NBS.data`
exposes those tables, plus the typed `LogicData` wrappers the game uses for characters,
projectiles and area effects.

**Everything here requires loaded assets.** Call it from `NBS.events.onReady` (or later);
otherwise the tables do not exist yet and the API throws
`… is not loaded yet, use NBS.events.onReady`.

## Table names and paths

Most calls take a table name. A name without `/` is resolved as `csv_logic/<name>.csv`:

| You pass | Path used |
| --- | --- |
| `"characters"` | `csv_logic/characters.csv` |
| `"characters.csv"` | `csv_logic/characters.csv` |
| `"csv_logic/characters"` | `csv_logic/characters.csv` |
| `"csv_logic/characters.csv"` | unchanged |

A name containing `/` is treated as a path and only gets `.csv` appended when missing. Use
the full path for tables outside `csv_logic`, for example `csv_logic/…` siblings or mod
tables loaded through the resource manager.

## Reading tables

### `NBS.data.rows(table)`

Returns the row names in table order.

```js
const brawlers = NBS.data.rows("characters");
```

### `NBS.data.hasColumn(table, column)` / `NBS.data.columnType(table, column)`

`hasColumn` returns a boolean. `columnType` returns `"string"`, `"int"`, `"boolean"`, or
`null` for an unknown column.

### Cell access

| Call | Returns | Missing row |
| --- | --- | --- |
| `get(table, row, column, index = 0)` | string | `""` |
| `getInt(table, row, column, index = 0)` | number | `0` |
| `getBool(table, row, column, index = 0)` | boolean | `false` |
| `arraySize(table, row, column)` | number of array entries | `0` |

```js
const hp = NBS.data.getInt("characters", "ShotgunGirl", "Hitpoints");
const rarity = NBS.data.get("characters", "ShotgunGirl", "Rarity");
const traits = NBS.data.arraySize("characters", "ShotgunGirl", "Traits");

for (let i = 0; i < traits; i++) {
  console.info(NBS.data.get("characters", "ShotgunGirl", "Traits", i));
}
```

Array columns use the `index` argument. Index `0` is the scalar value.

### `NBS.data.where(table, column, match?)`

Returns the names of rows that match, in table order.

| `match` | Matches when |
| --- | --- |
| omitted / `undefined` | the value is not empty, not `"0"` and not `"false"` |
| string / number / boolean | the value equals `String(match)` (booleans compare as `"true"`/`"false"`) |
| function | `match(value)` returns true |

```js
const legendary = NBS.data.where("characters", "Rarity", "Legendary");
const custom = NBS.data.where("characters", "MyFlag"); // any truthy value
const fast = NBS.data.where("characters", "Speed", (v) => Number(v) > 800);
```

An unknown column returns an empty array rather than throwing.

### `NBS.data.csv(table)`

Returns the raw `CSVTable` for advanced use:

```js
const csv = NBS.data.csv("characters");
for (let i = 0; i < csv.getRowCount(); i++) {
  const row = csv.getRowAt(i);
  console.info(row.getName().contents);
}
```

Useful `CSVTable` methods: `getRow(name)`, `getRowAt(index)`, `getRowCount()`,
`getColumnIndexByName(name)`, `getColumnType(index)`. A `CSVRow` has `getName()`,
`getValue(column, index)`, `getIntegerValue(column, index)`, `getBooleanValue(column, index)`
and `getArraySize(column)`.

## Typed game data

`LogicData` is the typed wrapper the game uses. It reads from the row named after the data
object and caches values.

### `NBS.data.byName(name, tableId)`

Returns a `LogicData`, or `null` when the name is not in that table.

Known table IDs:

| ID | Table | Example names |
| --- | --- | --- |
| `16` | characters | `"ShotgunGirl"`, `"Colt"` |
| `6` | projectiles | projectile rows |
| `17` | area effects | area effect rows |

Shortcuts:

```js
NBS.data.character("ShotgunGirl");             // table 16
NBS.data.projectile("...");                     // table 6, use a projectile row name
NBS.data.areaEffect("...");                     // table 17, use an area-effect row name
```

The wrapper type depends on the table: characters and area effects get their typed
`LogicCharacterData` / `LogicAreaEffectData` subclasses, other tables get the base
`LogicData`. Prefer the CSV helpers below when a typed getter is missing.

### `NBS.data.byGlobalId(id)`

Returns the `LogicData` for a packed Global ID. It returns `null` only for a null data
pointer; an ID with no game data throws `No game data for global ID …`.

Global IDs combine a class ID and an instance ID:

```js
const id = NBS.data.globalId.createGlobalID(16, 0); // class 16, instance 0
const data = NBS.data.byGlobalId(id);
```

`NBS.data.globalId` exposes `createGlobalID(classId, instanceId)`, `getClassID(id)` and
`getInstanceID(id)`.

### Reading a `LogicData`

| Call | Returns |
| --- | --- |
| `NBS.data.value(data, column, index = 0)` | string |
| `NBS.data.intValue(data, column, index = 0)` | number |
| `NBS.data.boolValue(data, column, index = 0)` | boolean |

```js
const shelly = NBS.data.character("ShotgunGirl");
if (shelly) {
  console.info(shelly.name, NBS.data.intValue(shelly, "Hitpoints"));
}
```

`LogicData` subclasses add typed getters: `LogicCharacterData` has `name`, `speed`,
`hitpoints`, `rarity`-style helpers and many combat stat getters; `LogicProjectileData` and
`LogicAreaEffectData` expose `damage`, `lifetime`, `speed` and similar fields. Use the CSV
helpers above when a getter does not exist.

## Examples

### List brawlers by rarity

```js
NBS.events.onReady(() => {
  const mythic = NBS.data.where("characters", "Rarity", "Mythic");
  NBS.ui.floater(`${mythic.length} mythic brawlers`);
});
```

### Find every row with a custom column

```js
NBS.events.onReady(() => {
  if (!NBS.data.hasColumn("characters", "MyModFlag")) {
    NBS.ui.floater("this build has no MyModFlag column");
    return;
  }
  for (const name of NBS.data.where("characters", "MyModFlag")) {
    console.info(name);
  }
});
```

### Compare CSV and typed data

```js
NBS.events.onReady(() => {
  const fromCsv = NBS.data.getInt("characters", "ShotgunGirl", "Hitpoints");
  const fromData = NBS.data.intValue(NBS.data.character("ShotgunGirl"), "Hitpoints");
  console.info(fromCsv, fromData);
});
```

## Notes

- Table and data caches are cleared on a game reload. Do not hold `CSVTable` or `LogicData`
  objects across a reload; re-read them after `onReady` fires again.
- `LogicData.getValue` caches by column and index. If you patch a CSV at runtime, read
  through `NBS.data.csv(...)` or clear the cache by reloading; a cached `LogicData` keeps the
  old value.
- Character names are the internal CSV names, not localized display names. They change
  between game versions: in v70 the row for Shelly is `ShotgunGirl`, and Colt is
  `Gunslinger`. Always confirm with `NBS.data.rows("characters")`; use
  `NBS.ui.text(data.getValue("TID"))` to show a localized name.
