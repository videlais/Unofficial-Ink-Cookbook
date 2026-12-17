---
title: "Testing and changing list values"
layout: lesson
---

Ink provides operators for testing whether values are enabled in a list. You can also add and remove values as the story progresses.

### Testing for inclusion

Use `?` or `has` to test whether a list contains all of the specified enabled values. Use `!?` or `hasnt` to test whether it does not contain all of them.

```ink
LIST moods = (happy), (angry), (sad), (melancholy)

{ moods ? (happy, angry): Both happy and angry are enabled. }
{ moods has (happy, angry): Both happy and angry are enabled. }
```

The keyword `has` provides the same test as `?`. Put multiple values inside parentheses when testing a group.

The inverse forms mean that at least one of the specified values is not enabled; they do not mean that none of the values are enabled.

```ink
LIST moods = happy, (angry), sad, melancholy

{ moods !? (happy, angry): At least one of happy or angry is not enabled. }
{ moods hasnt (happy, angry): At least one of happy or angry is not enabled. }
```

To test that neither value is enabled, test each one separately:

```ink
LIST moods = happy, angry, sad, melancholy

{ moods hasnt happy && moods hasnt angry: Neither happy nor angry is enabled. }
```

### Adding list values

Use `+=` to add an enabled value to a list variable. The value must be associated with a list in the story.

```ink
LIST Items = (Dagger), (Lead_Pipe), (Spanner), (Candlestick), (Revolver), (Rope)
LIST clues = (Main_Room)

~ clues += (Dagger)

Current clues: {clues}
```

The `+=` operator adds the item to the current value of `clues`.

### Removing list values

Use `-=` to remove a value from a list.

```ink
LIST Items = (Dagger), (Lead_Pipe), (Spanner), (Candlestick), (Revolver), (Rope)
LIST clues = (Main_Room)

~ Items -= (Dagger)
~ clues += (Dagger)

Current clues: {clues}
```

Here, the dagger is removed from `Items` before it is added to `clues`.

## What the player sees

Inclusion tests let your story show or hide text and choices based on list state. List operators also let you update that state when the player finds, uses, or loses an item.

## When to use this

Use inclusion tests when story content depends on whether a value is enabled. Use `+=` and `-=` to update inventory, clues, or any other collection of story state.

## Lesson navigation

**Previous:** [List functions]({{ site.baseurl }}/chapters/07/list-functions/)<br>
**Chapter topics:** [Chapter 7 topic index]({{ site.baseurl }}/chapters/07/)<br>
**Next:** [Comparing lists]({{ site.baseurl }}/chapters/07/comparing-lists/)
