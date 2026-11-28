---
title: "Chapter 4 Practice"
layout: lesson
---

## Try It

Variables and conditional logic are fundamental programming concepts that appear in nearly every programming language. Mastering them in Ink will not only improve your interactive storytelling but also help you develop skills transferable to other coding contexts.

> **Tip:** Start simple and build complexity gradually. Test your code frequently to catch errors early.

### Starter Code

Use this basic story structure as a starting point for your exercises:

```ink
// Variables
VAR playerName = "Adventurer"
VAR gold = 100
VAR health = 100
VAR hasMap = false

-> Introduction

=== Introduction ===
Welcome, {playerName}!

You begin your journey with {gold} gold coins and {health} health.

-> MainHub

=== MainHub ===
What would you like to do?

+ [Check inventory]
    -> CheckInventory
+ [Explore the area]
    -> Explore
+ [Rest]
    -> Rest
+ [End journey]
    -> DONE

=== CheckInventory ===
Your current status:
- Gold: {gold}
- Health: {health}
- Map: {hasMap: You have it!|You don't have one.}

-> MainHub

=== Explore ===
You explore the surrounding area...
-> MainHub

=== Rest ===
You rest for a while...
-> MainHub
```

### Objectives

The focused exercises are part of the related lessons:

- [Objective 1: Work with numeric variables](../data-types-and-values/#objective-1-work-with-numeric-variables)
- [Objective 2: Add string variables and choices](../data-types-and-values/#objective-2-add-string-variables-and-choices)
- [Objective 3: Implement boolean logic](../conditional-choices/#objective-3-implement-boolean-logic)
- [Objective 4: Track progress with knot values](../knot-visit-counts/#objective-4-track-progress-with-knot-values)

### Testing Your Story

As you build your story, test it regularly:

- Verify that all variable changes work as expected
- Check that conditional choices appear and disappear correctly
- Ensure you can't get stuck with no choices available
- Confirm that knot visit counters work properly
- Test edge cases like running out of gold or health

> **Important:** Good interactive fiction always gives players meaningful choices. Make sure your conditionals enhance the story rather than restrict it unnecessarily.

[Back to the Chapter 4 topic index]({{ site.baseurl }}/chapters/04/)
