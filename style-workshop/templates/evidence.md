---
style-version: 1
---
<!-- fill: Template for `my-style/evidence.md`.
How to fill a template: replace each {{…}} with what it describes; follow each fill note, then delete it, this one included. Write the produced file in the user's language, fixed text included, so the user can reread and correct it; keep YAML keys, dimension keys, use names, file names and skill names as they are. The produced file speaks in the user's voice to Claude: "I" is the user, "you" is Claude. Leave `style-version: 1` unchanged: it is the version of the file format, not a count of updates. Before saving, search the result for `{{` and `<!-- fill`: neither may remain.
- Produce this file only if the user agreed to keep it. Fill it from the draft, `style-workshop-draft.md`, before the draft is deleted.
- Keep the neutral markers of the draft ([3-analyze.md](../steps/3-analyze.md#quotes-without-private-facts)), and add one wherever a private fact is left: an update needs the wording, not the facts, and the file is less sensitive without them.
- Never copy the never-say answers of the draft's `## Scope`: they live only in `my-style-never-say.md`, the only "never say" list.
- Under each section, group by use with a `### {{use}}` heading, using the exact use names, `global` included. Delete a section that has nothing in it, heading included: an update reads a missing section as empty ([update.md](../steps/update.md#reading-files-you-did-not-write)), and writes it back in this form when it has something to add there. Write each section heading as `## Context`, `## Material`, `## To confirm` or `## Set aside`, followed by its name in the user's language, so that an update finds them.
-->

# The evidence behind my style

This file holds my own writing and the answers I gave while building my style. It is personal: it stays out of Git and out of shared folders. It can be deleted at any time: my style keeps working, and only a future update would ask again for what it holds.

Claude: never read this file to write a text. Read it only to update my style with the style-workshop skill.

## Context

<!-- fill: Only what a future update needs to make new exercises, and nothing that a style file already says. -->
- {{What the user does and whom they write to, in two lines, with neutral markers}}
- {{Whether Claude corrects the typos and spelling of the user's material, or keeps them}}

## Material

<!-- fill: One entry per piece of material, labelled with the name of the collect file it came from, without `.md`, so that an update knows how much weight each piece carries. Per way:
- `retouch-paragraphs`: the direction, Claude's paragraph, then the user's version, or "kept" or "never", and the `thin` mark when the draft has it;
- `duels`: the dimension key, the two sides in a few words, then the side chosen, "no preference" or the user's own version, and the `position` mark when the draft has it;
- `free-writing`: the situation, then the user's text;
- `existing-texts`: the excerpts kept in the draft (opening, closing, passage, phrasings), never the whole text;
- `chat-history`: only the excerpts quoted as proof, never the whole sample, because the user's messages to Claude may hold anything;
- `other-peoples-texts`: what the user liked or disliked, in a few words, never the text itself: it belongs to someone else and is never proof of the user's voice. -->

### {{use}}

- {{collect file name}}: {{the piece, as the note above says}}

## To confirm

<!-- fill: Every finding still `to-confirm` after the recap, one line each, with the same fields in the same order as its line in the draft, so that an update can put it back into a new draft as it is. -->

### {{use}}

{{The to-confirm lines of this use, copied from the draft}}

## Set aside

<!-- fill: The findings the user rejected at the recap or the test. An update reading the same material would find them again and offer them again; this section stops that. -->

### {{use}}

- {{dimension key}}: {{what Claude had concluded}} — {{what the user said instead}}
