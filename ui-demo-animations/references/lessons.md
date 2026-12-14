# Common mistakes to check before finishing

These come from real reviews of demos built with this skill. Treat each as a check to run before saying "done".

- **Invented UI**: overlays, decision cards or badges that are not in the design get rejected ("what is this?"). Show only the design's elements, or listed gap-fills.
- **Repeating copy**: a section title that restates the hero headline. Compare every heading with the hero.
- **Clear meaning, unclear presentation**: a dense grid of tiny steps with labels like "1 · 3 min" reads as a confusing block. Fix the presentation (tabs by role, a few large numbered steps) before touching the words.
- **Label vs content mismatch**: "28 categories" above ten visible items. If a number is shown, either show everything, add "show all N", or drop the number.
- **Alignment bugs in sliding indicators**: a bar offset by the container's own padding. Verify with measured coordinates, not by eye.
- **Ambiguous "cursor"**: the animated in-scene cursor (moves, clicks) and the real mouse hand are different things. Ask or restate when a term can mean either.
- **Oversized or invisible real cursor**: keep the drag hand at 20px with a dark outline.
- **Scene swaps mid-story and lag on loop two**: swap only after the slowest story; no blur; no will-change on big layers.
- **Empty space inside windows**: windows hug their content.
- **Mobile**: no drag, one centred animated window.
- **Truncated Figma frames** silently lose the right column: compare the render with the screenshot and fetch missing sub-nodes.
- **Background colour**: confirm exact values (#ffffff) rather than "white-ish" tokens.
- **Silent git failure**: a script that swallows a failed commit (no author configured) and then pushes nothing. Set `user.name`/`user.email` and show the real output.
