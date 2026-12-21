# Math Notes for Long-Term Memory

**A note stores knowledge. It doesn't put it in your head.**

The best-supported finding in learning research is that rereading and highlighting barely help. **Pulling the idea back out of memory** (retrieval) and **spacing those pulls over time** do.

So a good long-term math note does two jobs: it's a clear **reference** for later, and it's a **launchpad for retrieval**.

## 1. Toy example: the same note, two ways

| Passive note | Retrieval-ready note |
| :--- | :--- |
| "$\frac{dy}{dx} = \frac{dy/dt}{dx/dt}$" | Formula, **plus why** ($dt$ cancels / chain rule) |
| Copied textbook steps | Each step **named** ("use $\sin t = 2\sin\frac t2\cos\frac t2$") |
| Nothing about failure | "Tangent is vertical when $dx/dt = 0$" |
| Reread before the exam | 4–6 short questions you **answer from memory**, spaced out |

Six months later, the left column is a page you recognise but can't use. The right column is something you can rebuild.

---

## 2. The principles

1. **Write it in your own words, from understanding.** Making the note *is* most of the learning. Copying a solution teaches you very little.
2. **Worked example + why for every step.** Worked examples beat bare problem-solving for new material, but only when each step comes with a reason (self-explanation). This is the [[Intuition]] loop: break the problem down, find the core trick, explain why it works.
3. **One idea per note, linked to its neighbours.** Keep only **reusable results** in the vault: theorems, techniques, canonical examples. Scratch work and failed attempts go somewhere else.
4. **Map the boundaries.** Note where the result breaks: drop an assumption, find a counterexample, name the classic mistake. This is the stage of understanding you lose first.
5. **Add retrieval prompts.** These are short questions with answers, which you review later *without looking*.
6. **Space and mix your practice.** Review prompts at growing intervals. When you solve problems, mix topics instead of doing 20 of the same type in a row. Interleaved math practice beat blocked practice even after 30 days.
7. **Revise, don't append.** When you understand something better, rewrite the note. Delete prompts that were just scaffolding.

---

## 3. Writing good retrieval prompts

Matuschak's rules for good prompts:

| Property | Meaning | Bad → Good |
| :--- | :--- | :--- |
| **Focused** | one idea per prompt | "Explain parametric differentiation" → "Parametric $\frac{dy}{dx}$ formula?" |
| **Precise** | only one right answer | "What about $dx/dt = 0$?" → "What does $dx/dt = 0$ mean for the tangent?" |
| **Consistent** | same answer every time | avoid "give an example of…" unless the example is fixed |
| **Tractable** | you can usually answer it | split big proofs into steps |
| **Effortful** | real recall, not recognition | no yes/no questions, and no answer visible in the wording |

**For a concept, use several lenses:** what it is, why it works, when it fails, how it differs from its neighbour, and a canonical example.

**For a technique, use these:** the steps as keywords, the **condition** for choosing this technique, and **why** each step works.

> [!example]- Example: prompts for [[Parametric differentiation]]
> Format `Question::Answer`, which works as plain text or with a flashcard plugin. The prompts live in the note itself; this is an embed of them:
>
> ![[Parametric differentiation#Recall prompts]]

> [!question]- Quick sanity check
> Why is "Is $\frac{dy}{dx} = \frac{dy/dt}{dx/dt}$?" a weak prompt?
>
> **Answer:** It's yes/no and the answer is in the question. You *recognise* it instead of *recalling* it.

---

## 4. Tooling in this vault

- **Reference layer:** the atomic, linked notes in `Calculus/`, `Probability/` and similar folders. These already follow principles 2–4.
- **Retrieval layer:** a `## Recall prompts` section at the bottom of a note, one `Question::Answer` per line. The **Spaced Repetition** community plugin can schedule these, but it isn't installed yet. Anki works too, if you'd rather keep cards outside the vault.
- **Practice layer:** mixed problem sets (e.g. `IITJAM PYQ/`), done without notes, then checked.

---

## Common mistakes

- **Mistaking a beautiful note for knowledge.** Polishing feels productive. Testing yourself is what actually makes it stick.
- **Writing 50 cards before understanding.** Don't memorise what you don't understand: write the note first, then the prompts.
- **Turning the vault into a textbook dump.** If a section isn't reusable, it belongs in scratch, not the graph.
- **Only reviewing one topic at a time.** Blocked practice feels smoother but transfers worse than mixed practice.

## Related notes

- [[Intuition]] — the break-it-down → core trick → why loop is the self-explanation step in principle 2.
- [[Parametric differentiation]] — the worked example of turning a note into retrieval prompts.
- [[Implicit differentiation]] — a note built on the worked-example + why + common-mistakes pattern described here.

## Sources

- Dunlosky et al. (2013), *Improving students' learning with effective learning techniques*. Practice testing and distributed practice rated high utility; rereading and highlighting rated low.
- Rohrer et al., interleaved math practice: [UNH summary (Rohrer & Hartwig)](https://www.unh.edu/teaching-learning-resource-hub/sites/default/files/media/2023-06/itow-spaced-and-interleaved-mathematics-practice-rohrer-hartwig.pdf), [IES efficacy study](https://ies.ed.gov/use-work/awards/efficacy-study-interleaved-mathematics-practice).
- Retrieval practice review: [PMC article](https://pmc.ncbi.nlm.nih.gov/articles/PMC10950551).
- Worked examples with explanations: [Deans for Impact, *The Science of Learning*](https://www.deansforimpact.org/files/assets/thescienceoflearning2ndedspreads.pdf).
- Michael Nielsen, [Using spaced repetition systems to see through a piece of mathematics](https://cognitivemedium.com/srs-mathematics) — card-by-card "deep" understanding of a proof, then pushing its boundaries.
- Andy Matuschak, [How to write good prompts](https://andymatuschak.org/prompts/).
- Zettelkasten for math (anecdotal): [Zettelkasten forum thread](https://forum.zettelkasten.de/discussion/comment/12805/) — keep scratch work out, file reusable results.
