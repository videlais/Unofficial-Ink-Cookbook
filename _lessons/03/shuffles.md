---
title: "Shuffles"
layout: lesson
---

## Shuffles

A **shuffle** is a special type of alternative that presents elements *randomly* instead of in sequence. It picks a new, random element from the entries each time it is encountered.

Shuffles start with a tilde, `~`.

> **Important** Shuffles introduce randomness into your story. Each playthrough can be different, and the same shuffle might show the same element twice in a row—it's truly random!

### Code Example 3.5: Using Shuffles

```ink
-> Random_Day

== Random_Day ==
+ [Check the calendar]
    It was {~Monday|Tuesday|Wednesday|Thursday|Friday|Saturday|Sunday}.
    -> Random_Day
```

Unlike cycles, shuffles don't follow a predictable pattern. Each encounter randomly selects from all available elements.

### Interactive Example 3.5: Using Shuffles

{% include ink-player.html
   story="chapter03/shuffles"
   title="Example: Using Shuffles"
   height="400px"
%}

---

## What the player sees

A shuffle chooses an element at random, so its order cannot be predicted in the way a sequence or cycle can.

## When to use this

Use shuffles when you want variation without a fixed progression. Do not rely on a particular item appearing on a particular visit.

## Lesson navigation

**Previous:** [Once-only alternatives]({{ site.baseurl }}/chapters/03/once-only/)  
**Chapter topics:** [Chapter 3 topic index]({{ site.baseurl }}/chapters/03/)  
**Next:** [Multi-line alternatives]({{ site.baseurl }}/chapters/03/multiline-alternatives/)
