# Laser API

`NBS.laser` is the supported slice of the `laser` game API. It contains the classes a mod
actually needs for battle logic, game data, UI and player state. Internal lifecycle helpers
(`patch`, `install`, `destruct`, `uninstall`, `dispose`) are not part of this surface.

```js
const { LogicCharacterServer, LogicDataTables } = NBS.laser;
```

Use [NBS.engine](Engine-API) only for the unsupported leftovers.

## Battle

### `BattleMode`

Wrapper around a running battle.

- `server` – the `LogicBattleModeServer`.
- `setup(characters, skinId?)` – fill the player slots.
- `start()`, `stop()` – begin/end the match loop.
- `ranked` – whether the match counts for ranked.

### `LogicBattleModeServer`

The battle simulation.

- `gmv`, `gmvData`, `modeId`, `location`
- `players`, `objects`, `modifiers`
- `ticksGone`, `battleTicks`, `totalTicks`
- `winningTeam`, `teamAlive`, `teamsLeft`, `playersLeft`
- `tickUpdate(count)`, `addPlayer(player)`, `addGameObjects()`

### `LogicCharacterServer`

A character in the simulation.

- `data` – the `LogicCharacterData` row.
- `teamIdx`, `pos`, `hitpoints`, `maxHitpoints`
- `player`, `summoner`, `server`
- `isAlive()`
- `causeDamage(attacker, damage, normalDamage, skillType, source)`
- `heal(healer, amount)`
- `applyStatusEffectsByName("Slow;Poison", source)`
- `spawnAreaEffect(...)`, `spawnTraitAreas(...)`

### `LogicProjectileServer`

A live projectile.

- `data`, `owner`, `damage`, `state`
- `startX` / `startY`, `targetX` / `targetY`
- `tick()`, `shouldDestruct()`
- static `shootProjectile(...)` – the full native signature; prefer
  `NBS.battle.shootProjectile()`.

### `LogicAreaEffectServer`

A live area effect.

- `data`, `source`, `damage`, `teamIdx` (inherited), `active`
- `radius()`, `trigger()`, `tick()`

### `LogicGameObjectFactory`

- `createGameObjectByData(data)`
- `createGameObjectByClassId(data, classId)`

### `LogicPlayer`

- `playerIdx`, `teamIdx`, `brawlerId`, `skinId`
- `name`, `isBot`, `isAlive`, `kills`, `deaths`, `damage`, `healing`
- `brawlers`, `activeSetup`
- `useEmoji(...)`, `addScore(...)`, `addItem(...)`, `addPower(...)`

### `LogicHeroSetup`

- `character`, `skinId`, `upgrades`, `emotes`, `sprays`

### `LogicGamePlayUtil`

- `getClosestPassableSpot(x, y, tileMap, out)`
- `getDistanceBetween(a, b)`
- `isProtectedKing(gmvData, character)`, `isBigGameBoss(...)`

### `LogicGameModeUtil`

Read-only mode data.

- `gmv`, `playerCount`, `battleTicks`
- `teamSize`, `teamCount`, `respawnSeconds`, `numberOfRounds`
- `isGemGrab()`, `isSoloMode()`, `isDuoMode()`, `isTrioMode()`, `isKnockout()`, `isSoloShowdown()`
- `hasOvertime()`, `maxScore()`

## Game data

### `LogicData`

Base row wrapper.

- `name`, `globalID`, `row`, `isNull`
- `getValue(column, index?)`
- `getIntegerValue(column, index?)`
- `getBooleanValue(column, index?)`
- `getArraySize(column)`

### `LogicDataTables`

- `getDataByName(name, tableId)` – returns a `LogicData`; check `isNull`.
- `getDataById(globalId)`
- `getGameModeVariationData(gmv)`
- `getTable(tableId)`, `getTableByName(name)`
- `clearCache()`

### Typed data

`LogicCharacterData`, `LogicProjectileData`, `LogicAreaEffectData`, `LogicSkillData`,
`LogicCardData` and `LogicGearBoostData` extend `LogicData` with typed getters.

Useful examples:

- `LogicCharacterData`: `speed`, `hitpoints`, `weaponSkill()`, `ultimateSkill()`,
  `traits()`, `defaultSkin()`, `isHero()`.
- `LogicSkillData`: `damage()`, `cooldown()`, `castingRange()`, `projectiles()`,
  `attackPattern()`.
- `LogicProjectileData`: `speed()`, `radius()`, `travelType()`, `piercesCharacters()`,
  `spawnAreaEffectObject()`.
- `LogicAreaEffectData`: `damage()`, `radius()`, `timeMs()`.
- `LogicCardData`: `value()`, `skill()`, `target()`, `metaType()`.
- `LogicGearBoostData`: `modifierValue()`, `rarity()`.

### `GlobalID`

- `createGlobalID(classId, instanceId)`
- `getClassID(id)`, `getInstanceID(id)`

### `StringTable`

- `getString(tid)` – returns a string object with `contents`.

### `CSVTable`

- `getRow(name)`, `getRowAt(index)`, `getRowCount()`
- `getColumnIndexByName(name)`, `getColumnType(index)`, `getColumnCount()`

### `CSVRow`

- `getName()`
- `getValue(column, index?)`, `getIntegerValue(...)`, `getBooleanValue(...)`
- `getArraySize(column)`

## UI

### `MovieClip`

- `getTextFieldByName(name)`, `getChildByName(name)`, `childAt(index)`
- `getMovieClipByName(name)`
- `gotoAndStop(frame)`, `stop()`, `play()`
- `setText(field, text)`, `setChildVisible(child, visible)`

### `Sprite`

- `addChild(child)`, `addChildAt(child, index)`
- `removeChild(child)`, `removeChildAt(index)`
- `parent`

### `TextField`

- `text`, `fontSize`, `colorsEnabled`

### `GameButton`

- `movieClip`
- `text = "label"`
- `setText(text, verticallyCentered)`
- `setTextAt(field, text)`

## Game state

### `MessageManager`

- `MessageManager.instance`
- `battle` – current `BattleMode` or `null`
- `startBattle(options)` – used by `NBS.battle.start()`
- `receiveMessage(message)`, `receiveOfflineMessage(message)`
- `selectedCharacterId`

### `GameStateManager`

- `instance`
- `currentStateId`
- `isState(id)` – `4` is the home screen

## Primitives

### `Brawler`

- `character`, `skinID`, `setup`, `data`

### `LogicVector2`

- `x`, `y`
- `set(x, y)`, `getDistance(other)`, `isInDistanceXY(x, y, distance)`

### `LogicLong`

- `high`, `low`, `value`, `isZero()`

### `LogicArrayList`

- `size`, `get(index)`, `add(value)`, `toArray()`

### `SCString`

- `contents`

## Notes

- `NBS.laser` is a filtered namespace. A symbol that is not listed here may still exist on
  `NBS.engine`, but it is unsupported.
- Classes are live. Changes you make to a character, player or server affect the running
  battle immediately.
- Read-only CSV/data helpers reflect the current game version; re-read after a reload.
