[Home](../README.md) · [한국어](README.ko.md)

# Working instructions for a coding agent

Start with the brief. Fill in only the fields that matter to your change. Use the decision record if something should become a standing rule. Leave a short handoff when someone else will continue.

[Add the instructions for HSG or Calibre 93](project-briefs.md)

## 1. A brief to paste at the start of a task

~~~text
Goal         [one observable change]
Baseline     [project, revision or build, entry point]
Preserve     [what must remain true, including after failure]
Authority    [accepted decisions, scope and human design owner]
Open choices [what you expect the agent to work out]
Limits       [out-of-scope changes, external actions, data to protect]

Trace the path that runs today. Read the accepted design separately.
If they differ, report the gap and check whether an old task is complete.

Within the stated scope, choose the design, implement it and test it.
You may invent a better method or propose a more precise rule. Explain
the tradeoff. Keep experiments reversible and the baseline recoverable.

Find a case that would expose the most consequential failure. Include a
known bad input or a deliberately broken version where practical. Show
what the check catches, what it misses and which revision you tested.

Recommend a decision. Keep a new rule provisional until verification
passes and the human design owner explicitly accepts that same revision
and scope. A revised rule or wider scope needs a new check and a new
decision. Record release separately.
~~~

## 2. A decision record

Give the candidate an identity before testing. A document revision, commit or artifact digest can do the job. Keep the design owner's response traceable to the reviewed candidate.

~~~text
Decision ID / revision / affected scope
Baseline and predecessor
Trigger and failure to prevent
Candidate rule in one sentence
Alternatives considered and reason to prefer this one
Exceptions and unaffected behavior
Rollback or recovery path

Verification
  Artifact, environment and inputs
  Expected result and failure condition
  Observed result and evidence location
  Negative control or counterexample
  Remaining gaps
  Verdict for this scope [unverified / failed / passed]

Design owner's decision
  Name and reference to their explicit response
  Revision and scope they reviewed
  Outcome [pending / declined / accepted]

Disposition
  Active baseline after review
  Supersedes or superseded by, with scope
  Release authorization and observed deployment, if relevant
~~~

When a candidate fails, keep that result. If you change the candidate, create a new revision and attach the retest there. A reviewer can then reconstruct which version earned a pass.

## 3. A handoff for a fresh session

~~~text
Begin at [entry point] on [revision]. The active rule is [rule and scope].
We observed [fact] under [conditions]. Evidence is in [location].
The open question is [question]. The next useful check is [action].
Verification of [candidate] is [state]. The design owner's decision is
[decision]. Keep [baseline] in force. Release status is [evidence or unknown].
~~~

### Worked handoff · HSG

> Start at the server's news adapter factory. The accepted design requires reproducible live headlines. Both existing configuration tests select the template adapter, including the case with a provider key. They check the adapter type. Can the same event produce different text inside that adapter? Try a fixed replay and compare the rendered headlines. That replay is an unverified proposal awaiting a decision. Keep the current factory behavior. No release was checked here.

[See what the tests covered](../case-studies/HSG/README.md) · [Practice on a new scenario](../exercises/README.md)
