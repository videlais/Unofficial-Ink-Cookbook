---
title: "Advanced and nested alternatives"
layout: lesson
---

## Advanced Shuffles

The keyword `shuffle` can be combined with `once` and `stopping` to create more sophisticated randomization patterns.

### Shuffle Once

When paired with the keyword `once`, shuffle picks a random element once and then shows nothing on additional encounters.

> **Tip** Shuffle once is perfect for random events that should only happen one time, like drawing a card from a deck that you won't return.

### Code Example 3.10: Shuffle Once

```ink
{shuffle once:
  - King of Diamonds.
  - King of Spades.
  - King of Hearts
  - King of Clubs
}
```

### Shuffle Stopping

Using `shuffle` and `stopping` together shows a random element (excluding the last one) until all others have been used, then only shows the last element.

> **Note** Shuffle stopping is useful when you want random variety but need to ensure a specific final outcome occurs after all other options are exhausted.

### Code Example 3.11: Shuffle Stopping

```ink
{shuffle stopping:
  - King of Diamonds.
  - King of Spades.
  - King of Hearts
  - King of Clubs
  - (No more kings.)
}
```

---

## Advanced Alternatives

The power of alternatives extends beyond simple text variation. You can use them in sophisticated ways to create dynamic, responsive narratives.

### Blank Elements

Alternatives can contain blank elements—empty entries that show nothing. This allows you to delay content until a certain number of encounters.

> **Important** Blank elements in alternatives act as "silent" encounters. They count toward the alternative's progression but display nothing, allowing you to create timed reveals.

### Code Example 3.12: Blank Elements

```ink
-> Check

== Check ==
+ [Check everything]
    {!||A light suddenly came on by itself!}
    -> Check
```

In this example:
- **First encounter:** Nothing (blank element)
- **Second encounter:** Nothing (blank element)
- **Third encounter:** "A light suddenly came on by itself!"

This creates suspense—the player checks the room twice with nothing happening, then on the third check, something occurs!

### Interactive Example 3.12: Blank Elements

{% include ink-player.html
   story="chapter03/blank-elements"
   title="Example: Blank Elements"
   height="400px"
%}

### Nested Alternatives

Alternatives can be nested inside other alternatives to create complex variation patterns.

> **Tip** Nested alternatives allow you to combine different types—like a shuffle containing sequences, or a cycle containing shuffles—for rich, varied content.

### Code Example 3.13: Nested Alternatives

```ink
The {~vampire {~runs|flies}|zombie {~scrambles|crawls}} toward you.
```

This creates multiple layers of randomization:

1. **Outer shuffle:** Randomly picks between "vampire" or "zombie"
2. **Inner shuffles:** If vampire, randomly picks "runs" or "flies"; if zombie, randomly picks "scrambles" or "crawls"

Possible outputs:
- "The vampire runs toward you."
- "The vampire flies toward you."
- "The zombie scrambles toward you."
- "The zombie crawls toward you."

### Alternatives and Diverts

Since alternatives can contain any ink content, they can include diverts to create randomized story paths.

> **Warning** Using diverts in alternatives creates branching based on randomness or repetition. Make sure each possible path makes narrative sense!

### Code Example 3.14: Alternatives with Diverts

```ink
I awake on the shore. I am attacked by a <>

{~->Shark|->Crab}

== Shark ==
shark!
-> DONE

== Crab ==
crab!
-> DONE
```

**Reminder:** The `<>` is glue, making the next line flow together with the previous text.

This randomly diverts to either the Shark or Crab knot, creating different encounters each playthrough.

### Interactive Example 3.14: Alternatives with Diverts

{% include ink-player.html
   story="chapter03/alternatives-diverts"
   title="Example: Alternatives with Diverts"
   height="400px"
%}

---

## Choice Text and Alternatives

Alternatives can be used within choice text to vary what players see each time they encounter the same choice.

> **Tip** To avoid the alternative being interpreted as a conditional (which we'll learn about in later chapters), include some text before the alternative in the choice.

### Code Example 3.15: Alternatives in Choices

```ink
-> GreetShoppers

== GreetShoppers ==
+ Hello. {&Hey there!|Welcome!|Have a good time!}
    -> GreetShoppers
```

Each time the player makes this choice, they see "Hello." followed by a different cycling greeting.

### Interactive Example 3.15: Alternatives in Choices

{% include ink-player.html
   story="chapter03/alternatives-choices"
   title="Example: Alternatives in Choices"
   height="400px"
%}

---

## What the player sees

Worked trace: `{!||A light suddenly came on by itself!}` produces no text on encounters one and two, the reveal on encounter three, then no text after the once-only list is exhausted. For `{shuffle stopping: ...}`, the shuffled entries can appear in different orders, but the final entry is reserved for the end.

For example, one possible run of the `shuffle stopping` code is:

| Encounter | Output |
| --- | --- |
| 1 | King of Hearts |
| 2 | King of Diamonds |
| 3 | King of Clubs |
| 4 | King of Spades |
| 5 | (No more kings.) |

This is only one possible order. The first four entries can be shuffled differently on another run, while the final entry remains last. With `shuffle once`, the first encounter shows one randomly selected entry and later encounters show nothing.

## When to use this

Use blank entries to delay a reveal, nested alternatives to combine variation, and shuffle variants when random order better fits the story than predictable progression.

## Lesson navigation

**Previous:** [Multi-line alternatives]({{ site.baseurl }}/chapters/03/multiline-alternatives/)  
**Chapter topics:** [Chapter 3 topic index]({{ site.baseurl }}/chapters/03/)
  
**Next:** [Displaying values and data types]({{ site.baseurl }}/chapters/04/data-types-and-values/)
