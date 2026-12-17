---
title: "Combining lists"
layout: lesson
---

Values from one list can be used in other list variables. This lets you keep the full set of possible values in separate lists and combine selected values into a story-wide collection, such as a set of clues.

### Combining items from several lists

In this example, a random item and a random room are selected, then stored together in `CLUE`.

#### Code Example 7.1: Combining item and room clues

```ink
LIST Items = (Dagger), (Lead_Pipe), (Spanner), (Candlestick), (Revolver), (Rope)
LIST Rooms = (Dining_Room), (Lounge), (Kitchen), (Study), (Hall), (Billiard_Room), (Conservatory), (Ballroom), (Library), (Cellar)
VAR CLUE = ()

~ temp item = LIST_RANDOM(Items)
You found {item}.

~ temp room = LIST_RANDOM(Rooms)
You are in the {room}.

~ CLUE += item
~ CLUE += room

Current clues are: {CLUE}
```

`Items` and `Rooms` define different groups of possibilities. `CLUE` collects the values selected from both groups.

### Testing collected clues

You can use a function to package a repeated membership test. The list variable must be declared before story content, then the function can test whether the collected clues include a particular person.

```ink
LIST allPeople = (Major_Mustard), (Lt_Lemon), (Sam_White)
VAR clues = ()

~ temp randomPerson = LIST_RANDOM(allPeople)
~ clues += randomPerson

Who do you accuse?
* [Major Mustard]
    {checkClues(Major_Mustard):
    - 1:
        It is her!
    - 0:
        It is not her!
    }
    -> DONE
* [Lt. Lemon]
    {checkClues(Lt_Lemon):
    - 1:
        It is him!
    - 0:
        It is not him!
    }
    -> DONE
* [Sam White]
    {checkClues(Sam_White):
    - 1:
        It is them!
    - 0:
        It is not them!
    }
    -> DONE

=== function checkClues(person) ===
~ return clues ? person
```

The function returns whether the selected person is present in `clues`. This keeps the membership test in one place so each choice can use the same logic.

## What the player sees

The story can display a combined list of clues while still keeping item and location options organized in their own lists.

## When to use this

Combine lists when values belong to different categories but need to be tracked together later, such as an item and location that form a clue.

## Lesson navigation

**Previous:** [Comparing lists]({{ site.baseurl }}/chapters/07/comparing-lists/)<br>
**Chapter topics:** [Chapter 7 topic index]({{ site.baseurl }}/chapters/07/)<br>
**Next:** [List practice]({{ site.baseurl }}/chapters/07/practice/)
