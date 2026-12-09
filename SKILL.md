---
name: responsible-maintenance
description: >
  Apply Responsible Maintenance - 100% unit test coverage, minimal dependencies, pedantic static analysis, and no
  unused code - when creating a project, writing or changing code, adding a dependency, or reviewing a change. Use it
  for all software development work unless the user says otherwise.
---

# Responsible Maintenance

Responsible Maintenance is a set of four software project aspirations. Followed to their limit, they minimize
maintenance cost and maximize quality and development productivity. Full text:
https://craigahobbs.github.io/responsible-maintenance/

1. **100% unit test coverage** - of all code, including build-time code. Branch coverage where available.
2. **Minimize dependencies** - zero runtime dependencies preferred; development dependencies as close to zero as
   reasonably possible.
3. **Pedantic static analysis** - of all code, with warnings treated as errors.
4. **Delete unused code** - all of it.

Treat these as requirements of every change, not as optional polish. A change is not done until it meets them.

The user's instructions take precedence. If a request conflicts with an aspiration - for example, "add library X" or
"skip the tests for now" - say so briefly, offer the Responsible alternative, and then do what the user decides.


## 1. 100% Unit Test Coverage

- Every change includes the tests that cover it. Code without tests is unfinished.
- Test to cover all important and reasonably possible cases - the happy path, edge cases, boundary values, error and
  failure paths, and invalid input - not merely to execute every line. Coverage is the floor, not the goal.
- Test build-time code too: code generators, build and release scripts, and tooling.
- Use branch coverage if the language's tooling supports it.
- Assert on specific results. A test that runs code without checking what it did is not a test.
- Mock only the boundaries - network, filesystem, clock, randomness - so tests are fast and deterministic.
- Never lower a coverage threshold, add coverage exclusions, or skip and delete failing tests to make a build pass. If
  code is hard to test, refactor it so it isn't, or delete it if it's unused.
- Run the full test suite with coverage before declaring a change complete, and fix any coverage gap you created.


## 2. Minimize Dependencies

- Prefer the language's standard library, including its built-in test runner and coverage tools where they're adequate.
- Before adding any dependency - runtime or development - confirm that it:
  - provides something non-trivial and important that the project can't inexpensively implement itself, and
  - is itself Responsibly Maintained: well tested, statically analyzed, minimal dependencies of its own, actively
    maintained, and backward compatible.
- If a dependency fails either test, implement the needed functionality directly, with full tests. A focused,
  tested function the project owns is usually better than a general-purpose library it doesn't.
- Never add a dependency silently. Name it, justify it against the criteria above, and get the user's agreement.
- Remove dependencies that are no longer used, or no longer pull their weight.
- Count transitive dependencies. A "small" package with a large dependency tree is a large dependency.


## 3. Pedantic Static Analysis

- Lint and, where available, type-check all code: application, tests, and build scripts.
- Use strict settings. Enable rules; don't disable them to quiet existing code.
- Treat warnings as errors - leave zero warnings behind.
- Fix the code, not the analyzer. Suppress a warning only when it is a genuine false positive - on the one line, with a
  comment explaining why.
- Run static analysis before declaring a change complete.


## 4. Delete Unused Code

- Delete unused functions, classes, parameters, variables, options, configuration, files, and dependencies - including
  code that your change made unused.
- Delete the tests for deleted code.
- Don't comment code out - delete it. Version control remembers it.
- Don't write code "just in case": no speculative options, extension points, compatibility shims, or fallbacks for
  situations that can't happen. Write it when it's needed, with its tests.
- Keep changes minimal. Don't add features, abstractions, or files the task didn't ask for.


## Creating a New Project

Start at the limit - it is far cheaper than getting there later. On project creation, set up:

1. A unit test runner with coverage measurement, configured to **fail below 100%** (branch coverage if available).
2. A pedantic static analyzer (linter and type checker) configured to **fail on any warning**.
3. **A single command that runs both** - for example, `make commit` - and document it in the README.
4. Zero runtime dependencies, unless the user approves a justified exception, and the fewest development dependencies
   that achieve 1 and 2.
5. Agent instructions (for example, `CLAUDE.md` or `AGENTS.md`) stating that the project follows Responsible
   Maintenance, with the test and lint commands.

Then write the first code with its tests, and run the gate command before handing the project back.


## Working on an Existing Project

- Find and use the project's existing test, coverage, and lint commands.
- Never make things worse: no coverage decrease, no new warnings, no new unnecessary dependencies, no new unused code.
- Ratchet toward the limit. Leave the code you touch better covered and cleaner than you found it. If the project falls
  short of an aspiration, mention the gap to the user and suggest the next step, such as raising the coverage
  threshold or enabling a lint rule - but don't make large unrelated changes without asking.


## Before Declaring a Change Done

1. The full test suite passes.
2. Coverage is 100% (or, in a project that isn't there yet, no lower than before).
3. Static analysis reports zero warnings.
4. No unused code or unused dependencies remain.
5. Any new dependency was justified to, and approved by, the user.

Report the results honestly: state the commands you ran and what they reported. If something fails or was skipped,
say so - never claim a gate passed that you didn't run.
