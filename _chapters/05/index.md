---
title: "Functions and Reusable Knots"
order: 5
chapter_number: 5
layout: chapter
permalink: /chapters/05/
---

## Chapter Summary

This chapter introduces functions, useful built-in queries, and parameterized knots. You will learn when to use a function to calculate or transform a value, when to use a knot to present reusable story content, and how Ink's built-ins can help your story respond to randomness and player activity.

## Learning Objectives

By the end of this chapter, you will be able to:

- Define and call Ink functions with parameters.
- Return values from functions and use them in story text or calculations.
- Recognize the limits of functions, including that they cannot offer choices or divert the story.
- Use built-in functions to generate random values and inspect story state.
- Pass values to knots and use a tunnel to return from a reusable story section.

## Introduction

In the [previous chapter]({{ site.baseurl }}/chapters/04/), you used variables and conditionals to track story state and respond to it. Now you can package repeated logic into **functions** and repeated narrative patterns into parameterized **knots**.

These structures are related, but they do different jobs. A function can calculate a value and return it to the place where it was called. A parameterized knot can receive information and use it in story text; when called as a tunnel, it can return the flow to its caller. Ink also provides built-in functions for common tasks, such as generating random numbers and checking how many turns have passed.

## Lessons

- [Functions]({{ site.baseurl }}/chapters/05/functions/)
- [Built-in functions]({{ site.baseurl }}/chapters/05/built-in-functions/)
- [Parameterized knots]({{ site.baseurl }}/chapters/05/parameterized-knots/)
- [Practice]({{ site.baseurl }}/chapters/05/practice/)

## Summary

Functions package reusable logic. Define one with `=== function name(parameters) ===`, call it with parentheses, and use `~ return` to send a value back to the caller. Functions can use conditions and other functions, but they cannot contain stitches, choices, or story diverts.

Ink's built-in functions handle common tasks. `RANDOM()` generates a value within a range, `SEED_RANDOM()` makes random sequences repeatable for testing, and `TURNS()`, `TURNS_SINCE()`, and `CHOICE_COUNT()` expose useful information about the story's progress.

Parameterized knots reuse narrative sections. They can display story text and control the flow, while tunnel returns (`->->`) let a called section continue back at its caller. Choose a function for reusable logic and a knot for reusable story flow.

## Review Questions

1. How do you define a function, and how do you pass values to its parameters?
2. How can you use a function's returned value in story text or a calculation?
3. Name two things a function cannot do that a knot can.
4. How can `SEED_RANDOM()` help while testing a story?
5. What does `TURNS_SINCE()` return when a target has never been visited?
6. What does `CHOICE_COUNT()` measure?
7. How does a parameterized knot differ from a function?
8. What does `->->` do at the end of a knot called as a tunnel?

## Try It

Use the [Chapter 5 practice page]({{ site.baseurl }}/chapters/05/practice/) to build a village scene with reusable functions and parameterized knots.
