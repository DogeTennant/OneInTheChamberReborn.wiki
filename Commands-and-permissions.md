# Commands & Permissions

The main command is `/oitcr`. A configurable alias is also supported (default: `/oitc`) - see [Configuration Reference](Configuration-Reference).

---

## Permissions

| Permission | Description | Default |
|---|---|---|
| `oitcr.admin` | Access to all admin commands | OP |

All player commands are available to everyone with no permission required.

---

## Player Commands

| Command | Description |
|---|---|
| `/oitcr join <arena>` | Join the lobby of an arena |
| `/oitcr leave` | Leave the current lobby or game |
| `/oitcr ready` | Mark yourself as ready in the lobby |
| `/oitcr arenas` | List all available arenas and their status |
| `/oitcr stats` | View your own stats |
| `/oitcr stats <player>` | View another player's stats (currently only works if the player is online) |
| `/oitcr stats wins` | Top 10 leaderboard by wins |
| `/oitcr stats kills` | Top 10 leaderboard by kills |
| `/oitcr stats deaths` | Top 10 leaderboard by deaths |
| `/oitcr stats kd` | Top 10 leaderboard by K/D ratio |
| `/oitcr toggleannouncements` | Toggle win broadcast messages on/off for yourself |
| `/oitcr help` | Show the help menu |

---

## Admin Commands

All admin commands require the `oitcr.admin` permission.

### Arena Management

| Command | Description |
|---|---|
| `/oitcr create <arena>` | Create a new arena |
| `/oitcr delete <arena>` | Delete an arena permanently |
| `/oitcr enable <arena>` | Enable an arena so players can join |
| `/oitcr disable <arena>` | Disable an arena, preventing new joins |
| `/oitcr info <arena>` | Show a detailed info panel for an arena |

### Arena Setup

| Command | Description |
|---|---|
| `/oitcr setlobby <arena>` | Set the lobby spawn to your current position |
| `/oitcr addspawn <arena>` | Add a game spawn point at your current position |
| `/oitcr delspawn <arena> <number>` | Remove the selected spawn point |
| `/oitcr set arena <arena>` | Set arena region - run twice at two corners |
| `/oitcr set lobby <arena>` | Set lobby region - run twice at two corners |
| `/oitcr setglobby` | Set a global lobby location at your current position. All players are sent here when a game ends or they leave. If not set, players return to where they were before joining. |
| `/oitcr removeglobby` | Remove the global lobby. Players will go back to their pre-join location. |
| `/oitcr region remove` | Remove the region you are currently standing in |
| `/oitcr boundary` | Show particle border of the region you're standing in |
| `/oitcr setminplayers <arena> <n>` | Override min players for this arena |
| `/oitcr setmaxplayers <arena> <n>` | Override max players for this arena |

### Teleportation

| Command | Description |
|---|---|
| `/oitcr tpset <arena>` | Save your current position as the admin TP point |
| `/oitcr tp <arena>` | Teleport to the arena's saved TP point |

### Game Control

| Command | Description |
|---|---|
| `/oitcr start` | Force start the game in the arena you're in (minimum 2 players required) |
| `/oitcr start <arena>` | Force start a specific arena (also works from console) |
| `/oitcr stop` | Force stop the game in the arena you're in |
| `/oitcr stop <arena>` | Force stop a specific arena (also works from console) |

### Server Management

| Command | Description |
|---|---|
| `/oitcr reload` | Reload all configuration files |
| `/oitcr togglebroadcast` | Toggle server-wide win broadcast on/off |
| `/oitcr language <lang>` | Switch the active language file (e.g. `en_us`, `cs_cz`) |
| `/oitcr rewards` | Open the rewards configuration GUI |
| `/oitcr reset <player>` | Resets statistics for a player |

---

## Console-Compatible Commands

The following commands can be run from the server console (arena name argument required where applicable):

`reload`, `togglebroadcast`, `enable`, `disable`, `stop <arena>`, `start <arena>`, `setminplayers`, `setmaxplayers`

---

## Internal Commands

These commands are used internally by the clickable chat UI and are not intended for manual use. They are hidden from tab completion:

| Command | Used by |
|---|---|
| `/oitcr _tpgo <arena> <tp\|lobby\|arenaregion\|lobbyregion>` | TP buttons in `/oitcr info` and `/oitcr arenas` |
| `/oitcr _delregion <arena> <arena\|lobby>` | Delete region buttons in `/oitcr info` |
