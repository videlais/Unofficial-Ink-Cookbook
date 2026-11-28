---
title: "Built-in list functions"
layout: lesson
---

Ink provides functions for inspecting, selecting, and transforming list values. The following example starts with two active values in `Mood`.

The `LIST_RANDOM()` result is one active value chosen at random; the output below shows a sample run.

### Code Example 9.2: Inspecting a list

```ink
LIST Mood = (Calm), Tense, (Angry)

Active count: {LIST_COUNT(Mood)}
First active value: {LIST_MIN(Mood)}
Last active value: {LIST_MAX(Mood)}
All possible values: {LIST_ALL(Mood)}
Tense's list value: {LIST_VALUE(Tense)}
Values 2 through 3: {LIST_RANGE(LIST_ALL(Mood), 2, 3)}
Random active value: {LIST_RANDOM(Mood)}

~ Mood = LIST_INVERT(Mood)
After inversion: {Mood}
```

The player sees:

```
Active count: 2
First active value: Calm
Last active value: Angry
All possible values: Calm, Tense, Angry
Tense's list value: 2
Values 2 through 3: Tense, Angry
Random active value: Calm
After inversion: Tense
```

`LIST_RANDOM()` may return either `Calm` or `Angry`; it selects one active value at random. The other results are predictable. `LIST_MIN()` and `LIST_MAX()` return the first and last active values in the list's defined order. `LIST_ALL()` activates every possible value in its result, while `LIST_RANGE()` selects an inclusive range by list value. `LIST_VALUE()` returns a value's number, and `LIST_INVERT()` switches each value between active and inactive.

## What the player sees

List functions can produce either text, such as a count or selected value, or another list that can be printed and used in later expressions.

## When to use this

Use `LIST_COUNT()` to check how many items or clues are active, `LIST_MIN()` and `LIST_MAX()` to get the first or last active value, and `LIST_RANDOM()` when any active value can be selected.

## Lesson navigation

**Previous:** [Creating lists and understanding state]({{ site.baseurl }}/chapters/07/list-creation-and-state/)  
**Chapter topics:** [Chapter 9 topic index]({{ site.baseurl }}/chapters/07/)  
**Next:** [Testing list inclusion]({{ site.baseurl }}/chapters/07/list-inclusion/)
