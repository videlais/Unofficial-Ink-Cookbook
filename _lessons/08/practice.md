---
title: "Larger project practice"
layout: lesson
---

## Try It

Create this small project structure:

```text
story/
├── main.ink
├── state.ink
├── chapters/
│   ├── chapter_one.ink
│   └── chapter_two.ink
└── seasonal/
    └── winter_market.ink
```

Start with these contents.

In `main.ink`, include the files and choose the story's starting point:

```ink
INCLUDE state.ink
INCLUDE chapters/chapter_one.ink
INCLUDE chapters/chapter_two.ink
INCLUDE seasonal/winter_market.ink

-> Chapter_One.Opening
```

In `state.ink`, define values shared by the story:

```ink
VAR playerName = "Traveler"
VAR currentSeason = "winter"
VAR hasMap = false
```

In `chapters/chapter_one.ink`, define the opening and a choice to visit the seasonal content:

```ink
=== Chapter_One ===
= Opening
Welcome, {playerName}.

* {currentSeason == "winter"} [Visit the winter market] -> Winter_Market
* [Continue the journey] -> Chapter_Two.Opening
* [End the story] -> END
```

In `chapters/chapter_two.ink`, create the next section:

```ink
=== Chapter_Two ===
= Opening
The road continues beyond the village.
-> END
```

In `seasonal/winter_market.ink`, define the optional scene:

```ink
=== Winter_Market ===
Lanterns glow above the snow-covered stalls.
-> Chapter_One.Opening
```

### Extend the project

- Add a second act or chapter in its own file and divert to it.
- Add another global variable to `state.ink`, then use it from a knot in a different file.
- Add a different seasonal scene and show its choice only when `currentSeason` matches.
- Add a stitch to one of the chapter knots and navigate to it using its full address.
- Rename a knot in one file and update every divert to it.

## Testing your project

- Make sure each file is included from `main.ink`.
- Check that all knot and stitch names are unique or correctly addressed.
- Confirm shared variables are declared once and can be used from included story files.
- Test that conditional content is reachable only when its condition is true.
- Compile the main story file, not each included file as a separate story.

## Lesson navigation

**Previous:** [Organizing narrative structures]({{ site.baseurl }}/chapters/08/narrative-structures/)<br>
**Chapter topics:** [Chapter 8 topic index]({{ site.baseurl }}/chapters/08/)
