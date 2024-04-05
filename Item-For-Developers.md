**This section is dedicated to developers. If you are looking for the server admins page, [click here](Item-For-Server-Admins)**

**Many of the fields referenced on this page might be or require platform specific values. [Check the glossary](Glossary)**

The [item module](../tree/main/item) aims to **ease** and **improve** the **QOL** of both **server admins** and **developers** by providing **common**, **intuitive** methods of creating and customizing objects.

It does so by providing a comprehensive **API** with **method chaining** and **basic constructors** that reduces the overhead introduced by [ItemMeta](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/meta/ItemMeta.html).

**NOTE**: the [item module](../tree/main/item) automatically imports the corresponding [wrappers module](Wrappers-For-Developers) (when working with the `item-base` module, the `wrappers-base` will be imported, with the `item-serializer` the `wrappers-serializer` is and so on).
This is required for features like [enchantments](Wrappers-For-Developers#enchantment) to work properly and across versions.

All the objects described in this section are part of the [base module](../tree/main/item/base),
which is totally independent of any platform.
If you want to store or load data on files, you will need to import the [serializer module](../tree/main/item/serializer)
and use `ItemYAGLParser#addAllParsers()` **JUST ONCE** before starting any IO operation (it also includes calls to `WrappersYAGLParser#addAllParsers()` so you are not needed to specify that).
Any reference to **bukkit** requires the [bukkit module](../tree/main/item/bukkit) imported.

## Items
The core class of this module is [Item](../tree/main/item/base/src/main/java/it/angrybear/yagl/items/Item.java).
This interface introduces various methods to add, edit or remove attributes in the current item.

In this section, we will go over every implementation of [Item](#item), how they can be used and what are their capabilities.
Before proceeding, the reader must know the two most important functions:
- `Item#newItem()`: allows to **create** a new empty implementation of [Item](#item).
  This will create an empty item ready to be used;
- `Item#copy(Class)`: allows to **copy** the current [Item](#item) to another **implementation** of it.
  This is extremely useful for converting items, but be aware that in some cases **it may cause information loss**.
  For example, converting a [RecipeItem](#recipeitem) to an [Item](#item) will discard every previous configured recipe.

  Every time in this Wiki the `copy` keyword is present, it means that the item in question should invoke the `copy()` function.

| **Item implementations**                        |
|-------------------------------------------------|
| [Item](#item)                                   |
| [RecipeItem](#recipeitem)                       |
| [PersistentItem](#persistentitem)               |
| [MovablePersistentItem](#movablepersistentitem) |

### Item
[Item](../tree/main/item/base/src/main/java/it/angrybear/yagl/items/Item.java) is the parent of all other items.
As previously anticipated, it provides a huge amount of methods to facilitate the developer creation and declaration of items.
It does so by allowing **method chaining** for every **setter**, **adder** or **remover** method, thus keeping alive the coding flow.

#### BukkitItem
When using the [item-bukkit module](../tree/main/item/bukkit), the developer will be able to convert the item in [ItemStacks](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemStack.html).
To do so, it is required to _copy_ the current item to a [BukkitItem](../tree/main/item/bukkit/src/main/java/it/angrybear/yagl/items/BukkitItem.java) and then invoke the `BukkitItem#create` method:
```java
ItemStack stack = Item.newItem("diamond_sword").setAmount(1).copy(BukkitItem.class).create();
```
**NOTE**: you can also use `BukkitItem#newItem` to immediately have access to the `create` method, without calling `copy`.

In case the developer wants more control, or requires a feature in the moment of the creation that **YAGL** does not introduce, a `BukkitItem#create(Class, Consumer)` is provided:
this allows to change the final stack meta at the moment of the creation.
As an example, let's go over the creation of a skull with the skin of a player:
```java
// The Material enum can be used as well!
ItemStack skull = BukkitItem.newItem(Material.PLAYER_HEAD).create(SkullMeta.class, skullMeta -> {
  OfflinePlayer player = Bukkit.getOfflinePlayer(uuid);
  if (player != null) skullMeta.setOwningPlayer(player);
});
```

### RecipeItem
[RecipeItem](../tree/main/item/base/src/main/java/it/angrybear/yagl/items/RecipeItem.java), which directly inherits from [Item](#item), introduces only one feature: **custom crafting recipes**.
While we will look later at [how to create different recipes](#recipes), it is worth nothing that this special implementation allows to specify as many recipes as the user desires, thanks to the `setRecipes(Recipe[])` and `addRecipes(Recipe[])` methods.

A [RecipeItem](../tree/main/item/base/src/main/java/it/angrybear/yagl/items/RecipeItem.java) can be created by _copying_ the current item or by using `Item#newRecipeItem`.

#### BukkitRecipeItem
**WARNING**: by default, these will **not be registrable**. 
To actually register the recipes on the server and start using them, an instance of [BukkitRecipeItem](../tree/main/item/bukkit/src/main/java/it/angrybear/yagl/items/BukkitRecipeItem.java) is required.
This inherits from both [RecipeItem](#recipeitem) and [BukkitItem](#bukkititem) and provides actual uses for the methods `registerRecipes` and `unregisterRecipes`.

**NOTE**: a `clearRecipes` method is also present, which will **delete** all the previously set recipes. 
Doing so will **NOT unregister them**, so it is advised to manually unsubscribe all of them before proceeding.
```java
RecipeItem recipeItem = BukkitItem.newRecipeItem("diamond_block").setRecipes(/* ... */);
recipeItem.registerRecipes();
/* ... */
recipeItem.unregisterRecipes();
recipeItem.clearRecipes();
```