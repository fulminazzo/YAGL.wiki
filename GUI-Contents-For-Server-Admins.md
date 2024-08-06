**This section is dedicated to server admins. If you are looking for the developers' page, [click here](GUI-Contents-For-Developers)**

**Many of the fields referenced on this page might be or require platform-specific values. [Check the glossary](Glossary)**

<br/>

Each GUI may contain one or more visual elements (contents) for aesthetics or functional purposes.
The goal of this page is to illustrate how objects and their utilities can be implemented via a configuration file.

Say, for example, we want to define the content displayed on the first slot of the GUI.
What we can do is specify a list of objects under the contents section:
```yaml
gui:
  contents:
    '0': # The slot of the GUI, where zero is the first one.
      - # ...
```
Note that we are using a dash (-) to indicate that we may specify more than one content.
This becomes useful when dealing with fallback contents in case a certain [priority](#priorities) or [requirement](#requirements) is not met.

Having said that, a content can be defined in the item section just as shown in the [item configuration page](Item-For-Server-Admins#Items):
```yaml
gui:
  contents:
    '0':
      - item:
          material: stone_sword
          amount: 1
          durability: 1337
          display-name: "Strong sword"
          lore: []
          enchantments: []
          item-flags: []
          unbreakable: false
          custom-model-data: 1
        type: ITEM
```
NOTE: as of right now, specifying the type is useless, as there is only one implementation of GUI contents, but more might be implemented in the future.

This is the most basic configuration for a content, but more elements can be added to further customize the behavior of the object.
We will go through each option one by one to analyze them deeply and understand their meaning:

| Table of contents             |
|-------------------------------|
| [Priorities](#priorities)     |
| [Requirements](#requirements) |
| [Sound](#sound)               |
| [Actions](#actions)           |
| [Variables](#variables)       |

## Priorities
## Requirements
## Sound
## Actions
## Variables