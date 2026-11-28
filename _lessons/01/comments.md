---
title: "Comments"
layout: lesson
---

## Comments

There is also another type of text that can be added that helps with understanding how code works: comments.

> **Note** In programming terminology, a comment is some text that is included in code but is ignored when it is run.

Comments in ink are added through using two forward slashes, `//`. Anything that follows the slashes until the next line is considered a comment. This also includes adding comments on lines after code as well. In later chapters, you'll see how comments help document complex logic and game state.

### Code Example 1.11: Using Comments

```ink
// These are all comments.
// ink skips over anything written with two forward-slashes.

Hello! // Comments can also be written after code, too!
```

### Interactive Example 1.11: Using Comments

{% include ink-player.html
   story="chapter01/ninth-ink"
   title="Example: Using Comments"
   height="350px"
%}

---

## What the player sees

The player sees “Hello!” only. Text after `//` is part of the source for authors and is not shown as story output.

## When to use this

Use comments to leave notes about intent or structure without adding text to the story.

## Lesson navigation

**Previous:** [Gathering points]({{ site.baseurl }}/chapters/01/gathering-points/)  
**Chapter topics:** [Chapter 1 topic index]({{ site.baseurl }}/chapters/01/)
  
**Next:** [Knots and diverts]({{ site.baseurl }}/chapters/02/knots-and-diverts/)
