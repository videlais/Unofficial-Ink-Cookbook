---
title: "Tunnels and Threads Practice"
layout: lesson
---

## Try It

Start with this story, which uses a tunnel to describe several objects:

```ink
-> Gallery -> DONE

=== Gallery ===
You walk through the gallery.
-> Describe_Item("painting", "blue") -> Describe_Item("vase", "white") ->->

=== Describe_Item(item, color) ===
The {color} {item} catches your eye.
->->
```

Extend it with these objectives:

1. Add a third call to `Describe_Item` with different arguments.
2. Add another tunnel that describes a room, then call it from `Gallery`.
3. Create three separate knots that each add a line of story text, then use threads to bring them to one shared destination.
4. Compare the output and flow of your tunnel version with the threaded version.

## Testing your story

- Check that each tunnel returns to the expected point.
- Test the nested calls and make sure the outer tunnel returns after its inner tunnels finish.
- Confirm that every thread knot leads to the shared destination.
- Make sure the final flow ends with `DONE` or `END` as intended.

## Lesson navigation

**Previous:** [Threads]({{ site.baseurl }}/chapters/06/threads/)<br>
**Chapter topics:** [Chapter 6 topic index]({{ site.baseurl }}/chapters/06/)
