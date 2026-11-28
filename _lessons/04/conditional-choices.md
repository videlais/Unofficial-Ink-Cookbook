---
title: "Conditional choices"
layout: lesson
---

### Conditional Choices

Conditionals can control which choices appear to the player. This creates dynamic choice menus that respond to story state.

> **Tip:** Conditional choices are perfect for creating progression systems where new options unlock based on player actions or variable values.

#### Code Example 4.16: Conditional Choices

```ink
VAR hasKey = false
VAR knowsPassword = false
VAR gold = 30

-> Castle

=== Castle ===
You stand before the castle gate.

+ {hasKey} [Use the key to unlock the gate]
    You unlock the gate with the key.
    -> Inside
+ {knowsPassword} [Speak the password]
    The guard nods and opens the gate.
    -> Inside
+ {gold >= 50} [Bribe the guard (50 gold)]
    ~ gold -= 50
    The guard pockets the coins and looks away.
    -> Inside
+ [Try to sneak in]
    The guards catch you. Try a different approach!
    -> Castle

=== Inside ===
You've made it inside the castle!
-> DONE
```

#### Interactive Example 4.16

{% include ink-player.html storyPath="chapter04/conditional-choices.json" height="450px" %}

> **Warning:** Make sure players always have at least one choice available. If all choices are conditional, include a fallback option that's always accessible.

## What the player sees

With the initial values shown, only “Try to sneak in” is available: the key, password, and 50-gold conditions are false. After those values change, their choices can appear.

## When to use this

Use conditional choices to make options respond to the player’s state, and keep an unconditional fallback so the player is not left without a choice.

#### Objective 3: Implement Boolean Logic

Use the [Chapter 4 starter story]({{ site.baseurl }}/chapters/04/practice/) for this exercise.

Expand the story to include at least two boolean variables (like `hasMap`, `hasWeapon`, or `knowsSecret`). Create encounters in the `Explore` knot where these booleans can be set to `true` based on player choices. Then, use conditional choices in `MainHub` or `Explore` to show different options based on these boolean values—for example, a choice to "Use the map" only appears if `hasMap` is true.

## Lesson navigation

**Previous:** [Knot visit counts]({{ site.baseurl }}/chapters/04/knot-visit-counts/)  
**Chapter topics:** [Chapter 4 topic index]({{ site.baseurl }}/chapters/04/)  
**Next:** [Alternatives with variables]({{ site.baseurl }}/chapters/04/alternatives-and-variables/)
