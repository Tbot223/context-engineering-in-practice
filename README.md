# Context Engineering in Practice

**English** · [한국어](README.ko.md)

*How I give coding agents room to make decisions on projects that outlive a single conversation.*

My watch was getting lighter. Then I added **3,598 triangles** back.

The optimized inspection model selected for the T91 in Calibre 93 had 72,760 triangles. Integrating it into the game called for better crown guards, holes for working pivots and a seat for a serial number. Imagine handing the next agent just that first number and the instruction “keep optimizing.” Which parts would it remove?

In HSG, a stock market simulator, I had the same problem in text. An accepted design decision described a change the server needed. The server already did it. A new session could easily spend its first hour solving it again.

**I set the direction and the conditions a change must preserve. The agent works out the details, tries to break its own solution and proposes better rules. A rule becomes binding only after it passes verification and the human design owner explicitly accepts that revision and scope.**

**Use the instructions** · [Common brief](templates/README.md) · [HSG and Calibre 93 briefs](templates/project-briefs.md)

## Start with a real decision

| If you have seen an agent… | Read this case | What to take away |
| --- | --- | --- |
| Reopen a finished task because the plan still mentions it | [HSG · Does setting an API key change the news?](case-studies/HSG/README.md) | Trace what runs and what the design permits separately. |
| Turn a measured result into a permanent limit | [Calibre 93 · What the closed clasp hides](case-studies/Calibre93/README.md) | Preserve the physical constraint and specify a test that can catch a violation. |
| Carry a local fix into every future task | [Three decisions and what survived them](examples/README.md) | Keep the reason, the exception and the boundary of each decision. |

## Try it on your next change

1. **Name the failure you cannot afford.** For a watch transfer, a delayed repair request from the previous owner must leave both players' inventories intact.
2. **Leave a real choice open.** Let the agent decide where to recheck ownership and how to reproduce the race. Have it identify the code that commits the change.
3. **Ask for a counterexample.** Transfer the watch between the request and its completion. Compare the watch, the materials and both players' histories before and after the late response.
4. **Record the decision.** Match the verification report to the revision and scope the design owner reviewed. Keep the current rule in force until verification passes and the owner explicitly accepts the change.

[Copy the working brief and handoff forms](templates/README.md) · [Read the design principles](principles/README.md) · [Test a fresh session](exercises/README.md)

## What you can verify here

These are field notes from two projects. The case studies identify their source records, the checks performed and what remains untested. The exercises supply their own facts so you can run them in a new chat without either project's source tree. The shared workflow is my synthesis. Each project's own records govern its decisions.

## License

The original writing and templates in this repository are by **Tbot223**, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) ([full text](LICENSE)). When sharing an adaptation, credit the author, link the license, identify changes and share the adaptation under the same terms. This grant is limited to these documents. The underlying projects, source code, models, textures and third-party materials retain their respective terms.
