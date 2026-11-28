---
title: "Global, temporary, and constant variables"
layout: lesson
---

### Types of Variables

Ink provides three different categories of variables: **global**, **temporary**, and **constant**. Each serves a different purpose and has different scope and mutability.

> **Note** "Scope" refers to where a variable can be accessed in your code. "Mutability" refers to whether a variable's value can change after it's created.

#### Global Variables

**Global variables** are defined using the keyword `VAR` and can be accessed from anywhere in your ink project. They persist throughout the entire story and are perfect for tracking player stats, inventory, or story state.

> **Important** Global variables must be declared at the top of your ink file, before any knots or story content. This is a requirement of ink's structure.

### Code Example 4.9: Global Variables

```ink
VAR health = 100
VAR playerName = "Adventurer"

Welcome, {playerName}! Health: {health}

-> FIGHT

== FIGHT ==
+ [Attack]
    You attack! The enemy strikes back.
    ~ health = health - 20
    Your health: {health}
    {health <= 0: -> GameOver }
    -> FIGHT
+ {health > 50} [Run away]
    You flee to safety.
    -> DONE

== GameOver ==
You've been defeated!
-> DONE
```

### Interactive Example 4.9: Global Variables

{% include ink-player.html
   story="chapter04/global-vars"
   title="Example: Global Variables"
   height="450px"
%}

#### Temporary Variables

**Temporary variables** are created using the tilde `~` followed by the keyword `temp`. They only exist within the knot or stitch where they're created and are deleted when that knot/stitch ends.

> **Tip** Use temporary variables for calculations you only need momentarily, like random values, intermediate math results, or loop counters. They don't clutter your global namespace.

### Code Example 4.10: Temporary Variables

```ink
VAR health = 50

-> Potion

== Potion ==
+ [Drink a potion]
    ~ temp healAmount = RANDOM(1, 10)
    The potion glows warmly. You heal {healAmount} health!
    ~ health = health + healAmount
    Your health is now {health}.
    -> Potion
+ [Stop drinking potions]
    You've had enough potions.
    -> DONE
```

**Note:** The `RANDOM(1, 10)` function generates a random number between 1 and 10 (inclusive). `healAmount` only exists within the Potion knot.

#### Constant Variables

**Constants** are created using the keyword `CONST`. Like global variables, they can be accessed throughout your project, but unlike globals, their values cannot be changed once set.

> **Warning** Constants are truly constant—attempting to change a constant's value will cause an ink error. Use them for values that should never change, like maximum stats, damage values, or game rules.

### Code Example 4.11: Constant Variables

```ink
VAR enemyHealth = 50
CONST SWORD_DAMAGE = 10
CONST CRIT_DAMAGE = 20

Enemy health: {enemyHealth}

-> FIGHT

== FIGHT ==
+ [Normal attack]
    ~ enemyHealth = enemyHealth - SWORD_DAMAGE
    You deal {SWORD_DAMAGE} damage! Enemy: {enemyHealth}
    {enemyHealth <= 0: -> Victory }
    -> FIGHT
+ [Critical strike]
    ~ enemyHealth = enemyHealth - CRIT_DAMAGE
    Critical! {CRIT_DAMAGE} damage! Enemy: {enemyHealth}
    {enemyHealth <= 0: -> Victory }
    -> FIGHT

== Victory ==
Victory! The enemy is defeated!
-> DONE
```

### Interactive Example 4.11: Constant Variables

{% include ink-player.html
   story="chapter04/constants"
   title="Example: Constant Variables"
   height="450px"
%}

## What the player sees

A global value such as `health` remains available across knots. A temporary value such as `healAmount` is limited to its knot or stitch, while a constant such as `SWORD_DAMAGE` is available throughout but cannot be reassigned.

## When to use this

Choose a global for state used across the story, a temporary for a local calculation, and a constant for a value that should never change.

## Lesson navigation

**Previous:** [Displaying values and data types]({{ site.baseurl }}/chapters/04/data-types-and-values/)  
**Chapter topics:** [Chapter 4 topic index]({{ site.baseurl }}/chapters/04/)  
**Next:** [Comparison operators]({{ site.baseurl }}/chapters/04/comparison-operators/)
