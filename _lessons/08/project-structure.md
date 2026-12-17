---
title: "Planning a project file structure"
layout: lesson
---

When a story grows, source files can help you find and revise content. Choose file boundaries that fit how you plan and work on the story. You might separate shared state from story content, or give each act, chapter, or optional content set its own file.

For example, a project might use this structure:

```text
story/
├── main.ink
├── state/
│   ├── player.ink
│   └── world.ink
├── acts/
│   ├── act_one.ink
│   └── act_two.ink
└── seasonal/
    ├── winter_festival.ink
    └── summer_fair.ink
```

In this structure, `main.ink` is the entry point, `state/` contains shared variables, `acts/` holds the main narrative, and `seasonal/` holds optional story content. This is one possible organization, not a required convention.

### Put shared state where it is easy to find

Global variables can be defined in dedicated files by responsibility. For example, `state/player.ink` might contain:

```ink
VAR playerName = "Traveler"
VAR hasMap = false
VAR stamina = 10
```

And `state/world.ink` might contain:

```ink
VAR currentSeason = "winter"
VAR festivalComplete = false
```

The main file can include both state files before its story content. This makes shared state easier to find and reduces the chance of redeclaring a variable in a narrative file.

### Avoid splitting content without a reason

A file for every knot can make a project harder to navigate instead of easier. Consider what a writer or teammate will look for: a whole act, a chapter, a scene group, a shared state area, or a seasonal event. Keep closely related content together, and choose names that explain what each file contains.

## What the player sees

File organization is for the people working on the story. When the source files are included, the player experiences one story flow through its knots, stitches, choices, and diverts.

## When to use this

Plan a file structure when one story file becomes difficult to navigate or when several people need to work on different parts of the same project.

## Lesson navigation

**Chapter topics:** [Chapter 8 topic index]({{ site.baseurl }}/chapters/08/)<br>
**Next:** [Using INCLUDE]({{ site.baseurl }}/chapters/08/using-include/)
