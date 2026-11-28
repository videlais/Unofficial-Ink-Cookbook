---
title: "Testing list inclusion"
layout: lesson
---

Use `has` or `?` to test whether a list contains a value. When the right side contains several values, the test succeeds only if the list contains **all** of them. `hasnt` and `!?` negate that complete-containment test.

### Code Example 9.3: Testing for clues

```ink
LIST Facts = (Found_Map), Found_Key, (Read_Letter)

{Facts has Found_Map: The map is among your clues.}
{Facts ? (Found_Map, Read_Letter): You found both the map and the letter.}
{Facts hasnt Found_Key: You have not found the key.}
{Facts !? (Found_Map, Found_Key): You do not have both the map and the key.}
```

The player sees:

```
The map is among your clues.
You found both the map and the letter.
You have not found the key.
You do not have both the map and the key.
```

`has` and `?` are equivalent; `hasnt` and `!?` are equivalent. In the last line, the test is true because `Found_Key` is inactive. It does **not** mean that neither clue is present: the map is active, but the list does not contain both requested values.

## What the player sees

An inclusion test does not display a value by itself. It decides which conditional text appears.

## When to use this

Use an inclusion test to gate dialogue or choices on a collected item, a discovered clue, or a combination of story flags.

## Lesson navigation

**Previous:** [Built-in list functions]({{ site.baseurl }}/chapters/07/list-functions/)  
**Chapter topics:** [Chapter 9 topic index]({{ site.baseurl }}/chapters/07/)  
**Next:** [Manipulating list values]({{ site.baseurl }}/chapters/07/list-manipulation/)
