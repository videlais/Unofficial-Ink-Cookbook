---
title: "Functions"
order: 6
chapter_number: 6
layout: chapter
permalink: /chapters/06/
---

## Chapter Summary

Functions package reusable logic in ink. They can accept values, return a result, and help keep repeated calculations or tests in one place. This chapter explains how to define and call functions, work with parameters and return values, change values by reference, and use recursion safely.

## Learning Objectives

By the end of this chapter, you will be able to:

- Define and call an ink function.
- Pass arguments to a function through parameters.
- Return values and use them in story text or conditions.
- Change a caller's variable with a reference parameter.
- Explain how functions differ from knots and when recursion needs a stopping condition.

## Table of Contents

- [Chapter Summary](#chapter-summary)
- [Learning Objectives](#learning-objectives)
- [Introduction](#introduction)
- [Defining and Calling Functions](#defining-and-calling-functions)
- [Using Parameters](#using-parameters)
- [Returning Values](#returning-values)
- [Changing Values by Reference](#changing-values-by-reference)
- [Function Limits and Recursion](#function-limits-and-recursion)
- [Summary](#summary)
- [Review Questions](#review-questions)
- [Try It](#try-it)

## Introduction

Earlier chapters introduced variables, choices, knots, and diverts. Functions build on those ideas by letting you package reusable logic under a name. Instead of repeating a calculation or condition, you can call the same function wherever you need its result.

An ink function is written as a special knot with the `function` keyword. Unlike a regular knot, a function returns control to the place it was called from. It can also return a value for the story to use.

## Defining and Calling Functions

A function definition begins with `=== function`, followed by its name and parentheses. Call the function by writing its name with parentheses, even when it takes no arguments.

### Code Example 6.1: A function that returns a value

```ink
The value after adding one to four is {add_one(4)}.

=== function add_one(value) ===
    ~ return value + 1
```

The player sees:

```
The value after adding one to four is 5.
```

The definition names the function `add_one` and gives it one parameter, `value`. When the story calls `add_one(4)`, ink uses `4` for that parameter and returns `5`.

Functions can also be called on a code line. This is useful when you want to save a result for later:

```ink
VAR result = 0

~ result = add_one(4)
Saved result: {result}

=== function add_one(value) ===
    ~ return value + 1
```

## Using Parameters

Parameters let a function work with different inputs. The values in parentheses when you call a function are its **arguments**; ink assigns them to the matching parameters in the definition.

### Code Example 6.2: Passing multiple arguments

```ink
The total price is {price_with_tax(8, 0.25)} coins.

=== function price_with_tax(price, tax_rate) ===
    ~ return price * (1 + tax_rate)
```

The player sees:

```
The total price is 10 coins.
```

Here, `8` becomes `price` and `0.25` becomes `tax_rate`. The function can then use those parameter values in its calculation. Parameters are local to the function call, so the same function can be used with different arguments elsewhere in the story.

## Returning Values

Use `~ return` to send a value back from a function. A returned value can be displayed in story text, assigned to a variable, or used in a condition. Functions can return numbers, text, Boolean values, and other ink values.

### Code Example 6.3: Returning text from a function

```ink
VAR health = 8

Health status: {health_description(health)}

~ health = 3
Health status: {health_description(health)}

=== function health_description(value) ===
{
- value > 5:
    ~ return "ready"
- else:
    ~ return "tired"
}
```

The player sees:

```
Health status: ready
Health status: tired
```

The function returns a different string depending on its argument. The function itself does not choose a story path; it provides a value that the calling story can display or test.

A function does not have to return a value. It can also be used to group reusable logic that changes story state, as shown with reference parameters next.

## Changing Values by Reference

By default, a function parameter receives a value for the function to use. Add `ref` before a parameter when the function should change the variable passed by the caller.

### Code Example 6.4: Updating a value by reference

```ink
VAR gold = 10

~ add_bonus(gold, 5)
You now have {gold} gold.

=== function add_bonus(ref amount, bonus) ===
    ~ amount += bonus
```

The player sees:

```
You now have 15 gold.
```

Because `amount` is declared with `ref`, adding to it also changes `gold`. The `bonus` parameter is an ordinary value and is not changed by the function.

## Function Limits and Recursion

Functions can call other functions, print content, return values, and call themselves. They cannot contain stitches, offer choices, or use diverts to move the story elsewhere. Use a knot when you need to move the story or present choices; use a function for reusable logic.

A function that calls itself is **recursive**. Every recursive function needs a stopping condition, often called a base case, so that the calls eventually end.

### Code Example 6.5: A recursive function

```ink
The sum from one to five is {sum_to(5)}.

=== function sum_to(number) ===
{
- number <= 0:
    ~ return 0
- else:
    ~ return number + sum_to(number - 1)
}
```

The player sees:

```
The sum from one to five is 15.
```

When `sum_to(5)` runs, it adds `5` to the result of `sum_to(4)`, continuing until the argument reaches `0`. That base case returns `0` and lets the earlier calls finish. Without it, the function would keep calling itself.

## Summary

- Define a function with `=== function name(parameters) ===`.
- Call it with its name and parentheses; provide one argument for each parameter.
- Use `~ return` to provide a result to the calling story.
- Use a `ref` parameter when the function must change the caller's variable.
- Functions return to their call site and cannot contain choices or story diverts.
- Recursive functions need a base case that stops further calls.

## Review Questions

1. How does a function call differ from diverting to a knot?
2. What is the difference between an argument and a parameter?
3. What does `~ return` do?
4. When should a parameter be marked with `ref`?
5. Why does a recursive function need a base case?

## Try It

Write a function named `discounted_price` that accepts a price and a discount rate, then returns the discounted price. Call it with a price of `20` and a discount rate of `0.25`, and display the result. The expected price is `15`.
