**This section is dedicated to developers. If you are looking for the server admins page, [click here](Item-For-Server-Admins)**

**Many of the fields referenced on this page might be or require platform specific values. [Check the glossary](Glossary)**

The [item module](../tree/main/item) aims to **ease** and **improve** the **QOL** of both **server admins** and **developers** by providing **common**, **intuitive** methods of creating and customizing objects.

It does so by providing a comprehensive **API** with **method chaining** and **basic constructors** that reduces the overhead introduced by [ItemMeta](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/meta/ItemMeta.html).

All the objects described in this section are part of the [base module](../tree/main/item/base),
which is totally independent of any platform.
If you want to store or load data on files, you will need to import the [serializer module](../tree/main/item/serializer)
and use `ItemYAGLParser#addAllParsers()` **JUST ONCE** before starting any IO operation (it also includes calls to `WrappersYAGLParser#addAllParsers()` so you are not needed to specify that).
Any reference to **bukkit** requires the [bukkit module](../tree/main/item/bukkit) imported.

