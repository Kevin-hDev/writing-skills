# Step 2: collect

You choose with the user how to collect the material each entry's style is drawn from, run the routes in a set order, and check after each entry that the material is enough. In the draft header, `step` becomes `2-collect`.

## Which routes to offer

What the user has at hand decides which routes you suggest:

| The user has | You suggest |
|---|---|
| texts they wrote themselves for an entry | existing texts, then duels on what the texts leave silent |
| no texts, and a few minutes to write | retouch paragraphs, then duels; free writing instead of the paragraphs for a short use, if they would rather write from scratch |
| little time, or answers of a word or two | duels |
| Claude Code, used for a while | chat history, as a complement |
| texts by others they like or dislike | other people's texts, as a complement, never alone |

Each route's file gives, under `## When to offer`, the finer conditions. You read it when you start that route; if the route turns out not to fit, you say so and switch.

When the conversation has not told you, you first ask in one line whether the user has texts of their own at hand, and for which entries, so that you don't offer a route they can't take.

You ask once for the whole workshop. With the tool: two questions in one call, several answers allowed in each.

- Header "Routes": "How do you want to give me material? If you have texts you wrote yourself, they are the richest; without any, rewriting short paragraphs works well." Choices: "Texts I wrote", "Rewrite short paragraphs", "Pick between two sentences", "Write on a few situations".
- Header "Also": "Do you want to add one of these?" Choices: "Read some of my messages to Claude Code" (offered only in Claude Code; it asks for agreement first), "Texts by others I like or dislike", "Nothing more".

Without the tool:

> **How do you want to give me material?** One or more numbers. If you have texts you wrote yourself, they are the richest; without any, rewriting short paragraphs works well.
> 1. Texts I wrote · 2. Rewrite short paragraphs I give you · 3. Pick between two sentences · 4. Write a few lines on situations I give you · 5. Let me read some of your messages to Claude Code (I ask for your agreement first) · 6. Show me texts by others you like or dislike

Outside Claude Code, you leave out the fifth choice: the history it reads is out of reach there.

You add to `## Scope` the routes of each entry, by the names of their files: `routes: global → retouch-paragraphs, duels · email → existing-texts, duels`. A route that doesn't apply to an entry, such as existing texts for a use the user has no text for, is left out of its line.

When the routes chosen leave an entry with none it can take, such as texts of their own for a use they have none for, you say so and offer for that entry the routes that need no text, without asking the whole question again. A route the user turns down goes in `routes` in the form [1-scope.md](1-scope.md#the-draft) gives.

## In which order

The entries: the global style first, then the uses in the order the user gave. The global style is the base, and the route files ask for less material on a use that comes after another.

The routes, within an entry: existing texts, then chat history (once for the whole workshop), then retouch paragraphs or free writing, then other people's texts, and duels last. Duels pick the dimensions that the material so far leaves open, so they need that material first.

## How much in all

A first workshop should fit in the twenty minutes or so announced at step 1. Once the routes are chosen, you add up the paragraphs to retouch and the duels they will ask for, all entries together. Past about thirty, you cut the exercises, starting with the uses, whose style holds only what differs from the global style, and you tell the user in a line rather than making the workshop longer. Reason: each route sets its count for one entry, so a global style with two uses can pass thirty of them before the recap has asked anything, and a long questionnaire is what people give up on. The numbers in [retouch-paragraphs.md](../collect/retouch-paragraphs.md) and [duels.md](../collect/duels.md) stay caps for one entry.

## Rules for every route

Each route file adds its own rules to these three.

- You record what the user typed as they typed it, typos included. Whether to correct it is decided once, at [3-analyze.md](3-analyze.md#typos): a correction made now would erase a habit before the user says whether it is a slip.
- You write names, numbers and places as neutral markers the moment you write an entry in the draft, the way [3-analyze.md](3-analyze.md#quotes-without-private-facts) reduces any quote. The draft sits in the user's current folder, and a private fact written there stays even if the workshop stops.
- You set every exercise, whether a situation, a paragraph or a duel, in the user's life as `## Scope` describes, with invented, plausible details: never a private fact you guess, and nothing from the never-say topics. An exercise about the user's health would show them Claude writing what they asked it never to write.

## When the material is enough

The material of an entry is enough when the analysis can back its findings with the user's own words and say something on the dimensions that matter for that use. You check two things once the routes of an entry are done:

- **Own words.** About 150 words or more that the user wrote for this entry: their texts, rewrites, free writing, their own versions in duels, greetings and signatures included, each neutral marker counting as one word. Choices, "keep" and the planted words a rewrite kept don't count here, since those words are Claude's. Below that, the user's vocabulary, connectors and rhythm can't be seen to come back. The figure is an order of magnitude, not a line drawn to the word.
- **Coverage.** Something on each dimension that the use file's `## What matters here` names.

For an entry written in several languages, you look at each language in both checks: when one of them has almost nothing, the material is thin for that language, and you say which one, since what the other language shows holds only for that language ([3-analyze.md](3-analyze.md#rules-of-the-analysis)).

Each route file names its own signs of thin answers and sends you here when it sees them.

**What you say when it is thin.** In the user's language, three things: the style of this entry will be approximate until there is more material, and on which points, named in plain words; you fill no gap by guessing, so where the material says nothing, the style says nothing; and a lighter route exists. For example: "What you've given me for your emails is still thin: your style will be approximate, mostly on how you open and close. I won't fill the gaps by guessing. If you like, we can do a few duels: you just pick between two sentences, a few seconds each."

Then you let the user choose. With the tool: one question, header "Material", "How do you want to go on?", choices "Do a few duels", "Write the style with this", "Stop, finish later". When duels are already done, the first choice becomes "Rewrite a few paragraphs". Without the tool:

> 1. Do a few duels: you pick between two sentences
> 2. Write the style with what we have: it will be approximate
> 3. Stop here and finish later: everything is kept for later

"Stop, finish later" is the pause of the Pause rule of [SKILL.md](../SKILL.md): without file access, it hands the draft over in the conversation.

You don't push for more: a tired user gives worse material than a thin one, and the recap tells them which parts are approximate.

## Then

Once each entry has its material, or the user chose to go on with less, you read [3-analyze.md](3-analyze.md).
