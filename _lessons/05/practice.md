---
title: "Chapter 5 Practice"
layout: lesson
---

## Try It

Use this small scene to practice conditional logic:

```ink
VAR gold = 25
VAR hasKey = false
VAR room = "hall"

-> Gate

=== Gate ===
You stand before a locked gate.

+ [Check your supplies]
    You have {gold} gold. Key found: {hasKey}.
    -> Gate
* [Leave]
    You walk away from the gate.
    -> END
```

Build on it with these objectives:

1. Add a choice that appears only when the player has at least 10 gold.
2. Add a choice that requires both `hasKey` and another Boolean variable.
3. Use a switch-style block to describe `"hall"`, `"garden"`, and `"cellar"`.
4. Create an `Archive` knot and display different text on its first and later visits.
5. Select an alternative, store it in a variable, and use that value in a later condition.

## Testing your story

- Check each condition with both true and false values.
- Make sure every choice group has at least one available option.
- Confirm knot visit counts change after returning to a knot.
- Test that a saved alternative is reused consistently.

## Lesson navigation

**Previous:** [Alternatives with variables]({{ site.baseurl }}/chapters/05/alternatives-with-variables/)  
**Chapter topics:** [Chapter 5 topic index]({{ site.baseurl }}/chapters/05/)
