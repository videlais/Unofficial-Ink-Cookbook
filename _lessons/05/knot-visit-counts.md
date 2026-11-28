---
title: "Knot visit counts"
layout: lesson
---

A knot's value is its visit count. An unvisited knot has the value `0`; the value increases each time the story enters it. You can use that count to change text or unlock a choice.

### Code Example 5.4: Revisiting an archive

```ink
-> Progress

=== Progress ===
{Archive == 0:
    You have not visited the archive.
- else:
    You have visited the archive {Archive} time(s).
}

+ [Visit the archive]
    -> Archive
* {Archive >= 2} [Finish exploring]
    You have explored the archive enough.
    -> END

=== Archive ===
{Archive == 1:
    This is your first visit.
- else:
    The shelves are familiar now.
}
-> Progress
```

At first, the player has not visited the archive and sees only the visit option. After returning twice, the finish option becomes available.

## What the player sees

Entering `Archive` increments its visit count. The conditional text inside the knot distinguishes the first visit from later visits, while the choice in `Progress` checks whether the count has reached two.

## When to use this

Use knot values when a later scene should remember whether, or how often, the player visited an earlier part of the story.

## Lesson navigation

**Previous:** [Switch-style logic]({{ site.baseurl }}/chapters/05/switch-statements/)  
**Chapter topics:** [Chapter 5 topic index]({{ site.baseurl }}/chapters/05/)  
**Next:** [Conditional choices]({{ site.baseurl }}/chapters/05/conditional-choices/)
