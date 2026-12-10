# Collect route: duels

You show the same thing said two ways, differing in a single dimension, and the user picks the one that sounds like them, says either would do, or writes their own. A duel asks for a click, not a text.

## When to offer

You offer duels when the user writes little or has little time: a duel takes a few seconds and needs nothing written beforehand. You also offer them after another route, to settle the dimensions it left open or contradictory before the recap, and when [steps/2-collect.md](../steps/2-collect.md#when-the-material-is-enough) offers them as the lighter route.

For `conversation`, duels are the main route, about the replies the user wants from Claude rather than about their own writing: [uses/conversation.md](../uses/conversation.md) gives the dimensions to cover, how to word the question and how many to run.

## How to run

**How many.** You run 8 to 12 duels for the first entry other than `conversation` when no style exists yet, the global style or the first use. For every other entry, a use added to an existing style included, you run 4 to 6, only on the dimensions where that use may differ from what you already know: the rest is known, and a long questionnaire is what makes people give up. These ranges are not quotas: when the material leaves fewer dimensions open than the lower number, you run only those.

**Which dimensions.** You draw on the duel ideas of the use file (`uses/<use>.md`, section `## Duel ideas`; for the global style, [uses/global.md](../uses/global.md)), and you pick first the dimensions that the material already in the draft leaves open or contradicts: a duel on a habit the material already shows clearly costs a click and teaches nothing. Each duel tests a different dimension; you run a second duel on the same dimension only when the user answered the first with their own version and that version doesn't settle it.

**How you write a duel.**

- One dimension varies, and only one: same situation, same facts, same words wherever the dimension allows. For `emoji`, the versions differ by the emoji alone; for `address`, by the form of address or the level of formality alone; in a language with a familiar and a formal "you", the duel on `address` is that choice, the rest unchanged. If two things vary, the choice can't be read, because you don't know which of the two the user picked.
- Both versions are well written and plausible. If one is clumsier, the user picks the better sentence, not the one that sounds like them.
- One or two sentences per version, so the user judges by ear; with long versions, the duel turns into a reading test and the varying dimension gets lost. A duel on `length` or `layout` is the exception, since its variable is the size or the shape itself.
- A different situation from one duel to the next.
- Other events, details and phrasings than the duel idea you start from: an idea carried over line by line gives everyone the same duels.
- In the language the user writes this use in. If they write it in two languages, you alternate, because habits such as `address` and `punctuation` can differ from one language to the other.
- You don't name the dimension, in the question or in the choices. Named, it invites the user to pick the quality they would like to have ("warmer") rather than the sentence that sounds like them.
- You switch at random which version holds the more marked pole, so that always answering the same letter can't become a reflex.

**How you ask.** You send the duels four at a time. In your message, you write out each duel: its number, then version A and version B in full. Then you ask:

- With the question tool: one question per duel, each with a short header ("Duel 3") and three choices: "A" and "B", whose description repeats the version's text, and "Either" (both would do, or I see no difference). The question text says to write their own version in the free field the tool adds when neither fits. You keep the full versions in your message because a long description may be cut on screen.
- Without the tool: the same duels as a numbered list, answered in one line.

An illustration, in English; you write yours in the user's language, about their life:

> **Duel 3: which one sounds like you?**
> A. Got your message. I'll call the supplier tomorrow. I'll let you know.
> B. Got your message, I'll call the supplier tomorrow and let you know.

With the tool, this duel is the question "Duel 3: which one sounds like you? If neither, write yours in the free field.", header "Duel 3", choices "A" and "B" with their texts as descriptions and "Either", a single answer allowed.

The numbered form, for a send of four:

> 1. A: … / B: …
> 2. A: … / B: …
> 3. A: … / B: …
> 4. A: … / B: …
>
> Answer on one line, each duel by its number: "3A" to pick a version, "3=" when either would do, "3: …" with your own version when neither fits.

**The answers.** A or B is the user saying which version sounds like them. "Either" says nothing of the dimension, and it is a useful answer, not a failure: it keeps a choice made at random from turning into a habit. "Neither, here is mine" is worth more: it is their own words, and it often shows other dimensions besides the one the duel tested.

**When the answers get thin.** If the user picks the same letter for every duel of a send of four, the choices follow the position, not the text, since the sides were switched at random. You say what you see and ask once whether they would rather write their own version for the next few duels; if the answers stay mechanical, you tell them the material is thin as [steps/2-collect.md](../steps/2-collect.md) describes. You don't read a habit into answers that follow the position, since it would be a habit the user never showed: when you record a send of four answered with the same letter throughout, each of its entries ends with `· position`. If the user then tells you these were their real choices, you take the mark off: four honest picks land on one letter about one send in eight, and what they say wins.

## What to record in the draft

You write under `## Material` of `style-workshop-draft.md`, one entry per duel, after each send and before the next, so that an interruption costs the user no answer.

```
- [duels] use: email · lang: en · kind: duel-choice · dimension: sentence-length · A (short sentences): "…" · B (one longer sentence): "…" · chose: A
- [duels] use: email · lang: en · kind: own-version · dimension: warmth · A (warm): "…" · B (neutral): "…" · own: "…"
- [duels] use: email · lang: en · kind: no-preference · dimension: closings · A (a sign-off): "…" · B (none): "…"
```

- `kind` is `duel-choice` for A or B, `own-version` when the user wrote their own, `no-preference` for "Either", which has no `chose` and gives no finding ([steps/3-analyze.md](../steps/3-analyze.md#statuses)).
- `· position`, at the end of an entry, marks a choice that followed the position, as "When the answers get thin" says.
- In parentheses after each letter, you name the pole that version holds, as you planned it when writing the duel: the analysis then reads the choice without having to guess what the two versions meant.
- `dimension` is one of the sixteen names defined in [steps/3-analyze.md](../steps/3-analyze.md).
- The neutral markers of [steps/2-collect.md](../steps/2-collect.md#rules-for-every-route) go in the versions as in the user's own.

## Limits

- A choice between two sentences Claude wrote shows which pole is closer, not how far the user goes: someone who picks the short sentences may write medium ones. Their own versions are the only place where their real vocabulary appears.
- Duels capture `vocabulary`, `rhythm` and `connectors` poorly, since one sentence holds too little of them; existing texts, free writing or retouch paragraphs show those better.
- Even with the dimension unnamed, some users pick the version they find better rather than the one they would write. Duels alone can't tell the two apart; real texts can.
