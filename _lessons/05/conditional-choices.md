---
title: "Conditional choices"
layout: lesson
---

Add a condition between the choice marker and its text to show that choice only when the condition is true. Combine tests with `&&` when every condition must be true, or `||` when any one of them is enough.

### Code Example 5.5: Unlocking a vault

```ink
VAR hasKey = false
VAR knowsCode = false

-> Entrance

=== Entrance ===
The vault door has a keyhole and a number pad.

* {hasKey && knowsCode} [Unlock the vault]
    The lock clicks open.
    -> Vault
* {hasKey || knowsCode} [Try the lock]
    One part of the lock responds, but the vault stays shut.
    -> Entrance
* {not hasKey} [Search the desk]
    ~ hasKey = true
    You find a key.
    -> Entrance
* {not knowsCode} [Read the note]
    ~ knowsCode = true
    The note gives you the code.
    -> Entrance
* [Leave]
    You step away from the vault.
    -> END

=== Vault ===
Inside, you find a collection of old maps.
-> END
```

At the start, the player sees “Search the desk,” “Read the note,” and “Leave.” After finding either the key or the code, “Try the lock” becomes available. The vault opens only after both values become true.

## What the player sees

Choices whose conditions are false are hidden. The unconditional “Leave” option remains available, so the player is never left without a choice.

## When to use this

Use conditional choices to make menus respond to the player's progress, inventory, or previous decisions. Keep at least one available option in each choice group.

## Lesson navigation

**Previous:** [Knot visit counts]({{ site.baseurl }}/chapters/05/knot-visit-counts/)  
**Chapter topics:** [Chapter 5 topic index]({{ site.baseurl }}/chapters/05/)  
**Next:** [Alternatives with variables]({{ site.baseurl }}/chapters/05/alternatives-with-variables/)
