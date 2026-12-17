---
title: "Tunnels"
layout: lesson
---

A tunnel lets the story divert to a knot or stitch, run its content, and then return to the point where it was called. This is useful when you want to reuse a passage without writing a separate divert path back from every place that uses it.

To return from a tunnel, end the called knot with two divert arrows: `->->`.

### Code Example 6.1: Calling tunnels in sequence

```ink
-> Show_Day -> Show_Time -> DONE

=== Show_Day ===
Today is {~Monday|Tuesday|Wednesday|Thursday|Friday|Saturday|Sunday}
->->

=== Show_Time ===
It is {~1|2|3|4|5|6|7|8|9|10|11|12} {~am|pm}
->->
```

The story calls `Show_Day`, returns, then calls `Show_Time` and returns again before reaching `DONE`. Each helper knot can be reused wherever the story needs to show that information.

### Nested tunnels

You can call tunnels from within another tunnel. Each inner tunnel returns to its caller, and the outer tunnel returns when it reaches its own `->->`.

#### Code Example 6.2: Nesting tunnels

```ink
-> One -> Two -> Three -> Four -> Five -> Six -> DONE

=== One ===
It <>
->->

=== Two ===
starts <>
->->

=== Three ===
with <>
->->

=== Four ===
one <>
->->

=== Five ===
thing.
->->

=== Six ===
-> SixOne -> SixTwo -> SixThree -> SixFour ->->

= SixOne
I <>
->->

= SixTwo
don't <>
->->

= SixThree
know <>
->->

= SixFour
why.
->->
```

Each of the first five knots adds a word and returns. `Six` then calls four stitches as nested tunnels. The `<>` glue joins the words from each section.

The story produces:

```
It starts with one thing.

I don't know why.
```

## What the player sees

The player sees the combined story text, not the diverts that move between the tunnel knots. The flow returns after each helper section and continues at the next divert.

## When to use this

Use a tunnel for a reusable passage that should run and then return to its caller. For a passage that should permanently move the story elsewhere, use a regular divert instead.

## Lesson navigation

**Chapter topics:** [Chapter 6 topic index]({{ site.baseurl }}/chapters/06/)<br>
**Next:** [Threads]({{ site.baseurl }}/chapters/06/threads/)
