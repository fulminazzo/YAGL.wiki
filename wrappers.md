The [wrappers module](../tree/main/wrappers) is a general subproject for holding multiple **Minecraft objects**.
Its main focus is to provide an **easy solution** for both **server admins** and **developers** to **store** and **load** Minecraft specific **data from any platform**.

On this page we go over all the available wrappers and their usages.

## For server admins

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

# For developers
All the objects described in this section are part of the [base module](../tree/main/wrappers/base),
which is totally independent of any platform.
If you want to store or load data on files, you will need to import the [serializer module](../tree/main/wrappers/serializer)
and use `WrappersYAGLParser#addAllParsers()` **JUST ONCE** before starting any IO operation.
Any reference to **bukkit** requires the [bukkit module](../tree/main/wrappers/bukkit) imported.

| **Table of contents**         |
|-------------------------------|
| [Enchantment](#enchantment)   |
| [PotionEffect](#potioneffect) |
| [Sound](#sound)               |
| [Particle](#particle)         |

### Enchantment
The [Enchantment](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/wrappers/Enchantment.java) 
class allows to create a wrapper for an enchantment.
These will **NOT** be checked, so any invalid name can be specified (and should be treated with caution).
Check the [relative server admins section](#enchants) to understand the default values of the constructors.

Example:
```java
Enchantment enchantment = new Enchantment("sharpness", 3);  
```

To convert from and to Bukkit, you can use functions from 
[WrappersAdapter](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/WrappersAdapter.java):
- `enchantToWEnchant(Enchantment, int)`: allows to convert a **Bukkit** enchantment and a level to a **YAGL** Enchantment;
- `wEnchantToEnchant(Enchantment)`: allows to convert a **YAGL** enchantment by returning a tuple with the corresponding **Bukkit** enchantment and the level.

### PotionEffect
The [PotionEffect](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/wrappers/PotionEffect.java)
class allows to create a wrapper for a potion effect.
These will **NOT** be checked, so any invalid name can be specified (and should be treated with caution).
Check the [relative server admins section](#potions) to understand the default values of the constructors.

Example:
```java
PotionEffect potionEffect = new PotionEffect("strength", 2, 2, false, true);
```

To convert from and to Bukkit, you can use functions from
[WrappersAdapter](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/WrappersAdapter.java):
- `potionEffectToWPotionEffect(PotionEffect)`: allows to convert a **Bukkit** PotionEffect to a **YAGL** PotionEffect;
- `wPotionEffectToPotionEffect(PotionEffect)`: allows to convert a **YAGL** PotionEffect to a **Bukkit** PotionEffect;

### Sound
The [Sound](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/wrappers/Sound.java)
class allows to create a wrapper for a sound.
These will **NOT** be checked, so any invalid name can be specified (and should be treated with caution).
Check the [relative server admins section](#sounds) to understand the default values of the constructors.

Example:
```java
Sound sound = new Sound("entity_cat_ambient", 1.0f, 2.0f, "ambient");
```

You cannot directly convert a **YAGL** Sound to Bukkit, but you can play it for players.
To do so, you can use functions from
[WrappersAdapter](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/WrappersAdapter.java):
- `playSound(Player, Location, Sound)`: plays the specified sound for the player at the given location;
- `playCustomSound(Player, Location, Sound)`: contrary to its normal variant, this function allows to play a sounds for the player **WITHOUT** checking it first.
  This means that, if the sound is invalid, no exception will be thrown.

### Particle
[Particles](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/particles/Particle.java)
cannot be directly created, but instead they can be chosen from
[ParticleType](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/particles/ParticleType.java)
(**Minecraft 1.13+**).
To create one, a `ParticleType#createParticle()` method is provided.

**WARNING**: for **older versions** of Minecraft, check out the [effects section](#effect).

There are many functions to convert **YAGL** Particle to **Bukkit** in
[WrappersAdapter](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/WrappersAdapter.java):
- `wParticleToParticle(Particle)`: converts the given **YAGL** particle to a tuple containing the corresponding **Bukkit** particle and its particle option (if specified, see below for more);
- `spawnParticle(Player, Particle, Location, int, double, double, double)`: spawns the given **YAGL** particle for the specified player at the given location with the given parameters (count and offset).
  There is also a counterpart with no offsets required;
- `spawnParticle(Player, Particle, double, double, double, int, double, double, double)`: constructs a new _Location_ from the player current world and the given _x_, _y_, _z_ values.
  Then, invokes the previous function;
- `spawnParticle(Player, World, Location, int, double, double, double)`: like its _Player_ counterpart, but for the whole world;
- `spawnParticle(Player, World, double, double, double, int, double, double, double)`: like its _Player_ counterpart, but for the whole world.

#### Special types of particles
The majority of the types will not allow an option to be passed to the `ParticleType#createParticle(ParticleOption)` method.
However, some can have optional parameters passed that will change their default behaviour.
To do so, a [ParticleOption](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/particles/ParticleOption.java)
class is provided with many implementations.

Here are a full list of particles allowing options with examples:
- `REDSTONE`, requires a [DustParticleOption](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/particles/DustParticleOption.java) with two parameters:
  - the [Color](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/Color.java) of the particle, either with `Color#fromARGB(String)` or by one of the default values:
    _WHITE_, _SILVER_, _GRAY_, _BLACK_, _RED_, _MAROON_, _YELLOW_, _OLIVE_, _GREEN_, _AQUA_, _TEAL_, _BLUE_, _NAVY_, _FUCHSIA_, _PURPLE_, _ORANGE_;
  - the size of the particle as a float.
```java
Particle particle = ParticleType.REDSTONE.createParticle(new DustParticleOption(Color.fromARGB("#FFFF00AA"), 2.0f));
```
- `ITEM_CRACK`, requires a [ItemParticleOption](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/particles/ItemParticleOptiom.java)
  with an **Item** from the [item](/item) module to be passed.
  For more specific documentation, check [the official documentation](/item).
```java
Particle particle = ParticleType.ITEM_CRACK.create(new ItemParticleOption(item));
```
- `BLOCK_CRACK`, requires a [BlockDataOption](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/particles/BlockDataOption.java),
  specifying either the material and the nbt, or both in the format `<material>[<nbt>]`:
```java
Particle particle = ParticleType.BLOCK_CRACK.createParticle(new BlockDataOption("oak_log[axis=y]"));
```
- `BLOCK_DUST`, requires a [BlockDataOption](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/particles/BlockDataOption.java),
  specifying either the material and the nbt, or both in the format `<material>[<nbt>]`:
```java
Particle particle = ParticleType.BLOCK_DUST.createParticle(new BlockDataOption("oak_log[axis=y]"));
```
- `FALLING_DUST`, requires a [BlockDataOption](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/particles/BlockDataOption.java),
  specifying either the material and the nbt, or both in the format `<material>[<nbt>]`:
```java
Particle particle = ParticleType.FALLING_DUST.createParticle(new BlockDataOption("oak_log[axis=y]"));
```
- `DUST_COLOR_TRANSITION`, requires a [DustTransitionParticleOption](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/particles/DustTransitionParticleOption.java) with two parameters:
  - the starting [Color](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/Color.java) of the particle, either with `Color#fromARGB(String)` or by one of the default values:
    _WHITE_, _SILVER_, _GRAY_, _BLACK_, _RED_, _MAROON_, _YELLOW_, _OLIVE_, _GREEN_, _AQUA_, _TEAL_, _BLUE_, _NAVY_, _FUCHSIA_, _PURPLE_, _ORANGE_;
  - the ending [Color](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/Color.java);
  - the size of the particle as a float.
```java
Particle particle = ParticleType.DUST_COLOR_TRANSITION.createParticle(new DustTransitionParticleOption(Color.RED, Color.BLUE, 12f));
```
- `SCULK_CHARGE`, requires a [PrimitiveParticleOption](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/particles/PrimitiveParticleOption.java)
  with a float as argument:
```java
Particle particle = ParticleType.SCULK_CHARGE.createParticle(new PrimitiveParticleOption<>(3.0f));
```
- `SHRIEK`, requires a [PrimitiveParticleOption](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/particles/PrimitiveParticleOption.java)
  with an integer as argument:
```java
Particle particle = ParticleType.SHRIEK.createParticle(new PrimitiveParticleOption<>(3));
```
- `VIBRATION`, requires a [Vibration](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Vibration.html) object.
  There is no official [ParticleOption](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/particles/ParticleOption.java)
  nor parser for this particle. 
  This decision was taken because of the little use case that this particle has, but in the future this might change.
```java
Particle particle = ParticleType.VIBRATION.createParticle(new PrimitiveParticleOption<>(vibration));
```

#### Effect
**WARNING**: the following section contains some deprecated features for Minecraft versions prior to _1.13_.

In older versions of Minecraft, **particles** were handled differently, and they were named **effects**.
Although some **effects** remained during the course of the years, many were dropped in favor of **particles**.

The class from which they can be created is [LegacyParticleType](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/particles/LegacyParticleType.java)
which, despite its name, it contains effects present in both Minecraft _1.8_ and _1.20+_.

Similarly to its [Particle](#particle) counterpart, to create one, a `LegacyParticleType#createParticle()` method is provided.

The functions to spawn such effects are similar to the ones previously seen in [Particle](#particle),
but they are named with _Effect_ instead of _Particle_.
For example: `spawnParticle(Player, Particle, Location, int, double, double, double)` becomes `spawnEffect(Player, Particle, Location)`.

#### Special types of effects
As seen for **particles**, also **effects** can have specific options.

Here are a full list of effects allowing options with examples:
- `SMOKE`, allows to specify the direction of the smoke.
  Any value is accepted, but, based on the platform in use, these can be wrong.
  For **Bukkit**, [these are the valid values](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/BlockFace.html);
```java
Particle particle = ParticleType.SMOKE.createParticle(new PrimitiveParticleOption<>("NORTH"));
```
- `POTION_BREAK`, requires a [PotionParticleOption](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/particles/PotionParticleOption.java)
  with a [Potion](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/wrappers/Potion.java) passed.
  These will **NOT** be checked, so any invalid name can be specified (and should be treated with caution).
```java
Particle particle = ParticleType.POTION_BREAK.createParticle(new PotionParticleOption(new Potion("strength", 2, true, false)));
```
- `VILLAGER_PLANT_GROW`, allows to specify the number of particles.
```java
Particle particle = ParticleType.VILLAGER_PLANT_GROW.createParticle(new PrimitiveParticleOption<>(15));
```
- `ITEM_BREAK`, allows to specify the material (id) of the item.
  For **Bukkit**, [these are the valid values](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).
```java
Particle particle = ParticleType.ITEM_BREAK.createParticle(new PrimitiveParticleOption<>("DIAMOND_SWORD"));
```
- `TILE_BREAK`, requires a [MaterialDataOption](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/particles/MaterialDataOption.java),
  specifying either the material and its data in byte, or both in the format `<material>[<data>]`
  **WARNING**: this option is deprecated for Minecraft _1.13+_.
```java
Particle particle = ParticleType.TILE_BREAK.createParticle(new MaterialDataOption("oak_log[1]"));
```
- `TILE_DUST`, requires a [MaterialDataOption](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/particles/MaterialDataOption.java),
  specifying either the material and its data in byte, or both in the format `<material>[<data>]`
  **WARNING**: this option is deprecated for Minecraft _1.13+_.
```java
Particle particle = ParticleType.TILE_DUST.createParticle(new MaterialDataOption("oak_log[1]"));
```
- `COMPOSTER_FILL_ATTEMPT`, allows to specify if the attempt was successful or not.
```java
Particle particle = ParticleType.COMPOSTER_FILL_ATTEMPT.createParticle(new PrimitiveParticleOption<>(true));
```
- `BONE_MEAL_USE`, allows to specify the number of particles.
```java
Particle particle = ParticleType.BONE_MEAL_USE.createParticle(new PrimitiveParticleOption<>(7));
```
- `ELECTRIC_SPARK`, allows to specify the axis of the particle. This can either be `X`, `Y` or `Z`.
```java
Particle particle = ParticleType.ELECTRIC_SPARK.createParticle(new PrimitiveParticleOption<>("X"));
```
- `INSTANT_POTION_BREAK`, requires a [ColorParticleOption](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/particles/ColorParticleOption.java)
  with a [Color](../tree/main/wrappers/base/src/main/java/it/angrybear/yagl/Color.java), either with `Color#fromARGB(String)` or by one of the default values:
  _WHITE_, _SILVER_, _GRAY_, _BLACK_, _RED_, _MAROON_, _YELLOW_, _OLIVE_, _GREEN_, _AQUA_, _TEAL_, _BLUE_, _NAVY_, _FUCHSIA_, _PURPLE_, _ORANGE_.
```java
Particle particle = ParticleType.INSTANT_POTION_BREAK.createParticle(new ColorParticleOption(Color.PURPLE));
```