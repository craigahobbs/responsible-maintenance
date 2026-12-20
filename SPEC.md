# Responsible Maintenance

This is the Responsible Maintenance website. Responsible Maintenance is a set of software development project
aspirations which, when adhered to in their limit, help you minimize software maintenance costs, and also maximize your
software quality, and maximize your development productivity.

The site is to be published on github pages off of the main branch. Use a markdown-up html stub index.html. The
Responsible Maintenance manual - what's a better word? - is README.md.

The aspirations of Responsible Maintenance are as follows:

1. 100% unit test coverage. Don't just test for coverage - test to cover all important and reasonably possible cases.
   Use branch coverage if possible. All code in the project should be tested, including build-time code.

2. Minimize runtime and development dependencies. Zero runtime dependencies preferred. As close to reasonably possible
   for development dependencies. All dependencies should:

   - Provide something non-trivial and important to your project, that you can't inexpensively implement it yourself.
   - Is reasonably Responsibly Maintained itself - a project that fully adheres to Responsible Maintenance.

   The reason is that a dependency can break you - at runtime, and in development, and that causes wasted effort. To
   avoid this, avoid dependencies.

3. Perform pedantic static analysis of all code. Static analysis can catch errors that tests don't.

4. Delete all unused code. At some point that unused code will break as part of a change and your effort to fix it is a
   waste of effort.

The README.md can have markdown-script code blocks - for example for creating printable posters.

Write the Responsible Maintenance README.md file. If there is BareScript code in README.md, be sure to test it. Use
python-build's Makefile.tool.


## Skill and AI usage

There should be a SKILL.md file to guide AI to prioritize Responsible Maintenance goals in project creation and ongoing
development. AI is excellent at writing thorough and complete unit tests. The readme should provide adequate
instructions for different AI's to consistently follow Responsible Maintenance.


## Posters

Poster ideas - link to Responsible Maintenance site with QR Code:

- Delete Unused Code
- Better Software Now

Others?
