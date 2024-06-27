### Welcome to the ancSpawners wiki!


ancSpawners is a state-of-the-art and well-maintained Spawner plugin, adds new functionalities to the regular Minecraft spawners and makes them simply awesome.

You can learn how to setup the plugin correctly using the links below, if you want something else to be added to the wiki, please contact me through Discord.

***

Please click on which topic you wish to learn about.

> * [Installing the plugin.](#test.com)

> * [How to add new spawners?](test.com)
> * [How to add item spawners?](test.com)
> * [How to edit storage limits?](test.com)
> * [How to enable auto kill for everyone?](test.com)
> * [How to support vanilla spawners?](test.com)
> * [How to enable/disable silk touch for spawners?](test.com)
> * [How to increase max level of a spawner?](test.com)
> * [How to enable/disable holograms?](test.com)
> * [How to create custom loottables?](test.com)
> * [How to setup sell multipliers?](test.com)

> * [How to reset the plugin?](test.com)
> * [How to add a new language?](test.com)

> * [Supported plugin list.](test.com)
> * [Converting from a different plugin.](test.com)

<br/>
<br/>
<br/>

# Installing the Plugin
To install the ancSpawners plugin, first, download the latest version from BBB, SpigotMC or ancplugins.com. Place the downloaded .jar file into your server's plugins directory. Restart your Minecraft server to load the plugin. Once the server restarts, check the console for messages indicating that the plugin has loaded successfully. This confirms the installation is complete.

You must have these plugins for the plugin to work:
- Vault
- An economy plugin supported by Vault
- NBT-API
- (optional) DecentHolograms

<br/>
<br/>
<br/>

# How to Add New Spawners
To add new spawners, open the config.yml file located in the plugins/ancSpawners/ directory. Under the spawners: section, add a new entry for your spawner. For example:
```
spawners:
  example:
    name: "&9&lExample Spawner &8-- &7Spawner"
    lore:
      - ""
      - '&6www.example.com'
      - '&a Example Spawner.'
      - ""
    spawnerInfo:
      mode: ENTITY
      material: ZOMBIE
      range: 16
      delay: 8
```

Save the config.yml file and reload the plugin configuration using the command /ancspawners reload or restart the server. Your new spawner will now be available.

<br/>
<br/>
<br/>

# How to Add Item Spawners
To add item spawners, open the config.yml file located in the plugins/ancSpawners/ directory. Under the spawners: section, add a new entry for your item spawner. For example:

```
spawners:
  diamond:
    name: "&b&lDiamond &8-- &7Spawner"
    lore:
      - ""
      - "&7 Starts spawning diamonds "
      - "&7 when placed."
      - ""
    spawnerInfo:
      mode: ITEM
      material: DIAMOND
      range: 16
      delay: 8
      details:
        name: "&bA cool diamond!"
        lore:
          - ""
          - "&7This is a very cool diamond!"
          - ""
```

Save the config.yml file and reload the plugin configuration using the command /ancspawners reload or restart the server. Your new item spawner will now be available.

<br/>
<br/>
<br/>

# How to Edit Storage Limits
To edit storage limits, open the config.yml file located in the plugins/ancSpawners/ directory. Under the storage-limit: section, adjust the storage limits as needed:
```
storage-limit:
  enabled: true
  default: 2000
  xpLimit: 10000
  permissions:
    ancspawners-storage1: 5000
    ancspawners-storage2: 10000
    ancspawners-storage3: 20000
```

Save the config.yml file and reload the plugin configuration using the command /ancspawners reload or restart the server. Your new storage limits will now be in effect.

If a player has the permission "ancspawners-storage1", then they will have 5,000 storage, if they have the permission "ancspawners-storage2", they will have 10,000. You may add as many permissions as you want as long as they're in an ascending order.

<br/>
<br/>
<br/>

# How to Enable Auto Kill for Everyone
To enable auto kill for everyone, open the config.yml file located in the plugins/ancSpawners/ directory. Under the auto-kill: section, set force to true:

```
auto-kill:
  enabled: true
  force: true
  loottable-only-autokill: true
  permission: ancspawners.autokill
  ```

Save the config.yml file and reload the plugin configuration using the command /ancspawners reload or restart the server. Auto kill will now be enabled for everyone.

<br/>
<br/>
<br/>

# How to Support Vanilla Spawners
To support vanilla spawners, open the config.yml file located in the plugins/ancSpawners/ directory. Under the vanilla-spawner-support: section, set enabled to true:

```
vanilla-spawner-support:
  enabled: true
```

Save the config.yml file and reload the plugin configuration using the command /ancspawners reload or restart the server. Vanilla spawner support will now be enabled.