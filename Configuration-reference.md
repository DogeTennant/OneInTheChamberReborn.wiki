# Configuration Reference

All configuration is in `plugins/OneInTheChamberReborn/config.yml`. Changes take effect after `/oitcr reload` or a server restart.

---

## settings

```yaml
settings:
  language: "en_us"
  min-players: 3
  max-players: 24
  lobby-countdown: 60
  ready-countdown: 10
  game-duration: 300
  kill-goal: 25
  min-kills-for-default-win: 22
  command-alias: "oitc"
  broadcast-winner: true
  min-arena-region-size: 30
  min-lobby-region-size: 15
```

| Key | Default | Description |
|---|---|---|
| `language` | `en_us` | Language file to use. Included: `en_us`, `cs_cz`. |
| `min-players` | `3` | Minimum players required to start a game (global default). Can be overridden per arena. |
| `max-players` | `24` | Maximum players allowed in a game (global default). Can be overridden per arena. |
| `lobby-countdown` | `60` | Seconds players wait in the lobby before the ready phase begins. |
| `ready-countdown` | `10` | Seconds players have to ready up before the game force-starts. |
| `game-duration` | `300` | Maximum game length in seconds (5 minutes). The game also ends early if the kill goal is reached. |
| `kill-goal` | `25` | Number of kills required to win the game outright. |
| `min-kills-for-default-win` | `22` | When time runs out, the player with the most kills wins - but only if they have at least this many. Otherwise the game ends with no winner. |
| `command-alias` | `oitc` | A shortcut alias for `/oitcr`. Set to empty string `""` to disable. |
| `broadcast-winner` | `true` | Whether to broadcast win messages server-wide. Individual players can opt out with `/oitcr toggleannouncements`. |
| `min-arena-region-size` | `30` | Minimum XZ dimension (in blocks) for arena regions set with `/oitcr set arena`. |
| `min-lobby-region-size` | `15` | Minimum XZ dimension (in blocks) for lobby regions set with `/oitcr set lobby`. |

---

## mysql

```yaml
mysql:
  enabled: false
  host: localhost
  port: 3306
  database: oitcr
  username: root
  password: ''
  pool-size: 5
```

| Key | Default | Description |
|---|---|---|
| `enabled` | `false` | Set to `true` to use MySQL instead of the flat-file `stats.yml`. |
| `host` | `localhost` | MySQL server hostname or IP address. |
| `port` | `3306` | MySQL server port. |
| `database` | `oitcr` | Name of the database to use. Must be created manually before enabling. |
| `username` | `root` | MySQL username. |
| `password` | *(empty)* | MySQL password. |
| `pool-size` | `5` | Not used in the current connection implementation (reserved for future pooling). |

See [MySQL Setup](MySQL-Setup) for a full walkthrough.

---

## Per-Arena Overrides

Min and max player counts can be overridden per arena in-game using:

```
/oitcr setminplayers <arena> <n>
/oitcr setmaxplayers <arena> <n>
```