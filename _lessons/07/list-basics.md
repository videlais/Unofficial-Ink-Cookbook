---
title: "List basics"
layout: lesson
---

Ink's `LIST` type stores a collection of named values in a defined order. Lists can represent a set of possible values—such as moods or inventory items—and track which values are currently enabled.

### Defining a list

Define a list with `LIST`, a name, and a comma-separated set of values:

```ink
LIST moods = happy, angry, sad
```

List values have an order, and their positions start at 1 unless you set different values. Give each value a unique name so Ink can refer to it without ambiguity.

### Values start disabled

When you declare a list, its values are available but disabled by default. They do not contribute to the list's enabled values until you turn them on.

#### Code Example 7.1: A list with no enabled values

```ink
LIST moods = happy, angry, sad

{ LIST_COUNT(moods) }
```

`LIST_COUNT()` returns `0` because none of the values are enabled.

### Enabling values

Put parentheses around a value in the declaration to enable it initially.

#### Code Example 7.2: Enabling list values

```ink
LIST moods = (happy), (angry), (sad)

{ LIST_COUNT(moods) }
```

Here, all three values are enabled, so `LIST_COUNT(moods)` returns `3`. You can also change the enabled values as the story progresses; the [list operations lesson]({{ site.baseurl }}/chapters/07/list-operations/) shows how.

## What the player sees

List values can be displayed in story text, while their enabled state records which values currently apply. A list can therefore represent both the complete set of possibilities and the player's current selections.

## When to use this

Use a list when you want to keep related named values in one ordered collection, such as an inventory, a set of clues, or a character's current traits.

## Lesson navigation

**Chapter topics:** [Chapter 7 topic index]({{ site.baseurl }}/chapters/07/)<br>
**Next:** [List functions]({{ site.baseurl }}/chapters/07/list-functions/)
