---
name: visualize
description: Create a self-contained interactive HTML visualization and render it in the Balrog conversation.
---

# Visualize

Use this skill when the user asks for a chart, graph, diagram, interactive visual, simulator or other HTML-based visualization.

1. Create a complete, self-contained HTML document inside `<project-root>/codex-visualizations/`.
2. Use inline CSS and JavaScript. Do not require network access or external assets.
3. After the file exists, emit exactly one directive using this wire format:

`visualize{"path":"<absolute-html-path>","title":"<short-title>"}`

The delimiters are literal private-use Unicode characters: U+E200 before `visualize`, U+E202 before the JSON object and U+E201 after it. Emit the literal characters, not the text `\uE200`, `\uE202` or `\uE201`. The payload must be valid JSON with an absolute `.html` or `.htm` path. Do not wrap the directive in Markdown or a code fence, and do not print it more than once.
