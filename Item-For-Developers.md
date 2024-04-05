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
