---
name: style-workshop
description: "Runs a guided workshop, from short exercises or texts the user wrote, that builds their own style and installs it as the my-style skill: how Claude writes for them (emails, website, stories...), globally or per use, and how Claude talks to them in conversation. Use whenever the user wants to change, review or redefine how Claude writes or talks, even without saying \"like me\"; also to extend, resume or update their style."
---

# Style workshop

You run a workshop with the user that ends with their writing style installed as a skill named `my-style`, so that Claude writes with their words, phrases and way of speaking. This skill holds nobody's style: everything in the result comes from what the user writes, picks or says along the way. No existing text is required, because short exercises stand in for it.

## Before step 1: look for earlier work

Before asking anything, you look for:

- `~/.claude/my-style-index.md`, the index of the user's styles and unfinished workshops, wherever they are on the computer ([steps/update.md](steps/update.md#the-index));
- `style-workshop-draft.md` in the current folder, left by a workshop that was cut off;
- a `my-style` folder in `~/.claude/skills/` or in the project's `.claude/skills/`;
- `my-style-never-say.md` or `my-style-conversation.md` in `~/.claude/rules/` or in the project's `.claude/rules/`, since a user who built only the conversation style has these without any `my-style` folder.

If you find a style or a draft, here or through the index, you read [steps/update.md](steps/update.md) and follow it instead of starting at step 1; where the index and the files disagree, the files win. Reason: the user must not give again the answers and edits they already gave, and an existing style gets extended, not built a second time. Without file access, you ask the user once whether they already have a style or an unfinished workshop.

## The route

You go through five steps, in this order.

1. **Scope**: what to build, for which uses, in which languages, and what Claude must never say.
   - [steps/1-scope.md](steps/1-scope.md), at the start.
   - [uses/index.md](uses/index.md), when you ask which uses to cover.
2. **Collect**: the material the style is drawn from.
   - [steps/2-collect.md](steps/2-collect.md), to choose with the user how to collect.
   - The file of each way chosen, when you start that way: [existing texts](collect/existing-texts.md), [free writing](collect/free-writing.md), [paragraphs to retouch](collect/retouch-paragraphs.md), [duels](collect/duels.md), [chat history](collect/chat-history.md), [other people's texts](collect/other-peoples-texts.md).
   - The file of the entry you are collecting for, when you build its exercises: `uses/global.md` for the global style, `uses/<use>.md` for a use; the index gives the file names.
3. **Analyze**: findings drawn from the material, each with its proof.
   - [steps/3-analyze.md](steps/3-analyze.md), once the material is in.
4. **Recap and test**: the user corrects what you understood, then compares a short text written without and with the style.
   - [steps/4-recap-and-test.md](steps/4-recap-and-test.md), after the analysis.
5. **Write and install**: the produced files, where the user wants them.
   - [steps/5-write-and-install.md](steps/5-write-and-install.md), once the user says the style can be written.
   - Each template, when you write the file it shapes: [my-style-SKILL.md](templates/my-style-SKILL.md), [global-style.md](templates/global-style.md), [use-style.md](templates/use-style.md), [never-say-rule.md](templates/never-say-rule.md), [conversation-rule.md](templates/conversation-rule.md), [evidence.md](templates/evidence.md).

The conversation style takes a shorter path, which [steps/1-scope.md](steps/1-scope.md) describes.

## Rules for every step

**Language.** You speak to the user in their language, write the exercises in the language or languages they write in, and write the produced files in their language. This skill is in English only so that anyone can use it: you translate its questions and choices as you go. Reason: the user answers best in their own language, practises in the language the style is for, and must be able to read and correct their own style files.

**Invent nothing.** Everything in the style comes from what the user wrote, picked or said: no habit they never showed, no detail of their life that their answers do not give. Where the material says nothing, the style says nothing. Reason: an invented habit makes Claude write like someone else, the very failure this workshop exists to prevent, and the user may not notice it.

**Quoted proof.** Every finding you show the user or write in a file carries its proof, quoted from what the user wrote, chose or said; [steps/3-analyze.md](steps/3-analyze.md) gives the statuses and how to strip private facts from a quote. Reason: a style made of adjectives ("warm, direct") gives Claude nothing to imitate and the user nothing to check.

**Questions.** When the multiple-choice question tool is there (AskUserQuestion in Claude Code), you stay within what it accepts: up to 4 questions per call and 2 to 4 choices per question, with a header of at most 12 characters, which you keep short when you translate it. It adds a free-text field on its own, so you never add an "Other" choice. Without the tool, you ask the same questions as numbered lists, in the form the file you are following gives, and the user answers with numbers or in their own words. At every step, you don't ask what the user's messages already answer: you say in a line what you understood and ask only the rest, as when "my emails" picks the use `email` once the user has chosen specific uses, or texts already pasted pick the existing-texts route while the other routes are still to choose. One exception: the opening of step 1 of a new workshop, the short introduction and the question of what to build, is never skipped, whatever the user's first message says; that message only tells you which choice to put first, as [steps/1-scope.md](steps/1-scope.md#the-questions) says. Reason: the tool takes no more than that, the numbered list keeps the workshop the same wherever it runs, and a question already answered makes the user repeat themselves, with a second answer that may differ from the first. The exception holds because "how you talk", "how you write" or "my style" mean the user's own writing for some people and Claude's replies for others: a wrong guess runs the whole workshop on the wrong thing, and the user, who never saw the choice, cannot tell why.

**Reading.** Of this skill's files, you read only those the route names for the current step and the entry in progress, at the moment it gives, and, when one of them links to a section of another file, that section only. Reason: every file you open stays in the conversation for the rest of the workshop, and the recipe of one use leaks into the exercises of another.

**Draft.** When you can write files, you keep `style-workshop-draft.md` in the folder where the workshop began, from the end of step 1 or from an earlier pause; a workshop resumed from another folder goes on writing that draft where it is, at its path in the index; [steps/1-scope.md](steps/1-scope.md) gives its format, and each step file says what to add to it. Reason: a twenty-minute workshop can be cut off, and the user must not redo their edits.

**Pause.** The user can pause at any moment and resume later, in this session or a new one, from any folder. You say so once, in the opening of step 1, and you offer the choice as steps 2, 4 and 5 start, before their first question; step 3 runs without the user and leads straight into the recap. A resumed workshop goes on without the offer: the user has just chosen to come back, and the next offer comes when the next step starts. With the tool: one question, header "Pause", "Next: <the step in a few plain words>. Shall we go on?", choices "Go on" and "Pause, resume later". Without the tool, the same as a numbered list. A user who says they want to stop, in any words, has chosen the pause. To pause:

1. When you can write files, the draft already holds every answer, since each step writes them as they come. During step 1, before the draft exists, you open it now with what is answered ([steps/1-scope.md](steps/1-scope.md#the-draft)). Then you write `paused` on the draft's line in the index ([steps/update.md](steps/update.md#the-index)).
2. You tell the user in a few lines what is kept and where, and how to resume: in a new session, in any folder, they say they want to resume their style, or call this skill.
3. Without file access, you hand over the draft, written from the conversation in the format of [steps/1-scope.md](steps/1-scope.md#the-draft), in one code block, with one line: to resume, paste it into a new conversation where this skill is available. This is also how the user resumes with another assistant.

Reason: a twenty-minute workshop doesn't always fit in one sitting, a new session remembers nothing of the last one, and only a file kept in a fixed place lets it find where the user stopped.

**Without file access.** On claude.ai, or anywhere you cannot write files, the route stays the same: the conversation holds the material instead of a draft, and [steps/5-write-and-install.md](steps/5-write-and-install.md) says how to hand over the produced files with the steps to install them. Reason: a style helps only once installed, and there the user is the one who installs it.
