---
title: "Once-only alternatives"
layout: lesson
---

## Once-Only Alternatives

Instead of cycling through text indefinitely, ink also provides a **once-only** alternative that runs through its entries and then shows nothing. It only displays its elements "once."

Once-only alternatives start with the exclamation point, `!`.

> **Warning** Once-only alternatives become invisible after their last element is shown. Make sure this is the behavior you want, or use sequences (which repeat the last element) instead.

### Code Example 3.4: Once-Only

```ink
-> Confrontation

== Confrontation ==
+ [Demand they leave]
    {!"I don't want you around"|"You need to leave"|"Get out"}, I said.
    -> Confrontation
```

The dialogue escalates with each encounter, but after the third time, nothing appears—representing the character has said all they need to say.

### Interactive Example 3.4: Once-Only

{% include ink-player.html
   story="chapter03/once-only"
   title="Example: Once-Only"
   height="400px"
%}

---

## What the player sees

A once-only alternative shows each element once. After its final element has appeared, later encounters produce no text.

## When to use this

Use once-only alternatives for dialogue or events that should be exhausted rather than repeated.

## Lesson navigation

**Previous:** [Cycles]({{ site.baseurl }}/chapters/03/cycles/)  
**Chapter topics:** [Chapter 3 topic index]({{ site.baseurl }}/chapters/03/)  
**Next:** [Shuffles]({{ site.baseurl }}/chapters/03/shuffles/)
