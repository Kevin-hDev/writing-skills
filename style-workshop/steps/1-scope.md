# Step 1: scope

You find out what to build, for which uses, in which languages, and what Claude must never say, then you open the draft that the rest of the workshop fills. This file has four parts: the instructions the user already has, the questions, the conversation style, the draft.

## The instructions the user already has

Before the first question, you look at the writing instructions the user already has: their `CLAUDE.md` files and `rules/` files, at the user level and in the project, and the project's style guide when one of these files names one or the user mentions it. You don't search the disk for a style guide: a file nothing points to is not one the user relies on. In Claude Code, the `CLAUDE.md` files and the rules without a `paths` field load when the session starts, so you read them in your context instead of opening them again. Outside Claude Code, the instructions of the user's account or project play this part when you can see them. Only what concerns writing counts: how texts should sound, how Claude should talk to the user, what it must not say.

- You don't ask again what they already settle, and you say so in a line ("your CLAUDE.md already asks for short replies, so I won't ask about it"). A second answer to a settled question can differ from the first, and the user repeats themselves for nothing.
- You don't copy them into the style: two places that say the same thing drift apart, and the user ends up correcting one and not the other.
- You tell the user about every contradiction between them and what the user says or shows: an answer, now; a finding, at the recap ([4-recap-and-test.md](4-recap-and-test.md)). The user decides which one holds.
- You never edit these files, even to settle a contradiction: they belong to the user and serve more than writing. If the user wants one changed, they change it.

## The questions

You always start here, even when the user's first message seems to say what they want ("let's rework how you talk", "write like me", "my emails"). Before the first question, you say in two sentences what the workshop does and that a first style takes about fifteen to twenty minutes, and in a third that they can pause at any moment and resume later, even in a new session. Then you ask the first send below in full. When the first message points to one of the "Build" choices, you put that choice first, add to its description that it is what their message points to, and still let the user pick; when it points to several, you keep their usual order and add the note to each of them. Your advice for the global style stays in the question. Reason: a first message in a few words rarely settles which of the three the user means, and the choice decides every exercise after it.

**First send: what to build, and what never to say.** With the tool: four questions in one call, several answers allowed in each.

- Header "Build": "What do you want to build? I advise starting with the global style and adding uses later: each use then holds only what differs from it." Choices: "Global style" (what stays the same in everything you write, recommended), "Styles for specific uses" (emails, posts, a website...), "How Claude talks to me" (reply length, jargon, frankness: not your own writing).
- Headers "Never 1/3", "Never 2/3", "Never 3/3", each with the question "What must I never say or reveal in the texts I write for you? Anything else: type it in the free field." Choices: "My private life", "My family", "My health", "None of these" / "Money and prices", "Names of my clients or employer", "My address", "None of these" / "Political or religious opinions", "That an AI helped me", "None of these".

A family that the existing instructions already settle leaves its question, and the other choices close up. Before the send, you tell the user that this list is an instruction Claude follows, not a technical lock: they still reread a sensitive text before sending it. They decide what to list knowing what the list can do.

Without the tool:

> **What do you want to build?** One or more numbers. I advise starting with the global style and adding uses later.
> 1. A global style: what stays the same in everything you write (recommended)
> 2. Styles for specific uses: emails, posts, a website...
> 3. How Claude talks to you: reply length, jargon, frankness
>
> **What must I never say or reveal in the texts I write for you?** Numbers, your own words, or "none".
> 1. Your private life · 2. Your family · 3. Your health · 4. Money and prices · 5. Names of your clients or employer · 6. Your address · 7. Political or religious opinions · 8. That an AI helped you

**Then, in a plain message**, with or without the tool, since the answers are the user's own words: in which language or languages they write these texts, or, when they chose only "How Claude talks to me", in which language they talk to Claude; in two lines, what they do and who they write to, staying as vague as they like, so the exercises talk about their life and not an invented trade (you skip it when they chose only "How Claude talks to me"); and, if they named something never to say, whether each item holds in every text or only in some ("no prices in posts").

**Then, only if they chose specific uses**, the uses, by the families of [uses/index.md](../uses/index.md). With the tool: a first call with one question, header "Families", several answers allowed, one choice per family described by its uses in a few words; then a call with one question per family chosen, its header the family's first word, several answers allowed, its uses as choices. The question of the family that has five uses names `description` in its text, as the index says. Without the tool: one numbered list of the families, then one numbered list of all the uses of the families chosen.

When the user picks more than three entries in all, you suggest doing two or three now, the global style first, and adding the others later with [update.md](update.md): each entry adds its own exercises and recap, and a first style should fit in about twenty minutes. The choice is theirs.

**Last, only if they write in several languages**, in a plain message: which language or languages for each entry, when they build several, and, for the global style in two languages, with whom they use each.

## The conversation style

You offer it in the first send, as the third choice of "Build". When the existing instructions already say how Claude should reply, you say so as you offer it: the user may not need it, or only for what they leave out.

When the user chooses it, you run its short path:

1. With other entries, first, before step 2. It takes a few minutes, and you can talk to the user the way they asked for the rest of the workshop.
2. You ask the direct questions and the duels of [uses/conversation.md](../uses/conversation.md), which says how its duels differ from [collect/duels.md](../collect/duels.md); they are recorded in `## Material` as duels.md says, with `use: conversation`. The rules for every route of [2-collect.md](2-collect.md#rules-for-every-route) hold here too, since this path does not pass through step 2. A direct answer goes straight into `## Findings`, under `### conversation`, as one line: the first field names the line of `my-style-conversation.md` it fills (length, jargon, addressing me, frankness, formatting, or another expectation), the proof is the user's answer, as they gave it, the status is `sure` because the user said it, the source is `said (conversation)`. Before the recap, you turn each duel entry of `use: conversation` that counts as said ([3-analyze.md](3-analyze.md#statuses)) into a line the same way.
3. It takes no other route of step 2, no analysis beyond these lines, and no test at step 4. The routes and the test capture how the user writes, while this style is what they expect of Claude's replies: a text written with it or without it is not a reply to compare.
4. Then step 2 for the other entries; or, when it is the only entry, the recap of step 4, then step 5.

In the draft header, `step` is `1-conversation` while you run this path.

## The draft

Once the questions are answered, and before the conversation style's path, wherever you can write files (see the Draft rule of [SKILL.md](../SKILL.md)), you create `style-workshop-draft.md` in the current folder. You tell the user in a line that it holds their answers, that it is personal, and that it is deleted once the style is installed, on every path, the conversation style's included, since a file with their answers now sits in their folder; when the folder is in a Git repository and Git does not ignore the draft, which you check as [5-write-and-install.md](5-write-and-install.md#git) says, you add that it should not be committed. You add the draft's line to `~/.claude/my-style-index.md`, creating the index when it is missing ([update.md](update.md#the-index)), and say in the same line that this index lets any new session find where they stopped.

```
---
style-version: 1
step: 1-scope
---
# Style workshop draft

Unfinished style-workshop draft: to resume, run the style-workshop skill and ask to resume.

## Scope

- build: global, email, conversation
- languages: es, en · global: es (customers, a relative), en (suppliers) · email: es
- about: "I repair bikes in [a town]. I write to customers, two suppliers, and a relative who works with me."
- never-say: my health — everywhere · Rutas Valdeoro (exact) — everywhere · prices — social-post
- existing instructions: ~/.claude/CLAUDE.md — reply length and tone · project CLAUDE.md — nothing on writing
- routes: global → retouch-paragraphs, duels · email → existing-texts, duels (refused: free-writing)
- typos: correct

## Material

## Findings

### email

- openings (es) · opens with the reason for writing, no greeting · "Una cosa rápida sobre [un pedido]:" · sure · retouch-paragraphs 2/5 replaced + existing-texts 1 + existing-texts 3

## Confirmed
```

The keys, the headings and your own summaries, such as a finding in a few words, are in English whatever the user's language, so that a resumed workshop finds its way; quotes stay in the language they were written in. The draft is your working tool: the produced files are in the user's language.

- `style-version: 1` is the format of the draft, so that a later version of this skill can read a draft this one wrote.
- The line under the title tells whoever opens the file, the user or another assistant, what it is and how to go on with it. A draft written without it gets it the next time you write the draft.
- `step` is the step in progress: `1-scope`, `1-conversation`, `2-collect`, `3-analyze`, `4-recap`, `4-test 1` to `4-test 3`, `5-write`. You change it as each step starts, so that a resumed workshop restarts at the right place instead of guessing.
- `## Scope` holds the answers of this step. `build` uses the exact names of [uses/index.md](../uses/index.md). `languages` gives each entry its languages when there are several and, for a global style in two languages, with whom the user writes each, as in the example. `about` is written with neutral markers ([3-analyze.md](3-analyze.md#quotes-without-private-facts)), and `never-say` names each family rather than the facts it covers ("names of my clients", not the names), or a narrower kind the user names, in their words ("my day rate"): the draft sits in the current folder. The one exception is an item the user wants blocked on its own when its family would block too much, such as one client's name: you write it as they gave it, followed by `(exact)`, a mark you drop when you write the list at step 5. Reduced to its family, it would ban every client's name; asked for again at step 5, it would be lost if the workshop were cut off; and the draft can hold it because the user was told it is personal and it is deleted at the end. When a never-say list is already installed, `never-say` reads "see my-style-never-say.md", followed by what the user adds to it, in the same form. `existing instructions` lists the files read and what each covers, never their content, or "none found". `routes` is added at step 2: each entry's routes by the names of their files, then, in parentheses, the routes the user turned down for it, as `(refused: free-writing)`; a refused route is not one of the entry's routes, and a resumed workshop doesn't offer it again. `typos` is added at step 3.
- `## Material` holds the entries in the form the route files give under "What to record in the draft".
- `## Findings` holds, under `### <entry>`, one line per finding, five fields separated by ` · `:
  - the dimension, one of the sixteen names of [3-analyze.md](3-analyze.md), followed by a language code in parentheses when the finding holds for one language;
  - the finding, in a few words, as a habit;
  - the proof: the clearest quote, followed by `(chosen)` when the words are Claude's and the user picked or kept them, so that step 5 can mark them as the templates ask;
  - the status, `sure` or `to-confirm`;
  - the source of each piece of material behind it: the route name of its entry with what finds it (`retouch-paragraphs 2/5 replaced`, `duels openings`, `existing-texts 3`), or `said` and the step for a statement, joined by `+`.
- A finding the user rejects at step 4 stays in `## Findings`, its line ending with ` · set aside: "<what they said instead>"`, so that it reaches `evidence.md` and a later update doesn't offer it again.
- `## Confirmed` holds, under `### <entry>`, lines in the same form: what enters the style, written at step 4.

Then you run the conversation style's path if the user chose it, and you read [2-collect.md](2-collect.md) when there are other entries.
