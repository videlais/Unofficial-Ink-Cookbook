---
title: "It's All Variable"
order: 4
chapter_number: 4
layout: chapter
permalink: /chapters/04/
---

## Chapter Summary

In this chapter, you will learn about variables in ink—how to store and manipulate data to create dynamic, stat-based narratives. You'll discover how to use global, temporary, and constant variables to track player statistics, story state, and make decisions based on conditional logic. Variables transform ink from a simple branching narrative tool into a full programming language capable of complex game mechanics.

## Learning Objectives

By the end of this chapter, you will be able to:

- Differentiate between global, temporary, and constant variables
- Manipulate numerical, string, and boolean data types
- Implement conditional logic using comparison operators
- Construct switch statements for multi-condition testing
- Evaluate knot values to create conditional story branches
- Display variable values within your narrative

## Introduction

In Chapters 1 through 3, you learned how to create dynamic narratives using choices, knots, diverts, and alternatives. These tools allow you to build branching stories with variety and replayability.

However, you may have noticed a limitation: there's no way to track player decisions over time, accumulate statistics, or make story branches depend on accumulated choices rather than individual moments. For example, how would you create a health system, track a player's relationship with different characters, or unlock content based on collecting items?

**Variables** solve these problems by giving ink the power to remember and track information throughout your story. A variable is a named container that holds a value—like a health score, a character's name, or whether the player has found a key. Variables allow you to create RPG-style stats, inventory systems, relationship trackers, and sophisticated game mechanics within your narratives.

In this chapter, you'll learn about three types of variables (**global**, **temporary**, and **constant**), different kinds of data they can store (**numbers**, **strings**, **booleans**), and how to use **conditional logic** to make story decisions based on variable values. You'll also discover how to combine variables with the ink features you've already learned to create truly interactive, stat-driven narratives.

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
- [Chapter 4 practice]({{ site.baseurl }}/chapters/04/practice/)

## Summary

This chapter introduced you to variables and conditional logic in Ink—essential tools for creating dynamic, responsive interactive narratives.

**Variables** allow you to store and manipulate data throughout your story. Ink provides three types:

- **Global variables** (`VAR`) are accessible throughout your entire story and persist across knots and stitches. They're perfect for tracking player stats, inventory, relationships, or any story-wide state.
- **Temporary variables** (`temp`) exist only within the knot or stitch where they're created. They're ideal for calculations, intermediate values, or local state that doesn't need to persist.
- **Constants** (`CONST`) are global values that cannot be changed once set. They're useful for game rules, difficulty settings, or any value that should remain fixed throughout the story.

**Data types** in Ink include:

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

Together, these techniques form the foundation of sophisticated interactive storytelling. They enable you to create stories that remember player actions, respond to choices with nuanced consequences, and maintain complex narrative state across branching paths.

---

## Review Questions

1. **What is the difference between global variables (`VAR`), temporary variables (`temp`), and constants (`CONST`)? When would you use each type?**

2. **What are the five data types that variables can store in Ink? Give an example of when you might use each type in a story.**

3. **How do you display the value of a variable in your story text? What symbol is used?**

4. **What value does an unvisited knot have? How does this value change when the player visits the knot?**

5. **Explain the difference between `==` and `=` in Ink. What does each symbol do?**

6. **In an if-else conditional block, what happens if the first condition is false? How do you specify alternative code to run?**

7. **What is a switch statement and how does it differ from a series of if-else conditionals? When might a switch statement be more appropriate?**

8. **Why can't you assign an alternative (like `{~A|B|C}`) as the initial value of a variable? How should you work with alternatives and variables together?**

---

## Try It

Continue with the [chapter practice page]({{ site.baseurl }}/chapters/04/practice/), where the starter story is paired with focused exercises in the related lessons.
