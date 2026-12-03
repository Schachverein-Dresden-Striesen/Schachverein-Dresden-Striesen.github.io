---
name: jekyll-web-review
description: Review this Jekyll website's HTML, UX, and accessibility when explicitly asked for a UI, UX, or accessibility review.
---

# Jekyll Web Review

Use this skill only for an explicit UI, UX, or accessibility review. It is an optional review aid, not a required step for routine website edits. Normal website changes still follow the Jekyll build and rendered-site inspection in `DEVELOPER.md`.

Review the requested source files or patterns, focusing on:

- Semantic HTML and a logical heading hierarchy
- Descriptive links and buttons, labeled form controls, and useful image alternatives
- Keyboard access, visible focus, and sufficient text and control contrast
- Responsive layouts, readable content, and overflow at narrow viewport widths
- Jekyll source files rather than generated `_site` output, unless generated output is specifically requested

Report only actionable findings, one per line, in this format:

`file:line – problem – concrete correction`

If there are no actionable findings, say `Keine Befunde.` Do not add general praise or speculative redesign suggestions. If no files or patterns are specified, ask which files to review.
