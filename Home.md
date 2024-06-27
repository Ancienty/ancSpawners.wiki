
### Welcome to the ancSpawners wiki!

ancSpawners is a state-of-the-art and well-maintained Spawner plugin, adding new functionalities to the regular Minecraft spawners and making them simply awesome.

You can learn how to set up the plugin correctly using the links below. If you want something else to be added to the wiki, please contact me through Discord.

***

Please click on which topic you wish to learn about.

> * [Installing the plugin.](#installing-the-plugin)
<br/>

> * [How to add new spawners?](#how-to-add-new-spawners)
> * [How to add item spawners?](#how-to-add-item-spawners)
> * [How to edit storage limits?](#how-to-edit-storage-limits)
> * [How to enable auto kill for everyone?](#how-to-enable-auto-kill-for-everyone)
> * [How to support vanilla spawners?](#how-to-support-vanilla-spawners)
> * [How to enable/disable silk touch for spawners?](#how-to-enable-disable-silk-touch-for-spawners)
> * [How to increase max level of a spawner?](#how-to-increase-max-level-of-a-spawner)
> * [How to enable/disable holograms?](#how-to-enable-disable-holograms)
> * [How to create custom loottables?](#how-to-create-custom-loottables)
> * [How to set up sell multipliers?](#how-to-setup-sell-multipliers)
> * [How to enable/disable friends module?](#how-to-enable-disable-friends-module)
> * [How to configure spawner drop chances?](#how-to-configure-spawner-drop-chances)
> * [How to enable/disable permission-based XP?](#how-to-enable-disable-permission-based-xp)
> * [How to enable/disable auto pickup?](#how-to-enable-disable-auto-pickup)
> * [How to configure auto-kill?](#how-to-configure-auto-kill)
> * [How to configure spawner level limits?](#how-to-configure-spawner-level-limits)
> * [How to configure spawner range and delay?](#how-to-configure-spawner-range-and-delay)
> * [How to enable/disable break spawners permission?](#how-to-enable-disable-break-spawners-permission)
<br/>

> * [How to reset the plugin?](#how-to-reset-the-plugin)
> * [How to add a new language?](#how-to-add-a-new-language)
<br/>

> * [Supported plugin list.](#supported-plugin-list)
> * [Converting from a different plugin.](#converting-from-a-different-plugin)


<br/>
<br/>
<br/>

# Installing the Plugin
To install the ancSpawners plugin, first, download the latest version from BBB, SpigotMC, or ancplugins.com. Place the downloaded .jar file into your server's plugins directory. Restart your Minecraft server to load the plugin. Once the server restarts, check the console for messages indicating that the plugin has loaded successfully. This confirms the installation is complete.

You must have these plugins for the plugin to work:
- Vault
- An economy plugin supported by Vault
- NBT-API
- (optional) DecentHolograms

<br/>
<br/>
<br/>

# How to Add New Spawners
To add new spawners, open the `config.yml` file located in the `plugins/ancSpawners/` directory. Under the `spawners:` section, add a new entry for your spawner. For example:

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

### Explanation:
- **name:** The display name of the spawner.
- **lore:** The description or lore of the spawner, which appears in the item tooltip.
- **mode:** The type of spawner, which can be `ENTITY` for mob spawners or `ITEM` for item spawners.
- **material:** The type of entity or item that the spawner will generate.
- **range:** The range within which the spawner will activate and spawn entities or items.
- **delay:** The delay (in seconds) between spawns.

Save the `config.yml` file and reload the plugin configuration using the command `/ancspawners reload` or restart the server. Your new spawner will now be available.

<br/>
<br/>
<br/>

# How to Add Item Spawners
To add item spawners, open the `config.yml` file located in the `plugins/ancSpawners/` directory. Under the `spawners:` section, add a new entry for your item spawner. For example:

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

### Explanation:
- **name:** The display name of the item spawner.
- **lore:** The description or lore of the item spawner, which appears in the item tooltip.
- **mode:** Set to `ITEM` to indicate this is an item spawner.
- **material:** The type of item that the spawner will generate.
- **range:** The range within which the spawner will activate and spawn items.
- **delay:** The delay (in seconds) between spawns.
- **details:** Additional information about the item being spawned, including its name and lore.

Save the `config.yml` file and reload the plugin configuration using the command `/ancspawners reload` or restart the server. Your new item spawner will now be available.

<br/>
<br/>
<br/>


# How to Edit Storage Limits
To edit storage limits, open the `config.yml` file located in the `plugins/ancSpawners/` directory. Under the `storage-limit:` section, adjust the storage limits as needed:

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

### Explanation:
- **enabled:** Set to `true` to enable the storage limit feature.
- **default:** The default storage limit for players without specific permissions.
- **xpLimit:** The maximum amount of XP that can be stored.
- **permissions:** Define custom storage limits for players with specific permissions. For example, a player with the `ancspawners-storage1` permission can store up to 5000 items.

Save the `config.yml` file and reload the plugin configuration using the command `/ancspawners reload` or restart the server. Your new storage limits will now be in effect.

<br/>
<br/>
<br/>


# How to Enable Auto Kill for Everyone
To enable auto kill for everyone, open the `config.yml` file located in the `plugins/ancSpawners/` directory. Under the `auto-kill:` section, set `force` to `true`:

```
auto-kill:
  enabled: true
  force: true
  loottable-only-autokill: true
  permission: ancspawners.autokill
```

### Explanation:
- **enabled:** Set to `true` to enable the auto-kill feature.
- **force:** Set to `true` to force auto-kill for all spawners, making it mandatory and unchangeable by players.
- **loottable-only-autokill:** Set to `true` to apply custom loottables only to entities killed by the auto-kill feature.
- **permission:** The permission required to toggle the auto-kill feature if `force` is set to `false`.

Save the `config.yml` file and reload the plugin configuration using the command `/ancspawners reload` or restart the server. Auto kill will now be enabled for everyone.

<br/>
<br/>
<br/>


# How to Support Vanilla Spawners
To support vanilla spawners, open the `config.yml` file located in the `plugins/ancSpawners/` directory. Under the `vanilla-spawner-support:` section, set `enabled` to `true`:

```
vanilla-spawner-support:
  enabled: true
```

### Explanation:
- **enabled:** Set to `true` to enable support for vanilla spawners. This allows the plugin to integrate with standard Minecraft spawners.

Save the `config.yml` file and reload the plugin configuration using the command `/ancspawners reload` or restart the server. Vanilla spawner support will now be enabled.

<br/>
<br/>
<br/>


# How to Enable/Disable Silk Touch for Spawners
To enable or disable the requirement of Silk Touch for breaking spawners, open the `config.yml` file located in the `plugins/ancSpawners/` directory. Under the `silk-touch:` section, set `enabled` to `true` or `false`:

```
silk-touch:
  enabled: true
  exempt: ancspawners.nosilktouch
  block: true
```

### Explanation:
- **enabled:** Set to `true` to require Silk Touch for breaking spawners. Set to `false` to disable this requirement.
- **exempt:** Players with this permission can break spawners without Silk Touch.
- **block:** If `true`, spawners cannot be broken without Silk Touch. If `false`, spawners will be broken and lost (not dropped) if Silk Touch is not used.

Save the `config.yml` file and reload the plugin configuration using the command `/ancspawners reload` or restart the server. The Silk Touch requirement for breaking spawners will now be enabled or disabled based on your settings.

<br/>
<br/>
<br/>


# How to Increase Max Level of a Spawner
To increase the maximum level a spawner can be upgraded to, open the `config.yml` file located in the `plugins/ancSpawners/` directory. Under the `spawner-level-limit:` section, set `level-limit` to your desired value:

```
spawner-level-limit:
  level-limit: 60
```

### Explanation:
- **level-limit:** This setting determines the maximum level a spawner can be upgraded to. The default value is 60, but you can set it to any value you prefer.

Save the `config.yml` file and reload the plugin configuration using the command `/ancspawners reload` or restart the server. The new maximum spawner level will now be in effect.

<br/>
<br/>
<br/>


# How to Enable/Disable Holograms
To enable or disable holograms for spawners, open the `config.yml` file located in the `plugins/ancSpawners/` directory. Under the `hologram:` section, set `enabled` to `true` or `false`:

```
hologram:
  enabled: true
  hologram-height: 2.85
  positive-hologram-x: 0.5
  negative-hologram-x: -0.5
  positive-hologram-z: 0.5
  negative-hologram-z: -0.5
```

### Explanation:
- **enabled:** Set to `true` to enable holograms for spawners. Set to `false` to disable holograms.
- **hologram-height:** The height at which the hologram will be displayed above the spawner.
- **positive-hologram-x:** Adjusts the horizontal position of the hologram in the positive x-direction.
- **negative-hologram-x:** Adjusts the horizontal position of the hologram in the negative x-direction.
- **positive-hologram-z:** Adjusts the horizontal position of the hologram in the positive z-direction.
- **negative-hologram-z:** Adjusts the horizontal position of the hologram in the negative z-direction.

Save the `config.yml` file and reload the plugin configuration using the command `/ancspawners reload` or restart the server. The hologram settings will now be in effect.

<br/>
<br/>
<br/>


# How to Create Custom Loottables
To create custom loottables for spawners, you will need to create a loottable file in the `plugins/ancSpawners/loottables/` directory. Here is an example of how to create a custom loottable:

1. Navigate to the `plugins/ancSpawners/loottables/` directory.
2. Create a new file with a `.yml` extension, for example, `zombie_loot.yml`.
3. Define the loottable in the new file. For example:

```
zombie:
  items:
    - type: ROTTEN_FLESH
      amount: 1-3
      chance: 100
    - type: IRON_INGOT
      amount: 1
      chance: 5
  xp: 5-10
```

### Explanation:
- **type:** The type of item that will be dropped.
- **amount:** The amount range of the item that will be dropped.
- **chance:** The percentage chance of the item being dropped.
- **xp:** The range of XP that will be dropped.

Save the loottable file and restart the server. Your custom loottable will now be used for the specified spawner.

<br/>
<br/>
<br/>


# How to Setup Sell Multipliers
To set up sell multipliers, open the `config.yml` file located in the `plugins/ancSpawners/` directory. Under the `multipliers:` section, configure the permissions and their corresponding multipliers:

```
multipliers:
  enabled: true
  permissions:
    ancspawners-1-25x: 1.25
    ancspawners-1-50x: 1.50
```

### Explanation:
- **enabled:** Set to `true` to enable sell multipliers.
- **permissions:** Define custom permissions and their corresponding multipliers. For example, a player with the `ancspawners-1-25x` permission will receive a 1.25x multiplier when selling items from spawner storage.

Save the `config.yml` file and reload the plugin configuration using the command `/ancspawners reload` or restart the server. The new sell multipliers will now be in effect.

<br/>
<br/>
<br/>


# How to Reset the Plugin
To reset the ancSpawners plugin, you need to delete the plugin's data files and then restart your server. Follow these steps:

1. Stop your Minecraft server.
2. Navigate to the `plugins/ancSpawners/` directory on your server.
3. Delete the `config.yml`, `lang_en.yml`, and any other configuration or data files related to ancSpawners.
4. Start your Minecraft server again.

The plugin will recreate the default configuration files upon startup. You can then reconfigure the plugin as needed.

Note: This will reset all plugin settings and data, so make sure to back up any important configurations or data before proceeding.

<br/>
<br/>
<br/>


# How to Add a New Language
To add a new language to the ancSpawners plugin, follow these steps:

1. Navigate to the `plugins/ancSpawners/` directory on your server.
2. Locate the `lang` folder. Inside, you will find the existing language files such as `lang_en.yml`.
3. Create a new language file by copying an existing one, for example, `lang_en.yml`. Rename the copied file to the language code you want to add, for example, `lang_es.yml` for Spanish.
4. Open the new language file with a text editor and translate all the messages to the desired language.
5. Save the new language file.

Next, open the `config.yml` file located in the `plugins/ancSpawners/` directory. Under the `config:` section, set the `lang` parameter to the new language code:

```
config:
  lang: es
```

### Explanation:
- **lang:** This setting specifies the language file to be used. Set it to the language code of the new language file you created.

Save the `config.yml` file and reload the plugin configuration using the command `/ancspawners reload` or restart the server. The plugin will now use the new language.

<br/>
<br/>
<br/>


# Supported Plugin List
The ancSpawners plugin works best when used with certain other plugins. Here is a list of supported and recommended plugins:

### Required Plugins:
1. **Vault:** Provides a bridge for different economy plugins.
2. **NBT-API:** Allows the use of NBT data in Minecraft plugins.

### Optional Plugins:
1. **DecentHolograms:** Used for displaying holograms above spawners. Required if you want to enable the hologram feature.

Make sure these plugins are installed and configured properly for ancSpawners to function correctly. You can download these plugins from their respective sources and place the .jar files in your server's plugins directory. Restart your server after adding these plugins to ensure they are loaded correctly.

<br/>
<br/>
<br/>


# Converting from a Different Plugin
If you are using a different spawner plugin and want to switch to ancSpawners, follow these steps to make the transition smooth:

### Step 1: Backup Your Data
Before making any changes, make sure to backup your server data and configuration files. This ensures that you can revert to the previous setup if anything goes wrong.

### Step 2: Remove the Old Plugin
Stop your Minecraft server and remove the old spawner plugin's .jar file from the plugins directory. Delete any associated configuration files if necessary.

### Step 3: Install ancSpawners
Download the latest version of ancSpawners from the official source. Place the downloaded .jar file into your server's plugins directory. Restart your Minecraft server to load the plugin.

### Step 4: Configure ancSpawners
Open the `config.yml` file located in the `plugins/ancSpawners/` directory. Configure the plugin settings according to your preferences. Make sure to add any custom spawners or settings that were previously used in the old plugin.

### Step 5: Transfer Data (If Applicable)
If your old plugin supported exporting spawner data, you can use that data to populate the ancSpawners configuration. This may require manual editing of the configuration files or using a conversion tool if available.

### Step 6: Test the New Setup
Start your server and test the new ancSpawners setup to ensure everything is working as expected. Check the console for any error messages and verify that all spawners are functioning correctly.

By following these steps, you can smoothly transition from a different spawner plugin to ancSpawners.

<br/>
<br/>
<br/>


# How to Edit Storage Limits
To edit storage limits for spawners, open the `config.yml` file located in the `plugins/ancSpawners/` directory. Under the `storage-limit:` section, adjust the storage limits as needed:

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

### Explanation:
- **enabled:** Set to `true` to enable storage limits for spawners.
- **default:** The default storage limit for players without any special permissions.
- **xpLimit:** The maximum amount of XP that can be stored in a spawner.
- **permissions:** Define custom permissions and their corresponding storage limits. For example, a player with the `ancspawners-storage1` permission will have a storage limit of 5000 items.

Save the `config.yml` file and reload the plugin configuration using the command `/ancspawners reload` or restart the server. The new storage limits will now be in effect.

<br/>
<br/>
<br/>

# How to Support Vanilla Spawners
To support vanilla spawners, open the `config.yml` file located in the `plugins/ancSpawners/` directory. Under the `vanilla-spawner-support:` section, set `enabled` to `true`:

```
vanilla-spawner-support:
  enabled: true
```

### Explanation:
- **enabled:** Set to `true` to enable support for vanilla spawners. When enabled, breaking a vanilla spawner will convert it to an ancSpawners spawner if a match is found.

Save the `config.yml` file and reload the plugin configuration using the command `/ancspawners reload` or restart the server. Vanilla spawner support will now be enabled.

<br/>
<br/>
<br/>

# How to Enable/Disable Title Messages
To enable or disable title messages for spawners, open the `config.yml` file located in the `plugins/ancSpawners/` directory. Under the `title-messages:` section, set `money-title` and `xp-title` to `true` or `false`:

```
title-messages:
  money-title: true
  xp-title: true
```

### Explanation:
- **money-title:** Set to `true` to enable title messages when players sell items from spawner storage. Set to `false` to disable these messages.
- **xp-title:** Set to `true` to enable title messages when players take XP from spawners. Set to `false` to disable these messages.

Save the `config.yml` file and reload the plugin configuration using the command `/ancspawners reload` or restart the server. The title message settings will now be in effect.

<br/>
<br/>
<br/>

# How to Enable/Disable Friends Module
To enable or disable the friends module for spawners, open the `config.yml` file located in the `plugins/ancSpawners/` directory. Under the `friends:` section, set `enabled` to `true` or `false`:

```
friends:
  enabled: true
  permission: ancspawners.friends
```

### Explanation:
- **enabled:** Set to `true` to enable the friends module. Set to `false` to disable it.
- **permission:** The permission required for players to add friends to their spawners.

Save the `config.yml` file and reload the plugin configuration using the command `/ancspawners reload` or restart the server. The friends module settings will now be in effect.

<br/>
<br/>
<br/>

# How to Configure Spawner Drop Chances
To configure the drop chances for spawners, open the `config.yml` file located in the `plugins/ancSpawners/` directory. Under the `spawner-drop-chance:` section, you can set the default drop chance and define custom permissions for different drop chances:

```
spawner-drop-chance:
  default: 100
  permissions:
    ancspawners-drop1: 50
    ancspawners-drop2: 75
```

### Explanation:
- **default:** The default drop chance (in percentage) for players without any special permissions. For example, if set to 100, players have a 100% chance of getting the spawner when breaking it.
- **permissions:** Define custom permissions and their corresponding drop chances. For example, a player with the `ancspawners-drop1` permission will have a 50% chance of getting the spawner when breaking it.

Save the `config.yml` file and reload the plugin configuration using the command `/ancspawners reload` or restart the server. The new spawner drop chances will now be in effect.

<br/>
<br/>
<br/>

# How to Enable/Disable Permission-Based XP
To enable or disable permission-based XP for spawners, open the `config.yml` file located in the `plugins/ancSpawners/` directory. Under the `permission-based-xp:` section, set `enabled` to `true` or `false`:

```
permission-based-xp:
  enabled: false
  permission: ancspawners.getxp
```

### Explanation:
- **enabled:** Set to `true` to enable permission-based XP. Set to `false` to disable it.
- **permission:** The permission required for players to store XP in spawners. When enabled, players without this permission will have their XP deleted instead of stored.

Save the `config.yml` file and reload the plugin configuration using the command `/ancspawners reload` or restart the server. The permission-based XP settings will now be in effect.

<br/>
<br/>
<br/>

# How to Enable/Disable Auto Pickup
To enable or disable auto pickup for spawners, open the `config.yml` file located in the `plugins/ancSpawners/` directory. Under the `auto-pickup:` section, set `enabled` to `true` or `false`:

```
auto-pickup:
  enabled: false
  permission: ancspawners.autopickup
```

### Explanation:
- **enabled:** Set to `true` to enable auto pickup for spawners. Set to `false` to disable it.
- **permission:** The permission required for players to automatically pick up spawners when they drop. Players without this permission will not have spawners automatically added to their inventory.

Save the `config.yml` file and reload the plugin configuration using the command `/ancspawners reload` or restart the server. The auto pickup settings will now be in effect.

<br/>
<br/>
<br/>

# How to Configure Auto-Kill
To configure the auto-kill feature for spawners, open the `config.yml` file located in the `plugins/ancSpawners/` directory. Under the `auto-kill:` section, you can enable or disable auto-kill and set related options:

```
auto-kill:
  enabled: true
  force: true
  loottable-only-autokill: true
  permission: ancspawners.autokill
```

### Explanation:
- **enabled:** Set to `true` to enable the auto-kill feature. Set to `false` to disable it.
- **force:** Set to `true` to force auto-kill on all spawners. Players will not be able to turn off auto-kill.
- **loottable-only-autokill:** When set to `true`, only the custom loottables will be used for entities killed by auto-kill. Entities killed by players will not drop items from the custom loottables.
- **permission:** The permission required for players to toggle the auto-kill feature on their spawners.

Save the `config.yml` file and reload the plugin configuration using the command `/ancspawners reload` or restart the server. The auto-kill settings will now be in effect.

<br/>
<br/>
<br/>

# How to Configure Spawner Level Limits
To configure the maximum level for spawners, open the `config.yml` file located in the `plugins/ancSpawners/` directory. Under the `spawner-level-limit:` section, set `level-limit` to your desired value:

```
spawner-level-limit:
  level-limit: 60
```

### Explanation:
- **level-limit:** This setting determines the maximum level a spawner can be upgraded to. The default value is 60, but you can set it to any value you prefer.

Save the `config.yml` file and reload the plugin configuration using the command `/ancspawners reload` or restart the server. The new maximum spawner level will now be in effect.

<br/>
<br/>
<br/>

# How to Enable/Disable Break Spawners Permission
To enable or disable the permission for breaking spawners, open the `config.yml` file located in the `plugins/ancSpawners/` directory. Under the `break-spawners:` section, set the `permission` to your desired value:

```
break-spawners:
  permission: ancspawners.breakallspawners
```

### Explanation:
- **permission:** This setting specifies the permission required for players to break spawners that they did not place. Players with this permission can break any spawner.

Save the `config.yml` file and reload the plugin configuration using the command `/ancspawners reload` or restart the server. The new break spawners permission setting will now be in effect.
