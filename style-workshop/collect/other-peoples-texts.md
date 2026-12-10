# Collect route: other people's texts

The user shows texts written by others that they like or dislike, and says what they would take from them or never do. These texts are models or foils, never evidence of the user's own voice.

## When to offer

You offer this route when the user has models or foils in mind ("I love how this newsletter opens", "I can't stand corporate emails"), as a complement to another route. It shows what the user is aiming for or running from, which their own texts may not show.

You don't offer it as the only route: without anything the user wrote, the style would be made of someone else's habits.

Texts set aside by [existing-texts.md](existing-texts.md), because the user didn't write them alone or an AI reworded them, also come here.

## How to run

**What you ask for.** For a use in progress, one to three texts or passages, each marked by the user as a model (they like it) or a foil (they dislike it). In Claude Code, they can paste a passage or give a file; elsewhere, paste or attach it. A passage is enough: what matters is the part they point to.

**What you ask about each.** What they like or dislike in it, in their own words, and which part shows it. Only what the user says about a text counts; the text itself proves nothing about how they write. When they struggle to put it into words, you may name what you see in the part they point to ("she opens with a question", "every sentence ends on an exclamation mark") and ask whether that is what they mean. What gets recorded is their answer, not your reading.

You ask these questions in plain conversation, not as multiple choice, since what counts is the user's own words about the text.

**Texts set aside from existing texts.** You ask once whether they like how the text is written or kept it in spite of its style. With a stance, it is a model or a foil like any other; without one, you set it aside, since a text nobody takes a stance on teaches nothing. Its words stay out of the exercises: otherwise the turns of a text the user did not write come back in the exercises, then in `avoided-words`.

## What to record in the draft

You write under `## Material` of `style-workshop-draft.md`, one entry per text, once the user has said what they think of it, so that an interruption costs them no answer.

```
- [other-peoples-texts] use: social-post · lang: en · kind: liked · from: "a newsletter the user reads"
  - points to: "…"
  - user said: "…"
```

- `kind` is `liked`, `disliked`, or `set-aside` for a text with no stance, which gets no other field.
- `from` describes the source in a few words, without the author's name: the style file needs what the user said, not whom they read.
- `points to` holds at most one short phrase, the part the user points to, reduced to its phrasing with the neutral markers of [steps/2-collect.md](../steps/2-collect.md#rules-for-every-route). You never copy the text whole: it belongs to someone else, and the draft can pass into `evidence.md`.
- `user said` holds the user's words about the text, as typed.

## Limits

- A trait the user likes says what they would like to write, not what they write: the gap between the writers someone admires and their own texts is often wide.
- A trait the user dislikes counts only as far as they named it. Disliking a text doesn't mean avoiding everything in it: the user who can't stand a newsletter may share its sentence length.
- A whole style admired at once ("I want to write like her") gives no usable trait until the user points to a part. You ask for that part rather than describing the author's style yourself, which would be your reading, not theirs.
