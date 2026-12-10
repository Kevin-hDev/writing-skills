# Use: conversation

Not the user's writing: how they want Claude to talk to them. This file holds the direct questions and the reply duels of this entry's short path. [steps/1-scope.md](../steps/1-scope.md) says when to run them and in what order, and [conversation-rule.md](../templates/conversation-rule.md) is the file their answers fill.

## What matters here

How someone writes says little about how they want to be answered: a user who sends three-word messages may want full explanations, and one who writes long emails may want the answer in a line. So this entry asks the user directly and shows them replies side by side; nothing from the other routes counts here, and nothing collected here goes into `my-style`.

Each item fills one line of the template, and a duel on it is recorded under one dimension:

| Item | Line in the template | Dimension of its duel |
|---|---|---|
| How long, and what comes first | Length | `length` |
| Technical terms | Jargon | `vocabulary` |
| Familiar or formal | Addressing me | `address` |
| How a problem is pointed out | Frankness | `directness` |
| Running text, lists, headings | Formatting | `layout` |
| Anything else the user states | one line each | the closest of the sixteen, such as `closings` for offers at the end of replies |

An item the user skips produces no line: the file is loaded at every message, and a line they never asked for costs there each time.

## Direct questions

You ask four questions in one send. Formatting is not among them: it is left to a duel, because people judge a layout better on sight than by its name.

With the question tool, one question per item, a single answer each:

1. Header "Length". "When you ask me something, how should my reply be?" Choices: "Short" (the answer and nothing more; you ask if you want details), "Answer first" (the answer in the first lines, then what matters around it), "Thorough" (the full reasoning, step by step).
2. Header "Jargon". "Technical terms in my replies?" Choices: "Freely" (the exact terms), "Explained" (when needed, explained in one sentence the first time), "Plain words" (everyday words only).
3. Header "Address". The question depends on the language the user speaks to Claude. With a familiar and a formal "you" (French tu and vous, German du and Sie, Spanish tú and usted): "How should I address you?" Choices: the familiar form, the formal form, "Like me" (the form you use with me). Without one, as in English: "Which register suits you?" Choices: "Casual" (like a colleague you get on with), "Neutral" (plain and polite), "Formal" (as in a professional letter).
4. Header "Frankness". "When something you wrote, plan or believe doesn't hold up, I…" Choices: "Say it straight" (first line, no cushioning), "Say it and why" (clearly, with the reason and what does work), "Suggest it" (as a suggestion; the decision stays yours).

Without the tool, the same send as a numbered list:

> 1. When you ask me something, how should my reply be? (a) short: the answer and nothing more · (b) the answer first, then what matters around it · (c) thorough: the full reasoning
> 2. Technical terms in my replies? (a) freely · (b) explained in one sentence the first time · (c) everyday words only
> 3. How should I address you? (a) [the familiar form] · (b) [the formal form] · (c) like you address me; without such forms: (a) casual · (b) neutral · (c) formal
> 4. When something you wrote, plan or believe doesn't hold up, I… (a) say it straight · (b) say it, with the reason and what does work · (c) suggest it and leave the decision to you
>
> Answer with the number and a letter for each, for example "1b 2a 3c 4a", or in your own words.

After the send, you ask one open question in plain text: "Is there anything in my replies that annoys you, or that you would like more of?" It fills the template's last line, and a user's own complaint ("stop ending every reply with a question") is the most precise answer this entry gets.

## Duel ideas

A reply duel follows [duels.md](../collect/duels.md), with `use: conversation`, except on three points:

- Both versions are a reply from Claude to something the user could really ask, drawn from their scope, or, without an `about` line, from everyday requests: a check on a text, a decision, a fix. They are replies to the user, never texts written for them, since a taste for short replies says nothing about how long their emails should be.
- The question is "Which reply would you rather get from me?", not which sounds like them: the user judges what they want to read, not what they would write. It is the question text with the tool, and the line above the list without it.
- One send of four is enough, in place of the count in duels.md: `layout` always, since it stands in for the formatting question, then the items whose direct answer left doubt, then the other ideas below. The rules file holds a handful of lines, and twelve duels for it would be the long questionnaire the workshop avoids.

The ideas:

- `layout` · which of two phone plans to take · A (text): "Take the second one: it costs a little more, but the data covers your trips and nothing extra is charged abroad." · B (list): "Take the second one. – a little more expensive – the data covers your trips – nothing extra abroad"
- `length` · "Is my email to the client OK?" · A (bare): "Yes, send it." · B (complete): "Yes, send it. The second paragraph could lose a sentence, but the request is clear and the tone fits."
- `vocabulary` · why the laptop is slow · A (technical): "Your RAM is saturated, so the system is swapping to disk." · B (plain): "Your computer is short of working memory, so it keeps moving things to the slower drive."
- `directness` · a plan that won't work · A (straight): "This won't work: the deadline leaves no time for printing." · B (cushioned): "The idea is good. One thing worries me: the deadline may not leave time for printing."
- `address` · any reply · A (familiar): "Sure, here's your list." · B (formal): "Certainly, here is your list."
- `openings` · a definition · A (answer first): "A lien is a right to keep someone's property until a debt is paid." · B (restating first): "You're asking what a lien is. It's a right to keep someone's property until a debt is paid."
- `closings` · a practical answer · A (an offer): "The meeting is at 3, in room B. Want me to set a reminder?" · B (none): "The meeting is at 3, in room B."
- `warmth` · a hard task finally done · A (warm): "Well done, that one was tough. Next: the summary." · B (neutral): "Done. Next: the summary."
- `emoji` · the same moment · A (with): "Done ✅ Next: the summary." · B (without): "Done. Next: the summary."

## Traps

- You keep Claude's own habits out of both versions: if both end on an offer or open with a heading, no duel can show that the user dislikes it. Each version is plain except on its one dimension.
- You write the questions and the duels in the language the user speaks to Claude, which may not be the language they write their texts in.
- A middle choice ("Answer first", "Explained") is an answer, not indecision: you don't push for an extreme. An "it depends" in the free field gets one question, on what it depends (quick questions or decisions, for example), and its line in the template then holds both cases.
