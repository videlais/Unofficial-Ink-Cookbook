---
title: "Cycles"
layout: lesson
---

## Cycles

A **cycle** is an alternative that repeats indefinitely. It "cycles" through all entries in order and then starts back at the first element again.

Cycles start with the ampersand symbol, `&`.

> **Tip** Cycles are ideal for content that should vary but never run out—like days of the week, rotating guard patrols, or changing weather patterns that repeat naturally.

### Code Example 3.3: Using Cycles

```ink
-> New_Day

== New_Day ==
+ [It's a new day!]
    It was {&Monday|Tuesday|Wednesday|Thursday|Friday|Saturday|Sunday}.
    -> New_Day
```

Each time the player chooses to continue, the next day appears in sequence. After Sunday, it cycles back to Monday.

### Interactive Example 3.3: Using Cycles

{% include ink-player.html
   story="chapter03/cycles"
   title="Example: Using Cycles"
   height="400px"
%}

---

## What the player sees

A cycle moves through its elements in order and returns to the first element after the last one.

## When to use this

Use a cycle for repeating variation such as days, patrol lines, or rotating descriptions.

## Lesson navigation

**Previous:** [Sequences]({{ site.baseurl }}/chapters/03/sequences/)  
**Chapter topics:** [Chapter 3 topic index]({{ site.baseurl }}/chapters/03/)  
**Next:** [Once-only alternatives]({{ site.baseurl }}/chapters/03/once-only/)
