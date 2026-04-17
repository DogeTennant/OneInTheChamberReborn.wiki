  ### Scoreboard Customization

  Scoreboard lines are **not** configured in `config.yml` - they live in your active language file (e.g. `plugins/OneInTheChamberReborn/translations/en_us.yml`) under `scoreboard.ingame.lines` and `scoreboard.lobby.lines`.

  Both sections are plain YAML lists. You can freely reorder, remove, or add lines. An empty string `""` produces a blank line.

  **In-game special tokens:**

  | Token | Displays |
  |---|---|
  | `{rank1}` | Top player (name + kills) |
  | `{rank2}` | 2nd place |
  | `{rank3}` | 3rd place |
  | `{your-kills}` | The viewing player's own kill count |
  | `{time}` | Time remaining |

  **Lobby special tokens:**

  | Token | Displays |
  |---|---|
  | `{arena}` | Arena name |
  | `{players}` | Current lobby player count |
  | `{max}` | Maximum players |
  | `{min}` | Minimum players required to start |
  | `{countdown}` | Countdown seconds, or "Waiting..." if not yet started |
  | `{state}` | Current lobby state string |

  **Color support:** Lines support both legacy `&` color codes (`&6`, `&l`, etc.) and full [MiniMessage](https://docs.advntr.dev/minimessage/format.html) tags (`<gold>`, `<gradient:red:blue>`, `<#ff6600>`, etc.). The format is auto-detected per line.

  **Example with MiniMessage:**
  ```yaml
  scoreboard:
    ingame:
      title: "<gradient:gold:white><bold>One In The Chamber"
      lines:
        - "<yellow>⏱ <green>{time}"
        - ""
        - "<gold><bold>Top Players"
        - "{rank1}"
        - "{rank2}"
        - "{rank3}"