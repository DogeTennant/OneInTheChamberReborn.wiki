# PlaceholderAPI

OneInTheChamberReborn supports [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/). If PlaceholderAPI is installed, the plugin registers its expansion automatically on startup - no PAPI ecloud download is needed.

All placeholders use the `%oitcr_.._%` format.

---

## Player Stats

These placeholders return stats for the player viewing them (e.g. on a personal scoreboard).

| Placeholder | Returns |
|---|---|
| `%oitcr_kills%` | Player's total kills |
| `%oitcr_deaths%` | Player's total deaths |
| `%oitcr_wins%` | Player's total wins |
| `%oitcr_kd%` | Player's K/D ratio (rounded to 2 decimal places) |

---

## Leaderboards

These placeholders return data for a specific rank (1–10) on the server leaderboard.

### Score value
```
%oitcr_top_<type>_<rank>%
```

### Player name at that rank
```
%oitcr_top_<type>_<rank>_name%
```

Where `<type>` is one of: `kills`, `wins`, `deaths`, `kd`
And `<rank>` is a number from `1` to `10`.

**Examples:**

| Placeholder | Returns |
|---|---|
| `%oitcr_top_kills_1%` | Kill count of the #1 player |
| `%oitcr_top_kills_1_name%` | Name of the #1 player by kills |
| `%oitcr_top_wins_3_name%` | Name of the 3rd place player by wins |
| `%oitcr_top_kd_2%` | K/D ratio of the 2nd place player |

If a rank has no player (e.g. fewer than 10 players have played), the score returns `0` and the name returns `N/A`.

---

## Arena Placeholders

These placeholders return live data about a specific arena. Arena names with underscores are supported — the field name is always the last segment.

```
%oitcr_arena_<arenaname>_<field>%
```

| Field | Returns |
|---|---|
| `status` | `§cIdle`, `§eWaiting`, or `§aIn-Game` (coloured) |
| `players` | Current player count (lobby or in-game) |
| `minplayers` | Effective minimum players for this arena |
| `maxplayers` | Effective maximum players for this arena |
| `timer` | Time remaining in the current game, e.g. `2m 05s` or `45s`. Returns `0s` if not in game. |

**Examples:**

| Placeholder | Returns |
|---|---|
| `%oitcr_arena_arena1_status%` | `§aIn-Game` |
| `%oitcr_arena_arena1_players%` | `8` |
| `%oitcr_arena_my_arena_timer%` | `1m 32s` |

> **Note:** The colour codes in `status` use `§` (section sign), which Minecraft renders correctly when passed through PlaceholderAPI. If your plugin supports `&` codes you may need to convert them.
