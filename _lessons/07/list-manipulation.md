---
title: "Manipulating list values"
layout: lesson
---

Use `+=` to activate a value and `-=` to deactivate it. These operations change the list without affecting its other active values.

### Code Example 9.4: Tracking an inventory

```ink
LIST Inventory = (Key), Map, Torch, Rope

Starting inventory: {Inventory}

~ Inventory += Map
After finding the map: {Inventory}
{Inventory has Map: You found the map.}

~ Inventory -= Key
After using the key: {Inventory}
{Inventory hasnt Key: The key is no longer in your inventory.}

-> END
```

The player sees:

```
Starting inventory: Key
After finding the map: Key, Map
You found the map.
After using the key: Map
The key is no longer in your inventory.
```

Adding a value that is already active or removing one that is inactive does not create duplicates or cause an error. Use `=` when you intend to replace the list's active state; use `+=` and `-=` when you want to make a smaller change.

## What the player sees

The printed inventory includes only active values and follows the order in the `LIST` declaration. The map appears after the key because it follows the key in the declaration.

## When to use this

Use list changes to update an inventory, record new clues, or move a character between defined states.

## Lesson navigation

**Previous:** [Testing list inclusion]({{ site.baseurl }}/chapters/07/list-inclusion/)  
**Chapter topics:** [Chapter 9 topic index]({{ site.baseurl }}/chapters/07/)  
**Next:** [Comparing lists]({{ site.baseurl }}/chapters/07/list-comparisons/)
