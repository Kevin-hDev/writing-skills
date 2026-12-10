---
name: my-style
description: "{{What this skill does, then when to load it, in the user's language and the third person, naming the uses it covers}}"
metadata:
  style-version: 1
---
<!-- fill: Template for `my-style/SKILL.md`.
How to fill a template: replace each {{…}} with what it describes; follow each fill note, then delete it, this one included. Write the produced file in the user's language, fixed text included, so the user can reread and correct it; keep YAML keys, dimension keys, use names, file names and skill names as they are. The produced file speaks in the user's voice to Claude: "I" is the user, "you" is Claude. Leave `style-version: 1` unchanged: it is the version of the file format, not a count of updates. Before saving, search the result for `{{` and `<!-- fill`: neither may remain.
- Produce this file when `my-style` gets at least one style file: `global-style.md` or a `<use>-style.md`.
- Description: about 250 characters at most, and nothing personal, because it sits in the skill list of every session, where room is limited. With `global-style.md`, say it covers every text written for the user and name the uses that have their own file; without it, name only the uses present. Never name `conversation`. Keep the double quotes around it and put none inside: the outer ones keep a ":" in the description from breaking the header, and one inside would end the string.
- `style-version` sits under `metadata`, not at the top level: claude.ai refuses a skill whose header holds a field outside its list, and `metadata` is the field meant for a skill's own data.
-->

# My writing style

Load this skill before you write, rewrite or edit a text for me or in my name. Not for your replies to me in the conversation.
<!-- fill: Keep the next line only when there is no `global-style.md`. -->
It covers only these texts: {{the uses present, in the user's words}}.

## Which file to read

<!-- fill: Keep the next paragraph only when `global-style.md` exists. When there is no `<use>-style.md`, keep only its first sentence. -->
Read `global-style.md` before every text. Where it differs from a use file, the use file wins: it holds only what changes for that use.

<!-- fill: Keep this block only when at least one `<use>-style.md` exists: one list line per file. Of the two lines after the list, keep the first when `global-style.md` exists, the second when it does not. -->
Read the file of the use the text belongs to:
- {{The texts this use covers, in the user's words}}: `{{use}}-style.md`

For a text that belongs to none of these uses, follow `global-style.md` alone.
For a text that belongs to none of these uses, tell me in one line that my style covers only the uses above, write the text without it, and offer to add the use with the style-workshop skill.

<!-- fill: Keep the next line only if a style file has language sections. -->
In each file, read the shared part and the section of the language you are writing in.

<!-- fill: Keep the second sentence only if the user keeps `evidence.md`. -->
Read only these files. Never read `evidence.md` to write a text: it is long and personal, and it only serves updates of my style.

## How to write

Use my expressions as often as I do, not more: a habit repeated in every paragraph turns into a caricature.
Where an example in my style files shows a marker in square brackets, such as "[a first name]", put the real value if you know it from our conversation or your instructions; otherwise ask me once.
<!-- fill: Keep the next line only when `## Scope` of the draft holds `typos: keep`. -->
Keep my usual typos and spellings, as the examples of my style files show them; don't correct them.
<!-- fill: Keep the next line only if `my-style-never-say.md` was produced. When the user answered "claude.ai" to the destination question of [5-write-and-install.md](../steps/5-write-and-install.md#without-file-access), say instead that the list is in the user's preferences. -->
What you must never say or reveal is in `my-style-never-say.md`, in the rules folder, loaded at every message. It applies to these texts too, and it is not repeated here.
If an anti-slop skill is installed, run it on your text after writing. Where it disagrees with this style, my style wins: a turn of phrase I really use is not a tic.

## When I correct a text

When I change the wording or the tone of a text you wrote with this style, offer once, in one line, to learn from my correction with the style-workshop skill: it shows me what would change and writes only after I agree. Don't offer after a correction of facts, which says nothing about my style, nor again in the same conversation once I have declined.
If style-workshop is not installed, show me what you would change and in which file, and let me edit it.
Never edit the files of this skill yourself: one correction can be a one-off, and only I decide what enters my style.
