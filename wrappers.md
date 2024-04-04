**This section is dedicated to server admins. If you are looking for the developers page, [click here](wrappers-dev.md)**

The [wrappers module](../tree/main/wrappers) is a general subproject for holding multiple **Minecraft objects**.
Its main focus is to provide an **easy solution** for both **server admins** and **developers** to **store** and **load** Minecraft specific **data from any platform**.

On this page we go over all the available wrappers and their usages.

| **Table of contents**   |
|-------------------------|
| [Enchants](#enchants)   |
| [Potions](#potions)     |
| [Sounds](#sounds)       |
| [Particles](#particles) |

### Enchants
**Enchantments** can be specified by following the format `<enchantment>:<level>` where the level is optional.

Examples:
```yaml
enchant: "unbreaking" # The default value is 1
levelled-enchant: "sharpness:3" 
```

### Potions
There are many ways to specify **Potions**, but the main idea is that each value is separated by `:`.
Here are all the accepted values:
- the **name** of the potion (**mandatory**);
- its **duration** (**optional**, by default `1 second`);
- its **level** (**optional**, by default `1`);
- **display particles** (**optional**, by default `true`);
- **display icon** (**optional**, by default `true`).

Examples:
```yaml
simple-potion: "strength"
normal-potion: "strength:10.0:3"
extended-potion: "strength:10.0:3:false:true"
```

### Sounds
Similarly to [potions](#potions), also Sounds allow for multiple values to be specified.
Here are all the accepted ones:
- the **name** of the sound (**mandatory**);
- its **volume** (**optional**, by default `1.0`). 
  The volume on vanilla Minecraft is limited between `0.0` (the **quietest**) and `1.0` (the **loudest**).
  Inputting higher values will make farther players hear the sound as if they were near its source;
- its **pitch** (**optional**, by default `1.0`).
  The pitch on vanilla Minecraft is limited between `0.0` (the **slowest**) and `2.0` (the **fastest**).
  It defines the speed at which the sound will be played;
- its **category** (**optional**).
  Specifying the category will allow the sound to be played for the said category.
  For example, if the category is `hostiles` and the player muted it, they will not hear the sound.

Examples:
```yaml
simple-sound: "villager_happy"
high-sound: "villager_happy:10.0"
categorized-sound: "villager_happy:1.0:2.0:hostiles"
```

### Particles
**Particles** can be specified simply by their **name**.

You can find a **full list** [here](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/particles/ParticleType.java).

```yaml
simple-particle: 
  type: FLAME
simple-optionable-particle: 
  type: REDSTONE # Even though REDSTONE accepts an option, it is NOT required. 
```

**WARNING**: for **older versions** of Minecraft, check out the [effects section](#effects).

#### Special types of particles
As anticipated, some particles can have **specific options** that will change their **behaviour**.
These are particle specific, and **should not be mixed** with others, as they can be either **ignored** or cause **errors**.

Here are a full list with examples:
- `REDSTONE`, two options can be specified:
  - the color of the particle, either in [HEX format](https://g.co/kgs/vaHQ1re) or by one of the default values:
    _WHITE_, _SILVER_, _GRAY_, _BLACK_, _RED_, _MAROON_, _YELLOW_, _OLIVE_, _GREEN_, _AQUA_, _TEAL_, _BLUE_, _NAVY_, _FUCHSIA_, _PURPLE_, _ORANGE_;
  - the size of the particle (appending an _f_ to a decimal number).
```yaml
particle:
  type: REDSTONE
  option:
    color: RED
    size: 4.0f 
```
- `ITEM_CRACK`, it allows an **item** to be specified. It requires an **Item** from the [item](/item) module to be passed.
For more specific documentation, check [the official documentation](/item).
```yaml
particle:
  type: ITEM_CRACK
  option:
    material: DIAMOND_SWORD
```
- `BLOCK_CRACK`, it allows a **block** to be specified and, optionally, its **nbt tags** in square brackets.
```yaml
particle:
  type: BLOCK_CRACK
  option: oak_log[axis=y]  
```
- `BLOCK_DUST`, it allows a **block** to be specified and, optionally, its **nbt tags** in square brackets.
```yaml
particle:
  type: BLOCK_DUST
  option: oak_log[axis=y]  
```
- `FALLING_DUST`, it allows a **block** to be specified and, optionally, its **nbt tags** in square brackets.
```yaml
particle:
  type: FALLING_DUST
  option: oak_log[axis=y]  
```
- `DUST_COLOR_TRANSITION`, three options can be specified:
    - the color to start from, either in [HEX format](https://g.co/kgs/vaHQ1re) or by one of the default values:
      _WHITE_, _SILVER_, _GRAY_, _BLACK_, _RED_, _MAROON_, _YELLOW_, _OLIVE_, _GREEN_, _AQUA_, _TEAL_, _BLUE_, _NAVY_, _FUCHSIA_, _PURPLE_, _ORANGE_;
    - the color to end with;
    - the size of the particle (appending an _f_ to a decimal number).
```yaml
particle:
  type: DUST_COLOR_TRANSITION
  option:
    from: WHITE
    to: BLACK
    size: 5.0f
```
- `SCULK_CHARGE`, it accepts a decimal number with an _f_ at the end that represents the rotation of the particle (uses radians):
```yaml
particle:
  type: SCULK_CHARGE
  option: 2.0f
```
- `SHRIEK`, after how much time in ticks (1 second = 20 ticks) the particle should be displayed:
```yaml
particle:
  type: SHRIEK
  option: 3
```
- `VIBRATION`, there is no official way of modifying values for this type, therefore its interchangeability will depend on the developer.

#### Effects
**WARNING**: the following section contains some deprecated features for Minecraft versions prior to _1.13_.

In older versions of Minecraft, **particles** were handled differently, and they were named **effects**.
Although some **effects** remained during the course of the years, many were dropped in favor of **particles**.
Luckily, their configuration methods are unchanged: both `type` and `option` are still valid (and required) fields.

[Here](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/particles/LegacyParticleType.java)
you will find a **full list** of supported effects, with a clear separation between _1.13-_ and _1.20+_ specific effects.

```yaml
simple-effect: ENDER_SIGNAL
```

#### Special types of effects
As for the **particles** case, also **effects** support specific options based on the effect.

Here a full list with examples:
- `SMOKE`, allows to specify the direction of the smoke. 
  Any value is accepted, but, based on the platform in use, these can be wrong.
  For **Bukkit**, [these are the valid values](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/BlockFace.html);
```yaml
effect:
  type: SMOKE
  option: NORTH
```
- `POTION_BREAK`, allows to specify a potion in a format similar to [Potions](#potions).
  The allowed values are:
  - `type`: the type of the potion (name);
  - `level`: the level of the potion (can be either `1` or `2`, by default `1`);
  - `splash`: true if it is a splash potion (by default `false`);
  - `extended`: true if it is extended (by default `false`);
```yaml
effect:
  type: POTION_BREAK
  option: "strength:2:false:true"
```
- `VILLAGER_PLANT_GROW`, allows to specify the number of particles.
```yaml
effect:
  type: VILLAGER_PLANT_GROW
  option: 15
```
- `ITEM_BREAK`, allows to specify the material (id) of the item.
  For **Bukkit**, [these are the valid values](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).
```yaml
effect:
  type: ITEM_BREAK
  option: DIAMOND_SWORD
```
- `TILE_BREAK`, allows to specify the material (id) of the item and its data as numbers.
  For **Bukkit**, [these are the valid values](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).
  **WARNING**: this option is deprecated for Minecraft _1.13+_.
```yaml
effect:
  type: TILE_BREAK
  option: oak_log[1]
```
- `TILE_DUST`, allows to specify the material (id) of the item and its data as numbers.
  For **Bukkit**, [these are the valid values](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).
  **WARNING**: this option is deprecated for Minecraft _1.13+_.
```yaml
effect:
  type: TILE_DUST
  option: oak_log[1]
```
- `COMPOSTER_FILL_ATTEMPT`, allows to specify if the attempt was successful or not.
```yaml
effect:
  type: COMPOSTER_FILL_ATTEMPT
  option: true
```
- `BONE_MEAL_USE`, allows to specify the number of particles.
```yaml
effect:
  type: BONE_MEAL_USE
  option: 7
```
- `ELECTRIC_SPARK`, allows to specify the axis of the particle. This can either be `X`, `Y` or `Z`.
```yaml
effect:
  type: ELECTRIC_SPARK
  option: Z
```
- `INSTANT_POTION_BREAK`, allows to specify the color of the broken potion, either in [HEX format](https://g.co/kgs/vaHQ1re) or by one of the default values:
  _WHITE_, _SILVER_, _GRAY_, _BLACK_, _RED_, _MAROON_, _YELLOW_, _OLIVE_, _GREEN_, _AQUA_, _TEAL_, _BLUE_, _NAVY_, _FUCHSIA_, _PURPLE_, _ORANGE_.
```yaml
effect:
  type: INSTANT_POTION_BREAK
  option: PURPLE
```
