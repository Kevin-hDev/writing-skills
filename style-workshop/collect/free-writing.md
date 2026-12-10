# Collect route: free writing

You give the user two or three situations from their life, and they write five to ten lines for each, the way they would really send it.

## When to offer

You offer it when the user has no texts at hand but is willing to write a little. It fits short uses best (`email`, `short-message`, `customer-reply`, `social-post`), where five to ten lines make a whole text; for long uses such as `article` or `speech`, it shows the voice but not the length.

You don't offer it to a user who answers in single words: of all the routes, it asks for the most effort, and duels ([duels.md](duels.md)) get more from them.

## How to run

**Choosing the situations.** You pick two or three from the use file's `## Exercise situations` (`uses/<use>.md`; for the global style, [uses/global.md](../uses/global.md)), and you set them in the user's life as described in `## Scope` of the draft. You pick situations that differ in recipient and in what the text has to do (ask, refuse, thank, announce bad news), because each calls on different habits: `asking-and-refusing`, `warmth`, `openings`, `closings`.

**Writing a situation.** In two or three lines, it says who the text is for, what happened and what the text has to achieve. A vague situation ("write to a colleague") gets a vague text; a precise one ("your colleague sent the figures late for the second time and you need them by Friday") gets the text the user would really send.

**Language.** You write each situation in the language the user would use with that recipient, as recorded in `## Scope`. If they write in two languages, you give at least one situation in each, because the produced style keeps words and expressions per language.

**What you tell the user.** In their language: write it as you would send it, quickly, without polishing; names and details can be changed, only the way of writing counts. A polished exercise shows how the user would like to write, not how they do; and with the freedom to change details, no private fact needs to reach the draft.

You give one situation per message, and the next one after the answer, so each text stays a small task.

You don't comment on a text: a comment nudges the next text toward what you said you noticed.

## What to record in the draft

You write under `## Material` of `style-workshop-draft.md`, one entry per situation, as soon as the user answers, so that an interruption costs them no text.

```
- [free-writing] use: email · lang: en · kind: free-text · situation: "…"
  - text: "…"
```

- `situation` holds the situation as you gave it, so the analysis knows what the text had to do.
- `text` holds the user's whole text: five to ten lines written for the exercise are material from the first word to the last.

## Limits

- An exercise is written under observation, and people write it more carefully than their daily messages. Asking for speed reduces the gap without removing it.
- Five to ten lines show little of `length` and `layout` beyond short texts.
- Two or three situations meet two or three kinds of reader at most: a habit tied to another kind of reader stays unseen.
- A reply of a line or two, or the same short text for every situation, is thin material: you say so as [steps/2-collect.md](../steps/2-collect.md) describes, and give no third situation.
