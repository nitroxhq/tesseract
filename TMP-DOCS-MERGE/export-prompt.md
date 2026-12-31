I'm consolidating context from three separate ChatGPT threads about Tesseract into a set of source documents for a new internal project megadocument.

In this thread, I want you to create a **faithful export of this thread's own context**, similar in purpose to `chatgpt-readme-master.md` in the Tesseract repository.

edit: SIGN THE COMMIT WITH URSELF and not me lol

### Context

Tesseract is a long-running Nitrox project. I'm currently consolidating recent conversations to recover and document both its broader product direction and its lower-level technical/design implementation decisions.

The eventual documentation workflow is:

1. Export each of three ChatGPT threads independently.
2. Have my Nitrox documentation thread compile those three exports into one coherent, cross-thread context document.
3. Combine that document with older Tesseract documentation from earlier in the fall semester and the current repository README.
4. Produce a new, comprehensive internal Tesseract megadocument that reflects the project's current direction.

The public-facing `README.md` is primarily a high-to-mid-level project overview. The eventual megadocument is intended to be the actual internal source of truth, covering product philosophy, UX, features, architecture, implementation, and decisions in much greater depth.

### Your task

Create a new Markdown file in TMP-DOCS-MERGE folder in the `nitroxhq/tesseract` repository on the `dev` branch.

Use a distinct filename like related to the thread (DONT BLINDLY COPY THIS EXAMPLE actually think abt if u should or if thread name realted name smarter:) such as `chatgpt-readme-[thread-topic].md` so it doesn't overwrite the export from another thread.

Organize the document around the major topics and tasks we actually discussed in THIS thread. For example, distinguish product planning, UX/design, technical architecture, implementation, troubleshooting, and project organization wherever relevant.

### Important requirements

- **Prioritize fidelity over synthesis.** Preserve the actual substance of our discussions rather than rewriting everything into a polished but generic product spec.
- Capture important details, reasoning, trade-offs, decisions, rejected ideas, unresolved questions, and changes in direction.
- Distinguish confirmed decisions from proposals, experiments, temporary assumptions, and ideas that were never finalized.
- Preserve useful technical details, examples, file paths, commands, implementation approaches, and terminology.
- Include relevant context from earlier messages in this thread when it helps explain later decisions.
- Do not invent missing information or fill gaps with assumptions.
- Do not silently resolve contradictions. Record them where they matter.
- Avoid unnecessary repetition, conversational filler, and generic project descriptions.
- Do not pull in unrelated information from other threads or invent a unified project narrative that we haven't established here.
- Do not prematurely turn exploratory ideas into requirements.
- Include a concise status/continuation section identifying what was completed, what remains, and what another thread should recover or reconcile.

**This is a source export, not the final megadocument.** Don't try to merge this thread with the other two or rewrite the entire Tesseract specification. The documentation thread will handle that later.

After creating the file, verify that it exists on the `dev` branch and provide me its link and commit reference.