---
title: "Adding line-level metadata"
layout: lesson
---

A line-level tag describes one piece of output. This is useful when your game presents dialogue with portraits, expressions, voice-over, or different text styles.

Use a consistent `key: value` convention. Each `#` begins a separate tag:

```ink
Mira: I knew you would come. # speaker: Mira # expression: happy # portrait: portraits/mira_happy.png
```

Your game could read these values and display Mira's happy portrait with the line. Another line can supply different metadata:

```ink
Mira: We should leave before dark. # speaker: Mira # expression: worried # portrait: portraits/mira_worried.png
```

### Audio and presentation styles

Tags can carry a voice recording filename or a style name as well:

```ink
Mira: Keep your voice down. # speaker: Mira # expression: nervous # voice: audio/mira/market_04.ogg # style: whisper
```

Ink does not load the audio file or style the text. The runtime can use the `voice` value to find an audio asset and the `style` value to select a presentation rule defined by your game.

### Keep the data consistent

Choose a small set of tag keys and use them consistently. For example, use `speaker` for character identifiers, `expression` for facial expressions, `voice` for audio files, and `style` for presentation choices. If one line uses `mood` and another uses `expression` for the same kind of information, game code has to handle both.

Values can be filenames, identifiers, or short descriptive names. Prefer stable identifiers that your game can resolve, such as `portraits/mira_happy.png`, rather than values that depend on a particular folder or user interface.

## What the player sees

The dialogue is still “I knew you would come.” The speaker, expression, portrait, audio, and style tags are metadata for the runtime, not additional words in the dialogue.

## When to use this

Use line-level tags when presentation details belong to a specific line and may change from one line to the next. Keep dialogue in the story text and presentation data in tags.

## Lesson navigation

**Previous:** [Tag scopes and story chunks]({{ site.baseurl }}/chapters/09/tag-scopes/)<br>
**Chapter topics:** [Chapter 9 topic index]({{ site.baseurl }}/chapters/09/)<br>
**Next:** [Reading tags in a game runtime]({{ site.baseurl }}/chapters/09/runtime-tags/)
