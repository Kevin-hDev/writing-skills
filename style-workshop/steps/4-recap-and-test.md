# Step 4: recap and test

You show the user what you understood, they correct it, then they compare a short text written without and with their style. What this step leaves in `## Confirmed` is all that the style files will hold.

## The recap

In the draft header, `step` becomes `4-recap`. You go one entry at a time, in the order of `build` in `## Scope`.

**What you show.** In the user's language, the `sure` findings of the entry in the order of the dimensions, one line each: the habit in plain words rather than the dimension keys, then its proof quoted. You say which proofs are Claude's words that the user picked or kept, so that they can tell "I wrote this" from "I chose this". The findings whose only proof is a single duel choice come last, out of the order of the dimensions and apart from what the user wrote, under a sentence asking which of them were picked at random; those the user names are set aside like any finding they reject. This block is part of the recap message, not one of the to-confirm points below. Shown among the others, they would be accepted along with them, and a choice made to go fast looks like any other. In the same message, you point out:

- a finding whose source ends with `against`: you show what the user said and what their writing shows, and ask which is right;
- a finding that the existing instructions listed in `## Scope` already give: you name the file and leave the finding out of the style, as [1-scope.md](1-scope.md#the-instructions-the-user-already-has) explains;
- a finding that contradicts them: you show both, and the user decides whether the finding enters the style;
- the points the material left thin, if [2-collect.md](2-collect.md#when-the-material-is-enough) found it thin;
- for an entry written in several languages, in one line, that what was seen in one language only is filed under that language ([3-analyze.md](3-analyze.md#rules-of-the-analysis)), and that the user can say what holds for all of them.

Then you ask, in a plain message with or without the tool, what is wrong or missing, or whether this is them. A correction needs the user's own words, which no choice can hold.

**The to-confirm points.** Once every entry has been shown and corrected, you ask about the `to-confirm` findings of all the entries together, each question naming its entry when there are several. With the tool: up to four per call, one question each, headers "Check 1" to "Check 4", the question giving the finding in plain words and its quote, choices "Yes, that's me" and "No". The free field takes a nuance ("only with clients"). Without the tool:

> 1. You often end on a question: "…". Yes or no?
> 2. You write "…" where most people write "…". Yes or no?
>
> Answer like "1 yes, 2 no", or write a nuance after the number.

The `avoided-words` findings of an entry still `to-confirm` make a single point: "You took these phrasings out of my paragraphs: "…", "…". Which ones do you really never write?" With the tool and two to four phrasings, it is one question with several answers allowed, one choice per phrasing, the free field taking "none". With more than four, or without the tool, you ask it in your message as one numbered point whose phrasings are lettered, answered with the letters of those the user never writes, as in "a, c". A single phrasing is an ordinary point. Each phrasing picked is a yes, each one left out a no. You list eight phrasings at most, taking first those a text of yours would bring back most often, such as an opening, a closing or a connector, before the turns tied to one situation; the others stay `to-confirm`. A list of twenty phrasings is a questionnaire of its own, and a phrasing left unasked costs only precision. Whatever its form, it counts as one of the eight points below: asked one by one, the phrasings you planted would use them up on their own.

The phrasings the user wrote only once in place of yours, still `to-confirm`, make a single point per entry of the same form, with the same rules: "In my paragraphs, you wrote "…" instead of "…". Which of these do you really write?" Each phrasing picked is a yes, each one left out a no. A swap appears in this point only, not also in the point of avoided words, with the quote showing both sides, so that the same swap is not asked twice.

You ask first the points that would change a text the most if they were wrong, whatever their entry. After eight points for the whole recap, not per entry, which makes two calls with the tool, you ask whether to go on: the points left stay `to-confirm`. A long questionnaire is what makes people give up, and an unasked point costs only precision, since it stays out of the style.

**What you write in the draft.**

- A finding the user accepts moves to `## Confirmed`, under the same entry. Like every line written there, it leaves `## Findings`, so that no finding stands in both.
- A correction becomes the finding rewritten as the user put it, in `## Confirmed`, status `sure`, `said (recap)` added to its source.
- A `to-confirm` point answered yes goes to `## Confirmed`, status `sure`, `said (recap)` added to its source. Answered with a nuance, it goes there rewritten with the nuance.
- A finding the user rejects, or a point answered no, stays in `## Findings` with the set-aside mark of [1-scope.md](1-scope.md#the-draft).
- A point not asked, left unanswered, or answered neither yes nor no ("I don't know"), stays in `## Findings` as `to-confirm`, and out of the style ([3-analyze.md](3-analyze.md#statuses)).

## The test

There is none for `conversation` ([1-scope.md](1-scope.md#the-conversation-style) says why). When it is the only entry, you go straight to step 5. The user's yes at the recap is then the go-ahead.

**The subject.** In a plain message, you ask the user for a subject: something they might really write soon, in a sentence. When they built several entries other than `conversation`, you also ask what kind of text it is, and suggest a use rather than the global style: a text of a use applies the global findings and the use's at once. If they have no idea, you offer two subjects drawn from `## Scope`, and they pick one.

**The two texts.** In the draft header, `step` becomes `4-test 1`, then `4-test 2` and `4-test 3`. You write a short text on that subject twice, in one message: as long as a real one of this kind, up to about 150 words, or for a long use such as `article` or `speech`, its opening.

- "Without your style": the way you write when no style is given.
- "With your style": following only `## Confirmed`, the global findings and those of the use, the use's where the two differ, and the user's expressions no more often than they use them, so that the user judges the habit and not its excess.

Both respect the never-say list of `## Scope`. They come labelled, the first one first, so that the user sees what the style changes.

Then you ask. With the tool: one question, header "Test", "Does the second text sound like you?", choices "Yes, write my style" and "Almost: here's what's off", the user writing what's off in the free field. Without the tool:

> Does the second text sound like you?
> 1. Yes, write my style
> 2. Almost: here's what's off (write it after the number)

**Each remark** becomes a change in `## Confirmed`: a new or corrected finding, status `sure`, source `said (test 1)` with the round's number. A confirmed finding the user rejects goes back to `## Findings` with the set-aside mark. You say in one line what changes ("I'll stop opening with a greeting"), then write the second text again, on the same subject, for the next round.

**When both texts suit them.** The user may answer, in the free field or in their own words, that both texts suit them, or that the one without their style does too. It is neither an "Almost" nor a remark on the style: you change nothing in `## Confirmed`. You say in one line that the test doesn't tell the two texts apart: on this subject, their style is close to plain writing, or the subject did not show it. Then, when a round is left, you offer once, in a plain message, a test on another subject, of another kind, or in the other language when the entry has two. On their yes, it is the next round, and `step` moves to it: you get the subject as **The subject** says and write both texts on it. If they want none, that is the go-ahead. If the same answer comes back on the new subject, or no round is left, you ask for the go-ahead in a plain message, as after a third round still off.

**Three rounds at most.** After the third round, if something is still off, you say what, and that the style can still learn from the user's corrections later, which `my-style` offers when they correct a text. Past three rounds, the user starts polishing this one text rather than their style, and the workshop outgrows its twenty minutes.

"Yes, write my style" is the user's go-ahead. After a third round still off, you ask for it in a plain message. On the go-ahead, you read [5-write-and-install.md](5-write-and-install.md).
