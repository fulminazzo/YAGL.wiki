In this page, you will find all the possible values for many fields described in the wiki.
They are divided in **general** and **platform-specific**.

## General

### Variables

These values belong to **YAGL** itself.
They are proprieties automatically distributed and available to both
[admins](GUI-For-Server-Admins#variables) and
[developers](GUI-For-Developers#variables).

The following is a table with all the available **variables** and their **context** of use.

| Variable                | Meaning                                                             | Context                                                                                                                                |
|-------------------------|---------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| `<player_name>`         | The name of the player currently viewing the GUI                    | [GUIs](GUI-For-Server-Admins) and [contents](GUI-Contents-For-Server-Admins)                                                           |
| `<player_display_name>` | The visual name of the player currently viewing the GUI             | [GUIs](GUI-For-Server-Admins) and [contents](GUI-Contents-For-Server-Admins)                                                           |
| `<player_uuid>`         | The UUID of the player currently viewing the GUI                    | [GUIs](GUI-For-Server-Admins) and [contents](GUI-Contents-For-Server-Admins)                                                           |
| `<players_count>`       | The number of players currently playing in the server of the viewer | [GUIs](GUI-For-Server-Admins) and [contents](GUI-Contents-For-Server-Admins)                                                           |
| `<page>`                | The number of the current page                                      | [Pageable](GUI-For-Server-Admins#pageable) and [Data](GUI-For-Server-Admins#data) GUIs  and [contents](GUI-Contents-For-Server-Admins) |
| `<pages>`               | The number of pages available                                       | [Pageable](GUI-For-Server-Admins#pageable) and [Data](GUI-For-Server-Admins#data) GUIs and [contents](GUI-Contents-For-Server-Admins)  |
| `<previous_page>`       | The number of the previous page                                     | [Pageable](GUI-For-Server-Admins#pageable) and [Data](GUI-For-Server-Admins#data) GUIs and [contents](GUI-Contents-For-Server-Admins)  |
| `<next_page>`           | The number of the next page                                         | [Pageable](GUI-For-Server-Admins#pageable) and [Data](GUI-For-Server-Admins#data) GUIs and [contents](GUI-Contents-For-Server-Admins)  |

### [Particles](../tree/main/wrappers/base/src/main/java/it/fulminazzo/yagl/particles/ParticleType.java)

### [Colors](../tree/main/wrappers/base/src/main/java/it/fulminazzo/yagl/Color.java)

### [Item fields](../tree/main/wrappers/base/src/main/java/it/fulminazzo/yagl/items/fields/ItemField.java)

### [Item flags](../tree/main/wrappers/base/src/main/java/it/fulminazzo/yagl/items/fields/ItemFlag.java)

### [Special GUI types](../tree/main/gui/base/src/main/java/it/fulminazzo/yagl/guis/GUIType.java)

Note that some of these will not available in all Minecraft versions.

## General Bukkit/Spigot

### [BlockFace](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/BlockFace.html)

## Bukkit/Spigot 1.13+

### [Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)

### [Enchantments](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html)

They can be specified by using the name found in this page, by their `key` or by their `name` (from **Minecraft**).

### [Potions](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html)

### [Potion items](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionType.html)

Currently only used by the [particle `POTION_BREAK`](Wrappers-For-Server-Admins#special-types-of-effects).

### [Sounds](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html)

### [Sound categories](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/SoundCategory.html)

## Bukkit/Spigot 1.12-

### [Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)

### [Enchantments](https://helpch.at/docs/1.12.2/org/bukkit/enchantments/Enchantment.html)

They can be specified by using the name found in this page or by their `name` (from **Minecraft**).

### [Potions](https://helpch.at/docs/1.12.2/org/bukkit/potion/PotionEffectType.html)

### [Potion items](https://helpch.at/docs/1.12.2/org/bukkit/potion/PotionType.html)

Currently only used by the [particle `POTION_BREAK`](Wrappers-For-Server-Admins#special-types-of-effects).

### [Sounds](https://helpch.at/docs/1.12.2/org/bukkit/Sound.html)

### [Sound categories](https://helpch.at/docs/1.12.2/org/bukkit/SoundCategory.html)

**WARNING**: these were **NOT** available in **Minecraft 1.8**.