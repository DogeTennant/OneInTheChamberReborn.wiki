# FAQ & Troubleshooting

---

## Arena Setup

**Q: My arena won't let players join - it says "arena not ready"**

The arena is missing required setup. Run `/oitcr info <arena>` and check for any missing items. The most common causes are:
- Fewer than 4 spawn points added
- No lobby spawn set
- Arena is disabled (run `/oitcr enable <arena>`)

---

**Q: The region I set looks wrong / covers the wrong area**

Regions are set using two corner points at ground level (XZ only - Y is ignored). Make sure you're standing at diagonally opposite corners of the area you want to cover. Run `/oitcr boundary` while standing inside the region to see a particle visualizer of its bounds.

If you need to redo it, just run `/oitcr set arena <name>` again from scratch - the old region is replaced when you complete the two-step selection.

---

**Q: I accidentally deleted a region with the ✕ button in /oitcr info**

Re-run the two-step region setup: `/oitcr set arena <name>` (or `lobby`) at two corners.

---

## Stats & MySQL

**Q: Stats aren't saving between restarts**

If using YAML mode, check that `stats.yml` is writable and the plugin has file system access. If using MySQL, check the console for connection errors on startup.

---

**Q: MySQL connection failed on startup**

Check the following:
- MySQL server is running
- Host, port, username, and password in `config.yml` are correct
- The database named in `config.yml` actually exists (create it manually if not)
- Your MySQL user has permission to access that database

If the connection fails, the plugin falls back to YAML automatically - no stats are lost.

---

**Q: My stats from stats.yml didn't migrate to MySQL**

The migration runs once on startup when MySQL is first enabled and `stats.yml` is present. If it didn't run, check your console for errors. Common causes:
- MySQL connection failed during startup (fix the connection and restart)
- `stats.yml` was already renamed to `stats.yml.migrated` from a previous attempt - if so, rename it back to `stats.yml` and restart

---

**Q: Leaderboards show 0 or wrong data after switching to MySQL**

The leaderboard queries MySQL directly. If the table is empty, your stats didn't migrate. See the migration note above.

---

## Commands & Permissions

**Q: I can't use admin commands even as OP**

Make sure you have the `oitcr.admin` permission. On most servers, OP players have all permissions by default, but some permission plugins (like LuckPerms) can override this. Grant the permission explicitly: `/lp user <you> permission set oitcr.admin true`

---

**Q: The /oitc alias isn't working**

Check that `command-alias` in `config.yml` is set to `oitc` and that no other plugin is using the same command. After changing the alias, a full server restart is required (not just `/oitcr reload`).

---

## PlaceholderAPI

**Q: Placeholders show as their literal text (e.g. %oitcr_kills%)**

- Make sure PlaceholderAPI is installed and enabled
- Check your console for `[OITCR] PlaceholderAPI hook registered!` on startup
- If you don't see that message, PlaceholderAPI may not be loading before the plugin - try adding PlaceholderAPI to your server's startup priority or check for errors in its own loading

---

**Q: Arena status placeholder shows the wrong colour**

The `status` placeholder uses `§` colour codes (not `&`). Most plugins that display PlaceholderAPI values will render these correctly. If yours doesn't, you may need to convert them in your display plugin's config.

---

## General

**Q: How do I reload the config without restarting?**

Run `/oitcr reload`. This reloads `config.yml`, language files, and rewards. Note: arena data in `arenas.yml` and active games are not affected by reload.

**Q: Can I run this on Spigot, or does it require Paper?**

Both are supported. Paper is recommended for performance, but the plugin works on standard Spigot 1.21+.

**Q: Can multiple arenas run at the same time?**

Yes. Each arena is fully independent - multiple games can run simultaneously.