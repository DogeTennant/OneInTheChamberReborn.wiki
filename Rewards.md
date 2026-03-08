# Rewards

OneInTheChamberReborn supports configurable rewards for the top 3 finishers of each game. Rewards are managed entirely through an in-game GUI and support two types: **item rewards** and **command rewards**. Both types can be used together for the same placement.

---

## Opening the Rewards GUI

Run `/oitcr rewards` (requires `oitcr.admin`) to open the GUI.

---

## Main Menu

The main menu shows three buttons — 1st place, 2nd place, and 3rd place.

- **Left-click** to open its edit screen (only available when enabled)
- **Right-click** to toggle it on or off (1st place is always enabled and cannot be toggled)

2nd and 3rd place rewards are disabled by default.

---

## Edit Screen

Each placement has its own edit screen with two buttons:

### Item Rewards (Diamond icon)
Click to open the item reward inventory - a 4-row grid where you can place any items you want to give the winner. Items can be anything, including custom-named or enchanted items. Simply place them in the grid and close the inventory to save.

### Command Rewards (Paper icon)
Displays all currently configured commands for this placement. Commands are run as the **console** when a player wins.

- **Left-click** - type a command in chat to add it (type `cancel` to abort)
- **Right-click** - clear all commands for this placement

Commands are listed in the button's tooltip so you can see what's configured at a glance.

---

## Command Placeholders

| Placeholder | Replaced with |
|---|---|
| `%player%` | The name of the winning player |

Example: `eco give %player% 500`

---

## Notes

- Both item rewards and command rewards can be active at the same time for the same placement
- Rewards only fire when a game ends with a valid winner
- Don't type `/` when entering commands
- All changes are saved to `rewards.yml` immediately, no reload needed
