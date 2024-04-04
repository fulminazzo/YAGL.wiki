The [item module](../tree/main/item) is a specific module that allows **serialization** and creation of custom **items** in **Minecraft**.

Its main focus is to **ease** and **uniform** the **developers** work with **server admins** configurations, 
to allow a seamless integration for custom plugins.
**Developers** can use this library to introduce new **customized items**,
and **server admins** will have all the advantages in configuration that this project provides.

## For server admins

| **Table of contents**             |
|-----------------------------------|
| [Items](#item)                    |
| [Items with Recipes](#recipeitem) |

### Item
An **Item** can be created by specifying its values with their **Minecraft names**.
The only one required for the actual creation of the item is `material`:

```yaml
item:
  material: "bow"
  amount: 1
  durability: 15
  display-name: "&dCupid&e's bow"
  lore:
    - "&7This bow was used by Cupid during"
    - "&7the Trojan War."
    - " "
    - "&cBe careful with it:"
    - "&4It possesses immense power"
  enchantments:
    - "power:10"
    - "flame:3"
    - "unbreaking:5"
    - "infinity"
    - "mending:3" # Conflicting enchantments can be added
  item-flags:
    - "HIDE_ATTRIBUTES"
    - "HIDE_UNBREAKABLE"
  unbreakable: true
  custom-model-data: 1337
```

Here are a few notes for every field:
- `material`: this is the type of the item, basically its **Minecraft id**.
  
  **WARNING**: in **Minecraft obsolete** versions like **1.8.8**, not all items were identified by their name. 
  For example, **dyes** were identified by the `dye` material and the `duration` set to a certain value based on the color.
  ```yaml
  item:
    material: "dye"
    durability: 4
    display-name: "&9Custom Lapis Lazuli"
  ```
- `display-name` and `lore`: on versions higher than **Minecraft 1.16**, [HEX colors](https://g.co/kgs/vaHQ1re) can be used;
- `enchantments`: these can be specified using the format described in the [relative wrappers section](wrappers#enchants);

### RecipeItem