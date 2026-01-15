# AlfiePanel – Utils Functions Reference

This page documents the **utility functions** exposed on `main.Utils`.

If you’re writing **custom commands**, these are the helpers you’re expected to use instead of reinventing logic.

Everything here is server-safe and already battle-tested inside AlfiePanel.

---

## Text & Safety

### `Utils.filterBroadcastText(fromPlayer, text)`

Filters text using Roblox TextService so it’s safe to show to everyone.

**Use this for:** announcements, broadcasts, notices.

**Returns:**

* filtered string on success
* `nil, error` on failure

---

### `Utils.safeCall(fn, ...)`

Runs a function inside a `pcall`.

**Returns:**

* `true, result` on success
* `false, error` on failure

Useful when you don’t want a command to hard-error.

---

## DataStore Helpers

### `Utils.isTransientDSError(err)`

Checks whether a DataStore error is temporary (throttles, timeouts, 502/503, etc).

Used internally to decide if a retry is safe.

---

### `Utils.dataStoreCallWithRetry(callFn, opts)`

Executes a DataStore call with retries and exponential backoff.

**Options:**

* `attempts` (default: 5)
* `baseDelay` (default: 0.5)
* `maxDelay` (default: 5)

**Returns:**

* `true, result`
* `false, error`

Always use this instead of raw `GetAsync` / `UpdateAsync` in commands.

---

## Throttling & Limits

### `Utils.throttleCheck(map, key, windowSeconds)`

Simple cooldown system.

**Returns:**

* `true, 0` if allowed
* `false, secondsRemaining` if blocked

Used for rate-limited actions like bans.

---

## Rank & Permission Logic

### `Utils.resolvePlayerRank(player, settings)`

Calculates a player’s **final power level**.

Considers:

* Name-based ranks
* UserId-based ranks
* Experience owner / group owner
* Permanent ranks
* Temporary ranks

This is what **all commands should trust**.

---

### `Utils.canChangeRank(viewerPower, targetCurrentPower)`

Checks whether someone is allowed to change another player’s rank.

Prevents modifying equal or higher-ranked users.

---

### `Utils.computeDesiredPower(viewerPower, maxPower, requestedPower)`

Clamps a requested rank change so it’s never abusive.

If no rank is requested, it auto-selects the highest allowed value.

---

### `Utils.getMaxPower(settings)`

Returns the highest rank number defined in settings.

---

### `Utils.getRankName(settings, power)`

Returns the rank name for a power value.

Falls back to `"Rank X"` if unnamed.

---

### `Utils.parseDesiredPowerArg(argValue, settings)`

Parses rank input like:

* `3`
* `Admin`
* `Moderator`

Returns the matching power or `nil`.

---

### `Utils.findCurrentRankFor(userId, userName, settings)`

Finds the rank assigned directly in the rank table.

Does **not** account for perm/temp ranks.

---

## Player Lookup & Parsing

### `Utils.findPlayerByNameOrId(query)`

Finds a player using:

* exact name
* partial name
* userId

Handles ambiguous matches safely.

**Returns:**

* `player, nil`
* `nil, errorReason`

---

### `Utils.parseDuration(text)`

Parses time values like:

* `60`
* `10m`
* `2h`
* `1d`

Returns seconds or `nil`.

---

### `Utils.cleanupExpiredTempRanks(settings)`

Removes expired temporary ranks.

Should be called periodically or on join.

---

## UI Payload Builders

These functions format data for the admin UI.

### `Utils.buildRankPayload(speaker, settings)`

Builds the full rank panel payload.

Includes:

* all ranks
* online/offline users
* temp/perm status
* viewer power

---

### `Utils.buildCommandsPayload(settings, commandsList, filter)`

Formats the commands list for the UI.

Supports filtering by name or alias.

---

### `Utils.buildBanlandPayload(settings)`

Builds the ban panel payload.

Includes:

* all banned users
* timestamps
* sorted output

---

## Character & Movement Utilities

### `Utils.getHumanoidRoot(player)`

Returns the HumanoidRootPart if available.

---

### `Utils.getCharacterHead(player)`

Returns the character head as a fallback.

---

### `Utils.unSeatPlayer(player)`

Forces a player out of any seat.

---

### `Utils.teleportPlayers(players, targetPlayer)`

Teleports multiple players in front of a target player.

Used for group moderation commands.

---

### `Utils.convertCharacterToRig(player, rigType)`

Converts a character to `R6` or `R15`.

Requires rig templates named:

* `RigR6`
* `RigR15`

Templates must exist in **ServerStorage** or **ReplicatedStorage**.

Returns success or error reason.

---

## General Advice

* Always use `Utils.resolvePlayerRank`
* Never trust raw client input
* Prefer Utils helpers over custom logic
* Wrap risky operations

---

If it’s in `Utils`, it’s there because AlfiePanel already needed it.
Use it.
