---
name: ink-cookbook-style
description: Maintain the Unofficial Ink Cookbook's educational tone, terminology, and Markdown/Jekyll formatting when drafting or editing its text.
---

# Ink Cookbook tone and formatting

Use this skill editing the textbook, chapter prose, examples, or reader-facing project documentation. Treat the existing text as the source of truth; these are conventions to preserve, not a reason to rewrite unrelated material.

## Voice and teaching approach

- Write for students and hobbyists who may be new to ink. Explain specialized terms and introduce concepts before relying on them.
- Use a warm, clear, encouraging teaching voice. Address the reader directly as “you”; use “we” when guiding them through an example.
- Prefer plain language, short explanations, and concrete examples. Explain what the code does and, where useful, how its output differs from its source.
- Connect new ideas to concepts already introduced. Make cautions practical and frame suggestions as helpful guidance.
- Keep the book welcoming and inclusive. Do not assume specialist knowledge that the text has not introduced.
- Distinguish the language, **ink**, from the **Inky** editor. Preserve the capitalization used by nearby text when editing legacy passages.

## Markdown and Jekyll

- Preserve existing YAML front matter and its values. Chapter pages use `layout: chapter` with `title`, `order`, and `chapter_number`; do not change navigation metadata as a copy edit.
- Follow the page's existing heading hierarchy. Chapter pages commonly use `##` for main sections and `###` for subsections and numbered examples.
- Keep table-of-contents links synchronized with headings when editing a chapter that has a table of contents.
- Use fenced code blocks with the appropriate language tag, especially `ink` for ink source. Use inline code for literal syntax, keywords, symbols, and short snippets.
- Use Markdown italics for emphasis and choice labels, bold for key terms, and quotation marks for text described as player-visible output. Avoid adding emphasis that changes the meaning.
- Use the book's callout blockquotes for reader guidance: `> **Note**`, `> **Important**`, `> **Tip**`, and `> **Warning**`. Match the introduction's wording pattern when adding a new callout; preserve existing punctuation in older material unless that passage is being edited.
- Preserve Jekyll/Liquid tags and front matter as executable markup. Interactive examples use the existing `ink-player.html` include and a story path under `_examples/`; keep the story path and displayed title consistent with the surrounding example.
- Use the existing example labels, such as `Code Example 1.1` and `Interactive Example 1.1`, when adding to a chapter that follows that numbered pattern.

## Chapter structure and examples

- Many newer chapters begin with a summary, learning objectives, and a table of contents, then introduce concepts, demonstrate them, and finish with a summary, review questions, and a “Try It” activity. Follow the structure already present in the target chapter rather than imposing every section everywhere.
- Place an explanation near each example so readers know what to notice. Keep examples small enough to illustrate the concept under discussion, and make interactive examples correspond to the code example they demonstrate.
- When directing readers to interact with an example, retain useful keyboard guidance (Tab and Enter) and source-code alternatives where applicable.
- Preserve existing Ink syntax and behavior when making prose or formatting changes. Do not silently “correct” technical content during a tone-only edit; flag substantive uncertainties separately.

## Editing workflow

1. Read the target passage and nearby sections before changing it.
2. Match the terminology, heading depth, example numbering, and markup used in that file.
3. Make the smallest change that improves clarity or consistency.
4. Check that Markdown links, table-of-contents anchors, code fences, front matter, Liquid includes, and example references remain intact.
5. Do not standardize inconsistencies across unrelated or legacy chapters unless the task explicitly asks for a broader editorial pass.
