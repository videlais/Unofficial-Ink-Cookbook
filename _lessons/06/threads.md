---
title: "Threads"
layout: lesson
---

Threads use the divert arrow pointing left, `<-`, to bring content from separate knots together in a flow. They help keep sections of a story organized while gathering them at a shared knot.

### Code Example 6.3: Threading choices

```ink
This is a thread example:
<- FirstChoice
<- SecondChoice
<- ThirdChoice

=== FirstChoice ===
* Pick me!
-> CollectChoices

=== SecondChoice ===
* No, pick me!
-> CollectChoices

=== ThirdChoice ===
* No, this one! Me!
-> CollectChoices

=== CollectChoices ===
All of the above knots are collected (threaded together) and end up here!
-> DONE
```

The three thread diverts point to separate knots. Each knot leads to `CollectChoices`, where the story continues.

### Combining content

Threads can bring story text together as well as choices.

#### Code Example 6.4: Threading story text

```ink
This is a thread example:
<- FirstChoice
<- SecondChoice
<- ThirdChoice

=== FirstChoice ===
Show this thing!
-> CollectChoices

=== SecondChoice ===
Show this!
-> CollectChoices

=== ThirdChoice ===
Now show me!
-> CollectChoices

=== CollectChoices ===
-> DONE
```

The story keeps each sentence in its own knot, then brings the thread flow to the shared `CollectChoices` knot.

### Using threads instead of tunnels

The day-and-time example from the [tunnels lesson]({{ site.baseurl }}/chapters/06/tunnels/) can also be written with threads:

#### Code Example 6.5: Threading reusable content

```ink
<- Show_Day
<- Show_Time

=== Show_Day ===
Today is {~Monday|Tuesday|Wednesday|Thursday|Friday|Saturday|Sunday}
-> Update

=== Show_Time ===
It is {~1|2|3|4|5|6|7|8|9|10|11|12} {~am|pm}
-> Update

=== Update ===
-> DONE
```

Both approaches organize the content into separate knots. Tunnels return to the calling point after each section, while threads bring each section to the same update point.

## What the player sees

The player sees the content from the threaded knots and then reaches the shared destination. The thread diverts themselves do not appear in the story text.

## When to use this

Use threads when separate knots should contribute content to a shared destination. Use tunnels when each section should return to the point that called it before the story continues.

## Lesson navigation

**Previous:** [Tunnels]({{ site.baseurl }}/chapters/06/tunnels/)<br>
**Chapter topics:** [Chapter 6 topic index]({{ site.baseurl }}/chapters/06/)<br>
**Next:** [Tunnels and threads practice]({{ site.baseurl }}/chapters/06/practice/)
