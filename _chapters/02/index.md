---
title: "Diverts and Knots"
order: 2
chapter_number: 2
layout: chapter
permalink: /chapters/02/
---

## Chapter Summary

In this chapter, you will learn about knots, diverts, stitches, and how weaves affect the flow of complex, non-linear stories. Building on Chapter 1's foundation of choices and weaves, you'll discover how to organize stories into reusable sections, create loops and explorable spaces, and build sophisticated narrative structures that go beyond simple branching.

## Learning Objectives

By the end of this chapter, you will be able to:

- Design knots and diverts to organize story structure.
- Differentiate between regular choices and sticky choices.
- Construct looping patterns while avoiding infinite loops.

## Introduction

In Chapter 1, you learned the fundamental building blocks of ink: flow, choices, weaves, and gathering points. These concepts allow you to create branching narratives where players make choices and experience different paths through your story.

However, all the stories we created in Chapter 1 were fundamentally *linear*—they flowed from beginning to end in one direction. Even with multiple branches, once a player made a choice, they continued forward and never returned to previous sections.

In this chapter, you'll learn how to create truly *non-linear* stories where players can revisit locations, explore hubs with multiple destinations, and experience story sections in different orders. You'll discover how to organize your story into reusable sections called **knots**, navigate between them using **diverts**, and create even smaller subsections called **stitches**.

These tools will allow you to build complex interactive narratives like exploration games, conversation systems, and location-based stories where player agency truly matters.

> **Note** If an interactive example does not load, you can view the [source code]({{ site.baseurl }}/_examples/chapter02/) directly. Use Tab and Enter keys to navigate choices in the interactive examples.

---

## Lessons

- [Knots and diverts]({{ site.baseurl }}/chapters/02/knots-and-diverts/)
- [DONE and END]({{ site.baseurl }}/chapters/02/done-and-end/)
- [Loops and sticky choices]({{ site.baseurl }}/chapters/02/loops-and-sticky-choices/)
- [Stitches and visitable locations]({{ site.baseurl }}/chapters/02/stitches/)

## Summary

This chapter introduced the fundamental concepts for creating non-linear narratives in ink. You learned that **knots** are major sections of your story, defined with two or more equal signs (`==`), and that you can navigate between them using **diverts** (`->`).

You discovered the difference between `END` and `DONE`—both stop the flow, but `END` definitively ends the story while `DONE` closes off a branch. You also learned how to create **loops** by having knots divert back to themselves or each other, enabling players to revisit locations and content.

The distinction between **regular choices** (`*`) and **sticky choices** (`+`) is crucial for loop design. Regular choices disappear after selection, making each playthrough unique, while sticky choices remain available for repeated selection, perfect for explorable spaces.

You learned about the danger of **infinite loops** and how to prevent them by always providing an exit path. Examples showed how to combine regular and sticky choices to guide players toward story progression while still offering exploration.

Finally, you discovered **stitches**—subsections within knots marked with a single equals sign (`=`). Stitches help organize complex knots into manageable pieces, similar to how chapters contain sections. You learned how to address stitches using dot notation (`KnotName.StitchName`) and how to combine them with sticky choices to create rich, explorable locations.

These concepts form the foundation of non-linear storytelling in ink, allowing you to create everything from simple branching narratives to complex exploration games with multiple interconnected locations.

## Review Questions

Before moving on, test your understanding:

1. What symbol is used to create a knot in ink, and what naming restrictions apply?
2. How does a divert (`->`) differ from a choice (`*`)?
3. What's the difference between `END` and `DONE`?
4. What makes a sticky choice different from a regular choice, and when would you use each?
5. How do you prevent an infinite loop when creating a knot that diverts back to itself?
6. What symbol creates a stitch, and how is it different from a knot?
7. How do you address a stitch from outside its parent knot versus from within the same knot?
8. Why might you combine sticky choices with one regular choice in a loop structure?

## Try It

As seen in this chapter's examples, it is easy to create a complex branching story using a combination of choices, knots, diverts, and stitches. These basic building blocks of ink will form the backbone of most stories you create. Practicing with these kinds of ink code will help you get used to how ink works and will also prepare you for some of the more advanced content found in later chapters of this book.

Here's a starter project to extend:

```ink
You arrive at the town of Riverside.

-> Town_Square

== Town_Square ==
The town square bustles with activity. A fountain sits in the center.

* [Visit the market]
    -> Market
* [Visit the inn]
    -> Inn
* [Leave town]
    -> END

== Market ==
The market is crowded with vendors selling their wares.
-> Town_Square

== Inn ==
The inn is warm and welcoming. A fire crackles in the hearth.
-> Town_Square
```

As practice, complete the following objectives:

**Objective 1:** Add stitches to the Market knot to create at least two different vendors (like a blacksmith and a baker). Use sticky choices to allow the player to visit multiple vendors before returning to the town square.

**Objective 2:** Create a loop in the Inn knot where the player can talk to the innkeeper multiple times using sticky choices, but add one regular choice that allows them to leave and return to the town square.

**Objective 3:** Add a new knot called `River` that players can visit from the Town_Square. Inside the River knot, create at least two stitches (such as `fishing_spot` and `dock`) and use diverts to allow movement between them.

**Objective 4:** Test your story thoroughly to ensure there are no infinite loops. Make sure every knot and stitch has a clear path back to the town square or to the end of the story. Verify that all sticky choices have at least one regular choice to break the loop.

Once you've completed these objectives, have someone else play through your story to check for any issues you might have missed. Pay attention to whether they can navigate freely without getting stuck and whether the story flow feels natural.
