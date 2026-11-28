---
title: "Displaying values and data types"
layout: lesson
---

## Working with Code

Like many other scripting languages, ink provides the concept of **variables**—containers that store and track values during your story. Variables in ink can take different forms and serve various purposes, from tracking health points to remembering a character's name.

When using variables in ink, you'll write more direct code than you have with choices and diverts. While variables are declared using keywords (covered later in this chapter), changing their values requires understanding how ink handles programming operations.

> **Important** Previously, your ink "programming" consisted of knots, diverts, and alternatives—structural elements for navigation and variation. Variables introduce true computational programming: math, logic, and state tracking.

Ink code that manipulates variables takes two forms: **single line** or **multiple line** operations.

### Single Line Code

A single line of programming in ink starts with the tilde character, `~`. It signifies that an operation happens only on that line, and ink should process the next line normally.

> **Tip** Think of the tilde (`~`) as ink's way of saying "this line is code, not story text." It's how you tell ink to perform calculations or change variable values without displaying anything to the player.

### Code Example 4.1: Single Line Operations

```ink
VAR health = 10

You take damage!
~ health = health - 1

Your current health is {health}.
```

The tilde line subtracts 1 from health without displaying anything. Only the narrative text and the health value appear to the player.

### Multiple Line Code

For programming that spans multiple lines, opening and closing curly brackets `{}` create a code block. This is used for conditional testing (covered later) and complex logic.

> **Note** Multi-line code blocks are especially useful for if-else logic, where you need to test conditions and execute different code based on the results.

### Code Example 4.2: Multiple Line Operations

```ink
VAR health = 5

You take a devastating hit!

{health > 0:
    ~ health = health - 1
    You're hurt but still standing. Health: {health}
- else:
    You collapse, defeated.
    -> DEATH
}

== DEATH ==
Game Over.
-> END
```

---

## Variables

In programming terminology, a **variable** is something that can change. A common metaphor is a bucket or container: the variable represents a value while the program runs. You can "look into" the bucket to see its value or "change" what's inside by replacing it or adding to it.

> **Note** The term "variable" comes from "varies"—these containers hold values that can vary (change) as your story progresses.

### Displaying Variable Values

Variable values can be displayed by placing the variable name within curly brackets, `{}`. This allows you to show statistics, scores, or other tracked information to players.

### Code Example 4.3: Displaying Variables

```ink
VAR health = 100
VAR name = "Hero"
VAR hasKey = false

{name} stands ready for adventure.
Current health: {health}
Carrying a key: {hasKey}
```

When this runs, the player sees:
```
Hero stands ready for adventure.
Current health: 100
Carrying a key: false
```

### Types of Data

Ink supports several different types of data that variables can store. Understanding these **data types** is crucial for using variables effectively.

#### Numbers

Variables can hold any numeric value, including both whole numbers (integers) and decimal numbers (floats).

> **Tip** Ink handles both integers (1, 5, 100) and decimals (4.5, 0.25, 99.9) seamlessly. Use decimals when you need precision, like for damage multipliers or percentage calculations.

Numbers support mathematical operations:
- **Addition:** `+`
- **Subtraction:** `-`
- **Multiplication:** `*`
- **Division:** `/`
- **Modulo (remainder):** `%`

### Code Example 4.4: Working with Numbers

```ink
VAR gold = 100
VAR price = 25
VAR discount = 0.5

You have {gold} gold coins.

~ gold = gold - price
After buying the sword: {gold} gold

~ gold = gold * discount
After the mysterious curse halves your gold: {gold} gold

VAR remainder = 10 % 3
Ten divided by three leaves a remainder of {remainder}.
```

> **Important** The modulo operator (`%`) returns the remainder after division. For example, `10 % 3 = 1` because 10 divided by 3 is 3 with a remainder of 1. This is useful for cycling through values or checking if numbers are even/odd.

### Interactive Example 4.4: Numeric Variables

{% include ink-player.html
   story="chapter04/numbers"
   title="Example: Numeric Variables"
   height="450px"
%}

#### Strings

In programming terminology, a **string** is a collection of characters (letters, numbers, spaces, punctuation) enclosed in double quotation marks.

> **Warning** In ink, string manipulation is limited. You cannot concatenate (join) strings or perform complex operations. Strings are primarily for storage and comparison.

### Code Example 4.5: Working with Strings

```ink
VAR playerName = "Alice"
VAR npcResponse = "Welcome to my shop"

{npcResponse}, {playerName}!

// String comparisons:
{playerName == "Alice": You are Alice! }
{playerName != "Bob": You are not Bob. }
{"Welcome" ? npcResponse: The NPC said welcome. }
```

String operations:
- **Equality:** `==` (tests if strings are identical)
- **Inequality:** `!=` (tests if strings are different)
- **Substring:** `?` (tests if right string appears in left string)

#### Booleans

**Boolean** values are named after George Boole, who created boolean algebra. In programming, boolean values represent binary states: `true` or `false`, `1` or `0`, yes or no.

> **Note** Booleans are the result of all conditional tests. When you check `health > 0`, the result is a boolean: either true (health is greater than 0) or false (it isn't).

### Code Example 4.6: Working with Booleans

```ink
VAR hasKey = false
VAR doorUnlocked = false

{hasKey: You have the key. }
{not hasKey: You don't have the key. }

~ hasKey = true
~ doorUnlocked = hasKey

{doorUnlocked: The door is now unlocked! }
```

### Interactive Example 4.6: Boolean Variables

{% include ink-player.html
   story="chapter04/booleans"
   title="Example: Boolean Variables"
   height="400px"
%}

#### Text of Diverts

Because variables can hold strings, they can also store the "target" of a divert. While limited in application, this can be useful for saving navigation paths in complex projects.

> **Tip** Divert variables are advanced features. They're most useful in procedurally generated stories or when you need to dynamically choose destinations based on game state.

### Code Example 4.7: Divert Variables

```ink
VAR nextLocation = -> Market

You decide where to go next.

* [Head to the market]
    ~ nextLocation = -> Market
    -> nextLocation
* [Head to the tavern]
    ~ nextLocation = -> Tavern
    -> nextLocation

== Market ==
You arrive at the bustling market.
-> DONE

== Tavern ==
You enter the cozy tavern.
-> DONE
```

## What the player sees

The examples display values inside `{}`. In the numeric example, gold changes from 100 to 75, then to 37.5; `10 % 3` produces 1. Booleans display as `true` or `false`, and strings display their stored text.

## When to use this

Use the data type that matches the information you need to show or calculate: numbers for quantities, strings for text, booleans for flags, and divert values for destinations.

#### Objective 1: Work with Numeric Variables

Use the [Chapter 4 starter story]({{ site.baseurl }}/chapters/04/practice/) for this exercise.

Expand the `Explore` knot to create encounters that change your gold and health values. Create at least three different encounters:

- One that increases gold (finding treasure)
- One that decreases gold (paying a toll or buying something)
- One that decreases health (combat or an accident)

Display the updated values to the player after each encounter and use conditional logic to check if gold or health reach critical thresholds (like gold < 10 or health < 25).

#### Objective 2: Add String Variables and Choices

Continue with the [Chapter 4 starter story]({{ site.baseurl }}/chapters/04/practice/).

Add a `VAR location = "forest"` string variable at the top of your story. In the `Explore` knot, offer the player branching choices that change the location to different values (like "mountain", "village", or "cave"). Display the current location in the `MainHub` knot so players know where they are. Make the encounters in Objective 1 vary based on the current location using conditional logic.

## Lesson navigation

**Start here:** [Chapter 3 topic index]({{ site.baseurl }}/chapters/03/)  
**Chapter topics:** [Chapter 4 topic index]({{ site.baseurl }}/chapters/04/)  
**Next:** [Global, temporary, and constant variables]({{ site.baseurl }}/chapters/04/variable-scope/)
