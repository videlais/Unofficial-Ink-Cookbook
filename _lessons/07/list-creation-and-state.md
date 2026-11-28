---
title: "Creating lists and understanding state"
layout: lesson
---

## Defining a list

Use the `LIST` keyword to define named values. Values are ordered in the order they appear, starting at 1 by default. Parentheses mark values that are active at the start; unparenthesized values are known to the list but inactive.

### Code Example 9.1: Defining an inventory

```ink
LIST Inventory = (Key), Map, Torch, Rope

Current inventory: {Inventory}
Active item count: {LIST_COUNT(Inventory)}
Map's list value: {LIST_VALUE(Map)}
```

The player sees:

```
Current inventory: Key
Active item count: 1
Map's list value: 2
```

Although `Map`, `Torch`, and `Rope` are part of the list, only `Key` is active. The list value for `Map` is 2 because it is the second value in the declaration. Ink uses this ordering for functions and comparisons; it does not alphabetize the entries.

## What the player sees

Printing a list displays its active values, in the order defined by the list. An inactive value does not appear until the story activates it.

## When to use this

Use a list when you need to track a group of related values, such as items found, clues discovered, or possible character states.

## Lesson navigation

**Chapter topics:** [Chapter 9 topic index]({{ site.baseurl }}/chapters/07/)  
**Next:** [Built-in list functions]({{ site.baseurl }}/chapters/07/list-functions/)
