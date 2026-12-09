# Obsidian Vault Agent Instructions

This repository is an Obsidian Zettelkasten knowledge vault. Follow these rules across all sessions:

## 1. Workflow & Graph Rules

1. **Always create a Markdown note when explaining something:**
   - Whenever the user asks you to explain a concept, topic, theorem, or technique, write a clear, self-contained `.md` file in the appropriate topic folder (for example, `Probability/`, or create/use the matching subject folder when operating from the vault root).
   - Do **not** repeat or summarize the explanation in the chat unless the user explicitly asks for a chat response; just link to the created/updated note(s).

2. **Keep the Obsidian graph connected (concept-oriented & bidirectional):**
   - Before writing a new note, inspect the existing `.md` files in the target folder (and nearby relevant folders).
   - Connect the new note to existing notes using Obsidian wikilinks (`[[Note Name]]` or `[[Note Name|display text]]`) matching exact filenames (without `.md`).
   - Avoid leaving broken links unless intentionally creating a placeholder; add a brief, natural contextual backlink in closely related existing notes so connections work in both directions.
   - In `## Related notes`, annotate every link with a one-line explanation of **why** the concepts connect (never emit a bare link dump).
   - Preserve existing content, personal highlights (`==...==`), and style when editing existing notes.

---

## 2. Zettelkasten Atomicity & Scope Control

3. **One conceptual unit per note (aim for ~60–150 lines of visible prose):**
   - Never write bloated 250–450 line "textbook dump" notes. Keep each note focused on **one** core concept, theorem, or case study.
   - **When to split:** If a note covers multiple distinct named theorems, major extensions, or famous standalone applications (e.g., *Bayes' theorem* inside *Conditional probability*, *Delta method* inside *Taylor series*, *Box–Muller* inside *Jacobian transformation*), split them into separate atomic notes and link them instead of bundling everything onto one page.
   - **Do not duplicate derivations:** Link to `[[Existing Note]]` (or transclude `![[Note#Section]]`) instead of re-deriving a prerequisite formula from scratch.
   - **Stay strictly on scope:** Resist adding tangential "bonus" caveats, obscure counterexamples, or 3–4 extra applications unless the user asks for them or they are essential to a boundary mistake.

---

## 3. Math Pedagogy & Cognitive Load (Understandability First)

4. **Follow the intuition-first flow (mirrors `Personal/Intuition.md`):**
   - *Break the problem into simpler pieces → show the single core trick → explain why the association works.*
   - **Lead with "Why" + a concrete toy example before formalism:** Open with a 2–3 sentence plain-English pitch, then give a concrete numeric or tabular example (use `₹` for currency examples), **then** introduce the general symbolic definition.
   - **Deconstruct dense formulas:** Whenever a formula has multiple moving parts, follow it with a short bullet list or mini-table explaining what each symbol means.

5. **Use progressive disclosure (keep the main spine airy and scannable):**
   - Write short, direct sentences (1–2 sentences per paragraph) with generous vertical spacing. Avoid dense 4–5 line prose paragraphs packed with nested parentheticals.
   - Write derivations vertically one algebraic step per line, name the strategic move ("multiply by $r$ and subtract", "group preimages by $y$"), and box key results with `\boxed{...}`.
   - **Fold heavy details** using collapsed Obsidian callouts so they don't overwhelm the first read:
     - `> [!proof]- Proof / Derivation` for multi-line algebra or formal proofs
     - `> [!example]- Additional example` when a second worked example is helpful (keep **at most 1** canonical example inline)
     - `> [!question]- Quick sanity check` (optional, 1 short self-test prompt + answer)

6. **Teach boundaries & notation traps concisely:**
   - Include a short `## Common mistakes` section (2–4 crisp bullets targeting real conceptual traps or counterexamples).
   - Add a `> [!warning] Notation watch` only when textbooks or lectures conflict on symbols (e.g., $E(Z^2)$ vs $(EZ)^2$, $N(\mu, \sigma^2)$ vs $N(\mu, \sigma)$).

---

## 4. Formatting & Visuals

7. **Obsidian Markdown & LaTeX conventions:**
   - Use `# Title`, `## Section` headings, inline LaTeX `$...$`, and display LaTeX `$$...$$` on its own lines. Never use `\(...\)` or `\[...\]`.
   - Use `**bold**` (and `==highlights==` sparingly) for punchlines so key insights jump off the page when skimming.

8. **Purposeful visuals:**
   - Include `desmos-graph` code blocks (`left`/`right`/`top`/`bottom` bounds separated by `---` and LaTeX equations) or generated `.svg` diagrams (`![[figure.svg]]`) when visual intuition directly clarifies a curve, density/area vs. height, or two-path comparison. Skip decorative diagrams that don't add intuition.
