---
title: "Weaves"
layout: lesson
---

## Introducing Weaves

A *weave* is one or more choices as a collection. When written together, they are grouped as one single weave.

### Code Example 1.5: Understanding a Weave

```ink
This is one line.

* This is a choice!
* This is another choice!
```

### Interactive Example 1.5: Understanding a Weave

{% include ink-player.html
   story="chapter01/fifth-ink"
   title="Example: Understanding a Weave"
   height="350px"
%}

When making a *choice*, its text becomes the next line in the story.

We can also control if the text of a choice will be shown to a player or not. You'll learn more about advanced choice types in Chapter 2.

## Complex Weaves

A weave is not limited to one level of choices. We can create branches that branch.

### Weaves inside Weaves

For each level of a weave, we add an additional asterisk, `*`. Assuming the previous branch was chosen, what follows the choice becomes itself a branch.

### Code Example 1.7: Complex Weaves

```ink
* This is a choice.
** This is a sub-branch of the first weave.
* This is another choice.
** This is also a sub-branch of the first weave.
```

### Interactive Example 1.7: Complex Weaves

{% include ink-player.html
   story="chapter01/seventh-ink"
   title="Example: Complex Weaves"
   height="350px"
%}

To help readability for authors, we often tab each progressive branch of a complex weave.

> **Tip** Spacing before a line does not affect its meaning in ink. Use indentation to make your code more readable for yourself and others.

### Code Example 1.8: Reading Weaves

```ink
* This is a choice.
    ** This is a sub-branch of the first weave.
* This is another choice.
    ** This is also a sub-branch of the first weave.
```

Because the spacing before a line does not affect its meaning, [Example 1.7](#code-example-17-complex-weaves) and [Example 1.8](#code-example-18-reading-weaves) produce the same output.

### Interactive Example 1.8: Reading Weaves

{% include ink-player.html
   story="chapter01/eighth-ink"
   title="Example: Reading Weaves"
   height="350px"
%}

Weaves can easily become complex. To help us better manage them, ink has a companion concept named **gathering points**.

## What the player sees

The player sees the choices at the current level. A nested choice is available only after its parent choice is selected; indentation makes this structure easier to read.

## When to use this

Use a weave for related choices and nested weaves when a choice opens a smaller decision.

## Lesson navigation

**Previous:** [Choices and selective output]({{ site.baseurl }}/chapters/01/choices/)  
**Chapter topics:** [Chapter 1 topic index]({{ site.baseurl }}/chapters/01/)  
**Next:** [Gathering points]({{ site.baseurl }}/chapters/01/gathering-points/)
