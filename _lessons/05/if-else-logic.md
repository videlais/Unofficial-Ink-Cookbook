---
title: "If/else logic"
layout: lesson
---

An if/else block runs one section when a condition is true and another when it is false. Start the condition immediately after `{`; use `- else:` for the alternative branch.

### Code Example 5.2: Responding to health

```ink
VAR health = 35

{health > 50:
    You are ready to keep exploring.
- else:
    You should rest before going on.
}
```

The player sees:

```
You should rest before going on.
```

You can add more tests to make several ordered branches. Ink checks them from top to bottom and runs the first matching branch:

```ink
{health >= 75:
    You feel strong.
- health >= 50:
    You are doing well.
- health >= 25:
    You are hurt, but can continue.
- else:
    You can barely stand.
}
```

With `health` set to `35`, this displays “You are hurt, but can continue.”

## What the player sees

Only the selected branch appears. In the first example, `health > 50` is false, so the `else` branch runs.

## When to use this

Use if/else blocks to select story text or update state based on a test. Put more specific conditions before broader ones when you chain several branches.

## Lesson navigation

**Previous:** [Comparison operators]({{ site.baseurl }}/chapters/05/comparison-operators/)  
**Chapter topics:** [Chapter 5 topic index]({{ site.baseurl }}/chapters/05/)  
**Next:** [Switch-style logic]({{ site.baseurl }}/chapters/05/switch-statements/)
