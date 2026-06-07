# Programmable Wireless Computers (PWC) - LAU Language & API Reference

Welcome to the comprehensive reference manual for **Plant with Coding** (PWC), a Roblox automation and robotics experience. In this game, players use **LAU**, a custom, high-performance programming engine inspired by Lua/Luau, to script autonomous **Drones** to plow fields, plant seeds, irrigate crops, monitor markets, and build automated farming empires.

---

## 1. The LAU Programming Language

The LAU language shares similarities with standard Lua, but features several unique syntax changes, engine restrictions, and keywords.

### Language Divergences & Syntax Rules

> [!IMPORTANT]
> **Key Differences from Standard Lua:**
> - **Variable Declaration:** All variables must be declared using the `varol` keyword instead of `local`.
> - **Function Declaration:** Functions are defined using the `func` keyword instead of `function`.
> - **Null Values:** Empty or unassigned values are represented by `null` instead of `nil`.
> - **Module Loading:** External scripts are imported using `req()` instead of `require()`.
> - **Concatenation:** Join strings using the `+` operator. Standard Lua string concatenation (`..`) is **not** supported and will throw an error.
> - **Case-Sensitive Logic:** Logical operators must be written in strict **UPPERCASE** (`AND`, `OR`, `NOT`). Lowercase variants (`and`, `or`, `not`) and symbols (`&&`, `||`, `!`) are invalid.
> - **Table Iteration:** Tables are traversed in loops using the `inpairs()` iterator.

### Unique Arithmetic Operator: Square Root
LAU features a unary `#` operator for square roots. 
- Example: `#4` evaluates to `2`.
- Note: The `#` symbol is also used as a prefix operator to get the length of strings and lists (e.g., `#("hello")` evaluates to `5`).

### Crucial Restrictions
1. **Forbidden Characters:** Variable names, comments, and strings must **never** contain Turkish characters (`ö, ğ, ş, ç, ı, ü`), emojis, or special unicode symbols. The compiler replaces them with a `?` character, resulting in compilation failures.
2. **Single-Line Block Restriction:** If an `if` statement or loop is written on a single line, it is restricted to **exactly one statement**.
   - *Correct:* `if speed > 100 then print("Slow down!") end`
   - *Incorrect:* `if speed > 100 then print("Slow down!") speed = 50 end` (Causes compilation error)
   - *Correct (Multi-line):*
     ```lua
     if speed > 100 then
         print("Slow down!")
         speed = 50
     end
     ```
3. **Loop Safety Buffer:** The engine automatically manages execution time and includes a safety buffer. You do **not** need to manually include `task.wait()` in infinite `while` loops to prevent game client crashes or lag.

### Pragmas
- Placing `--!ndrone` at the very top of a script disables physical drone movement during execution. This allows you to test scripts and output prints safely.

---

## 2. In-Game API Modules

The PWC environment exposes several global modules for drone commands, player attributes, marketplace actions, environmental data, and persistent storage.

### `drone` (Basic Drone Actions)
Controls basic movement, tile inspections, and agricultural operations.
*Note: Check `drone.status()` before sending sequential actions.*

| Function | Returns | Description |
| :--- | :--- | :--- |
| `drone.move(dir)` | `void` | Moves the drone one tile in the specified `Enum.Direction`. |
| `drone.getPosition()` | `number, number` | Returns the current X and Z grid coordinates. |
| `drone.doFlip()` | `void` | Plays a backflip animation on the drone. |
| `drone.plant(seed)` | `void` | Plants the specified `Enum.Seed` on the current tile. |
| `drone.useItem(gear)` | `void` | Uses a gear item (e.g., `Enum.Gear.WateringCan`) on the current tile. |
| `drone.crop()` | `void` | Clears the tile or harvests a ground crop. |
| `drone.harvest()` | `void` | Picks fruit from a plant without destroying it. |
| `drone.canCrop()` | `boolean` | Returns `true` if the plant below can be harvested/cleared. |
| `drone.canHarvest()` | `boolean` | Returns `true` if the plant has harvestable fruit. |
| `drone.getPlant()` | `string` | Returns the name of the plant below the drone. |
| `drone.getFruit()` | `string` | Returns the name of the fruit growing on the plant. |
| `drone.status()` | `Enum.DroneStatus` | Returns `Enum.DroneStatus.Busy` or `Enum.DroneStatus.Sleep`. |

### `droneV2` (Advanced Robotics)
Expanded module for upgraded drones, adding coordinate-based movement and crop locking mechanisms.

| Function | Returns | Description |
| :--- | :--- | :--- |
| `droneV2.goto(x, z)` | `void` | Navigates the drone directly to the specified coordinates. |
| `droneV2.doSpin()` | `void` | Plays a spin animation. |
| `droneV2.doWobble()` | `void` | Plays a wobble animation. |
| `droneV2.doBig()` | `void` | Plays an enlargement animation. |
| `droneV2.lock()` | `void` | Locks the plant under the drone (prevents movements/external interactions). |
| `droneV2.unlock()` | `void` | Unlocks the plant under the drone. |
| `droneV2.isLocked()` | `boolean` | Returns whether the plant below is locked. |
| `droneV2.swap(dir)` | `void` | Swaps the crop under the drone with the crop one tile in `dir` direction. |
| `droneV2.getGear()` | `Enum.Gear` | Returns the currently equipped gear enum. |
| `droneV2.hasGear()` | `boolean` | Returns whether a gear is equipped. |
| `droneV2.getGearName()` | `string` | Returns the name of the equipped gear. |
| `droneV2.getGearDuration()` | `number` | Returns the remaining duration of the equipped gear. |
| `droneV2.getFertilizer()` | `number` | Returns the fertilizer value on the current tile. |
| `droneV2.getManualWater()` | `number` | Returns the manual watering level on the current tile. |
| `droneV2.getMachineWater()` | `number` | Returns the automated machine watering level on the current tile. |
| `droneV2.getLightning()` | `number` | Returns the lightning charge on the current tile. |

### `player` (Economy & Character Core)
Manages inventory capacity, camera modes, and player alerts.

| Function | Returns | Description |
| :--- | :--- | :--- |
| `player.scrap()` | `number` | Returns the player's current Scrap (currency) balance. |
| `player.calculateFinalScrap(val)`| `number` | Calculates the value of scrap with multipliers applied. |
| `player.getInventory()` | `list` | Returns the player's full inventory as a list of item tables. |
| `player.getInventorySize()` | `number` | Returns the current count of items in the inventory. |
| `player.getFruitCapacity()` | `number` | Returns the maximum number of fruits the inventory can hold. |
| `player.getItem(index)` | `table` | Returns the item data at the specified inventory slot index. |
| `player.getTileNumber()` | `number` | Returns the current tile count/number. |
| `player.sent(msg)` | `void` | Sends a chat/console message to the player. |
| `player.alert(msg)` | `void` | Displays a warning alert on the player's screen. |
| `player.getCurrentTile()` | `number, number` | Returns the X and Z coordinate of the tile the player stands on. |
| `player.camera(mode)` | `Enum.Camera` | Gets or sets the active camera focus target. |
| `player.cameraMode(behavior)` | `Enum.CameraMode` | Gets or sets the active camera behavior. |
| `player.controlEnabled(bool)` | `boolean` | Gets or sets whether player character controls are enabled. |

*Events:*
- `player.chatted:connect(func(msg) ... end)`: Fires whenever the player chats.
- `player.input:connect(func(key) ... end)`: Fires when the player presses a key matching `Enum.KeyCode`.

### `playerV2` (Advanced Player UI & Systems)
Adds UI controls, daily claim rewards, and character interaction triggers.

| Function | Returns | Description |
| :--- | :--- | :--- |
| `playerV2.getGift()` | `boolean` | Claims the daily gift reward; returns `true` if successful. |
| `playerV2.mainScreenEnable()` | `void` | Opens the main menu screen interface. |
| `playerV2.tpToDrone()` | `void` | Teleports the player character to the drone's position. |
| `playerV2.distanceToDrone()` | `number` | Returns the distance between the player and the drone. |
| `playerV2.getScrapLeaderboardRank()`| `number` | Returns the player's current leaderboard standing. |

*Events:*
- `playerV2.clicked:connect(func() ... end)`: Fires when the player clicks in the game world.
- `playerV2.boughtSeed:connect(func() ... end)`: Fires when the player purchases a seed.
- `playerV2.boughtGear:connect(func() ... end)`: Fires when the player purchases gear.

### `market` (Marketplace Transactions)
Enables buying seeds, purchasing gear, and selling inventory items.

| Function | Returns | Description |
| :--- | :--- | :--- |
| `market.getSeedStockTime()` | `number` | Seconds remaining until seed restock. |
| `market.getSeedStock()` | `list` | Returns a list of currently available seeds in stock. |
| `market.getSeedPrice(seed)` | `number` | Returns the current purchase price of a seed enum. |
| `market.buySeed(seed)` | `void` | Purchases one seed of the specified type. |
| `market.getGearStockTime()` | `number` | Seconds remaining until gear restock. |
| `market.getGearStock()` | `list` | Returns a list of currently available gear in stock. |
| `market.getGearPrice(gear)` | `number` | Returns the current purchase price of a gear enum. |
| `market.buyGear(gear)` | `void` | Purchases one gear item of the specified type. |
| `market.whatValue(slot)` | `number` | Returns the value of the item in the specified inventory slot. |
| `market.sellItem(slot)` | `void` | Sells the item in the specified inventory slot. |
| `market.sellAllItem()` | `void` | Sells every sellable item in the inventory. |

*Events:*
- `market.changedSeedStock:connect(func() ... end)`: Triggers on seed restock.
- `market.changedGearStock:connect(func() ... end)`: Triggers on gear restock.

### `garden` (Instant Server Scans)
Allows instant, zero-cost scans of the farm plot grid from the server. Empty tiles are omitted from results.

| Function | Returns | Description |
| :--- | :--- | :--- |
| `garden.getGardenPositions()` | `table` | Returns all planted tiles as a dictionary keyed by `"X,Z"` coordinate strings. |
| `garden.getPlantEnum(seed)` | `table` | Returns only planted tiles matching the specified seed enum. |
| `garden.getPlantPosition(x, z)` | `table` | Returns details for a specific tile (or `null` if empty). See schema below. |

*Plant Position Data Schema:*
- `PlantName` (`string`): Name of the crop type.
- `PlantWeight` (`number`): Weighted value of the crop.
- `PlantPercent` (`number`): Growth percentage (0 - 100).
- `HasFruit` (`boolean`): If the plant has harvestable fruit.
- `FruitName` (`string`): Name of the fruit type.
- `FruitWeight` (`number`): Weighted value of the fruit.
- `FruitPercent` (`number`): Growth percentage of the fruit.

### `game` (Server Info & Environmental Data)

| Function / Property | Returns | Description |
| :--- | :--- | :--- |
| `game.weather()` | `string` | Returns the current weather status. |
| `game.weatherDuration()` | `number` | Returns remaining duration of current weather in seconds. |
| `game.players()` | `list` | Returns a list of player data tables (containing `Name` and `scrap`). |
| `game.uptime` | `number` | Server running time in seconds (property). |
| `game.version` | `string` | Game server version (property). |
| `game.lauversion` | `string` | Compiler engine version (property). |
| `game.rejoin()` | `void` | Instantly reconnects the player to the server. |

*Events:*
- `game.changedWeather:connect(func() ... end)`: Triggers when the current weather changes.

### `data` (Cloud Saves) & `cache` (Session Saves)
*Note: Slots 1, 2, and 3 are available for cloud saves. Wrap raw values in tables `{}` before calling `data.save()`.*

| Function | Returns | Description |
| :--- | :--- | :--- |
| `data.save(slot, list)` | `void` | Saves a table persistently to the specified slot (1-3). |
| `data.load(slot)` | `table/null`| Loads data from the slot, returning `null` if empty. |
| `data.clear(slot)` | `void` | Permanently wipes data stored in the slot. |
| `cache.set(key, value)` | `void` | Caches a value temporarily in the session memory. |
| `cache.get(key)` | `any` | Returns cached value or `null` if not found. |
| `cache.remove(key)` | `void` | Removes a single key-value pair from the cache. |
| `cache.reset()` | `void` | Clears the entire temporary cache. |

### `http` (External API Gateway)
Sends requests to whitelisted domains. It is subject to rate-limiting: **70 requests/min** on public servers, and **200 requests/min** on private servers. Timeout is 5 seconds.

| Function | Returns | Description |
| :--- | :--- | :--- |
| `http.get(url)` | `string` | Sends a GET request and returns the response body. |
| `http.post(url, data)` | `string` | Sends a POST request with a string body. |
| `http.request(url, method, body, headers)` | `string` | Performs a custom HTTP request. |
| `http.jsonEncode(table)` | `string` | Serializes a table into a JSON string. |
| `http.jsonDecode(json)` | `table` | Parses a JSON string back into a table. |

> [!TIP]
> **Whitelisted LLM/Database Domains:**
> - `generativelanguage.googleapis.com` (Gemini API)
> - `api.openai.com` (OpenAI API)
> - `api.deepseek.com` (DeepSeek API)
> - `api.anthropic.com` (Claude API)
> - `openrouter.ai`
> - `supabase.co` (Supabase Databases)
> - `firebaseio.com` (Firebase Databases)
> - `discord.com` (Discord Webhooks)

---

## 3. Core Enums List

Enums are checked for equality using standard comparison (`==`).

- **Direction:** `Enum.Direction.North`, `Enum.Direction.South`, `Enum.Direction.East`, `Enum.Direction.West`
- **Seed:** `Enum.Seed.Apple`, `Enum.Seed.Wheat`, `Enum.Seed.Potato`, `Enum.Seed.Carrot`, `Enum.Seed.Lemon`, `Enum.Seed.Cacao`, `Enum.Seed.Lotus`
- **Gear:** `Enum.Gear.WateringCan`, `Enum.Gear.Fertilizer`, `Enum.Gear.Sprinkler`
- **DroneStatus:** `Enum.DroneStatus.Busy`, `Enum.DroneStatus.Sleep`
- **Camera:** `Enum.Camera.Player`, `Enum.Camera.Drone`, `Enum.Camera.Base`, `Enum.Camera.World`
- **CameraMode:** `Enum.CameraMode.Classic`, `Enum.CameraMode.Follow`, `Enum.CameraMode.Stable`, `Enum.CameraMode.Attach`, `Enum.CameraMode.Fixed`
- **KeyCode:** `Enum.KeyCode.W`, `Enum.KeyCode.A`, `Enum.KeyCode.S`, `Enum.KeyCode.D`, `Enum.KeyCode.E`, `Enum.KeyCode.Space`, `Enum.KeyCode.LeftShift`, `Enum.KeyCode.Tab`, `Enum.KeyCode.F`, `Enum.KeyCode.G`, `Enum.KeyCode.Return`, `Enum.KeyCode.BackSpace`, `Enum.KeyCode.Delete`
