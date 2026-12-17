---
title: "Using INCLUDE"
layout: lesson
---

Use the `INCLUDE` keyword to combine source files into one ink story. Put include directives at the top of a file, outside knots.

### Code Example 8.1: Combining source files

```ink
INCLUDE state/player.ink
INCLUDE state/world.ink
INCLUDE acts/act_one.ink
INCLUDE acts/act_two.ink
INCLUDE seasonal/winter_festival.ink

-> Act_One.Opening
```

The `INCLUDE` lines bring the named files into the story. The divert starts the story at the `Opening` stitch of the `Act_One` knot.

For example, `state/player.ink` can hold global variable declarations:

```ink
VAR playerName = "Traveler"
VAR hasMap = false
```

And `acts/act_one.ink` can define a knot and its stitches:

```ink
=== Act_One ===
= Opening
Welcome, {playerName}.
-> Market

= Market
The market is busy with travelers.
-> END
```

`Act_One.Opening` can use `playerName` because the included files are parts of the same story.

### Includes do not make separate modules

An included file does not create a separate namespace. Its knots, stitches, and variables belong to the same story as the file that includes it. There are no rules about which file a knot must be in before another knot can divert to it.

Because all included content is part of one story, use unique knot names and avoid declaring the same global variable more than once. Stitches are addressed through their parent knot, such as `Act_One.Opening`.

### Includes are not runtime switches

`INCLUDE` combines source files; it does not load or unload story content while the player is playing. If seasonal content is included, use choices and conditionals to control whether the player can reach it.

For example, if `currentSeason` is defined in an included state file, a story knot can use it to show an appropriate choice:

```ink
* {currentSeason == "winter"} [Visit the winter festival] -> Winter_Festival
```

## What the player sees

The player sees one story, regardless of how many source files the project uses. The included files provide the knots and variables that make up that story.

## When to use this

Use `INCLUDE` when you want to keep related source content in separate files while compiling and running it as one story.

## Lesson navigation

**Previous:** [Planning a project file structure]({{ site.baseurl }}/chapters/08/project-structure/)<br>
**Chapter topics:** [Chapter 8 topic index]({{ site.baseurl }}/chapters/08/)<br>
**Next:** [Organizing narrative structures]({{ site.baseurl }}/chapters/08/narrative-structures/)
