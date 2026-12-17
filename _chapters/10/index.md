---
title: "External Functionality"
order: 10
chapter_number: 10
layout: chapter
permalink: /chapters/10/
---

## Chapter Summary

Ink stories can call functions supplied by the game or another host runtime. In this chapter, you will declare external functions with `EXTERNAL`, connect them to runtime code, and pass values in both directions. You will also learn when to use an external function and how to avoid unexpected side effects.

## Learning Objectives

By the end of this chapter, you will be able to:

- Declare an external function in ink and call it from a story.
- Bind a matching host-side function in a runtime.
- Pass arguments from ink and use return values from the host.
- Share state between ink and the game runtime.
- Distinguish actions with side effects from safe, repeatable queries.

## Introduction

Ink is designed to manage narrative flow and story state. A game, however, may need to play a sound, check its inventory, or update a score. An **external function** connects an ink story to a function provided by the host game or runtime.

The connection has two parts: ink declares the function's name and parameters, and the host binds code that implements it. When ink calls that function, it can send values to the host and use a returned value in the story. The exact binding API depends on the runtime integration.

## Lessons

- [Declaring external functions]({{ site.baseurl }}/chapters/10/declaring-external-functions/)
- [Passing data between ink and the runtime]({{ site.baseurl }}/chapters/10/passing-data/)
- [External actions and safe queries]({{ site.baseurl }}/chapters/10/external-actions/)
- [External function practice]({{ site.baseurl }}/chapters/10/practice/)

## Summary

Declare host-provided functions with `EXTERNAL` at the top level of an ink file, then bind matching functions in the host before the story calls them. Ink can pass arguments to the host and use returned values. The host can also read and set Ink variables to share ongoing story state.

Use external functions for work that belongs to the game, such as audio, inventory checks, and game actions. Keep side effects deliberate: Ink may look ahead while preparing text, so only mark an external function safe for lookahead if calling it more than once has no side effects.

## Review Questions

1. What does an `EXTERNAL` declaration tell ink?
2. What must the host runtime do before ink calls an external function?
3. How can an external function pass a value back into ink?
4. What are two ways for the game to provide information to an ink story?
5. Why should playing a sound generally be treated differently from checking inventory?
6. When is an external function safe to run during lookahead?

## Try It

Use the [external function practice page]({{ site.baseurl }}/chapters/10/practice/) to connect a short ink story to game-side inventory, audio, and score functions.

