---
title: "Parameterized knots"
layout: lesson
---

Knots can accept parameters. This lets one knot present different content based on the values passed to it. Unlike a function, a regular knot is part of the story's flow: it can show prose and choices and can divert elsewhere.

When a parameterized knot is used as a tunnel, its ending `->->` returns the flow to the point after the tunnel call. This is helpful for reusable passages that add story text and then let the caller continue.

#### Code Example 5.4: Reusing a parameterized knot

```ink
-> Describe_Item("key", "brass") -> DONE

=== Describe_Item(item, material) ===
You turn the {material} {item} over in your hand.
->->
```

The knot receives `"key"` as `item` and `"brass"` as `material`. You can call it again with different arguments to reuse the same passage for another item. Parameters are useful when the story needs to reuse narrative structure; functions are a better fit when the story needs to calculate and return a value.

> **Tip** If you need the passage to make a choice or send the player to a different location, use a knot. If you need a value for an inline expression or calculation, use a function.

## What the player sees

The tunnel displays a sentence using the two supplied values, then returns to the divert after the call. Calling the same knot with different arguments changes the details without duplicating the passage.

## When to use this

Use a parameterized knot when several story paths need to reuse a passage with different details. Use a tunnel when the story should return to the point that called that passage.

## Lesson navigation

**Previous:** [Built-in functions]({{ site.baseurl }}/chapters/05/built-in-functions/)<br>
**Chapter topics:** [Chapter 5 topic index]({{ site.baseurl }}/chapters/05/)<br>
**Next:** [Practice]({{ site.baseurl }}/chapters/05/practice/)
