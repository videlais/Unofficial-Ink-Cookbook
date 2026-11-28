---
title: "Multi-line alternatives"
layout: lesson
---

## Multi-Line Alternatives

Alternatives are often written inline using curly brackets with entries separated by pipe characters. However, they also have an extended **multi-line format** that's more readable for longer content.

> **Tip** Use multi-line format when your alternative elements are long, contain multiple sentences, or when you want to make your code easier to read and maintain.

When written in multi-line format, each element is separated by a newline and then a hyphen, `-`. Everything on the line following the hyphen is considered part of that element.

### Multi-Line Sequences

The keyword `stopping` is used for multiline sequence alternatives.

### Code Example 3.6: Multi-Line Sequences

```ink
{stopping:
  - I entered the ancient passage.
  - I walked into the ancient passage again.
  - "Hello, ancient passage! We are old friends now."
}
```

### Multiline Cycles

Multiline cycles use the `cycle` keyword.

### Code Example 3.7: Multiline Cycles

```ink
{cycle:
  - I waited.
  - I looked around for a moment.
  - I continued to wait.
}
```

### Multiline Once-Only

The once-only alternative uses the keyword `once` for multiline usage.

### Code Example 3.8: Multiline Once-Only

```ink
{once:
  - Could I really win?
  - Dare I continue?
}
```

### Multi-line Shuffles

Multi-line shuffles use the `shuffle` keyword.

### Code Example 3.9: Multi-line Shuffles

```ink
{shuffle:
  - King of Diamonds.
  - King of Spades.
  - King of Hearts
  - King of Clubs
}
```

---

## What the player sees

Each `-` begins an element on its own line. The selected element follows the behavior named by the block keyword: `stopping`, `cycle`, `once`, or `shuffle`.

## When to use this

Use the multi-line form when alternatives contain full sentences or multiple lines and inline braces would be hard to scan.

## Lesson navigation

**Previous:** [Shuffles]({{ site.baseurl }}/chapters/03/shuffles/)  
**Chapter topics:** [Chapter 3 topic index]({{ site.baseurl }}/chapters/03/)  
**Next:** [Advanced and nested alternatives]({{ site.baseurl }}/chapters/03/advanced-alternatives/)
