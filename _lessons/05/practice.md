---
title: "Functions and reusable knots practice"
layout: lesson
---

## Try It

Build a small village scene with a healer and a trader. Start with this story:

```ink
VAR stamina = 6

-> Village

=== Village ===
You have {stamina} stamina.

* [Ask the healer how you look]
    The healer says you look {describe_health(stamina)}.
    -> Village
* [Inspect a potion]
    -> Describe_Item("potion", "blue") -> Village
* [Leave the village] -> END

=== function describe_health(value) ===
{
    - value >= 8:
        ~ return "well rested"
    - value >= 4:
        ~ return "a little tired"
    - else:
        ~ return "exhausted"
}

=== Describe_Item(item, color) ===
The {color} {item} smells of mint.
->->
```

Extend the story with these challenges:

- Add a function that takes a number and returns a new stamina value after resting. Use it to update `stamina`.
- Add a random event with `RANDOM()` and test it with more than one `SEED_RANDOM()` value.
- Use `TURNS()` or `TURNS_SINCE()` to make the healer's response change after the player has explored.
- Add another call to `Describe_Item` with different arguments, and confirm the same knot can describe both items.

## Testing your story

- Check the function with values from each of its conditional branches.
- Try more than one random seed and confirm that a fixed seed is repeatable.
- Test the reusable knot with different arguments.
- Check that the story can leave the village and does not get stuck in a loop.

## Lesson navigation

**Previous:** [Parameterized knots]({{ site.baseurl }}/chapters/05/parameterized-knots/)<br>
**Chapter topics:** [Chapter 5 topic index]({{ site.baseurl }}/chapters/05/)
