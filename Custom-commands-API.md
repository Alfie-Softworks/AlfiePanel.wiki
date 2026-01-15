# AlfiePanel – Custom Commands Wiki

This page explains how to make **custom commands** for **AlfiePanel**. If you already know basic Lua and Roblox server scripting, this should feel pretty straightforward.

Custom commands are just ModuleScripts that return a list of commands. AlfiePanel loads them and handles the rest.

---

## File Setup

Each custom command file is a **ModuleScript** that returns a function. AlfiePanel calls that function and gives you access to the panel internals.

Basic layout:

```
return function(main, settings)
	local commands = {}

	-- your commands go here

	return commands
end
```

If your module doesn’t return a table of commands, it won’t load.

---

## What `main` and `settings` Are

When AlfiePanel loads your commands, it passes in two values:

### `main`

This is the core AlfiePanel object. You’ll use this a lot.

Common things you’ll need:

* `main.Remotes.AdminMessage` – sends a notify to the panel ui
* `main.Utils.findPlayerByNameOrId()` – player lookup
* `main.Utils.resolvePlayerRank()` – rank checking
* `main.BanStore` – ban DataStore

### `settings`

This is your AlfiePanel config.

Useful values:

* `settings.Prefix` – command prefix (usually `;`)
* `settings.BannedUsers` – in-memory ban table
* `settings.BanIndexKey` – DataStore key for bans

---

## Command Table Breakdown

Each command is a table inserted into `commands`.

### Required Fields

* **Name** – main command name
* **Aliases** – other names (can be empty)
* **Prefixes** – normally `{ settings.Prefix }`
* **Rank** – minimum rank required
* **Tags** – used for help menus / categories
* **Function** – what runs when the command is used

### Optional Fields

* **RankLock** – if false, higher ranks can override
* **Args** – optional argument schema (not required)

---

## Simple Example: `test`

A basic command that just confirms things are working.

```
return function(main, settings)
	local commands = {}

	table.insert(commands, {
		Name = "test",
		Aliases = {},
		Prefixes = { settings.Prefix },
		Rank = 0,
		Tags = { "fun", "utility" },

		Args = {},
		Function = function(speaker)
			print("Running test for", speaker and speaker.Name or "?")

			local evt = main.Remotes and main.Remotes.AdminMessage
			if evt then
				evt:FireClient(speaker, {
					header = "Test",
					kind = "info",
					text = "Test command executed."
				})
			end
		end,
	})

	return commands
end
```

This registers `;test` and sends a message back to the admin panel.

---

## Kick Command Example

This shows:

* argument checking
* rank comparison
* safe kicking
* admin UI feedback

```
table.insert(commands, {
	Name = "kick",
	Aliases = { "k" },
	Prefixes = { settings.Prefix },
	Rank = 3,
	RankLock = false,
	Tags = { "moderation" },

	Function = function(speaker, args)
		local function msg(kind, text)
			local evt = main.Remotes and main.Remotes.AdminMessage
			if evt then
				evt:FireClient(speaker, { header = "Kick", kind = kind, text = text })
			end
		end

		if not args or #args < 1 then
			msg("error", "Usage: ;kick <player> [reason]")
			return
		end

		local target = main.Utils.findPlayerByNameOrId(args[1])
		if not target then
			msg("error", "Player not found")
			return
		end

		local speakerRank = tonumber(main.Utils.resolvePlayerRank(speaker, settings)) or 0
		local targetRank = tonumber(main.Utils.resolvePlayerRank(target, settings)) or 0

		if speakerRank <= targetRank then
			msg("error", "You can’t kick this player")
			return
		end

		local reason = table.concat(args, " ", 2)
		target:Kick(reason ~= "" and reason or "Kicked by admin")

		msg("info", "Kicked " .. target.Name)
	end,
})
```

---

## Ban Command Example

Bans are a bit more involved since they can be offline and saved.

Things this covers:

* offline users
* DataStore saving
* kicking online players

```
table.insert(commands, {
	Name = "ban",
	Aliases = { "b" },
	Prefixes = { settings.Prefix },
	Rank = 3,
	RankLock = false,
	Tags = { "admin", "moderation" },

	Function = function(speaker, args)
		local evt = main.Remotes and main.Remotes.AdminMessage

		local function msg(kind, text)
			if evt then
				evt:FireClient(speaker, { header = "Ban", kind = kind, text = text })
			end
		end

		if not args or #args < 1 then
			msg("error", "Usage: ;ban <userId|username>")
			return
		end

		local speakerRank = tonumber(main.Utils.resolvePlayerRank(speaker, settings)) or 0
		if speakerRank < 3 then
			msg("error", "Insufficient rank")
			return
		end

		local target = main.Utils.findPlayerByNameOrId(args[1])
		local userId = target and target.UserId or tonumber(args[1])
		local name = target and target.Name or tostring(args[1])

		settings.BannedUsers = settings.BannedUsers or {}
		settings.BannedUsers[userId] = {
			userId = userId,
			name = name,
			at = os.time(),
		}

		if target then
			target:Kick("You are banned from this experience")
		end

		msg("info", "Banned " .. name)
	end,
})
```

---

## Sending Messages to the Admin Panel

This is how most commands talk back to the UI:

```
AdminMessage:FireClient(player, {
	header = "Title",
	kind = "info" | "warn" | "error",
	text = "Message text"
})
```

---

## Tags You Should Use

Common ones:

* `moderation`
* `admin`
* `utility`
* `fun`

They help keep help menus organised.

---

## General Advice

* Always check arguments
* Always compare ranks
* Use `pcall` around kicks and DataStores
* Keep commands simple
* Don’t trust client input

---

That’s it. If you can write normal server-side Lua, you can write AlfiePanel commands.

other links that will help with creating custom commands:
https://github.com/Alfie-Softworks/AlfiePanel/wiki/Utils-Functions-Reference