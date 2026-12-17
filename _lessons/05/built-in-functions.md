---
title: "Built-in functions"
layout: lesson
---

Ink includes built-in functions for common operations and questions about story state. You can use them without defining them yourself.

### Random values

`RANDOM(min, max)` returns a random whole number from `min` through `max`, including both ends. `SEED_RANDOM(seed)` sets the random sequence. Giving the story the same seed produces the same sequence of random results, which is useful while testing.

#### Code Example 5.2: Rolling a die

```ink
~ SEED_RANDOM(17)
~ temp roll = RANDOM(1, 6)

You rolled {roll}.
```

While the seed stays the same and the story follows the same sequence of random calls, the roll will be repeatable. Remove or change the seed when you want to test different outcomes.

### Queries about story state

These built-ins help you use the story's progress in conditional logic:

| Built-in | What it returns |
| --- | --- |
| `TURNS()` | The number of game turns since the story began. |
| `TURNS_SINCE(-> target)` | The number of player inputs since a knot or stitch was last visited. It returns `0` if it was seen in the current chunk and `-1` if it has never been seen. |
| `CHOICE_COUNT()` | The number of choices created so far in the current chunk. |

`TURNS_SINCE` takes a divert target, written with the `->` arrow. The example uses it to distinguish a first visit to the library from a later return. It also uses `CHOICE_COUNT()` to limit the number of optional topics shown.

#### Code Example 5.3: Using story-state queries

```ink
-> Town_Square

=== Town_Square ===
Turn {TURNS()}.

{TURNS_SINCE(-> Library) == -1:
    You have not visited the library yet.
}

+ {CHOICE_COUNT() < 2} [Visit the library] -> Library
+ {CHOICE_COUNT() < 2} [Ask the guard] -> Guard
+ {CHOICE_COUNT() < 2} [Visit the fountain] -> Fountain
* [Leave town] -> END

=== Library ===
You look through the old books.
-> Town_Square

=== Guard ===
The guard points toward the road.
-> Town_Square

=== Fountain ===
Coins glint beneath the water.
-> Town_Square
```

The three topic choices share a limit: no more than two are shown in one turn. The final choice remains available so the player can leave. The turn queries let you make later scenes react to how the player has explored.

### List functions

For `LIST` values, Ink also provides list-specific built-ins such as `LIST_COUNT()` and `LIST_RANDOM()`. These are useful when you work with Ink lists.

## What the player sees

The random number in the first example falls between 1 and 6. With the same seed and the same sequence of random calls, it can be reproduced while you test. The query functions let you base story text and choices on how the player has moved through the story.

## When to use this

Use built-in functions when your story needs a common operation or information about the current playthrough. They save you from writing that logic yourself.

## Lesson navigation

**Previous:** [Functions]({{ site.baseurl }}/chapters/05/functions/)<br>
**Chapter topics:** [Chapter 5 topic index]({{ site.baseurl }}/chapters/05/)<br>
**Next:** [Parameterized knots]({{ site.baseurl }}/chapters/05/parameterized-knots/)
