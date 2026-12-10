# Step 5: write and install

You write the produced files from the templates, install them where the user chooses, keep the material in `evidence.md` if they agree, check that the style is in place, and delete the draft. In the draft header, `step` becomes `5-write`. Without file access, the last section replaces the installation.

## Where to install

When a `my-style` folder or one of the rules files is already installed, as in an update, you don't ask: you tell the user in a line that the new files go beside it, and where. If they want them elsewhere, it is a move, as "Move it here" below says. Otherwise, with the tool: one question, header "Where", "Where should I install your style?", choices "All my projects" (in your personal Claude folder) and "This project only: <folder name>" (in that project's folder). Without the tool:

> Where should I install your style?
> 1. For all my projects
> 2. For this project only: <folder name>

| Choice | The `my-style` skill | The two rules files |
|---|---|---|
| All my projects | `~/.claude/skills/my-style/` | `~/.claude/rules/` |
| This project only | `.claude/skills/my-style/` | `.claude/rules/` |

`~` is the user's home folder, `%USERPROFILE%` on Windows. The project is the draft's folder, where the workshop began, and you name it in the choice: a workshop resumed from another folder must not install in the wrong project. Its `.claude/` is the one at the root of that folder: a `.claude/` folder deeper down loads only once Claude works on a file there.

## One style, one place

Before writing, you look in both places, whichever the user chose: for a `my-style` folder in the two `skills/` folders, and for `my-style-never-say.md` and `my-style-conversation.md` in the two `rules/` folders. When the other place already holds one of them, you tell the user and don't create a second, for two reasons the Claude Code documentation gives:

- when a personal skill and a project skill share a name, the personal one runs, so a second `my-style` would either never run or take the place of the first in this project;
- user rules and project rules both load, and neither overrides the other, so two never-say lists or two conversation files would be read together, and where they differ Claude may follow either.

With the tool: one question, header "Existing", "You already have a style in <the other place>. What should I do?", choices "Update that one" and "Move it here" (to the place the user wants). Without the tool, the same question and choices as a numbered list. Moving it means the copy of the next section, then the move: there is still one style, and its line in the index names the new place. A style the index lists for another project is not in the way: only the two places of the table count.

## Changing an existing style

When a file you are about to write already exists, at this step or during an update:

1. You copy each file you will change into `~/.claude/my-style-backups/<date and time>/`, outside every `skills/` and `rules/` folder. Claude Code loads every `.md` file under a `rules/` folder, subfolders included, so a copy left there would be read as a second list; a copy left under `skills/` could load as one more skill.
2. You show the user, file by file, what changes.
3. You write only after their yes, and tell them where the copy is.

The style belongs to the user and may hold lines they wrote by hand: a change they did not see can erase one, and the copy lets them go back. How to read a file that this workshop did not write is in [update.md](update.md#reading-files-you-did-not-write).

## Keeping the material

You tell the user in a line what `evidence.md` would hold: their rewrites, excerpts of their texts and their answers, with names and figures replaced; that it is personal, read only to update their style, and can be deleted at any time. With the tool: one question, header "Evidence", "Shall I keep this material in `evidence.md`, for later updates of your style?", choices "Keep it" (a later update won't ask again for what it holds) and "Don't keep it" (the material goes with the draft). Without the tool:

> Shall I keep this material in `evidence.md`, for later updates of your style?
> 1. Yes, keep it
> 2. No, delete it with the draft

You ask it before the Git warning and before writing any file: the warning and `my-style/SKILL.md` name `evidence.md` only when the user keeps it. When `evidence.md` already exists, the user agreed before and you don't ask. Without a `my-style` folder, you skip this question: there is no folder to hold the file, and the answers of the conversation style are already in its rules file.

## Git

When the files go in a project and the project is a Git repository (`git rev-parse --is-inside-work-tree` answers `true`), you tell the user before writing that `my-style-never-say.md`, and `my-style/evidence.md` if they keep it, hold personal information, and that once committed, anyone with access to the repository can read them, in its history too. A file counts as in Git only if Git does not ignore it: `git check-ignore <path>` prints the path when Git ignores it, even before the file exists, and you leave such a file out of the warning. With the tool: one question, header "Git", "These files are personal: what should I do?", choices "Install for all projects", "Keep them out of Git" (listed in `.git/info/exclude`, which stays on this computer and is not committed) and "Leave it to me". Without the tool, the same three as a numbered list. On an update, "Install for all projects" moves the style as "Move it here" says.

You add their paths to `.git/info/exclude` only on that choice. If they are already tracked, excluding them does not take them out of the repository, and you say so. On an update, you warn only when one of these files is new in the project: the user already chose for the others.

## Writing the files

You write each file from its template, which says when the file is produced, how to fill it, and what to check before saving: [my-style-SKILL.md](../templates/my-style-SKILL.md), [global-style.md](../templates/global-style.md), [use-style.md](../templates/use-style.md), [never-say-rule.md](../templates/never-say-rule.md), [conversation-rule.md](../templates/conversation-rule.md).

The rules come from `## Confirmed` only: `### global` gives `global-style.md`, `### <use>` gives `<use>-style.md`, `### conversation` gives `my-style-conversation.md`. The never-say list comes from `## Scope`; on an update, where `## Scope` points to the installed `my-style-never-say.md`, that file stays as it is unless the user added to it or changed it. You write the style files first, then `my-style/SKILL.md`, which lists them, then the rules files. When `conversation` is the only entry, there is no style file and no `my-style` folder: only the rules files.

## evidence.md and the draft

When the user keeps it, you fill the [evidence.md template](../templates/evidence.md) from the draft. When `evidence.md` already exists, you add to it the material, the `to-confirm` lines and the set-aside findings of the new entry, as a change to an existing file. Before deleting the draft, you write the style's line under `## Installed` in the index, or update it ([update.md](update.md#the-index)). You delete `style-workshop-draft.md` last, after the checks below, then remove its line under `## In progress`: until then, the draft is what a cut-off workshop resumes from, and the index must never point to nothing.

## Checking the installation

- **The skill**, when you wrote `my-style`. Claude Code picks up a new skill during the session. You check that `my-style` is now among the skills you can use, with its description. If it is missing, you ask the user to run `/reload-skills`; in a terminal, `/skills` lists it. If it is there without its description, its header did not parse, and Claude cannot match a request to it: you fix the header.
- **The rules files.** They load when a session starts, so they act from the next session, not this one, and you tell the user. In a new session, they can check by asking Claude what it must never say for them.

Then you tell the user, in a few lines, where each file is, that `~/.claude/my-style-index.md` lists their style, that they can read and correct these files themselves, and that running style-workshop again adds a use or learns from a correction.

## Without file access

On claude.ai, or wherever you cannot write the user's files, you hand the files over in the conversation. Before writing any of them, you ask where the user will use their style, since what you hand over differs, and so does the line of `my-style/SKILL.md` on the never-say list. With the tool: one question, header "Destination", "Where will you use your style?", choices "claude.ai" and "Claude Code" (I put the files in place myself). Without the tool:

> Where will you use your style?
> 1. On claude.ai
> 2. In Claude Code: I put the files in place myself

**On claude.ai**, you hand over the files with what to do with each:

- **The `my-style` folder.** If you can create a file for the user to download, a ZIP holding the folder; otherwise each file in its own code block, headed by its path, and the user makes the folder. On claude.ai, a skill is uploaded as a ZIP holding a folder named like the skill, `my-style`, and uploading needs code execution to be on. The place of the upload button changes between versions, so you point the user to Anthropic's help page "Use skills in Claude" instead of naming buttons.
- **The two rules files.** Their text without the header between the `---` lines, to paste into the instructions their account applies to every conversation; the name of that setting varies between versions. Nothing reads the header there.
- **`evidence.md`**, if they agreed: a file they keep beside the folder, out of the ZIP, and give back at the next update. It holds their own texts and serves only updates, and whatever the ZIP holds goes into the skill. The `my-style/evidence.md` path of its template is the one for Claude Code.

On claude.ai, the two places, the copy and the Git warning have no object.

**In Claude Code**, you ask the question of [Where to install](#where-to-install), then hand over each file with its header, in its own code block headed by its path, in the place that section's table gives for their answer, `evidence.md` inside the `my-style` folder when they keep it. In plain words, since the user may never have opened these folders, you tell them:

- that `.claude` is in their home folder, or in the project's folder for one project, and that on a Mac or on Linux it is hidden, since its name starts with a dot: their file manager shows it once it shows hidden files;
- that they create the `skills` and `rules` folders in it when they are missing, and the `my-style` folder in `skills`;
- that each file name ends in `.md`, not `.md.txt`, which some text editors add on their own: a file named otherwise is not read;
- that the rules files act from the next session, as [Checking the installation](#checking-the-installation) says.

The checks come down to one, on either path: in a new conversation, the user asks for a short text and sees whether their style is used; for `my-style-conversation.md`, they ask any question and see whether the reply follows it; for the never-say list, they ask what Claude must never say for them.
