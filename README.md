# CARS

**Make sure your introduction says what the field is missing, and that your work supplies it.**

A Claude skill for researchers and writers in the humanities and social sciences. It maps an introduction onto John Swales's three moves (establish a territory, open a niche in it, occupy the niche) and checks the hinge between them. The fault it looks for first is the most common one: the field is surveyed, the work is announced, and nothing in between says what was lacking.

Built on Swales's Create a Research Space model, from *Genre Analysis* and *Academic Writing for Graduate Students*, with the problem formula from Booth and colleagues' *The Craft of Research*.

<img width="750" alt="CARS" src="assets/cars.jpg" />

[Download `cars.zip`](https://github.com/Halfofthesky/cars/releases/latest/download/cars.zip) · [View `SKILL.md`](cars/SKILL.md)

---

## When you need it

- Your **literature review runs straight into "In this article I…"** and you're not sure the reader knows why the article had to be written.
- A reviewer asks **"what is the contribution?"** or **"so what?"**, though you thought you'd said it.
- Your introduction names **several gaps**, and you can't tell which one the work fills.
- You claim **"no one has studied this"** and want to know whether your review supports it.
- You're writing a **chapter, book introduction, thesis or grant proposal**, and the article conventions don't quite fit.
- You want to know **what a published article claims to add** before you cite it.
- You write **in Russian**, or translate your Russian introductions into English, and the English signals for these moves don't carry over.

## Why you need it

Swales found that research introductions do three things, in roughly this order:

| Move | What it does | Typical signal |
|---|---|---|
| **1 Establish a territory** | Shows the area matters and reviews earlier work | "has attracted growing interest", citations |
| **2 Establish a niche** | Shows the story so far is incomplete: something is wrong, missing, unclear, or can be extended | "however, little is known about…" |
| **3 Occupy the niche** | Says what this work does, and sometimes what it finds and why it matters | "this article argues…" |

Move 2 is the hinge. Swales and Feak call it the key move in longer papers: it is what makes the work necessary rather than merely possible. Without it, readers must work out the contribution for themselves, and many won't. With a niche that the work then doesn't fill, they are promised one thing and given another.

Booth and colleagues add a test for Move 2 and Move 3 together. A problem has a condition (what we don't know) and a consequence (why that matters), and readers who aren't told the consequence ask "so what?". In the humanities, where many questions are ones the writer has found or invented, the condition must be stated outright.

The model describes tendencies, not rules. The skill knows the legitimate departures: proposals that open with the work, humanities articles without a plan of the paper, law and philosophy where counter-claims are normal, openings by quotation or anecdote. It judges each against the readers you're writing for.

## What it does

It reads your introduction and produces:

1. **A move map**: every sentence, quoted with its location, labelled with its move and step, the signal that marks it, and its citations.
2. **A configuration line**, e.g. `1a → 1b → 2B → 1b → 2B → 3a → 3d`, showing whether the review and the niche come in one block or in cycles.
3. **A niche table**: every niche statement, its type (counter-claim, gap, question, continuation) and strength, and whether the work as announced actually occupies it.
4. **The Booth line**: your topic, question and significance, in your own words, with any slot left empty marked.
5. **Flags**, each with its location in the text:

| Flag | What it catches |
|---|---|
| C1 Missing niche | Review and announcement, with nothing in between saying what was lacking |
| C2 Disconnected niche | The gap you state isn't the gap you fill |
| C3 Diffuse niche | Several gaps, none narrowed to what the work does |
| C4 Strength mismatch | A strong charge against the literature followed by a modest extension, or the reverse |
| C5 Overclaimed niche | "No one has studied this" where the review doesn't support it, or an unhedged value claim |
| C6 No consequence | The gap is stated but not why it matters, and these readers won't supply it |
| C7 Mispitched territory | The opening addresses too broad, too narrow or the wrong community |
| C8 Vague occupation | The work is announced only as a topic, or the announcement comes too late |
| C9 Review without stance | Earlier work is listed but not weighed, so it can't set up a niche |
| C10 Ambiguous move | Two readings of what a passage does, both given |

6. **Moves**: what to state, narrow, cut or hedge, and what each change will cost you.

It **doesn't rewrite your text**, score it, or rule on whether the gap is real in your field. If it suspects the gap is already filled, it says so once and labels that as its own knowledge.

## How to use it

Give Claude your introduction and say what you want. Three modes:

- **Audit**: your own draft. *"Run CARS on this introduction. Is my niche clear?"*
- **Read**: someone else's introduction. *"What does this article claim the field was missing?"*
- **Plan**: no introduction yet. *"Here's my thesis and the six sources I'm using. Map the moves my introduction needs."* It builds the move map and leaves the writing to you. It won't invent a gap your sources don't show.

It works on articles, chapters, books, theses and proposals, and says when it is extending Swales's article model to another genre.

**Russian-language introductions.** The moves are the same in any language, but the signals aren't. The skill comes with a reference file of Russian gap markers and calibrations, drawn from recent corpus studies of Russian research articles (see Sources). It covers gaps stated without negation, criticism that is softened, the absence of "we" from Move 3, and novelty claims that stand in for a niche.

**Tip:** say who your readers are and where you're publishing. What an introduction may leave unsaid depends on both.

## Install

**Claude (web and desktop):**
1. Download [`cars.zip`](https://github.com/Halfofthesky/cars/releases/latest/download/cars.zip).
2. Go to **Customize → Skills → + → Create skill → Upload a skill**.
3. Choose the zip. Code execution must be on in **Settings → Capabilities**.

**Claude Code:** copy the `cars/` folder, with its `references/` subfolder, into `~/.claude/skills/`.

**ChatGPT, Gemini or any other model:** the skill is plain Markdown with no scripts. Download [`SKILL.md`](https://github.com/Halfofthesky/cars/releases/latest/download/SKILL.md), and for Russian texts also [`russian-signals.md`](https://github.com/Halfofthesky/cars/releases/latest/download/russian-signals.md). Paste them into a custom GPT's instructions, a Gem, a project's instructions, or the start of a chat.

## Downloads

From the [latest release](https://github.com/Halfofthesky/cars/releases/latest):

| File | For |
|---|---|
| [`cars.zip`](https://github.com/Halfofthesky/cars/releases/latest/download/cars.zip) | Uploading to Claude (includes the Russian reference file) |
| [`cars.skill`](https://github.com/Halfofthesky/cars/releases/latest/download/cars.skill) | The same archive, `.skill` extension |
| [`SKILL.md`](https://github.com/Halfofthesky/cars/releases/latest/download/SKILL.md) | Any other model, as plain text |
| [`russian-signals.md`](https://github.com/Halfofthesky/cars/releases/latest/download/russian-signals.md) | Any other model, for Russian-language introductions |

## Sources

- John M. Swales, *Genre Analysis: English in Academic and Research Settings* (Cambridge University Press, 1990), ch. 7.4.
- John M. Swales and Christine B. Feak, *Academic Writing for Graduate Students: Essential Tasks and Skills*, 3rd ed. (University of Michigan Press, 2012), Unit Eight.
- Wayne C. Booth, Gregory G. Colomb, Joseph M. Williams, Joseph Bizup and William T. FitzGerald, *The Craft of Research*, 5th ed. (University of Chicago Press, 2024), chs. 1–2 and 14.

For Russian-language introductions:
- Olga A. Boginskaya, "Disciplinary influences on research gap identification," *Research Result. Theoretical and Applied Linguistics* 11.1 (2025): 50–71.
- Ольга А. Богинская, «Тактика указания на пробелы в исследованиях: эволюция жанрового маркера в эпоху конкуренции», *Вестник НГУ. Серия: Лингвистика и межкультурная коммуникация* 24.2 (2026): 15–28.
- Olga A. Boginskaya and Nikita V. Kachkov, "Shaping Academic Voice: Intellectual Style and Metadiscourse in Research Writing," *SibScript* 27.4 (2025): 573–584.
- Evgeniya V. Aleshinskaya, "Rhetorical structure of research paper introductions in computer science: a comparative analysis," *Research Result. Theoretical and Applied Linguistics* 9.3 (2023): 53–64.

The skill marks which source each rule comes from. Some parts are my own construction and are labelled as such: flags C2–C4 as numbered checks, the adjustments for chapters, books, theses and proposals, and the mapping of the Russian studies' gap types onto Swales and Feak's options. The skill is not affiliated with the authors.

## See also

- [BEAM](https://github.com/Halfofthesky/beam): maps what each source does in your text.
- [Concept Check](https://github.com/Halfofthesky/concept-check): tests whether a concept earns its place.
- [Evidence Tests](https://github.com/Halfofthesky/evidence-tests): weighs the evidence for causal claims against rival explanations.
- [Stasis](https://github.com/Halfofthesky/stasis): finds where a disagreement sits and whether the text meets it there.
- [Logic & Reasoning Skills](https://github.com/Halfofthesky/logic-reasoning-skills): reconstructs arguments, spots fallacies, solves formal logic.
- [Adversarial Editorial Review](https://github.com/Halfofthesky/adversarial-editorial-review): three reviewers and an editorial synthesis for humanities manuscripts.

## License

MIT
