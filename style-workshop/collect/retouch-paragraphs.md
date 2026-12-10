# Collect route: retouch paragraphs

You write short paragraphs in the user's place, each pushed hard in one direction, and the user rewrites them the way they would say it. What they keep, cut, replace and add shows their style even when they have no text of their own to give.

## When to offer

You offer this route when the user has no texts of their own at hand, or when their texts leave a use uncovered: it needs nothing from them but a few minutes of rewriting. It also completes existing texts, because a paragraph can push in a direction their texts never take, and the user's reaction shows where their limit is.

You don't offer it for `conversation`, which follows its own short path, described in [steps/1-scope.md](../steps/1-scope.md): these paragraphs show how the user writes, not how they want Claude to talk to them.

## How to run

**What you read first.** You read the file of the use in progress, `uses/<use>.md`, with the names listed in [uses/index.md](../uses/index.md); for the global style, [uses/global.md](../uses/global.md). It gives the situations to draw from, the directions that matter for this use and a worked example of a full set. The example is an illustration of how far each paragraph pulls: you never show it as it is, and you write the set again in the user's language, set in their life for the reason given below. You take other events, details and phrasings than the example's, even when you draw on a situation it also uses: an example carried over line by line gives everyone the same texts. This file gives the recipe that holds for every use; the use file says what to put in it.

**How many.** You write four to six paragraphs per use: six when this use is the only one and there is no other material, four when the user builds several entries (the global style included) in the same session or has already given texts. Fewer than four leaves too few directions to see where the user pushes back; more than six turns the route into a chore, and the last rewrites get careless.

**What each paragraph is.**

- 40 to 70 words: long enough to hold an opening, a link and a closing, short enough to rewrite in a minute.
- A situation of its own, drawn from the use file and set in the user's life as they described it in `## Scope` of the draft: their work, the people they write to. A paragraph set in an invented trade gets rewritten as a game; one set in their own week gets rewritten the way they would really send it. And the same situation five times bores the user, who then rewrites from memory of their previous answer instead of reacting.
- Plausible, invented details (a day, a task, a first name), never a private fact you guess: a wrong fact gets corrected as a fact, and the rewrite then shows nothing of the style.
- Off the never-say topics, which [the rules for every route](../steps/2-collect.md#rules-for-every-route) keep out of every exercise: when a situation of the use file touches one, such as a question about the price when prices are on the list, you take another situation or move it off that topic.
- One marked direction, a different one for each paragraph. The palette: very familiar, very formal, very short sentences, full of imagery, very warm, very dry. The use file's `## Directions to vary` says which of them matter for this use and may add directions of its own; you take its list first. You put opposite directions in the same set (familiar and formal, warm and dry), so the user pushes back from both sides and their own position shows between the two.
- At least two dimensions that set it apart from every other paragraph of the set (for example `address` and `punctuation`), so one rewrite doesn't teach the same thing as the next.
- At least three planted phrasings: a way to open, a connector, a way to close, plus, when the direction allows it, a signature expression, a punctuation habit or an emoji. You make them specific: "Quick heads-up:" teaches something and "Hello," does not, because a neutral phrase gets kept by default while a marked one forces a decision. The connector is one of the words that `connectors` covers in [steps/3-analyze.md](../steps/3-analyze.md#the-sixteen-dimensions), such as "so", "still", "that said" or "then", not a phrase that announces a sentence or adds a detail: duels capture connectors poorly, so these paragraphs are where they show. When the direction leaves none, as in a list, you write `connector none` and plant one more phrasing elsewhere.
- Something a real person could send. An absurd paragraph gets a "never" for being absurd, which says nothing about the direction.

**Why a bland paragraph is wasted.** A paragraph without marked choices is close to what anyone would write: the user changes almost nothing, so you learn almost nothing, and the route has cost them time for no material. Before showing a paragraph, you ask yourself whether anyone could have written it; if so, you push its direction further.

**Language.** You write the paragraphs in the language the user writes this use in, as recorded in `## Scope`. If they write it in two languages, you split the set, at least two paragraphs per language: the produced style keeps words and expressions per language, and a single paragraph in a language shows too little to learn from.

**Texts said aloud.** For the uses whose texts are heard, `video-script` and `speech`, you ask the user to say each paragraph aloud before rewriting it: a sentence that reads well can trip the voice, and what they change after hearing themselves is how they speak, which is what these uses are for. You keep lists, parentheses and asides out of the paragraphs, and out of the duels of these uses, in sentences that can be said in one breath: a listener can't hear where an aside closes, and the user would rewrite the shape of the text instead of its voice. `layout` there covers only the page the user reads from, since the listener sees none of it, and `emoji` has no place in what is said.

**How you present them.** Before the first paragraph, you tell the user, in their language, that the paragraphs are exaggerated on purpose; that for each one they can rewrite it the way they would say it, changing as much as they like, or answer "keep" (it is how they would say it) or "never" (they would never write like this); and that they may change names and details, since only the way of writing counts. Then you show one paragraph per message, numbered ("2 of 5"). One at a time keeps each rewrite a small task, and lets you stop early if the answers get thin. So you show first the paragraphs that would teach the most, and the situations that the use file asks for as early as they fit: one or two of them among the first two paragraphs. When the paragraph is an excerpt of a long text rather than a whole one, you name the part it stands for as you show it (the opening, a transition, the ending…), from the parts the use file lists: the user then rewrites only what that part has to do, instead of adding an introduction or a conclusion it would not have, which the analysis would read as their way of opening or closing.

**The three answers.**

- A rewrite: you record it as [steps/2-collect.md](../steps/2-collect.md#rules-for-every-route) says.
- "Keep": you take it as the user saying the paragraph sounds like them. A kept phrasing may be a convention, a template or what the user thinks the reader expects, one they accept rather than one they use; what they write in place of one, or add, is theirs, and says more.
- "Never": you ask once which word or turn made them say it, and they may skip the question. A "never" covers three planted phrasings or more; without the trigger, the analysis can only use the fact that the direction as a whole is rejected.

**The comparison.** After each rewrite, you compare it with the paragraph you showed, planted phrasing by planted phrasing, and sort what happened into four groups:

- kept: what the user left as it was;
- deleted: what they removed with nothing in its place;
- replaced: what they swapped, written as yours → theirs; a sentence cut in two, or two sentences joined into one, counts as replaced, since `sentence-length` and `rhythm` are what changed;
- added: what they put in that was not there.

When nothing of yours is left, you record the rewrite whole and note that nothing was kept: it is then the user's own text, worth more than a comparison.

You don't comment on each rewrite. The user sees what you learned at the recap, in [steps/4-recap-and-test.md](../steps/4-recap-and-test.md); comments now slow the route and nudge the next rewrites toward what you said you noticed.

**When the answers get thin.** Two signals. "Keep" given to paragraphs that pull in opposite directions (very formal, then very familiar): the answers cancel each other out, so you ask once which of the two is closer to how they write. Rewrites that change a word or two and nothing else, two paragraphs in a row: you stop the set and tell the user the material is thin as [steps/2-collect.md](../steps/2-collect.md) describes, and the answers that stopped it end the first line of their entry with `· thin`. In both cases you don't fill the gap by guessing what they would have changed: an invented habit is worse than a missing one.

## What to record in the draft

You write under `## Material` of `style-workshop-draft.md`, one entry per paragraph, in two steps.

Before you show a paragraph, you write its entry with what you planted and the text you show. Written before the answer, this list lets the comparison check what was really planted, instead of finding a meaning after the fact. Until the answer, the first line has no `kind`: that is how a resumed workshop knows the paragraph is still unanswered.

After the answer, and before you show the next paragraph, you add the kind of answer, the answer and the comparison, so that an interruption costs the user no rewrite.

```
- [retouch-paragraphs] use: email · lang: fr · kind: rewrite · paragraph: 2 of 5 · direction: very formal
  - planted: opening "…" · connector "…" · closing "…" · other "…"
  - shown: "…"
  - answer: "…"
  - compared: kept "…" · deleted "…" · replaced "…" → "…" · added "…"
```

- `kind` is `rewrite`, `keep` or `never`. A `keep` has no `answer` and no `compared`; for a `never`, `answer` holds the trigger the user named, or "none given".
- `· thin` ends the first line of the entry of an answer that stopped the set, as "When the answers get thin" says; [steps/3-analyze.md](../steps/3-analyze.md#statuses) says what such an entry weighs.
- `part` is added after `direction`, as `part: opening`, only when the paragraph is an excerpt of a long text: the part you named when you showed it, so that the analysis reads an opening as an opening.
- The neutral markers of [steps/2-collect.md](../steps/2-collect.md#rules-for-every-route) go in what you showed as in what the user answered, since the paragraphs are about their life.
- You record what changed, not what it means. The findings are drawn at the analysis, which needs the raw changes to weigh them against the rest of the material.

## Limits

- A retouch shows how the user reacts to Claude's sentences, not how they would have started from a blank page: that is why a "keep" says less than a rewrite, as the three answers above say.
- A habit outside the directions of the set (a regional word, a way of building a sentence) shows only if the user brings it into a rewrite.
- 40 to 70 words show nothing of `length` for long uses such as `article` or `speech`, nor how the whole text is built (order of parts, headings): for those, `length` needs existing texts or duels, and the build needs a whole text the user wrote, which you ask for; without one, it stays out of the style.
