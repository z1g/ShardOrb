# ShardOrb

A small Warlock orb for **WoW Forever** (Interface 16001). Inspired by Necrosis, not a port of it: shard count, a few casts, a demon flyout, a stones flyout, a summon queue, and a couple of combat warnings. No timers, no reagent shopping list.

MIT-style. Do what you like with it.


![shardorb](https://github.com/z1g/ShardOrb/releases/download/v1.0.9/shardorb.png)
![shardorb](https://github.com/z1g/ShardOrb/releases/download/v1.0.9/shardorb2.png)

## Install

Copy the `ShardOrb` folder to:

`World of Warcraft/_forever_/Interface/AddOns/ShardOrb`

You should have:

```
ShardOrb/
  ShardOrb.toc
  ShardOrb.lua
  shadowtrance.ogg   (optional, Nightfall sound)
  README.md
```

A **new** addon or a new `.toc` needs a full client quit. Lua-only edits are `/reload`. A new sound file usually needs a full quit if you added it while the game was running.

## The orb

- Black disc with the soul shard count (item **6265**).
- Purple ring around that, **one chunk per shard** in your bags (caps at 40). Outer black rim around the purple.
- Drag to move. `/so lock` to freeze it, `/so unlock` to drag again, `/so reset` to recenter, `/so scale 1.2` to resize (0.6–2.0, same as VitalOrb).
- `/so arrange` to drag orbit buttons onto each other and swap places (out of combat). `/so arrange reset` restores the default order. Stones stays on top in the default layout so its flyout does not run off the bottom of the screen.

Orbit buttons (and the flyouts) light up on mouseover and flash when you click.

Orbit buttons (macros, highest rank by name):

| Button | Click |
| --- | --- |
| Stones | Opens Firestone / Spellstone / Soulstone / Healthstone |
| Ritual of Summoning | Cast |
| Demons | Opens Imp / Voidwalker / Succubus / Felhunter |
| Eye of Kilrogg | Cast |
| Unending Breath | Cast |
| Demon Skin / Demon Armor | **Demon Skin** at the highest rank you have trained, until **Demon Armor** is in the spellbook — then that, highest trained rank |
| Fel Domination | Cast |
| Demonic Sacrifice | Cast |
| Soul Link | Cast |

Stones flyout:

| Button | Click |
| --- | --- |
| Create Firestone | Create if you have no stone; second click applies it to your **main-hand weapon** (`/use` the stone, then `/use 16`) |
| Create Spellstone | Create if you have no stone; second click applies it to your **main-hand weapon** (`/use` the stone, then `/use 16`) |
| Create Soulstone | Create if you have no stone; `/use` on your **current target** if you do |
| Create Healthstone | Create only (bind use yourself) |

Soulstone / Spellstone / Firestone create vs use, and Demon Skin to Demon Armor, are rewritten **out of combat** only. Forever will not change a secure button in a fight. Open the demon or stones flyout before combat if you need it mid-fight. Opening one flyout closes the other.

## Summon queue

Party / raid / instance chat, **exact** line (case-insensitive, Necrosis defaults):

`123` · `summon` · `inv` · `+1`

Must be a group member. You are not queued for typing it yourself.

Click a name: target them and start Ritual of Summoning. **x** drops one person, **Clear** empties the list.

When the ritual **starts**, you say in raid (or party):

`Summoning <name> to <zone>`

When it **finishes**, they leave the queue. Interrupt keeps them listed.

`/so queue` toggles the window. `/so queue clear` empties it.

## Alerts

**Fear** (red) — attackable NPC Undead or Mechanical, or a fear ward (Fear Ward, Berserker Rage, Divine Shield, etc.). Icon only, no sound.

**Drain** (green) — Mechanical / golems. Drain Life and Siphon Life will not work. Icon only, no sound.

**Banish** (blue) — attackable Demon or Elemental. Same `UnitCreatureType` check Necrosis used. Icon only, no sound.

**Shadow Trance / Nightfall** (purple) — icon + `shadowtrance.ogg`. Forever blocks addons from reading your auras in combat (`Auras cannot be accessed when secret`), so the live proc is detected by **Shadow Bolt cast time going to 0**, not by scanning the buff list. The icon clears when the bolt is no longer instant.

Drag the icons. `/so alerts` toggles fear / drain / banish. `/so trance` toggles Nightfall.

## Slash

`/so` and `/shardorb` are the same.

| Command | What it does |
| --- | --- |
| `/so lock` / `unlock` / `reset` | Orb position |
| `/so scale 1.2` | Orb size (0.6–2.0). `/so scale` prints the current value |
| `/so arrange` | Drag orbit buttons to swap places (gold overlay). Type it again when done |
| `/so arrange reset` | Default button order |
| `/so queue` / `queue clear` | Summon list |
| `/so alerts` | Fear / drain / banish icons |
| `/so trance` | Nightfall alert |
| `/so trance test` | Force icon + sound (no real proc) |
| `/so auras` | Debug dump of player auras / SB cast time |
| `/so status` / `refresh` / `count` / `spells` | Debug |

## Forever notes

This client is not retail and not a private server UI dump. In particular:

- No addon combat log (`COMBAT_LOG_EVENT` is blocked).
- `Enum.BagIndex.ReagentBag` can be nil on a cold login; shard count does not depend on that.
- Secure `SetAttribute` after a button has been used can fail silently; soulstone, armor, and queue rows only change out of combat (or get new frames).
- `GameTooltip:SetSpellByID` needs a numeric id. Passing a spell name leaves the tooltip empty.
- `UnitName("player")` returns name **and** surname. Queue targeting uses the full name.
- `PlaySoundFile` on this client wants **`.ogg`**, not `.wav`.

## Not included

Full Necrosis: curse menus, timer bars, shard sorting, destroy-extra-shards, click-to-banish/enslave buttons, speech packs, Ace libraries.
