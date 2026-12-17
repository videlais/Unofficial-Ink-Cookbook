---
title: "Functions"
layout: lesson
---

### Returning a value

A function is a named section of Ink that you can call from another part of your story. Define one by adding the `function` keyword to a knot header. Put its inputs, called **parameters**, in parentheses. A function can return a value with `~ return`.

In this example, `describe_health` takes a number and returns a short description. The returned string can be included directly in a line of story text.

#### Code Example 5.1: Returning a description

```ink
VAR stamina = 72

The traveler looks {describe_health(stamina)}.

=== function describe_health(value) ===
{
    - value >= 80:
        ~ return "strong"
    - value >= 50:
        ~ return "tired"
    - else:
        ~ return "weary"
}
```

The story prints:

```
The traveler looks tired.
```

The function receives `stamina` as its `value` parameter, tests that value, then returns one string. You can also save a return value for later use:

```ink
~ temp description = describe_health(stamina)
```

Call a function by writing its name followed by parentheses. Put its arguments—the values passed into the parameters—inside the parentheses, in the same order as the parameters in the definition. Use empty parentheses when a function has no parameters.

### Keep functions focused

Functions are useful for calculations, formatting, and small pieces of reusable logic. They can call other functions and can include conditional logic. They can also change variables without returning a value.

Functions have limits: they cannot contain stitches, offer choices, or divert the story's flow. Use a knot when you need to show a reusable passage, present choices, or move the player to another story location. A function may print content, but its main job is to return a value or perform a small piece of logic.

## What the player sees

With `stamina` set to `72`, the function returns `"tired"`, which appears in the sentence. The function can be reused with another value without repeating the conditional in the story text.

## When to use this

Use a function when you need reusable logic or a value that can be used in a condition, calculation, or line of text. Use a parameterized knot when the reusable part needs to control story flow or present choices.

## Lesson navigation

**Chapter topics:** [Chapter 5 topic index]({{ site.baseurl }}/chapters/05/)<br>
**Next:** [Built-in functions]({{ site.baseurl }}/chapters/05/built-in-functions/)
