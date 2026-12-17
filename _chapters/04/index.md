---
title: "Variables and Conditionals"
order: 4
chapter_number: 4
layout: chapter
permalink: /chapters/04/
---

## Chapter Summary

In this chapter, you will learn how to store and manipulate data with variables, then use conditional logic to make your story respond to that data and to the player's choices.

## Learning Objectives

By the end of this chapter, you will be able to:

- Differentiate between global, temporary, and constant variables.
- Manipulate numbers, strings, and Boolean values, and display them in your story.
- Use comparison and logical operators to test story state.
- Write if/else and switch-style conditional blocks.
- Use knot visit counts to make content respond to the player's history.
- Show choices only when their conditions are met.
- Save an alternative's result in a variable for later use.

## Introduction

In Chapters 1 through 3, you learned how to create dynamic narratives using choices, knots, diverts, and alternatives. These tools allow you to build branching stories with variety and replayability.

Variables let your story remember and track information over time. A variable is a named container that holds a value—such as a health score, a character's name, or whether the player has found a key. Variables make it possible to track player decisions, accumulate statistics, and build systems such as inventories and relationships.

Variables become more useful when you combine them with **conditionals**. A conditional is a test that evaluates to `true` or `false`. Ink uses conditionals to decide which text appears, which code runs, and which choices are available. For example, you can unlock content when the player collects an item or change a scene based on how often they have visited a knot.

You'll learn about global, temporary, and constant variables; the kinds of data they can store; and how to use comparison operators, if/else blocks, switch-style logic, knot visit counts, and conditional choices to make your story respond to its state.

> **Note** If an interactive example does not load, you can view the [source code]({{ site.baseurl }}/_examples/chapter04/) directly. Use Tab and Enter keys to navigate choices in the interactive examples.

---

## Lessons

- [Displaying values and data types]({{ site.baseurl }}/chapters/04/data-types-and-values/)
- [Global, temporary, and constant variables]({{ site.baseurl }}/chapters/04/variable-scope/)
- [Comparison operators]({{ site.baseurl }}/chapters/04/comparison-operators/)
- [If/else and switch logic]({{ site.baseurl }}/chapters/04/if-else-and-switch/)
- [Knot visit counts]({{ site.baseurl }}/chapters/04/knot-visit-counts/)
- [Conditional choices]({{ site.baseurl }}/chapters/04/conditional-choices/)
- [Alternatives with variables]({{ site.baseurl }}/chapters/04/alternatives-and-variables/)
- [Variables and conditionals practice]({{ site.baseurl }}/chapters/04/practice/)

## Summary

This chapter introduced you to variables and conditional logic in ink—essential tools for creating dynamic, responsive interactive narratives.

**Variables** allow you to store and manipulate data throughout your story. Ink provides three types:

- **Global variables** (`VAR`) are accessible throughout your entire story and persist across knots and stitches. They're perfect for tracking player stats, inventory, relationships, or any story-wide state.
- **Temporary variables** (`temp`) exist only within the knot or stitch where they're created. They're ideal for calculations, intermediate values, or local state that doesn't need to persist.
- **Constants** (`CONST`) are global values that cannot be changed once set. They're useful for game rules, difficulty settings, or any value that should remain fixed throughout the story.

**Data types** in ink include:

- **Numbers** for counting, calculations, and tracking quantities
- **Strings** for storing text like names, locations, or descriptions
- **Booleans** for true/false flags and yes/no decisions
- **Diverts** for storing story destinations
- **Knot values** which track how many times each knot has been visited

**Conditional logic** enables your story to make decisions based on variable values and story state:

- **Comparison operators** (`<`, `>`, `<=`, `>=`, `==`, `!=`, `&&`, `||`, `not`) test relationships between values
- **If-else statements** create branching logic that responds to conditions
- **Switch statements** efficiently test a variable against multiple specific values
- **Knot value testing** allows your story to remember and respond to which paths the player has taken
- **Conditional choices** show or hide options based on story state, creating dynamic menus that evolve with the narrative
- **Variables with alternatives** combine randomness with persistence for varied yet consistent content

Together, these techniques let you create stories that remember player actions, respond to choices with nuanced consequences, and maintain complex narrative state across branching paths.

---

## Review Questions

1. **What is the difference between global variables (`VAR`), temporary variables (`temp`), and constants (`CONST`)? When would you use each type?**

2. **What kinds of data can variables store, and how do you display a variable's value in story text?**

3. **What value does an unvisited knot have? How does this value change when the player visits the knot?**

4. **What is the difference between `==` and `=` in Ink? What does each symbol do?**

5. **What value does a conditional test produce? What happens when its test is false?**

6. **When is a switch-style block clearer than a series of if/else tests?**

7. **What should you provide if every choice in a weave has a condition?**

8. **Why might you save an alternative's result in a variable, and how can you reuse that result later?**

---

## Try It

Continue with the [variables and conditionals practice page]({{ site.baseurl }}/chapters/04/practice/) to apply these ideas in a short story.
