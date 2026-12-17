---
title: "Tag scopes and story chunks"
layout: lesson
---

Tags are short pieces of metadata written with `#`. Ink keeps them out of the player's main text, so your game can use them to describe story content without displaying them as dialogue.

You can add tags at different levels. Each level answers a different question: What is this story? What is this scene? What describes this line or choice?

### Story-wide tags

Tags at the very top of the main ink file can describe the story as a whole:

```ink
# title: The Lantern Market
# author: Example Author

-> Market
```

In the runtime, story-wide tags can be read as global metadata. They are useful for information such as a title, author, content category, or project version.

### Knot tags for a story chunk

A knot can represent a scene, conversation, or other chunk of narrative. Put its tags at the start of the knot, before its content:

```ink
=== Market ===
# location: town_square
# music: market_theme.ogg
# scene_type: hub

Lanterns glow above the market stalls.
-> END
```

These tags describe the `Market` chunk. A game can look them up by the knot's path before entering it, for example to prepare a location or music track. The knot tags are also included with the first line produced from that knot.

### Line and choice tags

Tags can be written at the end of a line, or on their own lines immediately before the content they describe:

```ink
# speaker: Mira
# expression: curious
Mira leans toward the lantern. # style: quiet
```

Tags on a choice can describe the option itself. For example, a runtime might use a choice tag to identify the topic or action associated with an option:

```ink
* [Ask about the lanterns # topic: lanterns] -> Lanterns
```

The placement of a tag on a choice affects whether it belongs to the choice, the content that follows it, or both. Treat choice metadata as data for your game's choice presentation, and test the tags returned by your chosen runtime integration.

## What the player sees

The player sees the story text and choices, not the tags. A game can use the tag values to prepare or present that content.

## When to use this

Use story-wide tags for information about the complete story, knot tags for metadata shared by a narrative chunk, and line or choice tags for details that change from one piece of content to another.

## Lesson navigation

**Chapter topics:** [Chapter 9 topic index]({{ site.baseurl }}/chapters/09/)<br>
**Next:** [Adding line-level metadata]({{ site.baseurl }}/chapters/09/line-metadata/)
