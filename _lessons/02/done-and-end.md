---
title: "DONE and END"
layout: lesson
---

## Using DONE and END

The special knot `END` *ends* the story. There is another special knot, `DONE`, for closing off of branches. In most cases, `END` and `DONE` will act the same.

> **Tip** Use `DONE` when you want to end a branch but might add more content later. Use `END` when you want to definitively end the entire story. While they function similarly, `DONE` signals "this branch is complete" while `END` signals "the story is over."

### Code Example 2.3: Using DONE

```ink
You find yourself at a crossroads in the forest.

* [Take the left path]
    You walk down the winding left path through dense trees. After a while, you reach a peaceful clearing with a small pond. You decide to rest here for the night.
    -> DONE

* [Take the right path]
    You follow the right path up a steep hill. At the top, you discover an abandoned watchtower. There's nothing more to explore here.
    -> DONE
```

### Interactive Example 2.3: Using DONE

{% include ink-player.html
   story="chapter02/crossroads"
   title="Example: Using DONE"
   height="350px"
%}

## Execution trace

| Player's choice | Divert | What happens next |
| --- | --- | --- |
| Take the left path | `-> DONE` | The player reaches the clearing and this branch finishes. |
| Take the right path | `-> DONE` | The player reaches the watchtower and this branch finishes. |

Both routes in this example finish a branch. If a route should return to a hub, divert to that knot instead. Use `END` when the selected route should end the entire story.

While the knots `DONE` and `END` can be helpful, if we want a non-linear or looping structures, we can re-visit knots.

## What the player sees

With `DONE`, the selected branch finishes; with `END`, the story is over. Example 2.3 uses `DONE` for both paths so the branches end without declaring that the whole story has reached its final ending.

## When to use this

Use `DONE` when a branch is complete but the larger story may continue; use `END` for a definitive story ending.

## Lesson navigation

**Previous:** [Knots and diverts]({{ site.baseurl }}/chapters/02/knots-and-diverts/)  
**Chapter topics:** [Chapter 2 topic index]({{ site.baseurl }}/chapters/02/)  
**Next:** [Loops and sticky choices]({{ site.baseurl }}/chapters/02/loops-and-sticky-choices/)
