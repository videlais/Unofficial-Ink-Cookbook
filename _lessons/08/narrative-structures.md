---
title: "Organizing narrative structures"
layout: lesson
---

After you split a story into files, decide how each file relates to the narrative. A project can be organized around **acts**, **chapters**, or groups of optional content such as **seasonal events**.

For example, the main story might have one file per act:

```text
acts/
├── act_one.ink
└── act_two.ink
```

Within an act, a knot can represent a large story section and its stitches can represent scenes or locations:

```ink
=== Act_One ===
= Opening
The journey begins.
-> Market

= Market
Travelers crowd around the stalls.
-> Act_Two.Opening
```

The next act can be defined in another included file:

```ink
=== Act_Two ===
= Opening
You leave the market and enter the forest.
-> DONE
```

The story can also keep optional content in a separate file:

```ink
=== Winter_Festival ===
Lanterns glow over the snow-covered square.
-> DONE
```

Because the files are included into one story, the `Market` stitch can divert to `Act_Two.Opening`, and a choice elsewhere can divert to `Winter_Festival`.

### Use names that show the narrative path

Including a file does not add a prefix or namespace to knot names. Name knots so they are clear across the whole project, such as `Act_One`, `Act_Two`, or `Winter_Festival`. Stitches belong to their parent knot, so common stitch names like `Opening` can be reused in different knots and addressed with the full path, such as `Act_One.Opening` or `Act_Two.Opening`.

Use the file structure that best matches the project. A game with seasonal events may use a `seasonal/` directory, while a linear story may be easier to navigate with `chapters/` or `acts/`.

## What the player sees

The folders and files are invisible to the player. They help you organize the source, while diverts and choices determine the story the player experiences.

## When to use this

Group knots and stitches by meaningful narrative units. Use separate files when those units are large enough to benefit from independent editing, review, or collaboration.

## Lesson navigation

**Previous:** [Using INCLUDE]({{ site.baseurl }}/chapters/08/using-include/)<br>
**Chapter topics:** [Chapter 8 topic index]({{ site.baseurl }}/chapters/08/)<br>
**Next:** [Larger project practice]({{ site.baseurl }}/chapters/08/practice/)
