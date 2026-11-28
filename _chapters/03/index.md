---
title: "Alternatives"
order: 3
chapter_number: 3
layout: chapter
permalink: /chapters/03/
---

## Chapter Summary

In this chapter, you will learn about alternatives and how to use sequences, cycles, and shuffles to create dynamic, varying text in your ink stories. Alternatives allow you to present different content each time the same section of your story is encountered, adding variety and replayability without writing repetitive code.

## Learning Objectives

By the end of this chapter, you will be able to:

- Create sequences that display different text in order.
- Implement cycles that repeat through content indefinitely.
- Use once-only alternatives for content that disappears after use.
- Generate random text using shuffles.
- Combine alternatives in nested structures for complex variation.
- Apply alternatives to create dynamic, re-playable narratives.

## Introduction

In Chapters 1 and 2, you learned how to create branching narratives using choices, weaves, knots, and diverts. These tools allow you to build complex, non-linear stories where players make meaningful decisions that affect their experience.

However, you may have noticed a limitation: each time a player encounters the same knot or choice, they see exactly the same text. If your story has loops or allows players to revisit locations, this repetition can make your narrative feel static and predictable.

**Alternatives** solve this problem by allowing you to present different content each time the same section is encountered. Instead of writing duplicate knots with slightly different text, you can use alternatives to vary dialogue, descriptions, or even story paths automatically.

In this chapter, you'll learn about four main types of alternatives—**sequences**, **cycles**, **once-only**, and **shuffles**—each serving different narrative purposes. You'll also discover how to combine them in sophisticated ways to create dynamic, replayable stories that feel alive and responsive.

> **Note** If an interactive example does not load, you can view the [source code]({{ site.baseurl }}/_examples/chapter03/) directly. Use Tab and Enter keys to navigate choices in the interactive examples.

---

## Lessons

- [Sequences]({{ site.baseurl }}/chapters/03/sequences/)
- [Cycles]({{ site.baseurl }}/chapters/03/cycles/)
- [Once-only alternatives]({{ site.baseurl }}/chapters/03/once-only/)
- [Shuffles]({{ site.baseurl }}/chapters/03/shuffles/)
- [Multi-line alternatives]({{ site.baseurl }}/chapters/03/multiline-alternatives/)
- [Advanced and nested alternatives]({{ site.baseurl }}/chapters/03/advanced-alternatives/)

## Summary

This chapter introduced **alternatives**, ink's powerful system for varying content based on how many times it's been encountered. You learned four main types of alternatives:

**Sequences** display elements in order, stopping at and repeating the final element. They're perfect for evolving dialogue or progressive descriptions.

**Cycles** move through elements in order and then loop back to the beginning, ideal for naturally repeating content like days of the week or patrol routes.

**Once-only** alternatives display each element once and then show nothing, useful for escalating dialogue or events that exhaust themselves.

**Shuffles** pick random elements each time, creating unpredictability and variation in your narratives.

You also learned about **multi-line format** using keywords like `stopping`, `cycle`, `once`, and `shuffle` for more readable code with longer content.

Advanced techniques covered include **shuffle once** (random then nothing) and **shuffle stopping** (random then fixed final element), **blank elements** for timed reveals, **nested alternatives** for complex variation patterns, **alternatives with diverts** for randomized story paths, and **alternatives in choice text** for varying player options.

Alternatives are essential for creating dynamic, replayable narratives. They allow your stories to feel alive and responsive, varying naturally as players explore and re-encounter the same locations, characters, and situations.

## Review Questions

Before moving on, test your understanding:

1. What symbol encloses all alternative content, and what symbol separates elements within an alternative?
2. How does a sequence behave when it reaches its last element?
3. What symbol starts a cycle, and how does cycling differ from a sequence?
4. When would you use a once-only alternative instead of a sequence?
5. What happens when you use a shuffle—how does it decide which element to show?
6. What keyword do you use for a multi-line sequence alternative?
7. What's the difference between `shuffle once` and `shuffle stopping`?
8. How can blank elements in alternatives be used to create timed reveals?

## Try It

This chapter's examples demonstrate the different kinds of alternatives available within ink. Alternatives allow you to create very complex stories with looping content, randomization, and sophisticated variation. Learning how alternatives work can be challenging, but practicing with them will help you understand how each type functions and how they can be combined to build advanced ink stories.

Here's a starter project to extend:

```ink
You enter the mysterious shop.

-> Browse

== Browse ==
The shopkeeper looks up. "{Hello there!|Back again?|Still browsing, I see.|You again!}"

+ [Browse weapons]
    You see swords and bows on the wall.
    -> Browse
+ [Browse potions]
    Colorful vials line the shelves.
    -> Browse
+ [Leave]
    You exit the shop.
    -> END
```

As practice, complete the following objectives:

**Objective 1:** Replace the weapon description ("You see swords and bows on the wall.") with a **sequence** that provides increasingly detailed descriptions each time the player browses weapons. Include at least three different descriptions that get progressively more detailed.

**Objective 2:** Replace the potion description with a **cycle** that rotates through different potion colors or effects each time the player browses them. Use at least four different cycle elements.

**Objective 3:** Add a new choice to examine a mysterious artifact. Use a **once-only** alternative with blank elements to create suspense—make the player examine it three times before something happens on the fourth examination. On the fourth time, reveal something significant about the artifact.

**Objective 4:** Add a **nested alternative** somewhere in your story. For example, you could create a random encounter when leaving the shop that shuffles between different creature types, each with its own shuffled behavior (similar to the vampire/zombie example from this chapter).

Once you've completed these objectives, test your story multiple times to see how the alternatives behave. Pay attention to:
- Does your sequence stop at the last element and repeat it?
- Does your cycle loop back to the beginning?
- Do your blank elements create the intended timing?
- Does your nested alternative produce varied, interesting results?

Have someone else play through your story several times to verify that the alternatives create a dynamic, engaging experience!
