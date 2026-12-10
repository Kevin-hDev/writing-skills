---
style-version: 1
---
<!-- fill: Template for `my-style/global-style.md`.
How to fill a template: replace each {{…}} with what it describes; follow each fill note, then delete it, this one included. Write the produced file in the user's language, fixed text included, so the user can reread and correct it; keep YAML keys, dimension keys, use names, file names and skill names as they are. The produced file speaks in the user's voice to Claude: "I" is the user, "you" is Claude. Leave `style-version: 1` unchanged: it is the version of the file format, not a count of updates. Before saving, search the result for `{{` and `<!-- fill`: neither may remain.
- Produce this file only if the user chose a global style. A user who chose only particular uses has no `global-style.md`.
- Write one section per dimension that has at least one line for this entry in `## Confirmed`, in the order [3-analyze.md](../steps/3-analyze.md) defines them, so that every style file lines up and an update finds a section without reading the whole file. Skip every other dimension: no empty section and no "nothing observed", because an absent section costs nothing and a missing proof is not a rule.
- Heading: the dimension key, then its name in the user's language. The key lets an update find the section whatever the language of the file.
- Rule line: one line per rule, the rule first, as an instruction to Claude in the imperative, then one example in quotation marks. A rule with no proof from the user stays out: a style made of adjectives teaches Claude nothing. A rule that states an absence ("no exclamation marks"), confirmed by the user's yes at the recap, has no words of theirs to show it: it ends with "(confirmed)" in the user's language instead of an example. An absence the user stated themselves keeps what they said as its example, as the next note says.
- Example: the user's own words, reduced to the turn of phrase. Keep the neutral markers of the draft, reduced as [3-analyze.md](../steps/3-analyze.md#quotes-without-private-facts) says: the file needs the wording, not the user's private facts. When the rule comes from something the user said about their writing, quote what they said. When its only proof is a duel choice or a paragraph kept as it was, the words are Claude's: add "(chosen)" in the user's language after the example, so that no one takes them for the user's writing. With `typos: keep` in `## Scope`, the example keeps the user's slips as written; otherwise it is corrected.
- `avoided-words` holds words and turns of phrase the user does not write: the rule quotes the word, and what the user wrote in its place, if anything, is the example. A subject, a fact or a name the user does not want said or revealed goes only in `my-style-never-say.md`, and a word already listed there is left out here: that file is the only "never say" list, and it is loaded at every message.
- Merge findings that say the same thing into one rule, and drop a rule any careful writer would follow anyway: this file is read before every text, so each line costs every time. Past about 40 rules, stop and check for rules that repeat each other or would not change what Claude writes.
-->

# My writing style: global

These rules apply to every text you write for me. When the text belongs to a use that has its own file, that file says what changes.

<!-- fill: Only if this entry is written in several languages: the findings that carry a language code ([3-analyze.md](../steps/3-analyze.md#rules-of-the-analysis)) go under one `## {{language name}}` section per language; all the others, which hold for every language, go under a `## {{"Shared" in the user's language}}` section placed first. A shared rule may carry one example per language, each in its own quotation marks, so that each language keeps its proof. Inside these sections, dimension headings become `###`. Write the fixed text and the rules in the language the user speaks to Claude; only the examples stay in the language they were written in. Write no language or shared section that would be empty. With a single language, write no language heading and no shared heading. -->

## {{dimension key}} — {{its name in the user's language}}

- {{Rule, as an instruction in the imperative}} — "{{Example}}"
