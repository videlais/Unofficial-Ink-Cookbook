---
title: "Switch-style logic"
layout: lesson
---

Ink can compare one value against several exact cases in a switch-style conditional block. The variable appears after `{`, each case begins with `-`, and `- else:` provides a default.

### Code Example 5.3: Describing a room

```ink
VAR currentRoom = "cellar"

{currentRoom:
    - "kitchen":
        You are in the kitchen. Fresh bread is cooling on the table.
    - "bedroom":
        You are in the bedroom. A soft bed sits by the window.
    - "cellar":
        You are in the cellar. The air is damp and cold.
    - else:
        You are somewhere else in the house.
}
```

The player sees:

```
You are in the cellar. The air is damp and cold.
```

Cases are checked against the value of `currentRoom`. If no case matches, the default text appears. The same pattern works with numbers, such as a score, a chapter number, or a character's state.

## What the player sees

Because `currentRoom` is `"cellar"`, only the cellar description is shown.

## When to use this

Use a switch-style block when one variable can have several known values and each value needs its own response. Use if/else when you are testing ranges or combining different conditions.

## Lesson navigation

**Previous:** [If/else logic]({{ site.baseurl }}/chapters/05/if-else-logic/)  
**Chapter topics:** [Chapter 5 topic index]({{ site.baseurl }}/chapters/05/)  
**Next:** [Knot visit counts]({{ site.baseurl }}/chapters/05/knot-visit-counts/)
