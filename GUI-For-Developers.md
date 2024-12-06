**This section is dedicated to developers. If you are looking for the admins' page, [click here](GUI-For-Server-Admins)**

**Many of the fields referenced on this page might be or require platform-specific values. [Check the glossary](Glossary)**

<br/>

**GUIs** are the main focus and the reason why this library has been created.
They offer an **easy to use**, **fast** and **reliable** system to **create** and **manage** **user menus**.
There are **many types** of **GUIs** available, which will be [later introduced](#types).

For now, we will focus on the common aspects for all of them.

| Table of Contents               |
|---------------------------------|
| [Contents](#contents)           |
| [Title](#title)                 |
| [Size](#size)                   |
| [Movable Slots](#movable-slots) |
| [Variables](#variables)         |
| [Actions](#actions)             |
| [Types](#types)                 |

### Contents
Assuming a **GUI** object is already been created, it can be populated using many **contents**.
These describe the **elements** of the **GUI**, they can be **user-defined** and are **interchangeable**.

In particular, a **GUI** is divided into **slots** for which one can specify **one or more** contents
that will be displayed accordingly based on certain **criteria**.

```java
GUI gui;
Item first;
Item second;
/* ... */
// Second will be displayed as first
gui.setContents(0, ItemGUIContent.newInstance(first).setPriority(0))
        .setContents(0, ItemGUIContent.newInstance(second).setPriority(10));
```

There is a [full guide](GUI-Contents-For-Developers)
dedicated to [contents](GUI-Contents-For-Developers)
that is highly advised to better understand how to properly configure this section.

### Title
The **title** is the name that will appear on top of the **GUI**.
**Colored names** with the **&** character can be used.
```java
GUI gui;
/* ... */
gui.setTitle("&cSuper GUI");
```

### Size
The **size** of the **GUI** represents how many slots are present in the GUI.
It is defined **upon creating** the **GUI**, 
it is usually a number **multiple of 9** and **not higher than 54** (there are [exceptions](#type))
and **cannot be changed after creating the **GUI** (unless a [Resizable GUI](#resizable) is used).

### Movable Slots
When adding a **content** to the **GUI**, by default they will be set as **unmovable**.
This means that, upon interacting, the viewer will not be able to pick up the item and move it around.
To change this, **movable slots** are introduced. 
A **GUI** can have one, some or all its slots set as movable (which will effectively convert it to an inventory).
```java
GUI gui;
/* ... */
gui.setMovable(3, true).setMovable(7, false);
// In case every slot should be movable
gui.setAllMovable();
```
**NOTE:** even though it is specified per slots, the **movable** attribute is bound to the **contents**.
This means that when a movable element is moved to a **non-movable** slot, it will **retain** its **mobility**.
In other words, **non-movable elements remain non-movable and viceversa**.

### Variables
**Variables** allow to define **internal parameters** in the **GUI**.
This is extremely helpful for two reasons:
- to avoid repetition of strings and ease changing them (think of the server or player name, or even an event);
- to allow the developer to use dynamic values inside their **GUIs**. 
  Think of a **GUI** that should change its title based on the player's name. 
  This can be easily done thanks to the use of variables.
  ```java
  public void openPlayerMoneyGUI(Viewer viewer, Player target) {
      GUI gui;
      /* ... */
      // The "<player>" string will be replaced with target's actual name
      gui.setTitle("<player>'s balance")
              .setVariable("player", target.getName())
              .open(viewer);
  }
  ```

This is also very helpful when working with [more advanced GUIs](#pageable).

### Actions
**Actions** represent functions that are executed in response to certain events happening.
They can be controlled using **lambda functions** in association with each method. 
There are currently four supported events:
- **opening the GUI**: it is triggered upon opening the **GUI**.
  It can be controlled using the `GUI#onOpenGUI` method:
  ```java
  GUI gui;
  /* ... */
  // g is the GUI that triggered the action
  gui.onOpenGUI((viewer, g) -> viewer.executeCommand("say Opened the GUI!"));
  // Or, less verbose
  gui.onOpenGUI("say Opened the GUI!");
  ```
- **closing the GUI**: it is triggered upon closing the **GUI**.
  It can be controlled using the `GUI#onCloseGUI` method:
  ```java
  GUI gui;
  /* ... */
  // g is the GUI that triggered the action
  gui.onCloseGUI((viewer, g) -> viewer.executeCommand("say Closed the GUI!"));
  // Or, less verbose
  gui.onCloseGUI("say Closed the GUI!");
  ```
- **changing the GUI**: it is triggered upon closing the **GUI** because another one is being opened.
  This can happen when, clicking on a certain content, redirects to another page.
  It can be controlled using the `GUI#onChangeGUI` method:
  ```java
  GUI gui;
  /* ... */
  // g1 is the GUI being closed, g2 is the one being opened
  gui.onChangeGUI((viewer, g1, g2) -> viewer.executeCommand("say I am changing GUIs"));
  // Or, less verbose
  gui.onChangeGUI("say I am changing GUIs");
  ```
- **clicking on a content** (check the [dedicated section](GUI-Contents-For-Developers#actions)).

**NOTE:** when saving the **GUI** on **file**, **YAGL** will try to **serialize** the **lambda functions**, but this process might fail.
If the action is the **execution of a command**, it is preferred to use the **String version of the methods** shown above,
to avoid errors and ensure a correct saving method (and also help the admin with the configuration):
```java
// NO!
gui.onOpen((v, g) -> v.executeCommand("say Hello"));
// Prefer this instead
gui.onOpen("say Hello");
```
The result will be:
```yaml
gui:
  open-gui-action:
    type: GUI_COMMAND
    content: "say Hello"
```

### Types
After looking at all the different common features that **GUIs** offer, it is now time to learn how to properly **initialize** them.
There are several versions of **GUIs** which are all described in the following section.

| Table of Contents       |
|-------------------------|
| [Default](#default)     |
| [Resizable](#resizable) |
| [Type](#type)           |
| [Pageable](#pageable)   |
| [Data](#data)           |

#### Default
As the name suggests, this is the default regular type of menus in Minecraft, corresponding to a **chest inventory**.
It requires the size to be a multiple of 9 not higher than 54.
```java
GUI gui = GUI.newGUI(9);
```

#### Resizable
This **GUI** is an extension of the [default one](#default) offering a new feature: the ability to resize it as the developer pleases.
The bounds for the new size are still the same (multiple of 9 not higher than 54).
```java
GUI gui = GUI.newResizableGUI(9).resize(27);
```

#### Type
This **GUI** is a **special menu** from one of the **inventories** already present in **game**.
This is useful for creating custom **anvils**, **workbenches**, **furnaces**, **hoppers** and **more**.
Check out the [glossary](Glossary) to see all the available **special GUI types**.
```yaml
GUI gui = GUI.newGUI(GUIType.ANVIL);
```

#### Pageable
This is a special type of GUI that allows to create **links among many interfaces**.
What this means is that it is possible to define **one general GUI** with **common contents**,
**title**, **size** and **type**.
Then, you can add as **many pages** as you'd like,
and they will all have the previously defined values (unless overwritten).
For example, it is possible to define a content just for the first page, one for the second and so on.
```yaml
gui:
  type: PAGEABLE
  pages: 4
  # These settings apply to all the pages
  contents: {} # The common contents
  movable-slots: [] # The common movable slots
  variables:
    hello: "friend"
  size: 9
  gui-type: DEFAULT # The type of the GUIs, from the previously defined ones
  # Individual GUIs settings
  gui-pages:
    # Settings for the first page
    '0':
      title: "First page"
    # Settings for the second page; will override the previous variable
    '2':
      variables:
        hello: "world"
    # Settings for the third page
    '3':
      movable-slots:
        - 3
```
**NOTE:**
in order to access the previous or the next page, two other options are available: `next-page` and `previous-page`.
They require a number as the slot where they will be placed in, and a [content](GUI-Contents-For-Server-Admins):
```yaml
gui:
  type: PAGEABLE
  # ...
  previous-page:
    slot: 1
    content:
      item:
        material: paper
        amount: 1
        durability: 0
        display-name: '&ePrevious Page'
        lore: []
        enchantments:
          - unbreaking:3
        item-flags:
          - hide_unbreakable
        unbreakable: false
        custom-model-data: 0
      priority: 0
      variables: {}
      type: ITEM
  next-page:
    slot: 1
    content:
      item:
        material: paper
        amount: 1
        durability: 0
        display-name: '&eNext Page'
        lore: []
        enchantments:
          - unbreaking:3
        item-flags:
          - hide_unbreakable
        unbreakable: false
        custom-model-data: 0
      priority: 0
      variables: {}
      type: ITEM
```

#### Data
**Data** GUIs are an extension of [Pageable](#pageable) ones
that help the developer display multiple information in GUIs in a simple and convenient way.
They have the same configuration as Pageable, so for the server admin these types are basically the same.
```yaml
gui:
  type: DATA
  pages: 4
  # ...
```