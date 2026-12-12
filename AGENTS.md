# OwOMultiFarm · agent instructions

## Repository contract

Treat this snapshot as a Windows binary distribution with a data file. Do not infer runtime internals from the README. Keep checks offline, never collect account tokens or run live automation. Record source, rights and build provenance gaps before proposing binary changes.

Read the applicable local sources before editing — [data/animals.json](data/animals.json), [LICENSE](LICENSE), [README.md](README.md).

Read the [architecture](ARCHITECTURE.md) preamble once. Pick the smallest relevant open ID in the [roadmap](ROADMAP.md), then read its linked section, ancestors and prerequisites. Keep IDs stable. Add children for partial work. Refresh line references after edits. Check a leaf only with its source, test or fixture, revision and observed result. Reopen contradicted claims. Check a parent only after every child passes.

## Owner workflow · Atomic & Incremental Commits

These defaults apply to every personal and organization project unless the owner explicitly changes them. Keep repository-specific constraints in force. Inspect the tree, working changes, history, relevant policies and nearest instructions before editing. Preserve unrelated work. Break the task into observable increments with a check for each.

- Review the diff, run relevant checks and commit each meaningful increment promptly during development. Never save the entire task for a final batch. Prefer a single file when independent. Keep coupled changes together so each commit remains coherent, reviewable, traceable, reversible, testable and buildable. Never split just to increase the count.
- Separate features (`feat`), fixes (`fix`), architecture and restructuring (`refactor`), formatting and visual changes (`style`), optimization (`perf`), tests (`test`), documentation (`docs`), build and packaging (`build`), automation (`ci`), maintenance (`chore`) and reversions (`revert`) when independent. Isolate dependencies, cleanup, security, platform compatibility and newly discovered defects by purpose. Update tests and documentation alongside behavior.
- Use short, specific English Conventional Commits. Add a scope, explanation of why or breaking change notice where useful. Check staged files for unrelated edits, secrets, temporary files and unnecessary build output.
- Use a suitable branch for substantial changes. Respect permissions and branch protections. Before a PR review changes, build status and relevant test results. Preserve the incremental history in review. Avoid unnecessary squash. Rewrite history only on explicit request or when repository policy requires it.

## Working with the engineering plugins

Apply each practice within its scope. Follow the project's own release, compatibility and review rules even when a tool is unavailable.

- **GitHub** · Confirm owner, repository, branch and revision. Read applicable issues, reviews and checks. Link changes to requirement IDs and evidence. Separate local results from remote CI. Never infer permission to publish, merge or change protection from write access.
- **Superpowers** · Select relevant skills first. Clarify material design choices and acceptance criteria before substantial implementation. Plan small verifiable steps. Reproduce bugs and trace the cause before fixing. For behavior changes, run a failing test, make it pass, then refactor. Check review feedback against the source. Run fresh verification and read its output before claiming completion.
- **Ponytail** · Question speculative scope. Reuse local code, then standard library and native capabilities before adding dependencies or custom machinery. Choose the smallest maintainable change that meets the contract. Preserve error handling, security, accessibility and tests. Measure before optimizing.
- **No AI Slop** · Keep the author's voice, vocabulary, uncertainty and meaning. Make minimal edits. Replace generic claims, filler and canned contrasts with concrete behavior, paths and results. Never invent citations, numbers or endorsements. For detection alone, quote the pattern and suggest a fix without rewriting or guessing authorship.
- **Elephant-Goldfish Model** · As builder, capture goals, assumptions, decisions and evidence. As reviewer, check the artifact against requirements with fresh context, looking for counterexamples, omissions and drift. Resolve findings with evidence and repeat affected checks. Distinguish self-review from independent review. When a phased protocol is invoked, respect its explicit checkpoints and approval boundaries.

## Security and evidence

Use the YoungLion security review approach within authorized scope. Trace data across trust boundaries, check permissions, dependency provenance, logs and CI exposure. Use synthetic fixtures, redact sensitive data and report private findings privately. Separate verified impact from hypotheses. Record the affected path, conditions, minimal fix, regression check and remaining risk. Keep credentials and personal data out of examples.

## Interface work · YoungLion UI and frontend

- Preserve the product's own identity, supplied references, native stack and extension points. Never impose a shared palette or framework. Use clear hierarchy, readable type, restrained motion and real actions. On brand sites keep the hero concise and brand-led, products below it and the footer curated and responsive.
- For new UI foundations offer reachable Light, Dark and System modes, persist the selection and follow OS changes in System. Use semantic tokens. Localize from the first language with stable keys, interpolation, fallback, locale formatting and glyph checks. Show a language selector only when there is a choice. Preserve existing catalogs and platform conventions.
- Separate editable prose (Markdown), diagrams (MMD), structured content and translations (JSON where appropriate) from behavior. Preserve live API or CMS ownership. Validate content and render it safely. Keep authorization outside the client.
- Verify the primary journey, loading, empty, error, disabled and success states, late responses, navigation, focus and retained input. Exercise narrow and wide layouts, large text, contrast, keyboard, touch and reduced motion as applicable. Fix overflow at its source. Defer expensive decoration. Keep narrow repairs scoped and report unverified devices or remaining gaps. Deliver working behavior and usage notes.
