---
title: "Writing Your First Ink Story"
order: 1
chapter_number: 1
layout: chapter
permalink: /chapters/01/
---

## Chapter Summary

This chapter introduces the basic building blocks of ink programming. You will learn how to write simple stories, create choices for players, and build branching narratives using weaves. By working through the interactive examples, you'll gain experience with ink's fundamental concepts.

## Learning Objectives

By the end of this chapter, you will be able to:

- Define key ink terminology including flow, choices, weave, lines, and glue.
- Create simple stories using ink's top-to-bottom flow structure.
- Construct basic choices and weaves to create branching narratives.
- Apply selective output to control what text appears to players.
- Use comments to document and annotate your code.
- Build complex weaves with multiple levels of choices.

## Introduction

Before we can begin to create interactive stories, we need to review the fundamental concepts of ink. These include **flow**, the movement of a story from top to bottom unless interrupted; **choices**, how interactivity is added to a story; and **weave**, how we achieve branching in an interactive story.

Across this chapter, we will review these core concepts and how others like **glue** and **selective output** can be used to allow authors to affect what a player sees for output.

> **Note** If an interactive example does not load, you can view the [source code]({{ site.baseurl }}/_examples/chapter01/) directly. Use Tab and Enter keys to navigate choices in the interactive examples using a keyboard.

Let's begin with the most common concept in ink, **flow**.

---

## Lessons

- [Flow]({{ site.baseurl }}/chapters/01/flow/)
- [Lines and glue]({{ site.baseurl }}/chapters/01/lines-and-glue/)
- [Choices and selective output]({{ site.baseurl }}/chapters/01/choices/)
- [Weaves]({{ site.baseurl }}/chapters/01/weaves/)
- [Gathering points]({{ site.baseurl }}/chapters/01/gathering-points/)
- [Comments]({{ site.baseurl }}/chapters/01/comments/)

## Summary

This chapter introduced the fundamental concepts of writing in ink. You learned that ink uses a top-to-bottom concept known as **flow** where text appears sequentially, and that lines can be joined together using glue (`<>`).

**Choices,** marked with asterisks (`*`), allow players to make decisions that branch the story in different directions. Multiple choices form a **weave**, and weaves can be nested to create complex branching narratives.

You learned how **gathering points**, marked with hyphens (`-`), allow you to collapse multiple branches back to a single point in the story. Multi-level weaves require matching levels of gathering points—`**` choices gather at `--`, `***` choices at `---`, and so on.

You also learned how to use **selective output** with square brackets (`[]`) to control what text appears to players, and how to add **comments** using double slashes (`//`) to document your code.

## Review Questions

Before moving on, test your understanding:

1. What symbol is used to create choices in ink?
2. How do you "glue" text together to prevent line breaks?
3. What's the difference between a *choice* and a *weave*?
4. How do you prevent choice text from appearing in the story output?
5. What symbol creates a gathering point, and how many do you need for a `**` choice?
6. What happens to text written after `//` in your ink code?

## Try It

The following is the start of a project.

```ink
You stand before a cave entrance.

* Go Deeper
    It gets very dark quickly.
    ** Do you keep going?
        You keep going and going into the cave. You believe you see some light and head towards it as the darkness recedes.

        You see what looks like an exit from the cave.

        You take it and find yourself emerging into a forest.
* Retreat
    You leave the cave.
```

**Challenge:** Extend this story by adding:

- A third initial choice at the cave entrance
- More nested choices in the forest scene
- Gathering points to bring branches back together
- Comments explaining what each branch does
