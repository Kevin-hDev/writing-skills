# Writing skills for Claude

[Version française](README.fr.md)

Two skills that change how Claude writes for you.

| Skill | What it does | Language |
|---|---|---|
| [`style-workshop`](style-workshop/) | A guided workshop that learns how *you* write, then installs your style so Claude writes with your words, and talks to you the way you want. | Any language (the skill is written in English) |
| [`anti-slop`](anti-slop/) | Rules and a small detector that remove the typical tics of AI writing from French texts: inflated importance, rules of three, empty contrasts, stock conclusions. | French |

## style-workshop

You don't need any text of your own to start: short exercises stand in for it. The workshop takes about fifteen to twenty minutes for a first style.

1. **Scope.** You choose what to build: a global writing style, a style for specific uses (emails, social posts, website, stories, résumé…), and how Claude talks to you in conversation. You also list what Claude must never mention for you.
2. **Collect.** You pick how you give material: texts you already wrote, quick duels between two phrasings, exaggerated paragraphs you rewrite in your own words, or free writing.
3. **Analyze.** Claude turns your answers into findings, each backed by what you actually wrote. One answer is never taken as a habit.
4. **Recap and test.** You correct what Claude got wrong, then compare texts written with and without your style.
5. **Write and install.** Your style becomes a skill named `my-style`, plus two rules files: what Claude never says for you, and how it answers you in conversation. You install it for all your projects or for one project only.

You can pause at any step and resume later, even in a new session started in another folder: the workshop keeps a draft where it began, and an index at `~/.claude/my-style-index.md` that points to your styles and unfinished workshops. Run it again later to add a use, or to correct your style from a text Claude got wrong.

To start, tell Claude something like "write like me", "let's rework how you write and talk to me", or call the skill by name.

## anti-slop

AI writing falls back to the average: it swaps the precise, rare fact for a generic, flattering phrase that would fit any subject. The skill asks for one fact per sentence, gives a reference list of tics with rewritten examples, and ships a detector:

```bash
python -I scripts/detecter_tics.py <file>
```

Run it from the skill's folder. It needs Python 3.11 or later, nothing else. Exit code 0 means no warning, 1 means warnings, 2 means an error. Add `--voix-off` for voice-over scripts. Tests: `python -I -m unittest discover -s scripts/tests -t scripts`.

The skill, its reference list and its messages are in French.

## Install

Copy a skill's folder into one of these places:

- `~/.claude/skills/` to use it in all your projects;
- `.claude/skills/` at the root of a project to use it there only.

A new Claude Code session picks it up. On claude.ai, where Claude cannot write files, `style-workshop` still runs and hands you the produced files with the steps to install them.

## Licence

- `style-workshop` and the files at the root of this repository: [MIT](LICENSE).
- `anti-slop`: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), because its list of tics is adapted from the Wikipedia page "Signs of AI writing", published under that licence. See [anti-slop/LICENCE.md](anti-slop/LICENCE.md) for the source and what was changed.

See the [changelog](CHANGELOG.md) for the history of versions.
