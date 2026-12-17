---
title: "External function practice"
layout: lesson
---

## Try It

This short story calls the game to check for a key, play sounds, and award points:

```ink
EXTERNAL has_item(item_name)
EXTERNAL play_sound(sound_name)
EXTERNAL award_points(amount)

VAR points_found = 0

-> Chest

=== Chest ===
~ play_sound("chest_open")

{has_item("brass_key"):
    The key turns. The chest opens.
    ~ award_points(10)
    ~ points_found = 10
- else:
    The key does not fit. The chest stays closed.
    ~ play_sound("locked")
}

You found {points_found} points.
-> END
```

Extend the example with these objectives:

1. Bind each external function in your game runtime.
2. Make `has_item` return a boolean based on the game's inventory.
3. Make `play_sound` accept a sound name and play the matching audio.
4. Make `award_points` update the game's score.
5. Add an Ink variable for a game-owned value, such as player health, and set it from the host before the story runs.
6. Test both outcomes of `has_item` and confirm each action happens only on the intended path.

## Testing your integration

- Confirm every `EXTERNAL` declaration has a matching host binding.
- Pass the expected number and kind of arguments to each binding.
- Check that returned values have the type the ink story expects.
- Test every branch that calls an external function.
- Confirm side-effecting actions are not marked safe for lookahead.

## Lesson navigation

**Previous:** [External actions and safe queries]({{ site.baseurl }}/chapters/10/external-actions/)<br>
**Chapter topics:** [Chapter 10 topic index]({{ site.baseurl }}/chapters/10/)
