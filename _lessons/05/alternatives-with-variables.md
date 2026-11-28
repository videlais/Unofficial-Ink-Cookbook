---
title: "Alternatives with variables"
layout: lesson
---

Alternatives can provide changing or random text, while variables let the story remember a value. Assign an alternative to a variable after declaring it when you need to reuse the selected result.

### Code Example 5.6: Remembering a selected day

```ink
VAR day = ""

~ day = "{~Monday|Tuesday|Wednesday|Thursday|Friday|Saturday|Sunday}"

Today is {day}.
{day == "Monday":The week is just beginning.}
```

One possible output is:

```
Today is Thursday.
```

The selected day can be any of the listed values. The same stored value is used both in the first line and in the conditional test. Declaring `day` as an empty string first gives it an initial value; the story assigns the alternative result when it runs.

## What the player sees

The player sees the selected day. If the selection is Monday, the additional sentence appears; otherwise, only the day is shown.

## When to use this

Save an alternative result in a variable when the story needs to refer to the same selection more than once or use it in later conditional logic.

## Lesson navigation

**Previous:** [Conditional choices]({{ site.baseurl }}/chapters/05/conditional-choices/)  
**Chapter topics:** [Chapter 5 topic index]({{ site.baseurl }}/chapters/05/)  
**Next:** [Chapter 5 practice]({{ site.baseurl }}/chapters/05/practice/)
