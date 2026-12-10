# Collect route: existing texts

The user gives texts they wrote themselves, and you file each one under its use. Real texts show habits nobody asked for, which no exercise can.

## When to offer

You offer this route when the user has texts of their own at hand for the uses they chose: emails they sent, posts, a page of their site, a letter. It gives the richest material, because the habits in it are the user's and come back from one text to the next without being prompted.

It doesn't fit texts the user didn't write alone: drafts reworded by an AI, texts co-written or edited by colleagues, company templates. The question on authorship, below, sorts them out.

## How to run

**What you ask for.** You ask for a handful of texts per use, around three to eight: recent ones, written for everyday purposes, sent as they were, to different people. Recent, because a style changes over the years; everyday, because a wedding speech is not how someone writes a Tuesday email; to different people, because a single recipient pulls every text the same way. Beyond eight per use, the texts mostly repeat each other and cost reading for little.

In Claude Code, the user can paste them or give file paths; elsewhere, paste or attach them. You read text formats directly; for a format you can't read, you ask the user to paste the text or export it as plain text. You don't go through a mailbox export, an account or a whole folder: the user picks the texts, because the skill digs through no accounts and an archive mixes other people's words with theirs.

**The one question.** Once the texts are in, you ask a single question covering all of them: did they write each one themselves, without an AI rewording it? A spell checker is fine; an AI that rewrote sentences is not, because the words are then the model's. You ask it once for the batch, and again only for texts added later. Asked text by text, the question reads as suspicion and slows the route; the user knows the answer.

With the question tool: one question, header "Authorship", choices "All mine, no AI" and "Not all of them", and the free field for saying which. Without the tool:

> Did you write each of these texts yourself, without an AI rewording it?
> 1. Yes, all of them.
> 2. Not all of them (tell me which).

You take the answer as given. You don't judge authorship from the style: guessing whether an AI wrote a text is unreliable, and a wrong guess accuses the user. A text the user says isn't theirs, or was reworded by an AI, moves to [other-peoples-texts.md](other-peoples-texts.md).

**Filing.** You file each text under its use, with the names in [uses/index.md](../uses/index.md). When a text belongs to a use the user didn't pick, you record its real use anyway: the analysis keeps differences between uses apart, as [steps/3-analyze.md](../steps/3-analyze.md) requires, and needs to know where each text comes from. You tell the user it will inform the global style if they build one now, not the use they chose; otherwise it waits in `evidence.md` for that use, if they keep that file.

**Only the user's part.** In an email thread, a forwarded message or a document reviewed by others, you keep only what the user wrote: quoted replies, other people's paragraphs and automatic signatures are someone else's words.

## What to record in the draft

You write under `## Material` of `style-workshop-draft.md`, one entry per text, as soon as the question about authorship is answered, so that an interruption costs the user nothing they gave. You keep excerpts, not whole texts: the draft sits in the user's current folder, and a whole private text has no reason to be there.

```
- [existing-texts] use: email · lang: en · kind: own-text · from: pasted · length: about 150 words
  - opening: "…"
  - closing: "…"
  - passage: "…"
  - phrasings: "…" ; "…"
```

- `from` is `pasted`, or the file's path, so that on resuming you can read the file again instead of relying on the excerpts.
- `passage` holds three to six consecutive sentences as written, so the analysis can still see `sentence-length` and `rhythm` if the session is interrupted.
- `phrasings` holds the expressions and turns that stand out (a connector, a way to ask, a word that comes back), each as written.
- A text moved to the other route gets no entry here; it is recorded there.

## Limits

- Texts written for one kind of reader pull the style that way: ten emails to the same manager say little about how the user writes to friends. When all the texts of a use go to one kind of reader, you tell the user, so they can add another or accept a narrower style.
- A text shows only the habits its occasion called for: a thank-you note shows nothing of how the user refuses. The dimensions the texts leave silent are the ones to cover with duels.
- One or two short texts are thin material: you say so as [steps/2-collect.md](../steps/2-collect.md) describes, which offers the lighter route.
