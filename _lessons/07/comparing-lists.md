---
title: "Comparing lists"
layout: lesson
---

List values have an order, so Ink can compare lists with `<`, `>`, `<=`, and `>=`. These comparisons use the numerical values of list entries rather than their names.

Use unique item names when defining lists. Reusing an item name across list definitions can make it unclear which list value you mean. When you need to move an item from one list to another, remove it from the first list before adding it to the second.

### Comparing list values

The relational operators compare the numerical values associated with the enabled entries:

| Operator | Meaning |
| --- | --- |
| `<` | Less than |
| `>` | Greater than |
| `<=` | Less than or equal to |
| `>=` | Greater than or equal to |

For example, you can test `LIST_A < LIST_B` or `LIST_A >= LIST_B` inside a conditional.

For `LIST_A > LIST_B`, the lowest enabled value in A must be greater than the highest enabled value in B. The `<` operator works in the opposite direction: the highest enabled value in A must be lower than the lowest enabled value in B.

The inclusive comparisons check both ends of the ranges. For example, `LIST_A >= LIST_B` tests whether A's lowest value is at least B's lowest value and A's highest value is at least B's highest value.

> **Warning** These comparisons do not behave exactly like ordinary numeric comparisons. In particular, `LIST_A >= LIST_B` is not simply the same as `LIST_A > LIST_B` or `LIST_A == LIST_B`. Use them only when you understand how the lists' ordered values will be compared.

## What the player sees

List comparisons return a Boolean result. You can use that result in a conditional to change story text or choices based on the relative order of list values.

## When to use this

Use relational comparisons when the order of enabled list values matters to your story. If you only need to know whether a particular item is enabled, use an inclusion test instead.

## Lesson navigation

**Previous:** [Testing and changing list values]({{ site.baseurl }}/chapters/07/list-operations/)<br>
**Chapter topics:** [Chapter 7 topic index]({{ site.baseurl }}/chapters/07/)<br>
**Next:** [Combining lists]({{ site.baseurl }}/chapters/07/combining-lists/)
