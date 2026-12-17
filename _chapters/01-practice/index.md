---
title: "Entering Brackenford"
order: 1.5
chapter_number: 1.5
layout: practice
permalink: /chapters/01-practice/
---

## Scenario

You are a fantasy traveler arriving at the gates of Brackenford just before sunset. Two guards ask why you want to enter. Your response shapes the conversation. You can ask for shelter, ask whether the town needs help, or keep your answer brief. Nested choices let you add a detail to your response, and gathering points bring those branches back together so the story can continue with a shared exchange at the gate.

After the guards hear you out, you can ask for directions, thank them, or wait quietly. The example uses only Chapter 1 concepts: top-to-bottom flow, choices, nested weaves, selective output, gathering points, glue, and comments. It does not use knots, diverts, or variables.

## Structure Description

This example uses a *branch and bottleneck* pattern where the player is given choices, those options lead to branches, but the structure then "bottlenecks" back to the gathering point from the first-level of the weave.

When creating branching dialogue, this is a useful pattern for using weaves and gathering points to allow players to explore different options and outcomes without needing to create too many different branches as outcomes of those paths.

## Code

```ink
/*
A Chapter 1 example: flow, choices, nested weaves, selective output,
gathering points, glue, and comments.
*/
You approach the gates of Brackenford at sunset. The tall, stone walls glow red in the last light of day.

Two guards watch the road. The first you recognize as Captain Rhea and a second you have not seen and appears to be younger.

Captain Rhea regards you. "Business?"

* [Ask politely for entry.] "Good evening. May I enter the town?"
    Rhea's expression softens.
    ** [Say you need a warm bed.] "I need a place to rest before nightfall."
        "The Lantern Inn is near the fountain," she says.
    ** [Say you are looking for work.] "I am looking for honest work."
        "Check the notice board by the well," says the younger guard.
    -- // The two polite answers gather here.
    The guards exchange a quiet nod.

* [Ask whether the town needs help.] "Is there trouble on the road?"
    Captain Rhea watches you carefully.
    ** [Offer to help.] "If someone needs help, I can lend a hand."
        "A supply cart is overdue," she says.
    ** [Ask for more information.] "What kind of trouble?"
        "A few wolves have been seen near the eastern road."
    -- // These questions return to the same point.
    The younger guard steps aside.

* [Give a short answer.] "I am passing through."
    The captain studies your travel-worn cloak.
    "Then be on your way before curfew."

- // First gather: each approach returns to the gate.
// This is the bottleneck where all choices collapse to before the next weave.

The guards return to their posts.
"Before you enter, do you have one last question?"

* [Ask for directions.] "Where can I find the market?"
* [Thank the guards.] "Thank you for letting me pass."
* [Say nothing more.] You nod and wait for the gate.
-

The gate creaks open. <>
Warm lamplight spills into the road.
You step beneath the arch and enter Brackenford.
```

## Running Example

{% include ink-player.html
   story="chapter01/town-gate-practice"
   title="Practice: Entering Brackenford"
   height="650px"
%}

## Extend the example

How could you extend this story using only the concepts from Chapter 1?

1. What new greeting could the hero choose, and how would you use selective output to show different choice text and dialogue?
2. What nested question could follow one of the guards' responses, and where would you place its matching gather?
3. How could you add another group of choices that rejoins the story before the gate opens?
4. Which two lines could you connect with glue, and how would that change the paragraph the player sees?
5. What comments would help another writer understand the purpose of each weave and gather?
