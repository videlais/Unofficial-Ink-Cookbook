---
title: "Knot visit counts"
layout: lesson
---

#### Knots as Values

When you place a knot name in curly brackets `{}`, you access its **value**—a number representing how many times it's been visited.

> **Important** Knot values start at 0 (not visited) and increment each time the knot is encountered. A knot visited once has value 1, twice has value 2, and so on.

### Code Example 4.8: Knot Values

```ink
// Example_Knot hasn't been visited yet, so its value is 0
The knot Example_Knot has value {Example_Knot} (not visited).

-> Example_Knot

== Example_Knot ==
// Now we're IN the knot, so it's been visited
This knot's value is now {Example_Knot} (visited once).

-> Example_Knot_Again

== Example_Knot_Again ==
Going back to check...
-> Example_Knot_Check

== Example_Knot_Check ==
After visiting Example_Knot, its value is {Example_Knot}.
-> DONE
```

### Interactive Example 4.8: Knot Values

{% include ink-player.html
   story="chapter04/knot-values"
   title="Example: Knot Values"
   height="400px"
%}

### Testing Knot Values

As mentioned earlier, knots have numeric values that track how many times they've been visited. You can use these values in conditional logic to create sophisticated control flow.

> **Important:** Unvisited knots have a value of `0` (which is equivalent to `false`). Each visit increments the count, so `{KnotName}` checks if it's been visited at least once, while `{KnotName > 2}` checks if it's been visited more than twice.

#### Code Example 4.15: Conditional Knot Testing

```ink
-> CheckProgress

=== CheckProgress ===
{SecretRoom:
    You remember the secret room you discovered.
- else:
    There might be hidden areas you haven't found yet.
}

{SecretRoom > 1:
    You've been to the secret room multiple times.
}

+ {not SecretRoom} [Search for secrets]
    -> SecretRoom
+ {SecretRoom} [Return to the secret room]
    -> SecretRoom
+ [Continue exploring]
    -> DONE

=== SecretRoom ===
You found the secret room!
-> CheckProgress
```

#### Interactive Example 4.15

{% include ink-player.html storyPath="chapter04/knot-conditionals.json" height="400px" %}

## What the player sees

An unvisited knot has a count of 0; each visit increases its count. The conditional example can distinguish a first visit from later returns and show choices based on whether `SecretRoom` has been visited.

## When to use this

Use knot visit counts when story history should affect a later scene, such as changing a greeting or unlocking a route after repeated visits.

#### Objective 4: Track Progress with Knot Values

Use the [Chapter 4 starter story]({{ site.baseurl }}/chapters/04/practice/) for this exercise.

Create a new knot called `SecretArea`. In your `Explore` knot, add a conditional choice that only appears after the player has explored a certain number of times—use the `Explore` knot's visit count to determine this (for example, `{Explore > 3}`). When the player visits `SecretArea`, display different text based on whether it's their first visit or a repeat visit using knot value conditionals.

## Lesson navigation

**Previous:** [If/else and switch logic]({{ site.baseurl }}/chapters/04/if-else-and-switch/)  
**Chapter topics:** [Chapter 4 topic index]({{ site.baseurl }}/chapters/04/)  
**Next:** [Conditional choices]({{ site.baseurl }}/chapters/04/conditional-choices/)
