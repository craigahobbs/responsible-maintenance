# Responsible Maintenance

[![Responsible Maintenance](badge.svg)](https://craigahobbs.github.io/responsible-maintenance/)

**Responsible Maintenance** is a set of software development project aspirations which, when adhered to in their limit,
minimize your software maintenance costs, maximize your software quality, and maximize your development productivity.

There are four aspirations:

1. [100% unit test coverage](#100-unit-test-coverage)
2. [Minimize total dependencies](#minimize-total-dependencies)
3. [Pedantic static analysis](#pedantic-static-analysis)
4. [Delete unused code](#delete-unused-code)

They are *aspirations* because you never finish them. Each is a limit your project approaches, one commit at a time.
The closer you get, the less time you spend fixing things that broke on their own, and the more time you spend building
things that matter.

**AI makes Responsible Maintenance automatic.** With the
[Responsible Maintenance AI skill](#responsible-maintenance-and-ai), your AI coding agent practices all four aspirations
on every change, in every project - consistently, and without being asked. It starts new projects at the limit, ratchets
existing projects toward it, and finishes every change the way the aspirations require: fully tested, free of static
analysis warnings, with no needless dependency and no unused code left behind. [Install the skill](#using-the-skill).


## Posters

Remind your team - and yourself. Click a poster to open its printable page, then print it from your browser (US Letter,
portrait). Each poster's QR code links back here.

~~~ markdown-script
include 'posters.bare'

postersIndex()
~~~


## Links

- [Responsible Maintenance AI skill (SKILL.md)](SKILL.md) - [install it](#using-the-skill)
- [Responsible Maintenance badge](#badge)
- [python-build](https://github.com/craigahobbs/python-build#readme) and
  [javascript-build](https://github.com/craigahobbs/javascript-build#readme) - build systems that are
  [Responsible by default](#responsible-by-default)
- [Source code](https://github.com/craigahobbs/responsible-maintenance)


## The Aspirations


### 100% Unit Test Coverage

**All code in the project is tested - 100% unit test coverage. Use branch coverage, if possible.**

Don't test merely to reach a coverage number. Test to cover *all important and reasonably possible cases* - the happy
path, the edge cases, the error paths, and the inputs that broke you last time. Coverage is the floor, not the goal: it
proves every line ran, not that every line is right.

*All* code means all code, including build-time code - code generators, build scripts, and release tooling. Untested
build code fails at the worst time: when you need to ship.

In practice:

- Fail the build when coverage drops below 100%. A coverage drop is a failing build, not a warning.
- Every change ships with the tests that cover it. New code without new tests is unfinished.
- Don't exclude code from coverage to make the number. Test it, or delete it.
- Keep tests fast and deterministic, so they are run on every change.

Why: Tests are how you change code without fear. With 100% coverage, a refactor, a dependency upgrade, or a new
language version is a routine change that the test suite verifies in seconds - not a risk that a person must reason
about for hours.


### Minimize Total Dependencies

**Minimize total runtime and development dependencies.** Zero runtime dependencies is preferred. Development
dependencies should be as close to zero as reasonably possible.

*Total* dependencies means every package your project installs - your direct dependencies and all of their dependencies,
to the bottom of the tree. A sub-dependency carries most of the same risks as a direct dependency - it can break, be
compromised, or be abandoned just the same - and you didn't choose it. A project with one direct dependency that
installs fifty packages has fifty dependencies.

*Total* dependencies also include the programs your build runs that your package manager doesn't install - a web
browser to render an image, an image converter, a command that comes with only one operating system. These are the
riskiest dependencies of all: nothing pins their version, nothing installs them, and the next machine to build your
project - a build server, a new contributor's laptop, another operating system - may not have them. Build with your
language's runtime, what your build installs, and the basic tools every platform has (make, a shell, and git), and
aspire to build on every major platform - Linux, macOS, and Windows.

Every dependency you add should:

- **Provide something non-trivial and important to your project** - something you can't inexpensively implement
  yourself.
- **Be Responsibly Maintained itself** - a project that fully adheres to Responsible Maintenance, including minimizing
  its own total dependencies.

**Use the latest version of every dependency you keep.** The latest version is the supported version - the one that
receives security and bug fixes. Staying behind doesn't avoid the cost of upgrading - it defers it, compounds it, and
leaves you exposed in the meantime.

**Let a new release settle before you take it.** A release that is hours old has been used by no one but its author,
and it is where a compromised package or a broken release is found. Most are found - and pulled, or fixed - within days.
So the latest version is the latest one that has been released for seven days. Wait that long before you upgrade to a
release, and have your build refuse anything newer, so that a fresh install can't pick one up for you. There are two
exceptions: a release that fixes a vulnerability you are exposed to, and the packages you maintain yourself.

Why: A dependency can break you - at runtime, and in development. A new release changes behavior, a transitive
dependency is compromised, a build plugin stops working with the new language version, or the project is abandoned.
Each of these costs you time that you didn't plan to spend, fixing code you didn't write. The way to avoid that wasted
effort is to avoid dependencies.

In practice:

- Prefer your language's standard library - including its built-in test runner and coverage tools.
- Before adding a dependency, estimate what it would cost to write the part you actually need. Often it's an afternoon.
- Before adding a dependency, count what it installs - not just what you asked for.
- Before a build step runs a program, ask whether a fresh machine, on every platform, has it. If not, do the work in a
  small script of your own, with its tests - or install the program with your build, as you would any dependency.
- Remove dependencies you no longer need, or no longer need enough.
- Upgrade promptly and routinely - to the latest release that is seven days old. With 100% test coverage, a dependency
  upgrade is a small change that the tests verify - and the fewer dependencies you have, the less often you make it.
- Set the wait where your package manager installs - npm's `min-release-age`, pip's `--uploaded-prior-to` - not only
  where you choose versions. A version range installs the newest release it matches.


### Pedantic Static Analysis

**Perform pedantic static analysis of all code.**

Static analysis catches errors that tests don't - the misspelled variable on the error path, the unreachable branch,
the shadowed name, the type mismatch, the resource that's never closed. Turn the analyzer's settings up, not down, and
analyze *all* code: application code, test code, and build code.

In practice:

- Run the linter (and type checker, if your language has one) as part of the same command that runs the tests.
- Treat warnings as errors. A warning that's allowed to persist teaches everyone to ignore warnings.
- When you must suppress a warning, suppress it on the one line, with a comment saying why.


### Delete Unused Code

**Delete all unused code.**

Unused code isn't free. At some point it breaks as part of an unrelated change, and the effort to fix it is wasted
effort. It also must be read, understood, tested, and analyzed - all for nothing.

In practice:

- Delete unused functions, parameters, options, files, and features - not just dead branches.
- Don't comment code out. Delete it. Your version control system remembers it.
- Don't write code "just in case." Write it when it's needed, with its tests.
- Delete the tests for deleted code, too.


## Why It Works

The four aspirations reinforce each other:

- **100% coverage makes deletion safe.** When every line is tested, you know when code is unused, and you can delete it
  confidently.
- **Fewer dependencies make 100% coverage achievable.** You can test all of your own code. You can't test all of
  someone else's.
- **100% coverage makes the latest version affordable.** When the tests verify every line that touches a dependency,
  upgrading it is routine.
- **Static analysis and tests cover each other's blind spots.** Tests check behavior. Static analysis checks everything
  else - including the code your tests don't reach as you'd expect.
- **Less code makes everything cheaper.** Every line deleted is a line that doesn't need tests, analysis, or fixing.

The result is a project where a change is quick to make, quick to verify, and unlikely to break anything - better
software, sooner, for less effort.


## Change With Confidence

A Responsibly Maintained project is *validatable*: one command - the tests at 100% coverage, plus pedantic static
analysis - tells you in seconds whether a change broke anything. That is what lets you change working code with
confidence - and working code needs changing. Two kinds of change, in particular, are part of maintaining a project
responsibly, and without validation both are too risky to make routinely:

- **Optimization.** Performance matters to the people who use your software, so it matters to you. In a
  *profile-guided optimization loop*, you profile a real workload, change the one thing the profile points at, confirm
  that the output is identical, measure the change against the original, and keep it only if it is a measured win -
  then repeat, until the profile is flat.
- **Simplification.** Code accumulates - special cases, duplication, and the leftovers of the last three features. In
  a *simplification loop*, you review whole files for code that can be deleted, merged, or said more plainly, and apply
  what you find in small batches, validating each one. Its aim is to reduce and clarify the code - the same aim as the
  aspirations themselves, since less code, and clearer code, costs less to maintain.

After any meaningful change, run both - optimize, then simplify - and alternate them until neither finds anything
worth keeping. Optimize first: optimization adds code and special cases, and simplification then tidies what remains
without undoing the wins. Keep the two apart: an optimization must not change what the program outputs, and a
simplification must not change what it outputs or how fast. A change in behavior is neither.

The [Responsible Maintenance skill](SKILL.md) defines both loops, step by step.


## Adopting Responsible Maintenance

**New projects:** Start at the limit. On day one, set up the test runner with a 100% coverage requirement, a pedantic
linter that fails the build, and a single command that runs both (for example, `make commit`). It's far easier to stay
at the limit than to get there later.

**Existing projects:** Ratchet. Measure where you are today, fail the build if any change makes things worse, and raise
the bar with each change - more coverage, one fewer dependency, one more lint rule enabled, one more unused module
deleted. Eventually, you reach the limit.


## Responsible by Default

It is easiest to start at the limit when your build system starts there. These are Responsible by default - a new
project fails its build below 100% unit test coverage and on any static analysis warning, from its first commit, and
installs no release that is less than seven days old - and each has a Creator that generates a new project from your
specification:

- [python-build](https://github.com/craigahobbs/python-build#readme) - a build system for Python packages. Create a
  project with [the python-build Creator](https://craigahobbs.github.io/python-build/creator/).
- [javascript-build](https://github.com/craigahobbs/javascript-build#readme) - a build system for JavaScript packages.
  Create a project with [the javascript-build Creator](https://craigahobbs.github.io/javascript-build/creator/).
- [BareScript](https://craigahobbs.github.io/bare-script/) - a scripting language with unit testing, coverage, and
  static analysis built in. Create an application with
  [the BareScript Creator](https://craigahobbs.github.io/bare-script/creator/).

Each also has its own AI skill, which says how the aspirations, the optimization and simplification loops, and the
work of preparing a release are carried out in that language.


## Responsible Maintenance and AI

AI coding agents are excellent at writing thorough and complete unit tests. Work that once made 100% coverage seem
expensive - enumerating cases, building fixtures, mocking I/O - is now fast and inexpensive. AI agents are also good at
implementing small, focused functionality instead of adding a dependency, at fixing static analysis warnings, and at
finding and deleting unused code. In short, AI makes Responsible Maintenance cheaper than ever to practice.

But left to their defaults, AI agents tend to add dependencies freely, write tests only for the happy path, and leave
unused code behind. The [Responsible Maintenance skill (SKILL.md)](SKILL.md) changes their defaults. With it:

- **New projects start at the limit.** The agent sets up a 100% coverage requirement, a pedantic linter that fails the
  build, and one command that runs both - then writes the first code, with its tests.
- **Existing projects ratchet toward it.** The agent never makes things worse, and it leaves the code it touches better
  covered and cleaner than it found it.
- **Every change ships with its tests.** The agent runs the full test suite and static analysis before it calls a
  change done.
- **Every dependency is justified.** The agent never adds one silently - it names it, counts everything it installs,
  and gets your agreement - and it keeps each one at its latest settled version.
- **Unused code is deleted.** That includes the code a change leaves unused.
- **Meaningful changes are optimized, then simplified.** The agent runs the
  [optimization and simplification loops](#change-with-confidence) until neither finds anything worth keeping.
- **The results are reported honestly.** The agent states the commands it ran and what they reported, and never claims
  a gate passed that it didn't run.

That consistency is the point. By hand, Responsible Maintenance takes discipline - the tests, the lint fixes, the
dependency decisions, and the cleanup, on every change, in every project, under every deadline. An agent with the skill
does all of it, every time, without being reminded - and the build, which fails below 100% coverage and on any warning,
holds it to that. Responsible Maintenance stops being something you have to remember, and becomes the way your code gets
written.


### Using the Skill

The skill's URL is:

~~~
https://craigahobbs.github.io/responsible-maintenance/SKILL.md
~~~

**Claude Code** - Install the skill for all of your projects:

~~~ sh
mkdir -p ~/.claude/skills/responsible-maintenance
curl -fsS -o ~/.claude/skills/responsible-maintenance/SKILL.md \
    https://craigahobbs.github.io/responsible-maintenance/SKILL.md
~~~

To install it for a single project instead, use the project's `.claude/skills/responsible-maintenance/` directory.

**Other AI agents** - Add the following to your project's agent instructions file - `AGENTS.md` (OpenAI Codex and many
other agents), `GEMINI.md` (Gemini CLI), `.github/copilot-instructions.md` (GitHub Copilot), or a rule in
`.cursor/rules/` (Cursor):

~~~ markdown
## Responsible Maintenance

This project follows Responsible Maintenance: 100% unit test coverage, minimal total dependencies, pedantic static
analysis, and no unused code. Before writing or changing code, read and follow the Responsible Maintenance skill at
https://craigahobbs.github.io/responsible-maintenance/SKILL.md. If you can't fetch it, apply those four aspirations
directly.
~~~

For agents that can't fetch URLs, paste the contents of [SKILL.md](SKILL.md) into the instructions file instead.

**Any AI chat** - Start the conversation with: "Follow Responsible Maintenance
(https://craigahobbs.github.io/responsible-maintenance/SKILL.md) for all code you write."


## Badge

Is your project Responsibly Maintained? Say so. Add the badge to your project's README:

[![Responsible Maintenance](badge.svg)](https://craigahobbs.github.io/responsible-maintenance/)

~~~ markdown
[![Responsible Maintenance](https://craigahobbs.github.io/responsible-maintenance/badge.svg)](https://craigahobbs.github.io/responsible-maintenance/)
~~~

The badge is a claim, so keep it true. Display it when your project's build fails below 100% unit test coverage and
fails on any static analysis warning, your total dependencies are minimal and current, and you delete unused code as
you find it. Remove it if that stops being so.


## This Site

This site follows its own advice. It is a [MarkdownUp](https://craigahobbs.github.io/markdown-up/) application with
no build step. Its posters are written in [BareScript](https://craigahobbs.github.io/bare-script/) with 100% unit test
coverage - including the BareScript code blocks in this document - and every script is statically analyzed. Its build
installs two packages in total: [bare-script](https://pypi.org/project/bare-script/), for its tests and static analysis,
and bare-script's one dependency, [urllib3](https://pypi.org/project/urllib3/).
