# MySQL Setup

By default, the plugin stores player stats in a flat file (`stats.yml`). MySQL is optional but recommended for larger servers, as it provides better performance and enables leaderboard queries across all players - not just those who have joined since the last server start.

---

## Requirements

- A running MySQL server (version 5.7+ or MariaDB 10.3+)
- A database created for the plugin

---

## Step 1 - Create the database

Using HeidiSQL, phpMyAdmin, or any MySQL client:

1. Connect to your MySQL server
2. Create a new database named `oitcr` (or whatever name you prefer)
3. Set the collation to `utf8mb4_general_ci`

You do **not** need to create any tables - the plugin creates the `oitcr_stats` table automatically on first connection.

If you already have a running database, simply connect the plugin to the database, and the table will be created.

---

## Step 2 - Configure the plugin

Edit `plugins/OneInTheChamberReborn/config.yml`:

```yaml
mysql:
  enabled: true
  host: localhost       # Your MySQL server IP or hostname
  port: 3306            # Default MySQL port
  database: oitcr       # The database name you created
  username: root        # Your MySQL username
  password: 'yourpass'  # Your MySQL password
```

---

## Step 3 - Restart your server

On startup, the plugin will:

1. Connect to MySQL
2. Create the `oitcr_stats` table if it doesn't exist
3. Check for an existing `stats.yml` file
4. If found, automatically **migrate all existing stats** into MySQL
5. Rename `stats.yml` to `stats.yml.migrated` so the migration never runs again

You will see the following in your console on success:

```
[OITCR] MySQL connection established.
[OITCR] Migrated X player(s) from stats.yml to MySQL.
[OITCR] Migration complete. stats.yml renamed to stats.yml.migrated
[OITCR] StatsManager running in MySQL mode.
```

You can safely delete `stats.yml.migrated` at any time after confirming your data is intact.

---

## Fallback Behaviour

If MySQL is enabled but the connection fails at startup (wrong credentials, server not running, etc.), the plugin will log a warning and automatically fall back to YAML mode:

```
[OITCR] MySQL connection failed - stats will fall back to YAML.
```

Stats will continue to work normally using `stats.yml`. No data is lost.

---

## Reverting to YAML

If you want to go back to YAML mode, set `mysql.enabled: false` in `config.yml` and restart. Note that stats recorded in MySQL while the plugin was in MySQL mode will not be in `stats.yml` - you would need to manually export them if you want to preserve them.
