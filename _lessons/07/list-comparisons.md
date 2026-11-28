---
title: "Comparing lists"
layout: lesson
---

Ink assigns list values numbers in their declared order, starting at 1 unless you give them other numbers. Comparisons use those numbers, not the spelling of the values.

### Code Example 9.5: Comparing ordered values

```ink
LIST Skill = novice, adept, master
VAR current = novice
VAR target = adept
VAR broad = (adept, master)
VAR mixed = (novice, master)

{current < target: Your current rank is below the target.}
{target > current: The target rank is above your current rank.}
{broad >= mixed: The broad set is at least the mixed set.}
{broad > mixed: The broad set is strictly above the mixed set.}
```

The player sees:

```
Your current rank is below the target.
The target rank is above your current rank.
The broad set is at least the mixed set.
```

`novice`, `adept`, and `master` have values 1, 2, and 3. For single values, this makes `current < target` true. For sets, `>` means every active value on the left is higher than every active value on the right. `>=` instead compares the lowest values with each other and the highest values with each other: `broad` has a range of 2–3 and `mixed` a range of 1–3, so `broad >= mixed` is true even though `broad > mixed` is false.

The operators `<=` and `<` apply the corresponding tests in the opposite direction. Set comparisons can be less intuitive than single-value comparisons, so prefer inclusion tests when you mean “contains these values.”

## What the player sees

Only the first three conditional lines appear. The `broad > mixed` test is false because the lowest value in `broad` (2) is not greater than the highest value in `mixed` (3).

## When to use this

Use ordered comparisons for a scale or progression, such as ranks or stages. Use `has` or `?` when you need to ask whether specific values are active.

## Lesson navigation

**Previous:** [Manipulating list values]({{ site.baseurl }}/chapters/07/list-manipulation/)  
**Chapter topics:** [Chapter 9 topic index]({{ site.baseurl }}/chapters/07/)
