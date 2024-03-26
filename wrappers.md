The [wrappers module](../tree/main/wrappers) is a general subproject for holding multiple **Minecraft objects**.
Its main focus is to provide an **easy solution** for both **configurators** and **developers** to **store** and **load** Minecraft specific **data from any platform**.

On this page we go over all the available wrappers and their usages.

## For configurators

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
Inputting higher values will make farther players to hear the sound as if they were near its source;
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
#### Special types of particles