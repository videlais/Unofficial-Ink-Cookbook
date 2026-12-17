---
title: "List functions"
layout: lesson
---

Ink provides built-in functions for inspecting `LIST` values. They work with enabled and disabled items in different ways.

### `LIST_COUNT()`

`LIST_COUNT()` returns the number of enabled values in a list.

```ink
LIST moods = (happy), angry, (sad)

{ LIST_COUNT(moods) }
```

This example returns `2`.

### `LIST_MIN()` and `LIST_MAX()`

`LIST_MIN()` returns the first enabled value in the list's order. `LIST_MAX()` returns the last enabled value. Each returns an empty result if no values are enabled.

```ink
LIST moods = happy, angry, (sad)

{ LIST_MIN(moods) }
{ LIST_MAX(moods) }
```

### `LIST_ALL()`

`LIST_ALL()` returns every value in the list, whether enabled or disabled, as comma-separated text.

```ink
LIST moods = happy, angry, (sad)

{ LIST_ALL(moods) }
```

### `LIST_RANGE()`

`LIST_RANGE(list, min, max)` returns the values in a range of list positions. Positions start at 1 unless you define different values. If an endpoint is outside the list's range, Ink uses the nearest valid endpoint.

```ink
LIST moods = happy, (angry), sad, melancholy

{ LIST_RANGE(moods, 2, 3) }
```

### `LIST_VALUE()`

`LIST_VALUE(item)` returns the numerical value assigned to a list item, whether or not that item is enabled.

```ink
LIST moods = happy, angry, sad, melancholy

{ LIST_VALUE(sad) }
```

### `LIST_INVERT()`

`LIST_INVERT(list)` returns a list in which each value's enabled state is reversed.

```ink
LIST moods = happy, angry, (sad), melancholy

{ LIST_COUNT(moods) }
~ moods = LIST_INVERT(moods)
{ LIST_COUNT(moods) }
```

The first count is `1`; after inversion, the count is `3`.

### `LIST_RANDOM()`

`LIST_RANDOM(list)` returns a random enabled value. It returns an empty result if no values are enabled.

```ink
LIST moods = (happy), (angry), (sad), (melancholy)

{ LIST_RANDOM(moods) }
```

## What the player sees

These functions return information about a list or one of its values. You can display the result, store it in a variable, or use it in another expression.

## When to use this

Use list functions when you need to count enabled values, find an enabled endpoint, choose a random enabled item, or work with the numerical order of list values.

## Lesson navigation

**Previous:** [List basics]({{ site.baseurl }}/chapters/07/list-basics/)<br>
**Chapter topics:** [Chapter 7 topic index]({{ site.baseurl }}/chapters/07/)<br>
**Next:** [Testing and changing list values]({{ site.baseurl }}/chapters/07/list-operations/)
