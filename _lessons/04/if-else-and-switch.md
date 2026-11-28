---
title: "If/else and switch logic"
layout: lesson
---

### If-Else Logic

The most common conditional pattern is if-else logic: if a condition is true, do one thing; otherwise (else), do another.

> **Important:** In multi-line conditional blocks, the first test must immediately follow the opening curly bracket `{`, then alternatives use `- else:`.

#### Code Example 4.13: If-Else Statements

```ink
VAR health = 75

{health > 50:
    You're feeling healthy and strong.
- else:
    You're wounded and weakened.
}

{health >= 100:
    Your health is at maximum!
- health >= 50:
    Your health is good.
- health >= 25:
    Your health is low. Be careful!
- else:
    You're critically injured!
}
```

#### Interactive Example 4.13

{% include ink-player.html storyPath="chapter04/if-else.json" %}

> **Warning:** Ink evaluates conditionals from top to bottom. Place more specific conditions before general ones to ensure correct logic flow.

### Switch Statements

Ink supports switch-style logic where you test a variable against multiple specific values. This is particularly useful for state machines or menu systems.

> **Note:** In switch statements, each case uses a single hyphen `-`, and `- else:` serves as the default case when no other values match.

#### Code Example 4.14: Switch Statements

```ink
VAR currentRoom = "kitchen"

{currentRoom:
    - "kitchen":
        You're in the kitchen. The smell of fresh bread fills the air.
    - "bedroom":
        You're in the bedroom. A soft bed beckons.
    - "cellar":
        You're in the dark cellar. It's damp and cold.
    - else:
        You're somewhere else entirely.
}
```

You can also use switch statements with numbers:

```ink
VAR suspicion = 3

{suspicion:
    - 0:
        They trust you completely.
    - 1:
        They're slightly wary of you.
    - 2:
        They're slightly wary of you.
    - 3:
        They're suspicious of your motives.
    - 4:
        They're suspicious of your motives.
    - else:
        They consider you an enemy!
}
```

#### Interactive Example 4.14

{% include ink-player.html storyPath="chapter04/switch-statements.json" height="400px" %}

## What the player sees

With `health = 75`, the if/else example displays “healthy and strong” and “Your health is good.” With `currentRoom = "kitchen"`, the switch example displays the kitchen description.

## When to use this

Use if/else for ranges or ordered tests, and switch-style blocks when one value should select among several exact cases.

## Lesson navigation

**Previous:** [Comparison operators]({{ site.baseurl }}/chapters/04/comparison-operators/)  
**Chapter topics:** [Chapter 4 topic index]({{ site.baseurl }}/chapters/04/)  
**Next:** [Knot visit counts]({{ site.baseurl }}/chapters/04/knot-visit-counts/)
