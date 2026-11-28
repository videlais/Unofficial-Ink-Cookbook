---
title: "Lines and glue"
layout: lesson
---

## Introducing Lines and Glue

A line is a single continuous section of textual content. A simple example would be a single sentence. It would be one *line*.

In ink, what is and is not one line can be affected by another concept, *glue*. To create a single line from multiple sentences, we can "glue" them together.

In ink, the use of the less-than and greater-than symbols together create glue, `<>`.

> **Tip** Glue is useful when combining dialogue with speaker tags, joining sentence fragments, or creating seamless text flow where you want to avoid unwanted line breaks.

### Code Example 1.3: Using Glue

```ink
This is <>
all <>
one line to ink!
```

### Interactive Example 1.3: Using glue

{% include ink-player.html
   story="chapter01/third-ink"
   title="Example: Using Glue"
   height="350px"
%}

## What the player sees

The player sees “This is all one line to ink!” as one continuous line, even though the source is split across lines.

## When to use this

Use glue (`<>`) when separate source fragments should join without an unwanted line break.

## Lesson navigation

**Previous:** [Flow]({{ site.baseurl }}/chapters/01/flow/)  
**Chapter topics:** [Chapter 1 topic index]({{ site.baseurl }}/chapters/01/)  
**Next:** [Choices and selective output]({{ site.baseurl }}/chapters/01/choices/)
