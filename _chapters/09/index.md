---
title: "Working with Tags"
order: 9
chapter_number: 9
layout: chapter
permalink: /chapters/09/
---

## Chapter Summary

Tags let you attach metadata to ink content without showing that metadata to the player. In this chapter, you will use tags to describe a whole story, a knot or scene, an individual line, and a choice. You will also see how an external game runtime can use tags to select speakers, expressions, audio files, and presentation styles.

## Learning Objectives

By the end of this chapter, you will be able to:

- Add tags to story metadata, knots, lines, and choices.
- Use a consistent key-and-value convention for tag data.
- Describe speakers, expressions, audio, assets, and styles with line-level tags.
- Explain how a game runtime can read tags and use them to present story content.
- Distinguish ink tags from commands that a game engine understands automatically.

## Introduction

The ink story produces text and choices, but a game may need more information to present them. A line might need a speaker portrait, a facial expression, a voice recording, or a particular text style. Tags provide a way to include that information alongside the story without making it part of the player's dialogue.

Ink stores tags as text. Your game or runtime decides what each tag means and how to use it. The same idea can be used with Unity, Godot, Unreal, or another runtime, though the APIs for reading the tags depend on the integration you use.

## Lessons

- [Tag scopes and story chunks]({{ site.baseurl }}/chapters/09/tag-scopes/)
- [Adding line-level metadata]({{ site.baseurl }}/chapters/09/line-metadata/)
- [Reading tags in a game runtime]({{ site.baseurl }}/chapters/09/runtime-tags/)
- [Tag practice]({{ site.baseurl }}/chapters/09/practice/)

## Summary

Use tags to attach metadata to a whole story, a knot or scene, a line of content, or a choice. A consistent convention such as `key:value` makes the tags easier for your game code to interpret. Line tags can describe speaker, expression, audio, image, and style information without adding those values to player-facing text.

Tags are data, not built-in game-engine instructions. Your runtime must read the tags, decide what they mean, and apply them to the user interface, audio, or other game systems. Keep that interpretation in your game-side code so the ink story remains focused on narrative content.

## Review Questions

1. What does ink do with the text after a tag marker?
2. How can tags describe a knot or scene before the player reaches it?
3. What is one advantage of using a `key:value` format for tags?
4. How might a runtime use `speaker`, `expression`, or `voice` tags?
5. Do tags automatically display a portrait or play an audio file in a game engine?
6. Why should a project agree on tag names and meanings?

## Try It

Use the [tag practice page]({{ site.baseurl }}/chapters/09/practice/) to add scene and line metadata to a short dialogue, then plan how your game would use it.
