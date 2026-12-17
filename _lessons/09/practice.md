---
title: "Tag practice"
layout: lesson
---

## Try It

Add metadata to this small dialogue scene:

```ink
# title: The Lantern Market

-> Market

=== Market ===
# location: town_square
# music: market_theme.ogg

Mira: Welcome to the market. # speaker: Mira # expression: happy # portrait: portraits/mira_happy.png

* [Ask about the lanterns # topic: lanterns] -> Lanterns
* [Say goodbye # topic: farewell] -> END

=== Lanterns ===
Mira: Each lantern carries a wish. # speaker: Mira # expression: thoughtful # voice: audio/mira/lanterns_01.ogg # style: quiet
-> END
```

Extend the story with these objectives:

1. Add a second character with a distinct `speaker` value.
2. Give that character at least two lines with different `expression` and `portrait` tags.
3. Add a knot tag for the scene's location or music.
4. Add a tag to each choice that describes its topic or action.
5. Decide how your game will use each tag key and what it should do if a value is missing.

## Testing your story

- Confirm that tags do not appear in the player's dialogue.
- Check that each line's tags describe the intended line.
- Check that knot tags describe the whole scene and choice tags describe the intended option.
- Use the tag-reading API provided by your runtime integration to inspect the values.
- Test missing, misspelled, and unknown tag keys in your game-side handling.

## Lesson navigation

**Previous:** [Reading tags in a game runtime]({{ site.baseurl }}/chapters/09/runtime-tags/)<br>
**Chapter topics:** [Chapter 9 topic index]({{ site.baseurl }}/chapters/09/)
