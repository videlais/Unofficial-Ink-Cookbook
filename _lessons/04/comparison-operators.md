---
title: "Comparison operators"
layout: lesson
---

### Comparison Operators

Ink uses comparison operators to test relationships between values. These operators work with numbers, strings, and booleans:

- `<` Less than
- `>` Greater than
- `<=` Less than or equal to
- `>=` Greater than or equal to
- `!=` Not equal
- `==` Equal
- `&&` And (both conditions must be true)
- `||` Or (at least one condition must be true)
- `not` Negation (opposite of the value)

> **Tip:** Comparison operators return boolean values (`true` or `false`), which makes them perfect for controlling story flow.

#### Code Example 4.12: Basic Conditionals

```ink
VAR gold = 50
VAR hasKey = false

You have {gold} gold coins.
{hasKey: You also have a key.}
{not hasKey: You don't have a key yet.}
{gold >= 100: You're quite wealthy!}
{gold < 20: You're running low on funds.}
```

#### Interactive Example 4.12

{% include ink-player.html storyPath="chapter04/basic-conditionals.json" %}

## What the player sees

With the example values, the player sees 50 gold and the “don’t have a key” line. The tests for at least 100 gold and fewer than 20 gold are false, so those lines do not appear.

## When to use this

Use comparison operators to turn story state into true/false tests for conditional text, branches, and choices.

## Lesson navigation

**Previous:** [Global, temporary, and constant variables]({{ site.baseurl }}/chapters/04/variable-scope/)  
**Chapter topics:** [Chapter 4 topic index]({{ site.baseurl }}/chapters/04/)  
**Next:** [If/else and switch logic]({{ site.baseurl }}/chapters/04/if-else-and-switch/)
