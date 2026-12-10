# Step 3: analyze

You turn the material of each entry into findings: habits of the user, each with its quoted proof, as the Quoted proof rule of [SKILL.md](../SKILL.md) requires, and a status. This file is the only place where the sixteen dimensions are defined, and their order here is the order of the sections in every style file. In the draft header, `step` becomes `3-analyze`.

You work from `## Scope` and `## Material` of the draft, or from the conversation when there is no draft. The `conversation` entry already has its lines ([1-scope.md](1-scope.md#the-conversation-style)) and you leave it as it is.

## The sixteen dimensions

| Dimension | What it covers | Goes elsewhere |
|---|---|---|
| `vocabulary` | the words and expressions that come back, and the kind of words: plain, slang, technical, images and comparisons | linking words: `connectors`; first and last words: `openings`, `closings` |
| `avoided-words` | words and turns the user cuts, replaces or says they never use, and what they put instead | a topic or a fact not to reveal: the never-say list |
| `sentence-length` | how long sentences are, and how much that varies | the length of a whole text: `length` |
| `rhythm` | how sentences follow each other: short after long, fragments, questions, one-line paragraphs, repetition | |
| `openings` | how a text starts: a greeting or none, what the first sentence does | |
| `closings` | how it ends: a sign-off, thanks, a question, a call to act, nothing | |
| `connectors` | the words that link sentences and ideas ("so", "that said", "anyway") | |
| `address` | how the user addresses the reader (familiar or formal, first name or title, the level of formality) and refers to themselves ("I", "we", no subject) | |
| `punctuation` | exclamation marks, ellipses, dashes, parentheses, capitals, missing punctuation | emoji: `emoji` |
| `emoji` | emoji and emoticons: whether, which, where, how many | |
| `humor` | whether and how the user jokes: irony, self-mockery, wordplay | |
| `warmth` | how much care shows: thanks, kind words, concern, enthusiasm | |
| `directness` | how fast the user gets to the point, their hedges and softeners, whether they state an opinion plainly | a request or a refusal: `asking-and-refusing` |
| `asking-and-refusing` | how they ask for something and how they say no: a question or an order, a reason given or not, an alternative offered | |
| `layout` | lists or running text, paragraphs, line breaks, headings, bold | |
| `length` | how long a whole text of this use is | |

A finding goes under one dimension only: when two fit, the one the third column points to. A habit under two dimensions would weigh twice at the recap and end up written in two places that drift apart.

## Statuses

- `sure`: seen at least three times, in at least two different pieces of material (texts, rewrites, free texts, own versions), or said by the user. Two pieces at least, because one text repeats the words of its subject, and three occurrences in a single text would pass for a habit.
- `to-confirm`: seen less than that.

These count as said by the user, hence `sure`:

- A or B chosen in a duel, for the dimension that duel tests; an entry marked `position`, or of kind `no-preference`, gives no finding at all; the user's own version in a duel counts as a choice for that dimension, and as material for the others;
- a "keep" on a retouch paragraph, for its direction and its planted phrasings; a "never", for the direction it rejects, and for the trigger the user named, which goes under `avoided-words`;
- what the user says about their own writing, at any step ("I never use exclamation marks").

Reason: without texts, almost nothing shows three times, and the recap would turn into a long questionnaire.

What the user writes in place of a planted phrasing, the "replaced" group of a retouch comparison, is their own words and counts as material, not as a choice: written once, it stays `to-confirm`, and it becomes `sure` by the count above, for instance when the same words come back in another rewrite or in a text, or when the user confirms it at the recap. What they add without replacing anything, the "added" group, follows the same count. Reason: a single swap may only fix a phrasing that sounded wrong in that one paragraph, and one occurrence is not a habit, as with avoided words below.

What a retouch entry marked `thin` keeps counts as no choice: it is material, counted like the rest, since a word or two changed out of weariness says nothing of the phrasings left around them.

A finding still `to-confirm` after the recap does not enter the style: it stays in `## Findings` and goes to `evidence.md` for a later update. The style keeps only what the user showed or confirmed, and a point kept aside costs nothing but precision.

## Rules of the analysis

- **What the user said wins over what you deduced.** When a statement or a choice goes against their own writing (they picked the short sentences, their rewrites run long), the finding follows the statement, and its source ends with `against` and the pieces that disagree, so that the recap asks about the gap: some users pick the sentence they find better rather than the one they write.
- **An absence is not a ban.** A finding drawn from what the material lacks ("no exclamation mark in any text") stays `to-confirm`, whatever the count, and only a cut, a replacement, a "never" or a statement makes an `avoided-words` finding. The occasions the material covers may simply never have called for it.
- **Each avoided word counts on its own.** In `avoided-words`, every word or turn is a finding of its own line, with its own count: a word cut or replaced only once stays `to-confirm`, and so do the user's words written once in its place. A paragraph rewritten with nothing kept replaces no phrasing one by one: it is the user's own text, as [retouch-paragraphs.md](../collect/retouch-paragraphs.md#how-to-run) says, and the planted phrasings gone from it are `to-confirm` at most. A "never" with its trigger, or what the user says, stays `sure`. Otherwise the list fills with the exaggerated phrasings you planted yourself.
- **A difference between entries stays a difference.** With a global style, a habit seen in the material of several entries is a global finding, and a habit of one use that differs from it is a finding of that use. You never average two entries into one rule: the average is a style the user has in no text. Material filed under a use the user is not building feeds the global style when the global style is being built; otherwise it stays as material only.
- **Chat history is another register.** Its material, filed under `global`, speaks only for the dimensions its route file names under `## Limits`. Without a global style, it only adds pieces to a finding that a use's own material already shows.
- **What the user said about other people's texts** makes at most a `to-confirm` finding ("avoid opening with a question, as in the newsletter you dislike?"), because liking a trait is not writing it; the texts themselves count for nothing, as [other-peoples-texts.md](../collect/other-peoples-texts.md) says.
- **No number you did not count.** A number in a finding counts pieces of material ("in 3 of the 4 emails"); no average, percentage or word count estimated by eye. You compare by reading, and an estimated figure reads as a measurement the user can't check.
- **Languages.** A finding whose proof is a word or a turn of one language, usually under `vocabulary`, `avoided-words`, `openings`, `closings`, `connectors` or `address`, carries the code of that language. In an entry written in several languages, so does a finding of any other dimension seen in the material of one language only: it holds for every language only when the material of each shows it, or when the user says so, since otherwise a habit shown in one language becomes a rule for another that nothing shows. Where the languages differ, there is one finding per language, as with entries.

## Quotes without private facts

A quote keeps the turn of phrase and drops the facts. You replace people's names, company and product names, numbers (amounts, dates, times, phone numbers), places and addresses, and anything from the never-say families with a neutral marker in square brackets, in the user's language: "[a first name]", "[a client]", "[an amount]", "[a town]". Everything else stays as written, punctuation, capitals and emoji included, since they are the style.

You cut a quote to the shortest span that shows the finding, from a few words to a sentence; for `sentence-length`, `rhythm` and `layout`, two or three sentences, since the span is the habit. When the private fact is itself the habit, such as a nickname the user always gives someone, you describe the habit with a marker and quote nothing.

Reason: the draft, the style files and `evidence.md` need the wording, not the user's life, and they may end up in a shared folder.

## Typos

By default, you correct the user's typos and spelling mistakes and keep only their words and turns: a slip is not a habit, and a style that copies slips makes every text look careless. A form the user writes on purpose is not a slip: an abbreviation, slang, lowercase everywhere, a spelling that comes back in every text. That is style, under `vocabulary` or `punctuation`.

Only when the material holds slips, or forms you can't sort, you ask the user once, quoting two or three of them. When `## Scope` already holds a `typos` line, from an earlier workshop, the question is answered. With the tool: one question, header "Typos", choices "Fix them" (recommended: your style keeps your words, not your slips) and "Keep them" (they are part of how I write). Without the tool:

> In what you wrote, I see "…" and "…". When I write in your style:
> 1. I fix typos and spelling, and keep your words (recommended)
> 2. I keep them as you write them

When the material holds none, you don't ask: you add `typos: correct` to `## Scope`, since a question without a slip to quote is abstract and the default already suits. You add the answer to `## Scope`: `typos: correct` or `typos: keep`.

## What you write in the draft

For each entry, under `### <entry>` in `## Findings`, one line per finding in the form [1-scope.md](1-scope.md#the-draft) gives, in the order of the dimensions above. Findings that say the same thing become one line, with all their sources.

Then you read [4-recap-and-test.md](4-recap-and-test.md).
