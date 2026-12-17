---
title: "Gathering points"
layout: lesson
---

## Gathering Points

As we add more weaves to our code, we risk having multiple branches with their own branches with their own branches. This can quickly become too complex to easily understand!

In ink, we can "collapse" a weave back down to a point. We call this a **gathering point**.

> **Warning** In narrative design, we use the term *combinatorial explosion* to describe how branches can lead to more and more branches, creating seemingly endless choices for a player to consider and designer to implement. We seek to avoid this problem through "collapsing" branching paths and controlling possibilities.

When a hyphen, `-`, is on a line following a weave, all choices within the weave "gather" to that point.

### Code Example 1.9: Using Gathering Points

```ink
The emperor stands before you.

"Pick your reward," he states, motioning to servants to bring treasures into the room.

* [Jewels]
* [Gold]
* [Swords]
-

The emperor nods. "Very good. Now take your treasure and leave."
```

### Interactive Example 1.9: Using Gathering Points

{% include ink-player.html
   story="chapter01/emperor"
   title="Example: Using Gathering Points"
   height="350px"
%}

Each level of a weave can use its own gathering point. This can be important to allow complex structures to "bottleneck" as choices would otherwise branch outward.

> **Note** The term *branch and bottleneck* is often used to describe a common narrative pattern where a player is given multiple choices or paths collapsing to the same point or outcome. The end result of making any choice in the set (*weave* in ink) is the same "bottleneck."
>
> This allows players to *choose* how they want to approach an encounter or situation while also reducing the overall complexity of what a writer or programmer needs to create.

For each "level" of a weave, we need the same number of hyphens. For example, if there are two asterisks, `**`, two hyphens, `--`, would be needed to gather the level.

### Code Example 1.10: Multi-Level Gathering Points

```ink
You enter a mysterious shop.

* Browse the weapons
    ** [Pick up a sword]
        The sword feels heavy in your hand.
    ** [Pick up a bow]
        The bow is beautifully carved.
    --
    The shopkeeper nods approvingly at your selection.
    
* Browse the potions
    ** [Red potion]
        It smells of cinnamon.
    ** [Blue potion]
        It glows faintly.
    --
    "Careful with those," warns the shopkeeper.
    
-

"Will you be purchasing today?" asks the shopkeeper.

* "Yes, I'll take it."
* "No, just looking."
-

You leave the shop.
```

In this example:

- The double hyphen (`--`) gathers the weapon sub-choices and the potion sub-choices separately.
- The single hyphen (`-`) gathers the main shop browsing choices together.
- Another single hyphen (`-`) gathers the final purchase decision.

This creates a structure where different branches can converge at different points, giving you fine control over your narrative flow.

### Interactive Example 1.10: Multi-Level Gathering Points

{% include ink-player.html
   story="chapter01/multi-gather"
   title="Example: Multi-Level Gathering Points"
   height="450px"
%}

> **Important** Each level of weave (marked by the number of asterisks) has its own corresponding level of gathering point (marked by the same number of hyphens). A `**` choice gathers at `--`, while a `*` choice gathers at `-`.

As our stories become more complex, we often want to add notes for ourselves and others. To help us with this, ink has an important concept named **comments**.

## What the player sees

After a player selects a reward or a nested shop option, flow reaches the matching gather point and continues with the shared text that follows it.

## When to use this

Use a gather point when several branches should converge on the same later passage instead of repeating it in each branch.

## Lesson navigation

**Previous:** [Weaves]({{ site.baseurl }}/chapters/01/weaves/)  
**Chapter topics:** [Chapter 1 topic index]({{ site.baseurl }}/chapters/01/)  
**Next:** [Comments]({{ site.baseurl }}/chapters/01/comments/)
