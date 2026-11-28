---
title: "Comparison operators"
layout: lesson
---

Comparison operators test the relationship between values. A comparison produces a Boolean result: `true` or `false`.

| Operator | Meaning |
| --- | --- |
| `<` | Less than |
| `>` | Greater than |
| `<=` | Less than or equal to |
| `>=` | Greater than or equal to |
| `==` | Equal to |
| `!=` | Not equal to |
| `&&` | Both conditions are true |
| `||` | At least one condition is true |
| `not` | Reverses a Boolean condition |

### Code Example 5.1: Combining comparisons

```ink
VAR gold = 50
VAR hasKey = false
VAR response = "The answer is yes."

You have {gold} gold coins.
{gold >= 50 && not hasKey:
    You have enough gold, but you still need a key.
}
{gold < 20 || hasKey:
    The shortcut is available.
- else:
    The shortcut is still closed.
}
{response ? "yes":The response contains "yes".}
```

The player sees:

```
You have 50 gold coins.
You have enough gold, but you still need a key.
The shortcut is still closed.
The response contains "yes".
```

`&&` requires both tests to be true. `||` requires at least one. The `?` operator in the last line checks whether the right-hand string appears inside the left-hand string.

## What the player sees

With `gold` set to `50` and `hasKey` set to `false`, the first combined test succeeds and the second fails. The `else` text appears for the second test.

## When to use this

Use comparisons when story text or choices should depend on values such as health, inventory flags, a player's answer, or a knot's visit count.

## Lesson navigation

**Chapter topics:** [Chapter 5 topic index]({{ site.baseurl }}/chapters/05/)  
**Next:** [If/else logic]({{ site.baseurl }}/chapters/05/if-else-logic/)
