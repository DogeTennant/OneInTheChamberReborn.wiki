# Installation

## Requirements

- Paper, Purpur or Spigot **1.17** or newer
- Java **17** or newer (You will need 17 specifically for versions like 1.17.1)
- [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) *(optional)*
- MySQL server *(optional — see [MySQL Setup](MySQL-Setup))*

---

## Steps

**1. Download the plugin**

Download the latest `OneInTheChamberReborn.jar` from the resource page.

**2. Drop it in your plugins folder**

Place the jar in your server's `/plugins` directory.

**3. Start your server**

The plugin will generate its default configuration files on first start:

```
plugins/
└── OneInTheChamberReborn/
    ├── config.yml
    ├── arenas.yml
    ├── rewards.yml
    ├── translations/
    │   ├── en_us.yml
    │   └── cs_cz.yml
    └── stats.yml        ← only if MySQL is disabled
```

**4. Configure**

Edit `config.yml` to adjust global game settings. See the [Configuration Reference](Configuration-Reference) for a full breakdown.

**5. Create your first arena**

See the [Creating Your First Arena](Creating-Your-First-Arena) guide.

---

## PlaceholderAPI

If you want to use placeholders on scoreboards, holograms, or other plugins, install PlaceholderAPI before starting your server. The plugin will detect it automatically and register its expansion. No additional setup is required.

---

## Updating

To update to a newer version, replace the jar in your `/plugins` folder and restart your server. Configuration files are never overwritten on update — new keys are added with defaults automatically.

> ⚠️ Always check the changelog before updating in case manual migration steps are noted.