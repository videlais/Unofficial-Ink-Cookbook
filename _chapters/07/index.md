---
title: "Using LIST"
order: 7
chapter_number: 7
layout: chapter
permalink: /chapters/07/
---

## Chapter Summary

This chapter introduces Ink's `LIST` type: an ordered collection of named values whose enabled state your story can track. You will learn to define lists, query and change them, test for membership, and combine values from multiple lists.

## Learning Objectives

By the end of this chapter, you will be able to:

- Define an ordered `LIST` and enable its values.
- Use built-in list functions to inspect values and their positions.
- Test whether values are enabled in a list.
- Add and remove values, and compare lists.
- Combine values from multiple lists to track story state.

## Introduction

Variables are useful for tracking individual values such as health or a character's name. When your story needs to track a group of related choices—such as inventory items, clues, or character traits—Ink's `LIST` type can keep those values together.

A list has named values in a defined order. Each value can be enabled or disabled, which lets a story track both the possible values and which ones currently apply. Ink also provides built-in functions and operators for checking and changing list values.

## Lessons

- [List basics]({{ site.baseurl }}/chapters/07/list-basics/)
- [List functions]({{ site.baseurl }}/chapters/07/list-functions/)
- [Testing and changing list values]({{ site.baseurl }}/chapters/07/list-operations/)
- [Comparing lists]({{ site.baseurl }}/chapters/07/comparing-lists/)
- [Combining lists]({{ site.baseurl }}/chapters/07/combining-lists/)
- [List practice]({{ site.baseurl }}/chapters/07/practice/)

## Summary

An Ink `LIST` defines named values in an order. Those values begin disabled unless you enable them, and built-in functions such as `LIST_COUNT()` and `LIST_RANDOM()` help inspect or select enabled values.

Use membership operators to test list state, and `+=` or `-=` to add or remove values. Lists can be compared using their ordered values and combined to track related information such as discovered items and locations.

## Review Questions

1. What does it mean when a value in a list is disabled?
2. How do you enable values in a `LIST` declaration?
3. How does `LIST_COUNT()` differ from `LIST_ALL()`?
4. How can you test whether a value is enabled in a list?
5. What do `+=` and `-=` do when used with list values?
6. Why should list item names be unique?
7. What information does the order of values in a list provide?
8. How could you use values from more than one list to track clues?

## Try It

Use the [List practice page]({{ site.baseurl }}/chapters/07/practice/) to build an inventory that tracks which items a player has found.
