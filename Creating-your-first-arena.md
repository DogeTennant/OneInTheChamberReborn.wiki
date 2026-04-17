# Creating Your First Arena

This will teach you how to make your own arena. You need the `oitcr.admin` permission (or be OP) for all of these commands.

---

## Step 1 - Create the arena

```
/oitcr create <arena_name>
```

Example: `/oitcr create arena1`

Arena names are case-insensitive and cannot contain spaces.

---

## Step 2 - Set the lobby spawn

Stand where you want players to appear when they join the lobby, then run:

```
/oitcr setlobby <arena_name>
```

This is the waiting area before the game starts. It should usually be outside the arena itself.

---

## Step 3 - Add spawn points

Stand at each spawn location inside the arena and run:

```
/oitcr addspawn <arena_name>
```

Repeat this for each spawn point. A minimum of **4 spawn points** is required before the arena can be used. You can add up to **24**.

> **Tip:** Spread spawns evenly around the arena so players don't repeatedly land near each other.

To remove a spawn point

```
/oitcr delspawn <arena_name> <number>
```

---

## Step 4 - Set the arena region *(completely optional)*

As of now, the arena region only does mob spawning suppression. Use this if you do not have any other plugin/tool to block mob spawning. Block protection is handled separately.

The region is set using two corner points (top-down, XZ only - height is not considered):

1. Stand at one corner of the arena and run: `/oitcr set arena <arena_name>`
2. Walk to the opposite corner and run: `/oitcr set arena <arena_name>` again

A particle border will appear for 10 seconds to confirm the region visually. The minimum region size is configurable in `config.yml` (default: 30 blocks).

---

## Step 5 - Set the lobby region *(completely optional)*

Same as the arena region, it currently only serves a purpose for denying mob spawning. Block protection is handled separately.

Same two-step process as the arena region:

1. Stand at one corner of the lobby and run: `/oitcr set lobby <arena_name>`
2. Walk to the opposite corner and run: `/oitcr set lobby <arena_name>` again

The minimum lobby region size is configurable (default: 15 blocks).

---

## Step 6 - Enable/Disable the arena

Arenas are enabled by default. Once setup is complete, you can disable it if you need more time for configuration.

```
/oitcr disable <arena_name>
/oitcr enable <arena_name>
```

---

## Step 7 - Verify with /oitcr info

Run `/oitcr info <arena_name>` to see a summary of the arena and confirm everything is set correctly. The panel shows:

- Enabled/disabled status
- Current state (Idle / Waiting / In-Game)
- Spawn count
- Effective min/max players
- Lobby spawn location
- Arena and lobby region coordinates
- Admin TP location

---

## Optional - Set an admin TP point

If you want a convenient teleport point for checking the arena:

```
/oitcr tpset <arena_name>
```

Then use `/oitcr tp <arena_name>` to teleport there anytime, or click the `[⬆ TP]` button next to the arena in `/oitcr arenas`.

---

## Optional - Per-arena player limits

Override the global min/max player settings for a specific arena:

```
/oitcr setminplayers <arena_name> <number> (by default cannot be lower than 3)
/oitcr setmaxplayers <arena_name> <number>
```

  ### Optional - Set a global lobby

  If you want all players to be sent to a central hub location after every game (instead of returning to where they were before joining), stand at that location and run:

  /oitcr setglobby

  This setting is server-wide and applies across all arenas. To remove it and revert to the default behavior:

  /oitcr removeglobby

  The global lobby location is saved in `config.yml` and persists across restarts.

---

## Checklist

Before opening an arena to players, make sure:

- [x] Lobby spawn is set
- [x] At least 4 spawn points are added
- [x] Arena is enabled (`/oitcr enable <name>`)
- [ ] Arena region is set *(optional but recommended if you do not have mob spawn prevention plugin)*
- [ ] Lobby region is set *(optional but recommended if you do not have mob spawn prevention plugin)*
- [ ] Global lobby set with `/oitcr setglobby` *(optional — for hub-based servers)*
- [ ] Admin TP is set *(optional)*

`/oitcr info <name>` will show you exactly what is and isn't configured.