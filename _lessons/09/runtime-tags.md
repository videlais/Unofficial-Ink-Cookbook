---
title: "Reading tags in a game runtime"
layout: lesson
---

Tags become useful when your game reads them alongside the content they describe. Ink does not interpret `speaker`, `expression`, or `voice` as special commands. Your runtime needs to define those keys and decide how they affect the game's presentation.

### Read tags with the content

In the C# Ink runtime used by Unity projects, a story can be continued one line at a time, and the tags for the current content can be read from `currentTags`:

```csharp
string line = story.Continue();
List<string> tags = story.currentTags;
```

The game can then pass the line and tags to its dialogue presentation code. For example, it might interpret tags such as `speaker: Mira` and `expression: happy` to select a character and portrait before displaying `line`.

The same design applies in Godot, Unreal, or another game runtime when its Ink integration exposes tag data. The method names and data types depend on the integration. If the integration does not expose tags directly, the game needs an adapter or another way to access them.

### Read chunk metadata before entering

Knot tags can help the game prepare for a scene before its first line is shown. In the C# runtime, `TagsForContentAtPath` can retrieve tags for a knot by its path:

```csharp
List<string> tags = story.TagsForContentAtPath("Market");
```

For example, the game could read `location: town_square` and `music: market_theme.ogg`, then load the scene or prepare the audio before diverting to `Market`.

Story-wide tags are available through the runtime's global tag data. Choice tags are attached to the choice, so a game can inspect them while building its choice interface.

### Interpret metadata in the game

A runtime typically turns the tag strings into values its presentation code can use. With a `key: value` convention, the game can split each tag at its first colon, trim surrounding whitespace, and look up the key in a known set:

| Tag | Possible game-side use |
| --- | --- |
| `speaker: Mira` | Select the speaker name or character object. |
| `expression: happy` | Choose an expression or portrait. |
| `voice: audio/mira/market_04.ogg` | Find and play a voice recording. |
| `style: whisper` | Apply a dialogue style defined by the game. |
| `music: market_theme.ogg` | Prepare music for a knot or scene. |

Treat tag keys as a small data format that your project owns. Agree on the spelling and meaning of each key, check for missing or unknown values, and decide how your game should respond when an asset cannot be found. Tags provide information; the runtime supplies the behavior.

## What the player sees

The runtime still presents the line of dialogue as text. It uses tag values to decide how to present the text, which speaker or expression to show, or whether to play an asset.

## When to use this

Use tags to pass descriptive metadata from ink to your game's presentation layer. Keep engine-specific loading, validation, and display behavior in the game-side adapter rather than embedding those assumptions in the story.

## Lesson navigation

**Previous:** [Adding line-level metadata]({{ site.baseurl }}/chapters/09/line-metadata/)<br>
**Chapter topics:** [Chapter 9 topic index]({{ site.baseurl }}/chapters/09/)<br>
**Next:** [Tag practice]({{ site.baseurl }}/chapters/09/practice/)
