<!-- GENERATED from rules/bp-documentation.md; edit that file and regenerate -->

# Documentation

Applies whenever you write or edit a doc.

- **Match the existing documentation.** Before editing or adding docs, read the neighbours and follow their voice, structure, and formatting. New content should be indistinguishable from what is already there.
- **Simple, clear, to the point.** Short sentences, plain words, one idea per line or paragraph. Cut anything that does not help the reader understand the thing. No filler, no throat-clearing, no restating the obvious.
- **Plain, not cryptic.** Cutting filler must not make a doc terse: a newcomer must still follow it without asking. Split a section when its title no longer matches what it holds. A module or script banner says, in its first two lines, what it is, which script starts it and what it runs.
- **Easy to read.** Write for a non-expert maintainer. Prefer the concrete term over the abstract one; name the class, token, or file rather than gesturing at it.
- **Schematic when possible.** Reach for a table, a labelled list, or a small code or ASCII diagram whenever it carries the structure better than a paragraph. The project's best existing concept docs are the reference example: target-state, skimmable, class and token oriented.
- **State a fact once, link elsewhere.** Define each term in one place (the glossary) and link to it; define a term before its first use. Keep one "Known limits" table for what is lost or missing, and link to it.
- **A root README for a new reader.** It holds what the system is (a few lines), a "start here" list with the prerequisites, the reading order of the docs, the glossary or a link to it, the test commands and a folder map.
- **Docs follow code.** When a doc and the code disagree, the code is ground truth unless the doc is an explicit target-state spec; fix the doc to match.
- **Log drift, then fix it soon.** While writing a target-state doc, write down every place the code differs from it (naming, location, structure) on a tracked list, instead of smoothing it over in prose. Schedule those fixes soon; the list is not a parking lot.
- **Brief another agent on these rules.** A helper agent (a planner, an executor) does not reliably apply the documentation and prose rules by itself. Restate them in its prompt (short lines, one idea per line, no dashes as punctuation, ASCII only, match the neighbours) and turn them into checks a command can run (no non-ASCII character, a maximum line length).

## Diagrams

- **Number every arrow in the order it happens:** `1: docker pull`, `2: run registry`. When one diagram shows several flows, prefix each flow (`A1:`, `B1:`). A side effect inside a step takes a letter (`4a:`). Leave an arrow unnumbered only when it is static structure, not a step.
- **Label every box with its role as a stereotype on the first line:** `<<client>>`, `<<service>>`, `<<worker>>` (asynchronous worker), `<<cli>>`, `<<DB>>`, `<<cache>>`. Anything else takes an ALL-CAPS stereotype (`<<CONFIG>>`, `<<K8S JOB>>`), which marks it for extra design scrutiny.
- **One plain rectangle for every box;** the stereotype tells them apart. Only queues, databases and caches get their own shapes.
- **A box that needs two stereotypes usually signals an architecture problem** worth discussing. A service that is a client of its own dependencies does not count.
- **Keep runtime and deploy-time pieces in separate diagrams.** Config files and charts do not belong in the runtime picture.
- **In Mermaid, keep the file ASCII:** write the stereotype with entity codes (`#171;service#187;`) and number arrows in the edge label (`a -->|1: call| b`).

Why: numbers let a reader follow a flow without tracing lines, and stereotypes let them read each box by its role, so an unusual role stands out.
