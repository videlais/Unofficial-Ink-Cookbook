---
title: "Loops and sticky choices"
layout: lesson
---

## Loops with Knots

A loop can be created when one or more knots divert back to themselves.

> **Important** Loops are powerful but dangerous. Every loop needs an exit condition—a way for the player to break out and continue the story. Without an exit, you create an infinite loop that traps the player.

### Code Example 2.4: Creating loops

```ink
-> Next
== Next ==
* [This is next!]
  -> Next
```

### Interactive Example 2.4: Creating Loops

{% include ink-player.html
   story="chapter02/loops"
   title="Example: Creating Loops"
   height="350px"
%}

> **Note** Despite Example 2.4 seemingly looping back internally, the choice will disappear after its first usage.

When we introduce loops using diverts and knots, we can see a new issue. In *Example 2.4*, there is a loop, but there is also a problem: the choice is gone!

## Using Choices and Sticky Choices

Every choice in a weave is considered used up when it chosen. This makes story traversal, the movement across weaves, unique for a player.

There are also cases where we might want to "add back" a choice to a weave to help us in contexts where looping might happen. For those cases, ink has the concept of a **sticky choice**.

Normally, we use the asterisk, `*`, to create a choice from a line. We can also use the plus symbol, `+`, to create a choice. If used, it "adds back" the choice to the current weave after it has been chosen by a player.

> **Important** Regular choices (`*`) disappear after being selected. Sticky choices (`+`) remain available and can be selected multiple times. This distinction is crucial when designing loops and explorable spaces.

### Code Example 2.5: Sticky Loops

```ink
-> Next
== Next ==
+ [This is next!]
  -> Next
```

### Interactive Example 2.5: Sticky Loops

{% include ink-player.html
   story="chapter02/sticky"
   title="Example: Sticky Loops"
   height="350px"
%}

In the updated version of the previous *Example 2.4* in *Example 2.5*, the use of the sticky choice allows a player to continue to choose the same option, looping the story back to the same point.

When using loops, we need to be careful of accidentally creating an infinite loop.

## Avoiding Infinite Looping

When using knots and diverts to create a looping structure, it is important to include a choice to break the loop or divert to another knot in the story.

> **Warning** An infinite loop occurs when the story keeps cycling through the same content with no way to progress. Always test your loops to ensure players have a clear path forward.

Let's examine a longer example.

### Code Example 2.6: Longer Loops

```ink
Assassin! You watch the woman as she inches closer to you. As you move the candle to get a better look, her sword reflects its light back to you.

-> Escape

== Escape ==
* [Try to fight her]
    You know there is no way you can win against her. You are just a monk and barely trained
    -> Escape
* [Run the other way]
    This seems like the best option. You take off running.
    -> DONE
* [Throw your candle at her]
    If you throw your candle, it could go out and you can barely see as it is.
    -> Escape
```

### Interactive Example 2.6: Longer Loops

{% include ink-player.html
   story="chapter02/longer"
   title="Example: Longer Loops"
   height="350px"
%}

In *Example 2.6*, the choices are removed from the weave as they are chosen by the player. For two of the choices, they loop back to the same knot. If the player chooses the solution, "Run the other way", they are finally able to escape.

In this case, an infinite loop is prevented by guiding the player to the choice to progress the story while also creating suspense.

It is also possible to combine sticky and normal choices to allow some branches to loop while also providing an escape from an infinite loop.

Let's consider a different approach to the previous pattern using sticky choices:

### Code Example 2.7: Island Adventures

```ink
You awake on the shore. As the waves lap at you, your memory tries to fill itself back in from the night before and how you came to be here. There was a storm, yes. A mighty storm. And then... well, you are not as sure. Something about a storm, for sure.

-> Explore_the_Island

=== Explore_the_Island ===
+ [Drink Water]
    You drink some water from a stream in the forest.
    -> Explore_the_Island
+ [Hunt for Food]
    You find some small berries and roots.
    -> Explore_the_Island
* [Try to Sleep]
    You try to find a good place to take a nap. As you sleep, your mind fills in the pieces. There was a storm, yes, but before that there was a murder.

    You remember two shots ringing out during the rain. There was screaming.

    You wake up with the sun bearing down on you. Time has passed. You dust yourself off and try to make a fire before it gets too dark.
    -> DONE
```

### Interactive Example 2.7: Island Adventures

{% include ink-player.html
   story="chapter02/island"
   title="Example: Island Adventues"
   height="350px"
%}

In a similar approach to how *Example 2.6* used normal choices to eventually "force" the player to choose to leave the loop, *Example 2.7* provides sticky choices to allow them to stay longer. In this example, the use of sticky choices prolongs the loop while the single normal choice breaks it.

## What the player sees

Execution trace: a player selects a choice in a knot; its `->` returns to the knot; a regular `*` choice is then unavailable, while a sticky `+` choice remains. In Example 2.6, “Run the other way” diverts to `DONE` and provides the exit.

## When to use this

Use regular choices for one-time actions and sticky choices for repeatable actions in a loop. Always include a visible way to leave.

## Lesson navigation

**Previous:** [DONE and END]({{ site.baseurl }}/chapters/02/done-and-end/)  
**Chapter topics:** [Chapter 2 topic index]({{ site.baseurl }}/chapters/02/)  
**Next:** [Stitches and visitable locations]({{ site.baseurl }}/chapters/02/stitches/)
