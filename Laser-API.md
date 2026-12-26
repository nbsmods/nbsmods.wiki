# Laser API

The `laser` package is the game and modding API. It exports the live game classes, typed
data wrappers and helpers that NBS Offline itself uses. There is no `NBS` global, no
`NBS.laser` namespace and no `NBS.engine`; import the named exports from `"laser"`:

```js
import {
  GameEvents,
  LogicDataTables,
  LogicCharacterServer,
  LogicBattleModeServer,
  MessageManager,
  UI,
  ModStorage,
  ChatCommands,
  Logger,
} from "laser";
```

`laser` has **named exports only** — there is no default export, and subpath imports such
as `"laser/battle/..."` are not resolved.

Internal lifecycle helpers (`patch`, `install`, `destruct`, `uninstall`, `dispose`) and
members marked internal/private are not part of this surface; some are renamed in the
built packages. Class names, fields and offsets follow the game version (the examples and
names here are for the current v70 build).

## Events, state and network

### `GameEvents`

The event and lifecycle API. See [Events](Events) for the full method and event reference.

- `on(name, callback)` / `once(name, callback)` → unsubscribe function
- `off(name, callback)`
- `onReady(callback)`
- `onUpdate(callback)` → unsubscribe function

### `GameStateManager`

- `GameStateManager.instance`
- `ptr` – native state manager pointer
- `currentStateId` – current state id (`4` is the home screen, `5` is battle)
- `isState(id)`

### `MessageManager`

- `MessageManager.instance`
- `battle` – current `BattleMode`, or `null`
- `clientAvatar` – current `LogicClientAvatar`, or `null`
- `team` – current team entry, or `null`
- `accountId` – `LogicLong` (after user data has loaded)
- `selectedCharacterId` – first selected brawler id, or `null`
- `startBattle({ gmv, location, character?, skinId?, modeId?, modifiers? })` – low-level
  battle launch used by `Battle.start()`; returns `BattleMode`
- `receiveMessage(message)` – handle a client/server message object
- `receiveOfflineMessage(message)` – deliver a server message to the client
- `sendOfflineOwnHomeData()`, `sendOfflineLoginOk()`, `sendOfflinePlayerProfile()`
- `syncHomeTrophies()`, `syncQuests()`

### `HomeMode`

- `HomeMode.instance` – current `HomeMode`, or `undefined` outside state 4
- `HomeMode.refresh()` – re-sends the home data when on the home screen
- `clientHome` – `LogicClientHome | null`
- `clientAvatar` – `LogicClientAvatar | null`
- `homeScreen` – `HomeScreen`
- `notifyTrophiesChanged()`

### `HomeScreen` and `HomePage`

- `HomeScreen.applyTheme()`, `HomeScreen.invalidateTheme()`
- `homeScreen.homePage` – the current `HomePage`
- `HomePage.onConstructed` / `HomePage.onUpdate` – arrays of callbacks
- `homePage.getButton(name)`, `friendsButton`, `clubButton`, `supercellIdButton`

### `BattleScreen` and `CombatHUD`

- `BattleScreen.instance`
- `cameraMode`, `zoom`, `viewDirection`
- `screenToWorld(u, v)`, `move(hero, x, y)`, `stop()`, `attack(hero, worldX, worldY)`,
  `autoAttack(hero)`, `ulti(hero, worldX, worldY)`, `goHome()`
- `BattleScreen.onUpdateCameraEnter` – callback array
- `CombatHUD` wraps the in-battle HUD: `isVisible`, `isDead`, `isEmotePanelOpen`,
  `hasButtonAt(x, y)`, `hideTouchControls()`, `useEmote(slot)`, `useGadget(aim?)`,
  `useHypercharge()`

`BattleControls` from the package handles mouse/keyboard battle controls; `Keybinds`
itself is not exported publicly.

### `Logger`

- `Logger.info(...)`, `warn(...)`, `error(...)`, `debug(...)`, `verbose(...)`
- `Logger.WRITE_TO_FILE` (enable writing to `Logger.logFile`), `Logger.LOG_LEVEL`,
  `Logger.onLog` (callback `(msg, level)` — used by the debug HUD)
- `Logger.logFile` – `log.txt` in the app data directory

## Battle simulation

### `BattleMode`

Wrapper around a running battle.

- `new BattleMode(gmv?, location?, modeId?, eventSlot?)` — `gmv` defaults to `0`,
  `location` to `15000007`
- `server` – the `LogicBattleModeServer`
- `event` – the `EventData` for the mode
- `ranked` – whether the match counts for ranked
- `starPlayer` – `LogicPlayer | null`
- `setup(characters, skinId?, botNames?)` – fill player slots
- `start()` / `stop()` – begin/end the match loop
- `update()`, `sendBattleEnd()`

Most mods should use `Battle.start()` / `Battle.stop()` from `nbsoffline`.

### `LogicBattleModeServer`

The battle simulation. Important members:

| Member | Meaning |
| --- | --- |
| `gmv`, `gmvData`, `modeId`, `location` | Mode and map information. |
| `players` | `LogicPlayer[]`. |
| `objects` | All `LogicGameObject` instances. |
| `modifiers` | Event modifier ids. |
| `ticksGone`, `battleTicks`, `totalTicks` | Tick counters (20 ticks = 1 second). |
| `winningTeam` | `-1` while running, otherwise the winning team index. |
| `teamAlive`, `teamsLeft`, `playersLeft` | Alive counters. |
| `round`, `roundStates`, `roundTicksGone` | Round state for round-based modes. |
| `replaceWinConditions` | Whether vanilla win checks are skipped. |
| `objMan`, `tileMap` | `LogicGameObjectManagerServer`, tile map. |
| `random`, `botAI` | Simulation helpers. |
| `replay` | Recorded vision frames (`Uint8Array[]`). |

Useful methods: `tickUpdate(count)`, `executeOneTick()`, `tick()`, `addPlayer(player)`,
`addBots(characters, botNames?)`, `addGameObjects()`, `playerCharacter(playerIdx)`,
`steer(playerIdx, dx, dy)`, `handleClientInput(input, playerIdx?)`,
`spawnCarryable(type, x, y, variant?)`, `rankTeams()`, `matchWinner()`,
`calculateIsGameOver()`, `getVisibleEnemies(character, result?)`,
`getClosestVisibleEnemy(character, requireLineOfSight?)`,
`getCharacterByInstanceId(globalId)`, `getTeamScore(team)`, `addTeamScore(team, score)`,
`hasEventModifier(modifier)`.

Static constants: `INTRO_TICKS`, `OUTRO_TICKS`, `REPLAY_OUTRO_TICKS`, `OVERTIME_TICKS`,
`SAFE_BRAWLERS`, `ROUND_DRAW`; `LogicBattleModeServer.getBotCharacters()`.

### `LogicCharacterServer`

A character in the simulation (a `LogicGameObject` with `type == 0`).

Identity/state:

- `data` – `LogicCharacterData` row
- `player` – owning `LogicPlayer`, or `null` for pets/summons
- `summoner` – summoning character, if any
- `teamIdx`, `pos`, `z`, `globalId`, `objectIdx`
- `skinId`, `characterType`, `level`, `powerLevel`, `isBot`
- `hitpoints`, `maxHitpoints`, `isAlive()`
- `server`, `objMan`

Combat and skills:

- `causeDamage(attacker, damage, normalDamage, skillType, source, ...)` — full native
  damage entry point (hooks and shields apply). `Battle.damage()` is the convenient wrapper.
- `heal(healer, amount, shouldShow?)`
- `applyStatusEffectsByName(names, source, skillType?)`
- `hasStatusEffect(name)`, `hasBuff(type)`, `applyBuff(type, duration?, value?, source?)`,
  `removeBuff(type)`
- `queueSkill(type, x, y, quickShot?)`, `activateSkill(type, x, y, quickShot?)`,
  `interruptAllSkills()`, `cancelQueuedSkill()`
- `spawnAreaEffect(data, x, y, options?)`,
  `spawnAreaEffectByName(name, x, y, skillType?, follow?, damage?)`,
  `spawnProjectileByName(name, targetX, targetY, damage?, isUlti?, useWeaponDamage?, normalDamage?)`,
  `summonCharacter(name, x, y, health?)`
- trait helpers: `spawnTraitAreas(type, x, y, follow?)`,
  `spawnTraitProjectiles(type, targetX, targetY, damage?)`,
  `spawnTraitCharacters(type, x, y)`, `spawnTraitItems(...)`
- `triggerStun(ticks, source?)`, `triggerAirborne(ticks, source?)`,
  `triggerSilence(ticks, source?)`, `startInvisibility(duration, breakOnAttack, revealDistance)`
- `chargeUlti(amount)`, `addExtraHealthRegen(...)`, `moveTo(x, y, force?)`,
  `kill()`, `getPosAtTick(tick)`, `getCharacterType()`, `isStunned`, `isSilenced`

Important fields include `weaponSkill`, `ultimateSkill`, `overchargedUltimateSkill`,
`skills`, `state`, `special`, `activeSP`, `activeOC`, `attacking`, `isCharging`,
`overchargeActive`, `statusEffects`, `buffs`, `componentsSetUp`, etc. The class has many
more public fields (charge state, timers, trait state) — inspect what is available on a live
instance or in the generated API list in the repository.

### `LogicProjectileServer`

A live projectile (`LogicGameObject` with `type == 1`).

- `data` – `LogicProjectileData` row
- `owner` – `LogicCharacterServer | null`, `spawner` – `LogicGameObject | null`
- `damage`, `normalDamage`, `isUlti`, `isChain`
- `startX` / `startY`, `prevX` / `prevY`, `currX` / `currY`, `targetX` / `targetY`
- `angle`, `state`, `hitCount`, `homingTarget`, `ignoredTargets`
- `tick()`, `shouldDestruct()`, `targetReached(state)`, `damageTarget(target, damage)`,
  `steerTo(x, y)`, `returnBoomerang(name?)`

Static `LogicProjectileServer.shootProjectile(...)` exists but has a long native signature;
prefer `Battle.shootProjectile()` or `character.spawnProjectileByName()`.

### `LogicAreaEffectServer`

A live area effect (`LogicGameObject` with `type == 2`).

- `data` – `LogicAreaEffectData` row
- `source` – source character, if any; `excludeTarget`
- `damage`, `skillType`, `teamIdx`, `active`, `triggered`
- `deployedTick`, `endingTick`, `radius` (getter), `lifeStealPercent`
- `insideBrawlers`, `insideAllies`, `insideEnemies`, `insideObjects`
- `trigger()`, `tick()`, `setSource(source, skillType)`,
  `setPosition(x, y, z)`, `extendLifetime(ticks)`, `setLifetimeTicks(ticks)`,
  `isInRange(character)`, `getDamageFor(obj)`, `shouldDestruct()`

### `LogicItemServer`

A map item (`LogicGameObject` with `type == 3`): `data`, `owner`, `picker`,
`canBePickedUp`, `pickedUp`, `countdown`, `pickUp(character)`, `cancelPickUp()`,
`shouldDestruct()`, `tick()`, `destroy()`, plus mine/box-specific helpers.

### Game-object plumbing

- `LogicGameObject` – base class: `type`, `data`, `pos`, `z`, `teamIdx`, `globalId`,
  `objectIdx`, `server`, `objMan`, `isOwnPlayer`, `isAlive()`, `setPosition(x, y, z)`,
  `tick()`, `encode(bitStream, gmv)`, `shouldDestruct()`, `onDestruct()`, `ticksGone`
- `LogicGameObjectFactory` – `createGameObjectByData(data)`,
  `createGameObjectByClassId(data, classId)`
- `LogicGameObjectManagerServer` – `characters`, `items`, `smokeScreens`, `server`,
  `addGameObject(obj)`, `removeGameObjects(predicate)`, `getNearbyCharacters(x, y, radius, result)`,
  `updateCharacterCell(character)`, `tick()`, `encode(bitStream, ownPlayerIndex?)`

### Players and setups

- `LogicPlayer` – `playerIdx`, `teamIdx`, `accountId`, `globalId`, `name` (`SCString`),
  `isBot`, `isAlive` (boolean), `brawlers`, `setups`, `activeSetup`, `brawlerId`,
  `skinId`, `kills`, `deaths`, `damage`, `healing`, `damageRecv`, `score`, `itemCount`,
  `power`, `ultiChargeAmount`, `ultiUsesLeft`, `spawn`, `startSpawn`, `accessory`,
  `overcharge`, `getCard(type)`, `getCardValueForPassive(type, value)`, `addScore(n, tick?)`,
  `addItem(n)`, `addPower(n)`, `resetScore()`, `resetItem()`, `resetPower()`,
  `setName(name)`, `useEmoji(index, tick)`, `nextSpawn()`, `getDPS()`
- `LogicHeroSetup` – `character`, `skinId`, `upgrades`, `emotes`, `sprays`,
  `new LogicHeroSetup(character, skinId)`
- `LogicHeroUpgrades` – `level`, `starpower`, `accessory`, `gear1`, `gear2`, `overcharge`,
  `bonusSkill`, `deck`, gadget/starpower/overcharge buddies, `getCard(type)`
- `LogicAccessory` – runtime gadget state: `data`, `state`, `skill`, `cooldown`,
  `usedCount`, `maxUses`, `maxCharge`, `isActive`, `trigger(...)`, `update(...)`
- `LogicDamageEvent` – `target`, `sourceProjectile`, `sourceArea`, `isUlti`,
  `new LogicDamageEvent(target, source, isUlti?)`
- `LogicBattleEmotes` / `LogicBattleSprays` – `emotes` / `sprays` id arrays
- `PlayerEntry` – battle-end entry (`you`, `enemy`, `mvp`, `brawlers`, `skins`,
  `newTrophies`, `powerLevels`, `accountId`, `displayData`, `kills`, `deaths`, `damage`,
  `healing`)

### Mode utilities

- `LogicGameModeUtil` – extends `LogicData`. Getter properties: `gmv`, `playerCount`,
  `battleTicks`, `teamSize`, `teamCount`, `respawnSeconds`, `numberOfRounds`,
  `heroSelectionCount`, `isGemGrab`, `isSoloMode`, `isDuoMode`, `isTrioMode`,
  `isKnockout`, `isSoloShowdown`, `hasOvertime`, `maxScore`, `hasTwoBases`,
  `modeHasFillingPoison`, `isCleaningDuty`, `isPayloadSingle`, and many mode-flag getters.
  Static `fromData(data)`.
- `LogicGamePlayUtil` – `getClosestPassableSpot(x, y, tileMap, out)`,
  `getDistanceBetween(x1, y1, x2, y2)`, `isProtectedKing(gmvData, character)`,
  `isBigGameBoss(gmvData, character)`, line-of-sight/collision helpers,
  `isHeroOrCoopNeutral(character)`, `isPet(data)`, `roundedDivision(a, b)`.
- `EventData` – `new EventData(slot, location, gmv)`, `slot`, `location` (`LogicLocationData`),
  `gmv` (`LogicGameModeUtil`), `attachRankedData()`, static `supportsRanked`.

## Game data

### `LogicDataTables`

The data table registry. See [Game data](Game-Data) for usage examples.

- `getDataByName(name, tableId)` → `LogicData` (check `isNull`; logs when the row is missing)
- `findDataByName<T>(name, tableId)` → `T | null`
- `getDataById(globalId)` → `LogicData`; **throws** `No game data for global ID …` when absent
- `getGameModeVariationData(gmv)` → cached `LogicGameModeUtil`
- `getComponents(names)` – resolves `;`-separated character component names (table 113)
- `getTable(id)`, `getTableByName(name)`, `getTableRow(table, index)`
- `clearCache()` – clears data-table and CSV caches
- `globals`, `goldData`, `blingData`, `heroLvlUpMaterialData`

### `LogicData`

Base wrapper around a CSV row.

- `ptr`, `isNull`, `globalID`, `row` (`CSVRow`), `name`, `type`
- `getValue(column, index?)` → string
- `getIntegerValue(column, index?)` → number
- `getBooleanValue(column, index?)` → boolean
- `getArraySize(column)` → number
- `hasBooleanAttribute(attribute)`, `namedValueIndex(name)`, `getNamedValue(name, fallback?)`
- `LogicData.fromPtr(ptr)`

Values are memoized per `LogicData` instance. To see changed CSV data, fetch a fresh
wrapper or call `LogicDataTables.clearCache()`.

### `LogicDataTable`

- `new LogicDataTable(ptr)`
- `ptr`
- `length`

### `CSVTable` and `CSVRow`

Raw CSV tables. Obtain a table with
`ResourceManager.getCSV("csv_logic/characters.csv").getTable()`.

`CSVTable`:

- `getRowCount()`, `getRowAt(index)` → `CSVRow`
- `getRow(name)` → `CSVRow | null`
- `getColumnIndexByName(name)`, `getColumnCount()`, `getColumnType(index)`
  (`-1` unknown, `0` string, `1` int, `2` boolean)
- `clearCache()` (static)

`CSVRow`:

- `table`, `dataTable`
- `getName()` → `SCString`
- `getValue(column, index?)` → string
- `getIntegerValue(column, index?)` → number
- `getBooleanValue(column, index?)` → boolean
- `getArraySize(column)` → number
- `getValueAt(column, index?)`, `getIntegerValueAt(...)`, `getBooleanValueAt(...)`,
  `getArraySizeAt(column)` (numeric column index)

### Typed data classes

All extend `LogicData` and add column getters:

- `LogicCharacterData` – `speed`, `hitpoints`, `weaponSkill`, `ultimateSkill`,
  `overchargedUltimateSkill`, `defaultSkin`, `isHero`, `isObjective`, `isCarryable`,
  `traits`, `areaEffect`, `statusEffect`, `spawnedPet`, `altPet`, `attackPattern` helpers,
  and many character-specific flags. Static `LogicCharacterData.empty`.
- `LogicSkillData` – `behaviorType`, `equipType`, `cooldown`, `castingTime`, `activeTime`,
  `castingRange`, `damage`, `spread`, `attackPattern` (numeric), `projectiles`,
  `projectileNames`, `overchargedProjectiles`, `maxCharge`, `isPositionalTargeted`, etc.
- `LogicProjectileData` – `speed`, `radius`, `travelType`, `piercesCharacters`,
  `piercesEnvironment`, `spawnAreaEffectObject`, `constantFlyTime`, `damagePercentStart/End`,
  `isBouncing`, `isBeam`, `statusEffectEnemy`, `statusEffectSelfOnHit`, etc.
- `LogicAreaEffectData` – `logic` (the logic row), `effectType`, `damage`, `radius`,
  `timeMs`, `statusEffectSelf/Ally/Enemy`, `statusEffectTickInterval`, `snapToTile`,
  `destroyEnvironment`, `lifeStealPercent`, `chainAreaEffect*`, `childAreaEffect`, etc.
- `LogicCardData` – `value`…`value6`, `getCardValue(n)`, `skill`, `cardType`, `target`,
  `metaType`, `areaEffect`, `statusEffect`, `areaEffects`, `projectiles`, `traits`,
  `components`, `disabled`, buddy helpers
- `LogicGearBoostData` – `modifierValue`, `rarity`, `extraHerosAvailableTo`,
  `heroDeprecated`, `logicType`
- `LogicAccessoryData` – gadget data: `accessoryType`, `cooldown`, `chargeCount`,
  `areaEffect`, `skill`, `shieldPercent`, `activeTicks`, etc.
- `LogicItemData`, `LogicLocationData`, `LogicSkinData`, `LogicThemeData`,
  `LogicTileData`, `LogicTraitData`, `LogicStatusEffectData`,
  `LogicCarryableData`, `LogicCharacterComponentData`, `LogicConditionData`,
  `LogicActionData`, `LogicRandomRewardContainerData`
- `LogicLocationData` – `map`, `gameModeVariation`, `theme`
- `LogicThemeData` – `isDisabled`, `fileName`, `exportName`, `themeMusic`,
  `safeSkinOverride`, `safeCharacterOverride`

### `GlobalID` and `StringTable`

- `GlobalID.createGlobalID(classID, instanceID)` → packed id (`classID * 1000000 + instanceID`)
- `GlobalID.getClassID(globalId)`, `GlobalID.getInstanceID(globalId)`
- `StringTable.getString(tid)` → `SCString` (`.contents` for the string)

## Player and home classes

- `LogicClientHome` – `dailyData`, `randomRewardManager`,
  `setBattleCard(index, data)`
- `LogicClientAvatar` – `gems`, `freeGems`, `getCommodityCount(kind, data)`,
  `setCommodityCount(kind, data, count, extra)`, `unlockHero(data, kind)`
- `PlayerProfile` – `accountId`, `favouriteCharacter`, `winstreakCharacter`, `heroes`,
  `stats`, `displayData`, `dataRefs`, `frameLevel`, `winstreak`, `setStat(id, value)`,
  `encode(stream)`
- `Brawler` – `character`, `name`, `cardID`, `skinID`, `setup`, `data` (profile brawler
  record; `data` holds trophies, power level, cards, gears, etc.)
- `Skin` – `skinID`, `characterID`, `name`

The offline profile helpers (`UserData`, `UserDataHelper`, `BrawlPass`, `EventManager`,
`Battle`, `Buttons`, `HomeButtons`) live in `nbsoffline`: see
[Player and home](Player-and-Home) and [UI](UI).

## UI classes

`laser` exports the UI primitives and helpers:

- `UI`, `UIScreen`, `UIElement`
- `MovieClip`, `Sprite`, `DisplayObject`, `TextField`, `TextFieldInput`, `TextInput`
- `GameButton`, `CustomButton`, `SelectableButton`, `GameSelectableButton`, `IButtonListener`
- `GUI`, `GUIContainer`, `DropGUIContainer`, `PopupBase`, `GenericPopup`, `QuestionPopup`
- `ScrollArea`, `Stage`, `Screen`, `ResourceManager`, `SoundManager`, `FramerateManager`,
  `Keyboard`, `DownloadedImage`, `MovieClipHelper`, `NativeDialog`

See [UI](UI) for usage. `MovieClip` also exposes `static isLoaded(file)` and
`static getCSV(file)` (returns a `CSVNode` with `.getTable()`); `ResourceManager.getCSV(file)`
returns the same wrapper.

## Storage, chat and debug

- `ModStorage` – per-mod JSON storage. `ModStorage.open(name, defaults?)`, `get(key)`,
  `set(key, value)`, `save()`, `data`, `path`. See
  [Storage, chat and debug](Storage-Chat-Debug).
- `ChatCommands` – `ChatCommands.register(name, command)`; see
  [Storage, chat and debug](Storage-Chat-Debug).
- `Logger` – logging with levels and optional file output.
- Debug-menu classes (`Debug`, `DebugMenu`, `DebugHud`, ...) are exported by the
  `debugmenu` package, not `laser`.

## Primitives and utilities

- `LogicVector2` – `x`, `y`, `new LogicVector2(x?, y?)`, `set(x, y)`,
  `getDistance(other)`, `isInDistanceXY(x, y, radius)`, `rotate(angle)`
- `LogicLong` – `high`, `low`, `sValue`, `isZero()`, `equals(other)`,
  `encode(stream)`, `decode(stream)`, `new LogicLong(high?, low?)`
- `LogicArrayList` – `size`, `get(index)`, `add(value)`, `toArray()`, `ensureCapacity(n)`,
  `copy(dest)`, `arrayPtr`, `capacity`
- `LogicMath` – `sin(angle)`, `getRotatedX/Y(x, y, angle)`, `getAngle(x, y)`,
  `clamp(value, min, max)`
- `LogicRandom` – `seed`, `new LogicRandom(seed?)`, `rand(max)`
- `SCString` – `contents`, `new SCString(value)`, `SCString.fromPtr(ptr)`, `destruct()`
- `StringUtil` – `bytesToString(bytes)`
- `BitStream` – bit-level reader/writer: `fromBytes`, `fromByteStream`, `fromNative`,
  `toNative`, `bytes`, `writeBits/readBits`, `writeBoolean/readBoolean`, and the
  `read/writeIntMax*`, `read/writePositiveIntMax*`, `read/writePositiveVIntMax*` families
- `ByteStream` – message byte buffer: `fromPtr`, `writeString`, `readString`,
  `writeBoolean/readBoolean`, `writeInt/readInt`, `writeVInt/readVInt`,
  `writeLong/readLong`, `writeBytes`, `writeByte`, `dump`, `done`, etc.

## Notes

- Classes are live: changes you make to a character, player or server affect the running
  battle immediately.
- Data and CSV caches are cleared on reload. Re-read data after `GameEvents.onReady` fires
  again instead of keeping old wrappers.
- Very few things in `laser` are wrapped in safety checks; a wrong field or null object can
  crash the process. Prefer the `nbsoffline` helpers where they exist.
