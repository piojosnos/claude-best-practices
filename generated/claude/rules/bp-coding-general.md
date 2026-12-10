<!-- GENERATED from rules/bp-coding-general.md; edit that file and regenerate -->

# General coding

Language-agnostic conventions for new application code.

## Control flow: prefer imperative over functional-chain style

- Default to `if` / `for` / `while` over lambdas and stream or pipeline chains. Reach for a lambda or chain only when there is no clean imperative equivalent.
- Avoid: a `filter().map().collect()` chain where a `for` loop accumulating into a local list would read more plainly; a Python comprehension with nested loops or conditions; a deferred-callback form of a plain null-check.
- Framework callbacks the framework demands (event handlers, visitor dispatch, template directives) are fine; this rule targets new application code.

## Braces always

- Every `if` / `else` / `for` / `while` / `do` body uses braces, even a one-statement body. No brace-less `if (x) foo();`.
- Opening brace on the same line as the keyword; body multi-line. This removes a class of dangling-else and merge-conflict bugs.

## Variable naming: full names by default

- Use full descriptive names (`macroContribution`, not `m`; `resourcePath`, not `p`). The cost of typing is trivial; ambiguous one-letter names compound across grep, review, and refactor.
- Sanctioned short forms (the only ones): loop counters `i` / `j` / `k`; caught exceptions `e`; `StringBuilder` -> `strbld`, `StringBuffer` -> `strbuf`.
- Name a variable, field or parameter after its type (`RestClient restClient`, `ComponentRequest componentRequest`), not a shortened or purpose name. Depart from it only for a strong reason: the name mirrors a JSON field or database column (`result`, `status`), or several values of one type meet in one scope. Collections keep the suffix rule below.

## Names say what a thing does

- A method name says what the caller does with the answer (`isRetryable`, `isReadyToTakeTraffic`), never a vague word such as `settled`.
- A file or module is named for its action (`run_python_tests.py`, `check_chart_renders.py`), not for a topic (`python_check.py`, `chart_check.py`). A module that backs a script takes the script's name.
- A test name says the behavior and the condition (`test_check_fails_with_the_diff_when_the_render_differs`). Prefer a better name to a comment on the test.

## Collection naming: type suffix

- Suffix every collection-typed variable, field, and parameter with its shape: `List<X> xList`, `Set<X> xSet`, `X[] xArray`, `Map<X,Y> xByYMap` (read "x by y").
- Disambiguate collisions with a prefix (`fooXList` / `barXList`). The suffix tells a reader it is iterable, sized and indexable without chasing the declaration.

## Test fixture naming: abstract over semantic

- In test fixtures (ids, keys, paths, and the local variables derived from them), prefer abstract, numbered names (`tags1`, `tags2`) over semantic ones (`tags`, `places`), unless the explicit name genuinely adds value to that test.
- Example: prefer `taxos/tags1` and `taxos/tags2` to `taxos/tags` and `taxos/places`; prefer `feeds/a` and `feeds/b` to `feeds/news` and `feeds/photos`.
- A semantic name earns its place only when the test is about that meaning (for example a test that a `drafts` feed is excluded).

## Blank lines around control flow

Applies to every language. In brace languages it looks like the bullets below; in shell the same goes for `if ... fi`, `for ... done` and `while ... done`.

- Blank line before every `for` / `while` / `if` / `do`, and after its closing brace, so control-flow boundaries are scannable.
- Exceptions (cuddle, no blank line): `} else if {` / `} else {` chains stay attached to the prior brace (treat the whole chain as one construct; blank line only after the final outer brace); stacked closing braces `} } }` stay together, with the blank line after the outermost one.

## Separators between members

- Separate every two members (functions, methods, classes) with one full-width comment rule on its own line, with no title. It shows at a glance where one member ends and the next begins.
- Exceptions: a getter and setter pair, and members that are variants of one thing (overloads: the same name with other arguments). Keep those together without a rule between them.
- A titled section banner already separates; no member rule goes directly under one.
- Each language rule gives the syntax.

## Comments

- No "rationale of past changes" comments (`// was X`, `// pre-N this did Y`). They rot and add nothing over `git log` and `git blame`.
- No planning-document or internal-ID references in code (for example a comment citing a planning file and a decision number, or a phase ID). External readers do not have those docs. State the reasoning self-contained if a design choice is non-obvious.
- Forward-looking design context IS fine when it answers "why not the obvious thing?" Keep it short and self-contained.
- A comment says only what the code cannot: a reason that is not obvious. Never restate what a name already says (`// Returns the user id` above `getUserId()`). One short line, or no comment; when in doubt, leave it out.
- `TODO:` is fine for tracked work; prefer `// TODO(<phase/ticket>): <action>` so it has an owner and a deadline.
- ASCII only inside source files: no smart quotes, arrows, ellipses, em or en dashes. Use `->`, `...`, plain quotes.

## Documentation comments only when asked

- Do not add doc-comments (Javadoc, docstrings) unless asked or unless they were already there. Names carry the meaning; review threads document the non-obvious. Pre-existing doc-comments stay.

## Codegen and types over hand-written plumbing

- Lean on the language or framework's standard codegen or idiom instead of re-implementing boilerplate by hand; keep it consistent across the codebase.
- Wrap domain values that have their own equality, ordering or parsing rules in a type; do not pass them around as bare strings.

## No magic literals

- Name a literal that carries meaning (a key, a status, a limit, a file name) as a constant, so its meaning and every use are one search away.
- Declare the constant in the narrowest scope that uses it: the class, not a shared constants file. A value that only some temporary special case needs stays private to that code and leaves with it.
- In tests, name fixture values too, and prefer abstract ones (`kind1`, `kind2`) unless the test is about that exact value.
- A bare number in a condition is a magic literal too: `code >= 500` becomes `code >= FIRST_SERVER_ERROR_CODE`, `code == 0` becomes `code == NO_HTTP_RESPONSE_CODE`. A reviewer should not have to guess what the number means.
- Exceptions: `0`, `1` and the empty string, when their meaning is plain where they appear.

## Long calls: one argument per line

- A call with about four or more arguments, above all arguments that are calls themselves (`job.getJobId(), job.getStatus(), ...`), puts one argument per line. A short call stays on one line.

## A concept gets its own small class

- A cross-cutting concept (tracing, JSON comparison, validation messages, idempotency) lives in a small class with one job, its own simple test and no dependency on one service. Nobody re-implements it, and it can move to a shared module later.
- The smell: a helper widened to package-private or static only so a test can reach it. Extract it into its own class and test that class directly.
- Keep it in a `util` package until a second consumer needs it elsewhere.

## No duplicated utility code

- Extract to a helper at three or more duplicates. Two hand-rolled copies is tolerable; the third should consolidate.
- Prefer a library already on the classpath over a hand-rolled wrapper (recursive copy, deep-equals, string-join, etc.). If the hand-roll is more than a ~3-line loop, there is probably a library helper; search first. The library version handles the edge cases the hand-roll silently ignores.

## Composition over inheritance

- Default to composition: build behavior by holding and delegating to other types, not by extending them. Inheritance couples a subclass to its parent's implementation and is hard to unpick later.
- Use inheritance only when the subtype genuinely IS-A the supertype and is substitutable for it everywhere the supertype is used (the Liskov substitution principle): a caller holding the base type must work correctly with any subtype, with no type checks or special-casing. If a subtype would narrow behavior, throw on an inherited method, or need callers to know its concrete type, it does not fit; compose instead.

## Early return

- Handle edge cases and bad input first, and return or throw at once. The main path then reads at one indentation level instead of inside nested `if` blocks.

## Method design

- Split a method that does several things. The outer method orchestrates and reads as a list of named steps; each private method does one thing.
- Move each top-level loop of a long method into its own named method.
- Order members top-down: the public entry methods first, then each private method below its first caller, in the order the caller uses them. The file reads like the outer method's list of steps, from overview to detail.
- Keep related methods next to each other (`addError()` right below `getErrorList()`).
- Put a precondition inside the method that needs it, not in every caller. If callers validate and then call, move the validation into the callee.
- Overloads: the one with fewer parameters calls the one with more and passes the defaults, never the reverse.

## Visibility and coupling

- Keep every member as private as it can be. Widen its scope only when a caller outside needs it.
- A constant used by one class lives in that class, not in a shared constants file.
- Generic utils stay generic: a transformation specific to your domain belongs with the domain code, not in a shared utility class.
- Do not couple unrelated modules through error handling. If a module has no meaningful response to a failure, let it propagate instead of catching and wrapping it to keep it local.

## String methods before regex

- When a plain string method does the job (`startsWith`, `split`, `indexOf`), use it instead of a regex, even if that takes a small helper method. Keep regex for genuine patterns.

## Generated files

- Never hand-edit a generated file. Change its source (spec, template, generator config) and rerun the generator; otherwise the next run silently undoes the edit.
- The script that generates code for a module lives in that module.
- Commit generated code the build needs, so the project builds without running the generator.

## Linters

- Every language in a project gets a linter, and it runs as part of the normal build or test command, so a finding fails like a failing test. The language rules say where and how.
- Generated code is never linted; it is never hand-edited either.

## Secrets and environment-specific values

- Never hardcode secrets, tokens, credentials or values that belong to one environment (hosts, ports, machine paths). Read them from environment variables or config files, following the project's existing pattern. Never commit a secret value.

## Testing (every language)

- A bug fix starts with a test that reproduces the bug and fails. Then fix the code and watch the test pass.
- New behavior ships with its tests, planned as part of the work, not added afterwards.
- A test asserts something meaningful about behavior. Reject a test that only runs code or asserts something trivially true.
- Each test starts from a clean state and never depends on another test or on execution order.
- Commit test fixtures to the repo, so a run is reproducible.

### Two kinds of test, nothing in between

- **Unit test:** one class or module. Mock its collaborators where needed; cheap local things (a temp folder) are fine. It runs anywhere, including a sandbox with no Docker.
- **Integration test:** the deployed system end to end, through its public API. It does not read the database or the queue behind the API.
- Nothing in between: no test that runs part of the app half wired, such as an application context with a real database but no server, or a container started to check one class.
- No hand-rolled fakes of external tools (`docker`, `kubectl`, `helm`): nothing that copies a tool's behavior (subcommands, state, branching on its arguments). Mock the small wrapper of ours that calls them, or test end to end.
- A stand-in that only prints a fixed answer is a mock, not a fake: when the code under test runs a program and reads its output, a one-line script on the `PATH` the test passes in is fine.
- Each language rule says how a mock comes in.

### When a test earns its place

Ask "whose logic does this assert?" Write the test only when the answer is "ours".

- Test logic the project owns that makes a decision: branching, mapping rules, loops, error handling that chooses what happens.
- Do not test:
  - framework or library behavior, directly or through our code (assert a library's result only where our logic depends on it);
  - records, getters and setters, configuration, the presence of an annotation;
  - a constant or a message string restated;
  - a method that only throws or only delegates;
  - the tests' own helpers;
  - a rule a code review can check by reading.
- A tiny rule of ours earns a test when getting it wrong is a real bug. Example: ids compared with `equals`, not `==` (which compares objects in Java), so a replayed message with the same id is not taken for a conflict.
- A helper that exists only for tests says so in its name and in a warning comment, above all when it does something real code must never do. For example `BrokenRequestsForTests`, with `WARNING: tests only; use the real client everywhere else`.

### Keep the suite small and plain

- Every test earns its place: it would catch a plausible regression in code the project owns. Skip scenarios that are extremely unlikely, near-duplicate variants of a check already made, and behavior that is obviously true.
- One clear test per behavior. Use a table of inputs only when the inputs really lead to different outcomes.
- Keep a test plain: setup, action, assertion. Add a helper only when several tests share it.
- When the list of possible tests is long, propose the short list and let the user add more, rather than writing them all.

### Integration tests of a service

- The base URL is a setting that defaults to localhost, so one suite runs against every environment. A test that breaks things (restarts a pod) runs only where the team controls the cluster.
- Before the tests start, wait for the service's health endpoint, never for a business call.
- Call the service through a typed client for its API. Keep a raw request helper only for requests that client cannot express.
- The default build skips the suite; it runs through its own profile or the project's script.

### Logging

- Do not test logging. Test a log line only when the feature itself is about that line (an audit entry, a trace id the logs must carry). Then assert that one line, never every line around it.

Why: log wording changes freely.

### Test file layout: the TDL split

- Every test file, in any language, has the tests first, then a `TDL` banner, then the helpers (builders, request factories, assertion helpers, finders, stub handlers).
- Frame the banner with the language's separator rule on its own line above and below it: `// TDL` between two `// ---` rules in Java, `# TDL` between two `# ---` rules in Python.
- Module constants stay at the top. A file that holds only fixtures (for example `conftest.py`) needs no split.

## Symmetry

When two things can be implemented the same way, implement them the same way, as long as it makes sense and is not a hack. Symmetry lets a maintainer reason about one thing and apply that to its sibling.

- Prefer the symmetric design when offering options.
- Flag honest asymmetries explicitly and justify them by a genuine difference between the two things (a bounded card needs a layout wrapper that an unbounded page does not). Do not force symmetry onto things that only look similar.
- Align names with what they represent: if `UserService` has `findById`, the sibling `OrderService` gets `findById`, not `getOrder`, so a name strongly reflects its target.
- When symmetry fixes keep surfacing inconsistent names, propose a wider naming audit.
- Keep parameter order consistent. When several functions take parameters of the same kinds, take them in the same order everywhere, so a caller never has to check which comes first. When functions take many similar parameters, put the most common ones first and the rarer ones last.

## First-party tooling

Use the project's own scripts and tools for a task the project already solves; never reach for an ad-hoc substitute.

- If the project ships a build, test or run script, use it, not a bare `mvn`, `npm` or `pytest` call. Generate fixtures with the project's own generator.
- Before substituting an external tool, search for a project one (script folders, tool modules, module READMEs). Fall back only when the search genuinely comes up empty, and say so.

Why: first-party tools encode project-specific behavior (for example the flags, environment variables or paths a project's test script sets) that a generic tool silently gets wrong.

## Scripting language: Python over shell for logic

Write scripts that hold logic in Python, not shell: CLIs, file and folder checks, multi-step scripting, anything that reads or writes JSON or other structured data.

- Logic means: parsing arguments or files, resolving paths, comparing versions, branching on results, retrying, or printing a report.
- Shell stays for thin glue only: a wrapper that sets a few variables and hands off with `exec`, or a one-line build step.
- Pin the Python version and the dependencies with the project's tooling, so nobody manages an environment by hand.
- Test that logic with pytest, not shell harnesses.
- Keep config and state files structured (JSON), not line formats parsed by hand.

Why: shell logic grows into long, fragile scripts whose tests outgrow the code.
