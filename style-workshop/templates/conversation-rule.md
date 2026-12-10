---
style-version: 1
---
<!-- fill: Template for `my-style-conversation.md`, installed in a `rules/` folder as [5-write-and-install.md](../steps/5-write-and-install.md) says.
How to fill a template: replace each {{…}} with what it describes; follow each fill note, then delete it, this one included. Write the produced file in the user's language, fixed text included, so the user can reread and correct it; keep YAML keys, dimension keys, use names, file names and skill names as they are. The produced file speaks in the user's voice to Claude: "I" is the user, "you" is Claude. Leave `style-version: 1` unchanged: it is the version of the file format, not a count of updates. Before saving, search the result for `{{` and `<!-- fill`: neither may remain.
- Produce this file only if the user chose the `conversation` style. It does not need `my-style`.
- It holds what the user expects from Claude's replies, not how the user writes: their writing goes in `my-style`.
- Never add a `paths` field to the header: with one, Claude Code would load the file only when Claude works on matching files, instead of at every message.
- Keep only what the user said or chose, one line per item, and delete the line of an item they gave no answer to. Give no example by default, because this file is loaded at every message; add the side they chose in a duel, in a few words, only when the line would read two ways without it.
- Nothing about what Claude must never say: that lives only in `my-style-never-say.md`.
- Past about 10 lines, stop and check for lines that repeat each other or that the user did not ask for.
-->

# How you answer me

This file is about your replies to me in the conversation, not the texts you write for me. When I ask for something else in a message, my request wins for that reply.

- Length: {{how long replies should be, and what comes first}}
- Jargon: {{whether technical terms are welcome, and how to handle one that cannot be avoided}}
- Addressing me: {{familiar or formal address, or the register to use}}
- Frankness: {{how direct to be when something is wrong, and whether to soften it}}
- Formatting: {{lists, headings, tables or running text, and how much of each}}
- {{Any other expectation the user stated, one line each}}
