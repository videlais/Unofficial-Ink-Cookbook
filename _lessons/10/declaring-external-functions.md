---
title: "Declaring external functions"
layout: lesson
---

An external function is implemented outside ink, usually in the game or runtime that runs the story. In ink, declare it with `EXTERNAL` at the top level of a file, outside knots:

```ink
EXTERNAL play_sound(sound_name)
EXTERNAL has_item(item_name)

-> Room

=== Room ===
~ play_sound("door_open")

{has_item("brass_key"):
    The key fits the lock.
- else:
    The lock will not turn.
}
-> END
```

The declaration gives ink a function name and its parameters. The story calls `play_sound` as an action and uses the result of `has_item` as a condition.

### Bind the functions in the host

The host runtime must connect each declared name to a function with compatible inputs and output. In the C# Ink runtime, a Unity game might bind them like this:

```csharp
story.BindExternalFunction("play_sound", (string soundName) =>
{
    audio.Play(soundName);
});

story.BindExternalFunction("has_item", (string itemName) =>
{
    return inventory.Contains(itemName);
});
```

Here, `audio`, `inventory`, and their methods are examples from the game code; they are not part of ink. Bind external functions before the story reaches a call to them. Other runtimes use their own APIs, but the same connection is needed: the ink declaration and host binding must agree.

Ink's `EXTERNAL` declaration does not list parameter or return types. The host binding determines those types. Common values passed between ink and a host include numbers, booleans, and strings; make sure the values in your story match what the binding expects.

## What the player sees

The `play_sound` call does not add text to the story. The host code plays the sound. The boolean returned from `has_item` controls which line ink produces.

## When to use this

Use an external function when the story needs to ask the game to perform an action or provide information that belongs to the host, such as checking inventory or triggering audio.

## Lesson navigation

**Chapter topics:** [Chapter 10 topic index]({{ site.baseurl }}/chapters/10/)<br>
**Next:** [Passing data between ink and the runtime]({{ site.baseurl }}/chapters/10/passing-data/)
