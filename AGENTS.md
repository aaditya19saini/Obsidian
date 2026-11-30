# Obsidian Vault Agent Instructions

This repository is an Obsidian knowledge vault. Follow these rules across all sessions:

## Explaining Concepts & Writing Notes

1. **Always create a Markdown note when explaining something:**
   - Whenever the user asks you to explain a concept, topic, theorem, or technique, write a clear, self-contained `.md` file for it in the appropriate topic folder (for example, `Probability/`, or create/use the matching subject folder when operating from the vault root).
   - Do **not** repeat or summarize the explanation in the chat unless the user explicitly asks for a chat response; just link to the created/updated note(s).

2. **Keep the Obsidian graph connected:**
   - Before writing a new note, inspect the existing `.md` files in the target folder (and nearby relevant folders).
   - Connect the new note to existing notes using Obsidian wikilinks (`[[Note Name]]` or `[[Note Name|display text]]`) matching exact filenames (without `.md`).
   - Avoid leaving broken links unless intentionally creating a placeholder; prefer linking existing notes and, when appropriate, add a brief, natural contextual link or `Related` mention in closely related existing notes so connections work in both directions.

3. **Note style & formatting:**
   - Use clean Obsidian Markdown: `# Title`, `## Section` headings, inline LaTeX `$...$`, and display LaTeX `$$...$$` on its own lines.
   - Include intuition, definitions/formulas, worked examples, common mistakes, and a brief summary where helpful.
   - Include graphs when visual intuition helps (functions, distributions, transformations, symmetry): prefer `desmos-graph` code blocks (using the installed `obsidian-desmos` plugin, with `left`/`right`/`top`/`bottom` bounds separated by `---` and LaTeX equations), or generated `.svg` images (`![[figure.svg]]`) when custom annotations or diagrams are needed.
   - Preserve existing content and style when editing existing notes.
