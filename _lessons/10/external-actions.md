---
title: "External actions and safe queries"
layout: lesson
---

Some external functions change the game, while others only report information. It is useful to plan for these two roles before binding functions.

### Actions can change game state

Actions include playing a sound, awarding points, or opening a door in the game. For example:

```ink
EXTERNAL play_sound(sound_name)
EXTERNAL award_points(amount)

~ play_sound("chest_open")
~ award_points(10)
```

The host implements each action. These functions have side effects: calling them changes something outside the story.

### Queries return information

A query checks the game without changing it:

```ink
EXTERNAL has_item(item_name)

{has_item("brass_key"):
    You unlock the chest.
- else:
    The lock stays shut.
}
```

The host can return `true` or `false`. A query should be safe to run more than once and should not change game state.

### Be careful with lookahead

Ink may look ahead through content while it works out how lines fit together, including when glue is used. A side-effecting external function should not run during that lookahead. In the C# Ink runtime, external functions default to not being lookahead-safe.

Only mark a function as lookahead-safe when it is a pure query or calculation: it must be harmless to run more than once and must not change game state. Leave actions such as playing sounds or awarding points unsafe for lookahead. If your integration exposes a `lookaheadSafe` option, use it only for functions that meet those conditions.

### Check every binding

If ink calls an external function that has not been bound, the story cannot complete that call. Check that the host binds every external name with compatible parameters and return values before the story reaches it. When testing, exercise each path that can call an external function, not only the first story passage.

## What the player sees

The player sees the result of an action or query, not the binding itself. A query can choose which story text appears; an action can cause the game to respond outside the text flow.

## When to use this

Separate actions from queries in your design and naming. Keep queries repeatable and side-effect-free, and use actions only where the story flow intends a change in the game.

## Lesson navigation

**Previous:** [Passing data between ink and the runtime]({{ site.baseurl }}/chapters/10/passing-data/)<br>
**Chapter topics:** [Chapter 10 topic index]({{ site.baseurl }}/chapters/10/)<br>
**Next:** [External function practice]({{ site.baseurl }}/chapters/10/practice/)
