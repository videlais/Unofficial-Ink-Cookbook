---
title: "Organizing Larger Ink Projects"
order: 8
chapter_number: 8
layout: chapter
permalink: /chapters/08/
---

## Chapter Summary

This chapter shows how to organize a growing ink story across multiple source files. You will use `INCLUDE` to combine those files into one story, keep shared variables in dedicated files, and arrange knots and stitches around narrative structures such as acts, chapters, and seasonal content.

## Learning Objectives

By the end of this chapter, you will be able to:

- Plan a file structure that reflects the needs of a larger story.
- Group global variables in dedicated source files.
- Use `INCLUDE` to combine files into one ink story.
- Organize knots and stitches around acts, chapters, or optional content.
- Explain why included files do not create separate namespaces or runtime modules.

## Introduction

The earlier chapters introduced the building blocks of ink: variables, knots, stitches, diverts, and lists. A small story can fit in one file, but a larger project can become difficult to navigate when all of its content is kept together.

Ink lets you split source content into files and combine them with `INCLUDE`. You can separate shared state from narrative content, or keep each act, chapter, or seasonal story section in its own file. These files still form one story when included, so the structure helps you and your collaborators organize the project without changing how knots and variables work.

## Lessons

- [Planning a project file structure]({{ site.baseurl }}/chapters/08/project-structure/)
- [Using INCLUDE]({{ site.baseurl }}/chapters/08/using-include/)
- [Organizing narrative structures]({{ site.baseurl }}/chapters/08/narrative-structures/)
- [Larger project practice]({{ site.baseurl }}/chapters/08/practice/)

## Summary

Use separate source files to group shared variables and narrative content in a way that suits your project. Put `INCLUDE` directives at the top of a file, outside knots, to combine those files into one story.

An included file does not create its own namespace or run-time module. Knots and variables are still part of the same story, so use clear names and make sure diverts point to valid knots and stitches. Organize files around your writing workflow—such as acts, chapters, or seasonal content—rather than splitting content without a purpose.

## Review Questions

1. What problem can splitting a large story across files help solve?
2. Where should an `INCLUDE` directive appear?
3. Does including a file create a separate namespace for its knots and variables?
4. How might you organize files for a story with several acts and seasonal scenes?
5. Where could you place global variables shared by several narrative files?
6. If seasonal content is included in a project, what controls whether the player can reach it?

## Try It

Use the [larger project practice page]({{ site.baseurl }}/chapters/08/practice/) to organize a small story into shared state, chapter, and seasonal files.
