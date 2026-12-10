# Collect route: chat history

With the user's agreement, you read a bounded sample of the messages they typed to Claude Code on this computer. Nobody asked them to write those messages well, which is what makes them useful.

## When to offer

You offer this route only in Claude Code, in a terminal or the desktop app, running on the user's own computer. Elsewhere, or in a session running on a remote machine, the history is out of reach, and asking the user to dig it out costs more than writing something fresh.

It fits a user who has worked with Claude Code for a while; a few sessions give too few messages. It completes another route rather than replacing one, since these messages are written to a machine and show only part of a style (see Limits).

When you list the routes, you say that this one reads their own messages and needs their agreement.

## How to run

**What you say before asking.** Before the question, you tell the user, in their language:

- what you would read: a sample of at most 40 messages they typed to Claude Code, filtered on their computer to leave out Claude's replies, files and the pasted content the filter can recognise; a short paste can still get through, and you discard it when you read the sample;
- where it goes: what you read is sent to Claude's service, like every message in this conversation and under the same settings, and goes nowhere else;
- what you keep: their phrasings, in the draft, with names, numbers and places replaced.

Once read, a message has been sent; an agreement given before knowing that is not an agreement.

**The question.** With the question tool: one question, header "History", choices "Yes, all my projects", "Yes, this project only" and "No". Without the tool:

> May I read a sample of your messages to Claude Code?
> 1. Yes, from all my projects.
> 2. Yes, from this project only.
> 3. No.

On "No", you drop the route without insisting and offer another: asking twice turns an agreement into pressure.

**Where the messages are.** In the Claude Code configuration folder: `~/.claude` by default, `%USERPROFILE%\.claude` on Windows, elsewhere if the `CLAUDE_CONFIG_DIR` environment variable points elsewhere. Two sources:

- `history.jsonl`, at the root of that folder: one JSON object per line, one line per prompt typed. `display` holds the typed text, with long pastes replaced by a placeholder such as `[Pasted text #1 +12 lines]`; `pastedContents` holds the pasted content itself; `project`, `sessionId` and `timestamp` say where and when.
- `projects/<folder>/<session>.jsonl`: the full transcripts, one folder per project, named after the project's path. They also hold Claude's replies, tool outputs, file contents and pasted text. The subfolders of a session, such as `<session>/subagents/`, hold Claude's exchanges with its helpers, not the user's words.

You take the messages from `history.jsonl` first, because apart from `pastedContents` it holds only what was typed. You turn to the transcripts only when `history.jsonl` is missing, holds too few messages for the agreed scope, or its newest entries are much older than the newest transcripts, a sign that the user works in a way that doesn't write there.

**How you read them.** Never with the file-reading tool, and never by printing whole lines: whatever a tool returns enters the conversation and is sent, so a plain read would send tool outputs, files and pasted content the user didn't agree to share, and what you told them would become false. You write a short one-off command, with whatever the machine has for parsing JSON lines (a scripting language, a JSON tool), that reads the files locally and prints only the messages that pass the tests below. It writes nothing to disk. If nothing on the machine can do this, you tell the user the route isn't available here and offer another.

**Checking the shape first.** The format of these files belongs to Claude Code and changes between versions. Before filtering, you print the field names of a few records, never their values, and compare them with the description here. You keep a message only when it passes every test; a record you don't recognise is dropped, since a record that slips through could be a tool output or a pasted file. If a source has no field that marks typed messages, you skip that source.

**The tests.** For `history.jsonl`:

- you read `display` only, never `pastedContents`;
- you remove the square-bracket placeholders that stand for pasted content;
- you skip entries that start with `/` (commands) or `!` (shell commands).

For the transcripts:

- you read only the `.jsonl` files that sit directly in a project folder, never those in a session's subfolders;
- `type` is `"user"`, and the record carries the marker of a message typed by a person: in the version this route was checked against, an `origin` field whose `kind` is `"human"`;
- the record has no `toolUseResult` field, and none of `isMeta`, `isCompactSummary` or `isSidechain` set to true;
- the text is `message.content` when it is a string, or its `text` items when it is a list; other items, such as images, are dropped;
- you remove every block wrapped in angle-bracket tags, such as `<system-reminder>…</system-reminder>` or `<pasted_content …>…</pasted_content>`: Claude Code adds them, or they wrap pasted content.

For both:

- you leave out the session you are running in, the most recent session of the current project: its messages are answers to this workshop;
- you take only the projects the user agreed to;
- newest first, at most five messages per session, at most 40 messages in all;
- after cleaning, you skip messages under five words and messages over 800 characters.

**Why this bound.** 40 messages are enough for a word that comes back to show as a habit rather than a one-off, and few enough that what goes to Claude's service stays small. Five per session, because one session's messages share one topic and repeat its words, which would pass for habits. 800 characters, because a message typed to Claude is usually a few lines, and longer ones mostly carry pasted text or a prepared brief: a long typed message lost is a loss you accept, a pasted one kept is a leak you avoid. Under five words ("ok", "go on"), a message shows nothing.

**Reading the sample.** You then drop by reading whatever still looks pasted: code, logs, error messages, quoted emails, text in a register unlike the rest. Short pastes enter the typed text without any placeholder, so no filter catches them all. You also drop messages about private matters and the topics of the never-say list: no phrasing is worth a private fact in the draft. Then you tell the user how many messages you kept, and from how many sessions.

## What to record in the draft

You write under `## Material` of `style-workshop-draft.md`, one entry for the whole sample, once you have read it and before you move on.

```
- [chat-history] use: global · lang: fr · kind: chat-message · register: messages to an AI assistant · scope: this project only · sessions: 9
  - "…"
  - "…"
```

- One line per kept message.
- `use` is `global`: these messages belong to none of the uses, and `register` tells the analysis where they come from, so it doesn't carry them where they don't belong.
- `scope` records the user's choice. You write no project names and no session identifiers: they say nothing about style, and they point back to the user's work.
- Besides the neutral markers of [steps/2-collect.md](../steps/2-collect.md#rules-for-every-route), file paths become "[a path]": a path names the user's folders and projects, and says nothing about style.

## Limits

- Messages to Claude are written to a machine: instructions, typed fast, without greetings or sign-offs. They show little of `openings`, `closings`, `warmth`, `address` and `length` as the user writes to people, and nothing of `layout`. They show `vocabulary`, `connectors`, `punctuation` and `emoji` better.
- Claude Code deletes old transcripts after the period set by `cleanupPeriodDays` in its settings, so a sample taken from transcripts may cover only recent weeks.
- The tests make a leak unlikely, not impossible: a short paste can look typed. That is why you read the sample before recording it, and why the draft keeps it reduced.
- A handful of messages, or only commands and one-word replies, is thin material: you say so as [steps/2-collect.md](../steps/2-collect.md) describes.
