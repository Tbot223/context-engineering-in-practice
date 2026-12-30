[Home](../README.md) · [한국어](README.ko.md)

# Who decides what carries into the next session?

I want an agent to notice that two bracelet parts need a common pivot, build a jig to check it, and tell me when my original plan makes the watch worse. I also want to be able to throw away that jig without renegotiating the direction of the project.

That distinction determines what goes into the standing instructions.

## 1. Set the direction at the level where failure matters

| Project | What I hold fixed | What the agent can decide |
| --- | --- | --- |
| HSG | Market events must be reproducible. Use integer units for prices and money. Pass the clock into the logic that depends on it. | How to arrange fixtures, select a deterministic template, isolate an adapter or expose a failing replay. |
| Calibre 93 | A moving part needs a support, an axis and room to travel. Keep the editable assembly. A player's watch must keep its identity across transfers. | How to construct a bearing, where to spend geometry and how to check an export for interference. |

These constraints have different origins. HSG's clock boundary comes from its software architecture. Calibre 93's pivot requirement comes from the mechanism. Moving the same folder layout between projects would carry over very little of the reasoning.

**A useful test for a standing instruction** is to name two different implementations that satisfy it. A clasp can use a modeled pin or a shared geometric axis to drive a test rig. Either way, a misaligned hinge must fail inspection. When the choice of implementation itself affects compatibility, record that dependency explicitly.

## 2. Read for the question at hand

| Question | Evidence to consult | What can go wrong |
| --- | --- | --- |
| What happens today? | The entry point, active configuration, persisted data and a run on the target build | A working preview can hide a disconnected production path. |
| What behavior do we intend? | Accepted decisions in scope, then the current design and its constraints | A proposal can read just as confidently as an accepted rule. |
| Why did it change? | The earlier decision, the failure that prompted review and the replacement | A completed migration can be mistaken for an open task. |
| What reached users? | The published artifact and a comparison with the verified build | A locally accepted candidate may still be unreleased. |

When the answers disagree, keep both findings. An accepted design can be ahead of the implementation. An old paragraph inside that same decision can be behind it. [The HSG news factory](../case-studies/HSG/README.md) illustrates the second case.

## 3. Identify who can change the state

For a risky change, sketch two paths before editing.

- **Write.** Who requested it? Which component checks ownership at the instant of commitment? Where does it persist the result? What happens on retry?
- **Read.** Which committed facts does the screen display? What can it reconstruct? What should stay unchanged if the screen opens twice?

In a watch collection, the model code identifies a design. The serial identifies one physical watch. The owner's collection history has a separate lifetime. A repair request that names only the model is ambiguous as soon as a player owns two copies.

A good check starts with two watches of the same model, acts on one, then reloads the save. Compare both serials, the material count and the history. Add a transfer before completion and repeat. This is a proposed test.

## 4. Turn a discovery into a rule carefully

The agent may research, design, implement within the task, test alternatives and write a candidate rule. Give the candidate a revision, a scope and a concrete way it could fail. If it conflicts with a standing rule, isolate the experiment and explain the conflict before replacing anything.

| Evidence for this exact candidate | Decision by the human design owner | What the next session may use |
| --- | --- | --- |
| Missing, failed or incomplete for the claimed scope | Any response | Existing baseline. Resolve the evidence gap. |
| Passed | Pending, ambiguous or declined | Existing baseline. Keep the result and the decision separately. |
| Passed | Explicit acceptance for this revision and scope | Adopt within that scope. Record what it replaces. |
| Passed for another revision or a narrower use | Acceptance for the old scope | Keep the old scope intact. Verify the change and seek explicit acceptance from the design owner. |

Permission to try an idea, a passing test, a merge and silence all leave the acceptance field empty. If the design owner wants to change the criteria, write down the revised claim and verify it. Keep release authorization and evidence of publication separate.

## 5. Maintain the context as the project moves

- **Start** with the active baseline and one live question. Follow references until you can name the constraint and the code or artifact it affects.
- **During the task**, keep hypotheses and experiments beside their evidence. Mark failed approaches with the condition that made them fail. A discarded approach can still explain a valuable exception.
- **After acceptance**, update the active rule and link the predecessor in both directions. Keep the predecessor's rationale accessible. Retire only the overlapping scope.
- **At handoff**, leave the active rule, the latest observation, the open decision and the cheapest check that could change the answer. If the target changed, reopen the affected checks.

A new agent should be able to answer “What am I free to change?” and “What would justify changing the baseline?” without the previous chat.

[Copy a decision record](../templates/README.md) · [See the decisions in context](../examples/README.md)
