# Events

`GameEvents` from the `laser` package is the lifecycle surface of the game. Use it to wait
for assets, run code every frame, and react to home and battle transitions.

```js
import { GameEvents } from "laser";

const off = GameEvents.on("battleStart", (server) => {
  console.info("battle started", server.gmvData.name);
});

// later
off();
```

## Registering listeners

| Method | Returns | Notes |
| --- | --- | --- |
| `GameEvents.on(name, callback)` | unsubscribe function | Adds a listener. The same callback can be added more than once. |
| `GameEvents.once(name, callback)` | unsubscribe function | Removes itself before calling the callback. |
| `GameEvents.off(name, callback)` | nothing | Removes one matching registration. |

Listener exceptions are caught and logged; other listeners for the same event still run.

## Readiness and frames

### `GameEvents.onReady(callback)`

Calls `callback()` once the game assets are loaded and the game has reached the home state
(state id 4 or later). It also re-arms after a game reload. It returns nothing.

Use it before touching CSV tables, brawler data, UI movie clips or player state:

```js
import { GameEvents, LogicDataTables } from "laser";

GameEvents.onReady(() => {
  const shelly = LogicDataTables.getDataByName("ShotgunGirl", 16);
  console.info(shelly.name, shelly.getIntegerValue("Hitpoints"));
});
```

`onReady` is polled on the game update; it does not fire while the game is still loading.
If the game is already ready when `onReady` is called, the callback runs immediately.

**Exceptions are not caught in the `onReady` callback.** Wrap risky code in `try`/`catch`.

### `GameEvents.onUpdate(callback)`

Calls `callback(dt)` on every game frame. `dt` is the frame delta in seconds (the same value
the game uses for its update). Returns a function that removes the callback.

```js
const stop = GameEvents.onUpdate((dt) => {
  // ...
});
```

**Exceptions are not caught here.** An exception thrown from an `onUpdate` callback
interrupts the game's update pass, so wrap your own risky code in `try`/`catch`:

```js
GameEvents.onUpdate(() => {
  try {
    doSomething();
  } catch (e) {
    console.error(e);
  }
});
```

Keep per-frame work small. `onUpdate` runs on the game thread; long loops drop frames.

## Event reference

| Event | Arguments | Fires when |
| --- | --- | --- |
| `clientHello` | none | The offline server receives the client's hello, early in login. |
| `loginComplete` | none | Login to the offline server has completed. |
| `hideLobbyInfo` | none | The lobby info overlay is hidden (entering a battle, opening a profile, etc.). |
| `battleTicks` | `ticksElapsed: number` | A battle simulation update ran. The argument is the number of fixed 20 Hz ticks processed in that frame (1–4). |
| `battleStart` | `server` | A battle is starting. `server` is the `LogicBattleModeServer`. |
| `battleEnd` | `server` | A battle is ending, after the winner is decided. |
| `homeData` | `home, avatar` | The offline server sends the home data (`LogicClientHome`, `LogicClientAvatar`). |
| `playerProfile` | `profile` | A player profile is opened/sent (`PlayerProfile`). |

Typical order for a battle:

```text
homeData … battleStart → battleTicks (many) → battleEnd … homeData
```

`battleEnd` always runs before the result is sent; the event fires once per battle. The
battle server object remains usable during the callback (read state, not mutate objects
that are being torn down).

## Examples

### Welcome message after loading

```js
import { GameEvents, UI } from "laser";

GameEvents.onReady(() => {
  UI.floater("NBS Offline is ready");
});
```

### Show the mode and duration when a battle starts

```js
import { GameEvents, UI } from "laser";

GameEvents.on("battleStart", (server) => {
  const mode = server.gmvData.name;
  const seconds = Math.round(server.battleTicks / 20);
  UI.floater(`${mode} – ${seconds}s`);
});
```

### Do something once per battle

```js
import { GameEvents, UI } from "laser";

let off = null;

function attach(server) {
  let ticks = 0;
  off = GameEvents.on("battleTicks", (elapsed) => {
    ticks += elapsed;
    if (ticks < 20 * 30) return; // 30 seconds
    off();
    off = null;
    UI.floater("30 seconds in");
  });
}

GameEvents.on("battleStart", attach);
```

### Clean up on battle end

```js
import { GameEvents } from "laser";

const timers = new Map();

GameEvents.on("battleStart", (server) => {
  timers.set(server, 0);
});

GameEvents.on("battleTicks", (elapsed) => {
  for (const [server, value] of timers) timers.set(server, value + elapsed);
});

GameEvents.on("battleEnd", (server) => {
  timers.delete(server);
});
```

`battleStart` and `battleEnd` receive the same server object, which makes it a safe map key
for per-battle state.

## Related

- Battle hooks receive more granular callbacks (spawn, damage, skills, deaths) on top of
  these events: [Battle hooks](Battle-Hooks).
- UI work usually starts from `onReady`: [UI](UI).
