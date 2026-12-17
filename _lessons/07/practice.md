---
title: "List practice"
layout: lesson
---

## Try It

Use this story as a starting point for an inventory that tracks which items the player has found:

```ink
LIST Inventory = Key, Coin, Map

-> Hub

=== Hub ===
Your inventory: {Inventory}

+ [Take the key]
    ~ Inventory += (Key)
    -> Hub
+ [Leave the key]
    ~ Inventory -= (Key)
    -> Hub
* [Leave the hub] -> END
```

Extend the story with these objectives:

1. Add at least two more items and choices for finding them.
2. Display the number of enabled inventory items with `LIST_COUNT()`.
3. Add a choice that is available only when the player has the key.
4. Create a second list for discovered clues and move a found item into it.
5. Use `LIST_RANDOM()` to select an enabled item for a short description.

## Testing your story

- Check the inventory before and after each item is added or removed.
- Confirm conditional choices appear only when their required values are enabled.
- Test list functions when no items are enabled and when several are enabled.
- Make sure the player always has a way to leave the hub.

## Lesson navigation

**Previous:** [Combining lists]({{ site.baseurl }}/chapters/07/combining-lists/)<br>
**Chapter topics:** [Chapter 7 topic index]({{ site.baseurl }}/chapters/07/)
