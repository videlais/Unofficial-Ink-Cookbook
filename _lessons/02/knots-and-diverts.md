---
title: "Knots and diverts"
layout: lesson
---

## Making Choices

Agency is at the center of how games are played. If a player feels like their decisions matter, they will invest in the story more. Presenting ways a player can choose is central to making an engaging story and ink project.

The ability to choose a path through a story's weave is core to how ink works. By showing the user different options, they can pick one and then follow different paths through the story.

In [Chapter 1]({{ site.baseurl }}/chapters/01/), we reviewed how to use choices and create weaves. We also saw how gathering points can be used to "collapse" complex structures back to a single point, even across levels of a complex weave.

What is missing is how to create non-linear structures. We have seen how to branch a story, but these branches, using choices, are still fundamentally linear in nature.

## Section of a Story

Let's consider a simple example. In a longer story including merchants, a player may want to re-visit the same location multiple times. In what we know so far, we would need to copy and paste the same code to re-create this for the player.

In ink, there is an easier way. We can define sections of a story, named **knots**, and then visit them as needed. This allows us to re-use sections and also create a non-linear structure at the same time.

> **Note** The term "knot" comes from thinking about story structure as threads that weave together and tie off at specific points. A knot represents a significant location, scene, or moment in your narrative.

To create a **knot**, we begin a line with at least two equal signs, `==`, and then the name of the section.

> **Warning** In ink, the name of a knot cannot contain spaces. We can use letters, numbers, and the underscore, but no spaces. Use descriptive names like `merchants_shop` or `Chapter_3` instead of `merchants shop`.

While the use of a knot begins with two equal signs, `==`, many authors find it helpful to add more after the name of the knot on the same line. This is allowed in ink.

> **Tip** To help with readability, some authors add equal signs after the name of the knot as well. This approach would transform `== merchants_shop` into `== merchants_shop ==`, which might be easier to identify when scanning longer projects for particular knots.


### Code Example 2.1: Introducing Knots

```ink
This story has multiple sections.

== Section_1

== Section_2

== Section_3
```

While it may seem correct, **Example 2.1** has a major issue: the flow runs out!

Every section of a story, a knot, must also have an available path to an end.

To resolve this problem, we need another concept, a **divert**.

## Diverts and Knots

To move to a knot in ink, we use a **divert**, a combination of a hyphen and the greater-than sign, `->`. This combination "points" to some location in the story.

> **Tip** Think of a divert as a "go to" command. The arrow `->` literally points to where the story should flow next. This makes your code more readable—you can see the story's path just by following the arrows.

To fix the code in *Example 2.1*, we need to add diverts to not only access the knots themselves but to move out of them.

For this common issue, of needing to divert out of a knot, there is a special knot for this, `END`.

Updating the previous code, we can add diverts to move between the knots and finally end with `END`.

### Code Example 2.2: Using Knots

```ink
This story has multiple sections.
-> Section_1

== Section_1
This is section 1!
-> Section_2

== Section_2
This is section 2!
-> Section_3

== Section_3
This is section 3!
-> END
```

### Interactive Example 2.2: Using Knots

{% include ink-player.html
   story="chapter02/knots"
   title="Example: Using Knots"
   height="350px"
%}

## What the player sees

| Current position | Divert | Next output or destination |
| --- | --- | --- |
| Start of story | `-> Section_1` | “This story has multiple sections.”, then “This is section 1!” |
| `Section_1` | `-> Section_2` | “This is section 2!” |
| `Section_2` | `-> Section_3` | “This is section 3!” |
| `Section_3` | `-> END` | The story ends. |

## When to use this

Use knots to name reusable story sections and diverts to make the route between sections explicit.

## Lesson navigation

**Start here:** [Chapter 1 topic index]({{ site.baseurl }}/chapters/01/)  
**Chapter topics:** [Chapter 2 topic index]({{ site.baseurl }}/chapters/02/)  
**Next:** [DONE and END]({{ site.baseurl }}/chapters/02/done-and-end/)
