[Home](../../README.md) · [한국어](README.ko.md)

# HSG · Does setting an API key change the news?

HSG is a market simulation game. Imagine asking an agent to make its news headlines less repetitive. It finds a model provider, a configuration field for a key, and a test that exercises the provider. Connecting those pieces looks like a small fix. It would let a machine setting change how the game generates news.

## Give the agent two questions

HSG's project guide gives each question its own reading order.

| Question | Where to start | What to read next |
| --- | --- | --- |
| What runs today? | Runtime code, configuration and migrations | Implementation status, OpenAPI, then the active plan |
| What should the design allow? | Accepted architecture decision records (ADRs) | Project charter, domain plan, then roadmap |

**Observed in source.** Tracing server startup showed how the server chooses an adapter for the news service. With or without a provider key, the same adapter builds articles from templates and validates them.

**Documented intent.** The accepted design requires live news to be reproducible. It permits model assistance for optional administrator drafts and previews, subject to validation and administrator approval before publication. The same record mentions an earlier key-triggered path as work to remove. That historical note would give the wrong answer to the first question.

## Let the agent choose the wording

For the headline task, an agent could propose several templates and a repeatable way to pick one using event data. The choice of wording stays open. The same simulated event should yield the same headline when only the provider key changes.

**Try to break the proposal.** Suppose the factory starts selecting the provider whenever a key exists. The test with an empty configuration would still pass. The test with a key would catch the change. Both tests check the adapter type. A renderer could still choose a random headline internally, so a useful additional check would replay a fixed event twice and compare the text.

## What the tests established

Both checks passed in a local run. They exercised the choice of adapter.

| Configuration | Observed result | What the check would catch |
| --- | --- | --- |
| No provider key | Template adapter | An unintended change to the default |
| Provider key present | Template adapter | A return to key-based model selection |

The headline variation and replay test are proposals. A new rule becomes binding only after it passes verification and the human design owner explicitly accepts that revision and scope.
