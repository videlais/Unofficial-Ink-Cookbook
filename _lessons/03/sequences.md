---
title: "Sequences"
layout: lesson
---

## Understanding Alternatives

Along with writing text, ink provides a powerful feature called **alternatives**—a programmable way to create sequences of text, cycling content, and randomized output from a collection.

In ink, alternatives are text or code within curly brackets, `{}`. When used in your story, they provide "alternative" content based on how many times they've been encountered.

> **Note** Think of alternatives as ink's way of remembering "how many times have I shown this text before?" and adjusting what appears next based on that memory.

Each element in an alternative is separated by the pipe character, `|`. Different alternative types use special characters at the start to control their behavior.

### Code Example 3.1: Basic Alternatives

```ink
The merchant greets you: "{Hello traveler!|Back again?|Still browsing?}"
```

This is a sequence—the simplest form of alternative. The first time it's encountered, it shows "Hello traveler!", the second time "Back again?", and the third time "Still browsing?" (which repeats thereafter).

### Interactive Example 3.1: Basic Alternatives

{% include ink-player.html
   story="chapter03/basic-alternatives"
   title="Example: Basic Alternatives"
   height="400px"
%}

> **Important** Alternatives automatically track how many times they've been encountered. Each alternative in your story has its own independent counter, allowing you to create rich, varied content throughout your narrative.

---

## Sequences

A **sequence** is a series of values that ink moves through in order until there are no more to show. Once a sequence reaches its last element, it continues showing that final element on all subsequent encounters.

> **Tip** Sequences are perfect for character dialogue that evolves over time, descriptions that get more detailed with each visit, or any content where you want natural progression from first encounter to later visits.

### Code Example 3.2: Using Sequences

```ink
-> Freaking_Out

== Freaking_Out ==
+ [Think more about it]
    {What should I do? | What if I didn't say anything? | Should I ask him out?}
    -> Freaking_Out
```

In this example:

- **First encounter:** "What should I do?"
- **Second encounter:** "What if I didn't say anything?"
- **Third encounter and beyond:** "Should I ask him out?"

### Interactive Example 3.2: Using Sequences

{% include ink-player.html
   story="chapter03/sequences"
   title="Example: Using Sequences"
   height="400px"
%}

---

## What the player sees

A sequence shows its first element on the first encounter, the next element on the second, and repeats its final element after it runs out.

| Alternative | First encounter | Later encounters | After its entries are used |
| --- | --- | --- | --- |
| Sequence | First entry | Next entry in order | Repeats its final entry |
| Cycle | First entry | Next entry in order | Returns to the first entry |
| Once-only | First entry | Next entry in order | Shows nothing |
| Shuffle | A random entry | Another random selection | Continues selecting randomly; there is no fixed final entry |

## When to use this

Use a sequence when a response should progress predictably and then settle on a final line.

## Lesson navigation

**Start here:** [Chapter 2 topic index]({{ site.baseurl }}/chapters/02/)  
**Chapter topics:** [Chapter 3 topic index]({{ site.baseurl }}/chapters/03/)  
**Next:** [Cycles]({{ site.baseurl }}/chapters/03/cycles/)
