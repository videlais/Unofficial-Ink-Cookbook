---
title: "Choices and selective output"
layout: lesson
---

## Introducing Choices

Players interact with a work through *choices*. In ink, we add choices to a story using the asterisk, `*`.

A line beginning with an asterisk is a *choice*.

Choices are the basic building block of any ink project. They affect the *flow*, branching it in a different path than it started.

### Code Example 1.4: Adding Choices

```ink
This is one line.

* This line is a choice!
```

### Interactive Example 1.4: Adding Choices

{% include ink-player.html
   story="chapter01/fourth-ink"
   title="Example: Adding Choices"
   height="350px"
%}

When using choices, we are creating a *weave*.

## Weaving Content

A **weave** is one or more choices. It gets its name from the "weaving" of options.

We often discuss interactive narratives as having "branching" paths. In ink, one of these forms of branching is using **weaves.**

When we present choices, we are allowing a player to have influence over the the story itself.

The presentation of these choices can be different than how it appears to writers and programmers.

## Source and Output

ink is a programming language. This means the "source" or original content may not match the output.

We can see a simple example with glue. What an author writes and what a player might see can be different.

When working with choices, we can also use an additional concept known as *selective output*.

### Using Selective Output

The use of an opening and closing square bracket around some text makes it *selective*. When combined with a choice, the text enclosed in the square brackets will be removed from the next line of output a player would see.

> **Tip** Selective output is commonly used to create shorter, clearer choice labels while maintaining natural narrative flow in the story text. For example, `* [Look around]` appears as just "Look around" to the player, but nothing is added to the story output.

### Code Example 1.6: Using Selective Output

```ink
You are standing in a room.

* [Look around] You scan the room carefully.
* Look at the door
  The door is old and wooden.
```

Notice the difference: the first choice uses `[Look around]` so only "You scan the room carefully." appears in the output. The second choice shows "Look at the door" followed by the description.

### Interactive Example 1.6: Using Selective Output

{% include ink-player.html
   story="chapter01/sixth-ink"
   title="Example: Using Selective Output"
   height="350px"
%}

In the same way glue and selective output can add extra symbols and text in the source of a story, we can also add notes to ourselves and others in the code.

> **Warning** Common mistakes beginners make include: forgetting the space after asterisks in choices (`*Choice` won't work, use `* Choice`), mixing tabs and spaces in weaves (be consistent!), and mismatched square brackets in selective output (always use pairs: `[text]`).

## What the player sees

The player sees choice labels, but bracketed selective text is removed from the resulting story line. In the example, choosing “Look around” adds “You scan the room carefully.” to the output.

## When to use this

Use choices to let the player select a branch; use brackets when the choice label should not be repeated in the resulting prose. Weaves can be a powerful tool for allowing for branching paths in a story and allow a player to have influence over its progress.

## Lesson navigation

**Previous:** [Lines and glue]({{ site.baseurl }}/chapters/01/lines-and-glue/)  
**Chapter topics:** [Chapter 1 topic index]({{ site.baseurl }}/chapters/01/)  
**Next:** [Weaves]({{ site.baseurl }}/chapters/01/weaves/)
