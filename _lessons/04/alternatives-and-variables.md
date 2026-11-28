---
title: "Alternatives with variables"
layout: lesson
---

### Combining Variables and Alternatives

Variables and alternatives can work together to create dynamic, varied content that remembers state.

> **Important:** You cannot assign an alternative directly as a variable's initial value (e.g., `VAR day = {~Mon|Tue}` won't work). Instead, declare the variable first, then assign the alternative result using a line of code.

#### Code Example 4.17: Variables with Alternatives

```ink
VAR currentWeather = ""
VAR mood = "neutral"

// Assign a random weather condition
~ currentWeather = "{~sunny|rainy|cloudy|snowy}"

The day is {currentWeather}.

{currentWeather == "sunny":
    ~ mood = "happy"
    The sunshine lifts your spirits!
}

{currentWeather == "rainy":
    ~ mood = "gloomy"
    The rain dampens your mood.
}

Your current mood: {mood}
```

#### Interactive Example 4.17

{% include ink-player.html storyPath="chapter04/alternatives-vars.json" height="350px" %}

> **Tip:** This technique is excellent for creating dynamic descriptions, random events, or procedurally generated content that still maintains consistency throughout your story.

---

## What the player sees

The story selects one weather value and stores it in `currentWeather`. The same value is then displayed and tested to set a matching mood, so later output stays consistent with the chosen weather.

## When to use this

Use a variable when a randomly selected alternative must be remembered and reused later in the story.

## Lesson navigation

**Previous:** [Conditional choices]({{ site.baseurl }}/chapters/04/conditional-choices/)  
**Chapter topics:** [Chapter 4 topic index]({{ site.baseurl }}/chapters/04/)
  
**Next:** [Chapter 5: Managing Project Files]({{ site.baseurl }}/chapters/05/index/)
