---
title: "Conditionals"
order: 5
chapter_number: 5
layout: chapter
permalink: /chapters/05/
---

## Chapter Summary

Conditionals let an ink story respond to its current state. This chapter builds on variables and values from Chapter 4, then shows how to compare values, choose between outcomes, test knot visits, control choices, and preserve an alternative in a variable.

## Learning Objectives

By the end of this chapter, you will be able to:

- Combine comparison and logical operators to test story state.
- Write if/else and switch-style conditional blocks.
- Use knot visit counts to make story content respond to history.
- Show choices only when their conditions are met.
- Save an alternative's result in a variable for later use.

## Introduction

Conditionals are tests that evaluate to `true` or `false`. Ink uses them to decide which text appears, which code runs, and which choices are available. They become more useful when paired with the variables introduced in [Chapter 4]({{ site.baseurl }}/chapters/04/).

If you need a refresher, start with [data types and values]({{ site.baseurl }}/chapters/04/data-types-and-values/) or [variable scope]({{ site.baseurl }}/chapters/04/variable-scope/). The lessons below focus on using that story state to control what happens next.

## Lessons

- [Comparison operators]({{ site.baseurl }}/chapters/05/comparison-operators/)
- [If/else logic]({{ site.baseurl }}/chapters/05/if-else-logic/)
- [Switch-style logic]({{ site.baseurl }}/chapters/05/switch-statements/)
- [Knot visit counts]({{ site.baseurl }}/chapters/05/knot-visit-counts/)
- [Conditional choices]({{ site.baseurl }}/chapters/05/conditional-choices/)
- [Alternatives with variables]({{ site.baseurl }}/chapters/05/alternatives-with-variables/)
- [Chapter 5 practice]({{ site.baseurl }}/chapters/05/practice/)

## Summary

Comparison operators test values and combine into larger conditions. If/else and switch-style blocks select text or code to run. Knot visit counts let stories respond to prior paths, and conditional choices keep options relevant to the player's state. A variable can also retain an alternative's selected result so the story can reuse it consistently.

## Review Questions

1. What value does a conditional test produce?
2. When is a switch-style block clearer than a series of if/else tests?
3. How can a knot's visit count affect a later scene?
4. What should you provide if every choice in a weave has a condition?
5. Why might you save an alternative's result in a variable?

## Try It

Use the [Chapter 5 practice page]({{ site.baseurl }}/chapters/05/practice/) to build and test a small scene controlled by variables and conditional logic.
