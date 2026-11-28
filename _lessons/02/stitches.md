---
title: "Stitches and visitable locations"
layout: lesson
---

## Stitches

While knots allow us to organize our story into major sections, sometimes we need to break those sections into smaller, more manageable pieces. For this purpose, ink provides **stitches**.

A **stitch** is a sub-section within a knot. Think of knots as chapters in a book and stitches as sections within those chapters. Stitches help organize complex knots without creating entirely separate story sections.

To create a stitch, we use a single equals sign, `=`, followed by the stitch name. Stitches must be defined inside a knot and cannot exist on their own.

> **Important** Stitches belong to knots. You cannot create a stitch outside of a knot, and stitch names only need to be unique within their parent knot.

### Code Example 2.8: Introducing Stitches

```ink
You enter the castle.
-> Castle

== Castle ==
The grand hall stretches before you.

* [Explore the east wing]
    -> east_wing
* [Explore the west wing]
    -> west_wing

= east_wing
You walk down the eastern corridor. Portraits line the walls, their eyes seeming to follow you.
-> END

= west_wing
The western passage leads to the kitchen. The smell of fresh bread fills the air.
-> END
```

### Interactive Example 2.8: Introducing Stitches

{% include ink-player.html
   story="chapter02/stitches-basic"
   title="Example: Introducing Stitches"
   height="400px"
%}

### Addressing Stitches

To divert to a stitch, we use the knot name, followed by a period, then the stitch name: `-> KnotName.StitchName`. If you're already inside the knot, you can simply use the stitch name: `-> StitchName`.

> **Tip** When referencing a stitch from within the same knot, you can omit the knot name. This makes your code more readable and easier to maintain.

### Code Example 2.9: Navigating Between Stitches

```ink
You stand in the town square.
-> Town

== Town ==
= square
The fountain bubbles in the center of the square. Where do you want to go?

+ [Visit the market]
    -> market
+ [Visit the tavern]
    -> tavern
+ [Leave town]
    -> END

= market
The market is bustling with activity. Vendors call out their wares.

* [Buy some supplies]
    You purchase bread and water for your journey.
    -> square
* [Return to square]
    -> square

= tavern
The tavern is warm and inviting. A bard plays in the corner.

* [Order a drink]
    The innkeeper pours you a mug of ale.
    -> square
* [Return to square]
    -> square
```

### Interactive Example 2.9: Navigating Between Stitches

{% include ink-player.html
   story="chapter02/stitches-nav"
   title="Example: Navigating Between Stitches"
   height="450px"
%}

### Combining Stitches with Sticky Choices

Stitches work particularly well with sticky choices to create multiple locations where players can move between different areas.

### Code Example 2.10: Stitches with Sticky Choices

```ink
-> Museum

== Museum ==
= entrance
You're in the museum entrance hall. Glass cases display ancient artifacts.

+ [Examine the Egyptian exhibit]
    -> egyptian
+ [Examine the Greek exhibit]
    -> greek
+ [Visit the gift shop]
    -> gift_shop
* [Leave the museum]
    You exit the museum, satisfied with your visit.
    -> END

= egyptian
You study the hieroglyphics and golden masks. Fascinating!
-> entrance

= greek
Marble statues and pottery fragments tell stories of ancient gods.
-> entrance

= gift_shop
The gift shop sells postcards and replica artifacts.
-> entrance
```

### Interactive Example 2.10: Stitches with Sticky Choices

{% include ink-player.html
   story="chapter02/museum"
   title="Example: Stitches with Sticky Choices"
   height="450px"
%}

> **Note** In Example 2.10, the sticky choices (`+`) allow the player to explore different exhibits multiple times, while the regular choice (`*`) provides a way to exit. This is a common pattern for creating explorable spaces.

Stitches are powerful organizational tools that help keep your story code clean and manageable. They're especially useful when creating locations with multiple sub-locations or scenes with multiple actions.

---

## What the player sees

The player can move from the town square to the market or tavern stitches, then divert back to the square. In the museum example, sticky choices let them revisit exhibits while a regular choice leaves the museum.

## When to use this

Use stitches to organize smaller destinations inside a knot, especially when you are building a location with several places the player can revisit.

## Lesson navigation

**Previous:** [Loops and sticky choices]({{ site.baseurl }}/chapters/02/loops-and-sticky-choices/)  
**Chapter topics:** [Chapter 2 topic index]({{ site.baseurl }}/chapters/02/)
  
**Next:** [Sequences]({{ site.baseurl }}/chapters/03/sequences/)
