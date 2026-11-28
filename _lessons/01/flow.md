---
title: "Flow"
layout: lesson
---

## Understanding Flow

ink was designed to help writers create narrative content.

A simple story can often appear as one or more sentences.

### Code Example 1.1: Beginning with ink

```ink
Hello!
```

### Interactive Example 1.1: Beginning with ink

{% include ink-player.html
   story="chapter01/first-ink"
   title="Example: Beginning with ink"
   height="350px"
%}

In ink, *flow* runs from top to bottom. The first sentence is shown and then any others. This can often make writing in ink the same as writing in other text editing software.

### Code Example 1.2: Multiple sentences

```ink
This is a single sentence.

This is another.

This is all valid ink code!
```

### Interactive Example 1.2: Multiple sentences

{% include ink-player.html
   story="chapter01/second-ink"
   title="Example: Seeing Flow"
   height="350px"
%}

## What the player sees

In the first example, the player sees “Hello!” The second example prints its sentences in the order they appear in the source.

## When to use this

Use top-to-bottom flow for passages that should appear in a fixed order before the story branches.

## Lesson navigation

**Start here:** [Introduction (Chapter 0)]({{ site.baseurl }}/chapters/00/index/)  
**Chapter topics:** [Chapter 1 topic index]({{ site.baseurl }}/chapters/01/)  
**Next:** [Lines and glue]({{ site.baseurl }}/chapters/01/lines-and-glue/)
