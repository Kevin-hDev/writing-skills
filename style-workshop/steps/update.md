# Update: resume, add a use, learn from a correction

You come here when [SKILL.md](../SKILL.md) found a draft, a `my-style` folder or one of the two rules files, in their usual places or through the index. You resume what was cut off, or extend the style, without asking again for what the user already gave.

## What the user wants

You tell the user in a line or two what you found, and where. When the index lists several drafts in progress, you first ask which one to resume: with the tool, one question, header "Workshop", one choice per draft giving its folder name, its entries and the date of its last pause or, without one, of its opening, the most recent first, up to four; without the tool, a numbered list. If they already said what they want ("learn from this correction"), you go there; with a draft, a message that only asks to go on ("let's continue my style") is the answer "Resume the workshop". Otherwise, with the tool: one question, header "Next", "What do you want to do?", with the choices that apply: "Resume the workshop" and "Start over" when a draft exists, "Add a use" and "Learn from a correction" when a `my-style` exists, "Build a writing style" when only the rules files exist, "Change how Claude talks to me" when `my-style-conversation.md` exists, and "Change the never-say list" when that list is the only file found. When that makes five choices, as with a draft, a `my-style` and `my-style-conversation.md`, you leave out "Change how Claude talks to me": the tool takes four at most, and the free field still takes that wish. The free field takes any other wish, such as taking an item off the never-say list; a change to that list, chosen or typed, goes as [5-write-and-install.md](5-write-and-install.md#changing-an-existing-style) says. Without the tool, the same choices as a numbered list.

There is one draft per folder, since its name is fixed; the index may list drafts in several folders. On "Start over", you ask whether to delete the draft there, delete it only on the user's yes, since it holds their answers, remove its line from the index, and start at step 1. The same question comes before anything else that opens a new draft in a folder that already holds one, such as adding a use.

On "Build a writing style", you run the route from step 1, with what the rules files found already settle: the never-say list found stands as the answer to the never-say questions, and you only ask whether to add to it; "How Claude talks to me" leaves the "Build" question when `my-style-conversation.md` exists. At step 5, the new files go in the same place as these rules files, which stay as they are unless the user changes them.

On "Change how Claude talks to me", you run the short path of [1-scope.md](1-scope.md#the-conversation-style), the installed file standing as the answers, and ask only what the user wants to change.

## The index

`~/.claude/my-style-index.md` lists the user's styles and their workshops in progress, wherever they are on the computer, so that a session started in any folder finds them. It holds pointers only: where, which entries, dates. The step and the material stay in the draft. Reason: a copy of the step in the index would drift from the draft, and the draft is what a resume reads. It sits outside every `skills/` and `rules/` folder, which Claude Code loads, and outside this skill's folder, which an update of the skill replaces.

```
---
style-version: 1
---
# My style index

Kept by the style-workshop skill. It points to your style and to unfinished workshops; the files it points to are what counts.

## Installed

- all projects · ~/.claude/skills/my-style/ · global, email, conversation · updated 2026-12-10

## In progress

- /home/sam/projects/shop/style-workshop-draft.md · email · started 2026-12-08 · paused 2026-12-09
```

- Under `## Installed`, one line per style: `all projects` or `project`, the folder of `my-style` (for a conversation style alone, the `rules/` folder that holds its file), the entries, and the date of the last change. The two rules files go with it, in the `rules/` folder of the same place.
- Under `## In progress`, one line per draft: its absolute path, since the index is read from any folder, its entries, the date it was opened, and `paused <date>` once the user has paused.
- A section with nothing under it keeps its heading.

Every path that opens, pauses, installs, moves or deletes writes the index, so that it never lags behind the files:

- a draft opened, at step 1 or by an update: its line under `## In progress`, the index created when missing ([1-scope.md](1-scope.md#the-draft));
- a pause: `paused <date>` on that line; a resume: that mention removed;
- step 5: the style's line under `## Installed` written or updated before the draft is deleted, the line under `## In progress` removed after ([5-write-and-install.md](5-write-and-install.md#evidencemd-and-the-draft));
- a draft deleted on "Start over", or a style moved: its line removed, or changed to the new place.

Each of these writes creates the index when it is missing, and the draft's line when the index lacks it.

**The files win.** Each time you come here, you check the index against the files, and create it when it is missing and the search of [SKILL.md](../SKILL.md) found a draft or a style: a line whose draft or folder no longer exists, you remove; a draft or style that the search of [SKILL.md](../SKILL.md) finds and the index lacks, such as a draft written before the index existed, you add, with the file's date as the date it was opened, since such a draft holds none. You tell the user in a line each time. An index you cannot read is not overwritten: you tell the user, and rebuild it from that search only on their yes. Without file access, there is no index.

## Reading files you did not write

The draft, the `my-style` files and the rules files may come from an older version of this workshop, or have been retouched by hand. You read them tolerantly:

- **The version** is `style-version`, at the top of the header, or under `metadata:` in `my-style/SKILL.md`. A file without it was written by hand, or before versions existed: you read it as version 1, the only format so far. When you write to such a file, you add `style-version: 1` where its template puts it, as part of the change the user sees. A version above 1 comes from a newer style-workshop: you change only the lines your task needs, and tell the user that a newer version of the workshop wrote the file.
- **An unknown field, section or line** is left out of your reading and kept as it is when you write: the user may have added it on purpose.
- **A missing field or section** takes its default. A section of the draft is empty. A draft without `step` resumes from the last section that holds something: `## Scope` alone, step 2; `## Material`, step 2, where the routes still to run show; `## Findings`, step 4; `## Confirmed`, step 4, after asking the user whether the test was done. A `my-style/SKILL.md` without its list of uses takes it from the style files present. Rules written under headings that are not dimension keys are read as they are, each under the dimension it clearly belongs to.
- **What the user wrote by hand counts as said by them**, and wins over a finding that disagrees ([3-analyze.md](3-analyze.md#rules-of-the-analysis)).
- **A file you cannot read**, such as a header that doesn't parse, is not replaced: you tell the user what is wrong and offer to fix it.
- **Nothing is overwritten** without the copy and the user's yes ([5-write-and-install.md](5-write-and-install.md#changing-an-existing-style)).

A file retouched by hand, or written by a version since replaced, must neither stop the workshop nor lose what the user put in it.

## Resuming the workshop

You show the user, in a few lines, where they stopped: the entries, the step, what is done. A draft found through the index in another folder stays where it is: you read and write it at its path, and say in a line that the workshop goes on in that file. You remove `paused <date>` from the draft's line in the index: the workshop is running again. You show `## Scope` in two lines and ask whether it still holds, since days may have passed; if it does, you don't ask its questions again. In the same message, you say in a few words that they can pause again at any moment: a draft begun with an older version of this skill was never told so.

Then you reopen [1-scope.md](1-scope.md#the-draft) for the format of the draft, and the files of the step in `step`:

- `1-scope`: [1-scope.md](1-scope.md), from the first question that has no answer in `## Scope`.
- `1-conversation`: [1-scope.md](1-scope.md#the-conversation-style), [uses/conversation.md](../uses/conversation.md) and the rules for every route of [2-collect.md](2-collect.md#rules-for-every-route), from the first question without a line.
- `2-collect`: [2-collect.md](2-collect.md) first, then the route in progress and the entry's file, `uses/<use>.md` or `uses/global.md`. Without a `routes` line in `## Scope`, you start at the routes question. Otherwise, the route in progress is the first one in `routes` whose entries in `## Material` are missing or unfinished. An entry written before the user answered, such as a paragraph shown and not answered, is shown again. When the route had already started, you repeat in a line or two what its file tells the user before its first exercise, since the new session may come days later.
- `3-analyze`: [3-analyze.md](3-analyze.md).
- `4-recap`, `4-test 1` to `4-test 3`: [4-recap-and-test.md](4-recap-and-test.md). A test resumes at the round written, on the same subject if the user still wants it.
- `5-write`: [5-write-and-install.md](5-write-and-install.md). Some files may already be written: you check them against their template before writing again.

Without file access there is no draft: if the user pastes what they kept, you resume from it; otherwise you start again at step 1.

## Adding a use

1. You read what the new entry needs from the existing style: `my-style/SKILL.md` for the uses present, `global-style.md` if there is one, and, if `evidence.md` exists, its `## Context` and the parts of `## Material`, `## To confirm` and `## Set aside` for this entry. You read `my-style-never-say.md`, so that the exercises stay off its topics.
2. You open a new draft ([1-scope.md](1-scope.md#the-draft)). Its `## Scope` comes from these files: `build` is the new entry, `about` and `typos` come from the Context of `evidence.md`, and `never-say` points to `my-style-never-say.md` when that file exists, as [1-scope.md](1-scope.md#the-draft) says, and you ask only whether to add to it; when it doesn't, you ask the never-say questions of [1-scope.md](1-scope.md#the-questions), with the warning that the list is not a lock. You ask only what they don't give: the entry, with the "Build" question of [1-scope.md](1-scope.md#the-questions) without the choices already built, then the families question if they choose specific uses, or that question alone when "Styles for specific uses" is the only choice left; its language; and the two lines about the user when `evidence.md` doesn't hold them. You look at the user's existing instructions again, as the first part of [1-scope.md](1-scope.md) says, since they may have changed.
3. You put the `to-confirm` lines of this entry from `evidence.md` back into `## Findings`, so that the recap asks them, and its `## Material` entries for this entry back into `## Material` (all of them when the new entry is `global`), so that the routes ask only for what is missing; and you offer nothing that its `## Set aside` holds.
4. Then steps 2 to 5 for the new entry only. The existing style counts as what you already know, so the route files ask for less material, as for a use that comes after another. A new `conversation` entry takes its short path ([1-scope.md](1-scope.md#the-conversation-style)).
5. At step 5, `my-style/SKILL.md` gets the new use in its description and its list of files, the line on `my-style-never-say.md` when this update creates that file, and the sentence on `evidence.md` when this update creates it. On a `SKILL.md` you did not write, that is all you add from the template, besides the `style-version` line of [Reading files you did not write](#reading-files-you-did-not-write): you leave its title and the user's lines as they are, show each line you add or change before the user's yes, and change its description only with their agreement, shown before and after. When the new entry is the global style, each existing `<use>-style.md` is cut down to what differs from it, as the [use-style.md template](../templates/use-style.md) says. Both are changes to existing files, so they go through the copy and the user's yes.

## Learning from a correction

The user gives a text Claude wrote and their own version of it, pasted or from this conversation. You keep no draft for it: the job is short, and nothing is lost if it stops.

1. You find the use the text belongs to, and read that use's style file and `global-style.md` if there is one.
2. You compare the two versions in the four groups of the comparison in [retouch-paragraphs.md](../collect/retouch-paragraphs.md): kept, deleted, replaced, added. You leave out the changes of facts, which say nothing about style.
3. From each other change, you draw what would change in the style: a rule added, replaced or removed, in which file and under which dimension, with the before and after as proof, reduced as [3-analyze.md](3-analyze.md#quotes-without-private-facts) says. When the change matches a rule Claude's text broke, it is no new rule: you tell the user that Claude did not follow their style. Where a change for one use goes against the global style, the use-style template says where the difference goes.
4. You show the user these changes and ask which to apply. With the tool: up to four per call, one question each, headers "Change 1" to "Change 4", choices "Apply" and "Not this one". Without the tool:

   > 1. In your email style, "…" instead of "…". Apply?
   > 2. …
   >
   > Answer like "1 yes, 2 no".

5. You write the changes the user accepts, through [5-write-and-install.md](5-write-and-install.md#changing-an-existing-style) (the "Apply" answers are the yes of its step 3: you make the copy, then write). If `evidence.md` exists, you add the two versions, reduced, to its `## Material` as a `retouch-paragraphs` entry whose direction is `correction`, since they are Claude's text and the user's version of it, and the refused changes to its `## Set aside`, and tell the user.
6. When the user's version takes out a private fact, you offer to add its family to the never-say list, and, when that creates the file, add its line to `my-style/SKILL.md` as the template says.

You write nothing before the user's choice: one correction can be a one-off, and only the user decides what enters their style.
