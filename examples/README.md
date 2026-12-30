[Home](../README.md) · [한국어](README.ko.md)

# Three decisions and what survived them

Below, the **record** summarizes project evidence. The **handoff** is a new instruction written for the next session. Keeping them separate lets a reviewer challenge the advice without losing the observation.

## 1. A design decision survives its migration task

**Record · HSG.** The accepted design reserves language models for optional administrator drafts and previews. At the time of writing, the decision also identified a runtime path that selected a model when a key was present. The server factory now selects the template adapter in both configurations. The two local factory tests passed.

If an agent reads the whole decision as a to-do list, it may “fix” a path the server no longer uses. If it discards the entire document as stale, it may bring the path back.

**Handoff**

> Keep live news reproducible. Trace the adapter used by the server before changing anything. Retain both configuration tests. If headline selection changes, propose a replay that compares the rendered text as well.

The design remains in force. The migration note describes the earlier implementation. A replay test would provide new evidence. [See what the two tests established](../case-studies/HSG/README.md).

## 2. A candidate succeeds at the wrong level

**Record · Calibre 93.** In the T91 readability comparison, variant B reduced bright metal reflections on the hour hand by up to 32%. That made the hour hand stand out. It also made the hour and minute hands look like different colors. The comparison selected A for T91 and B for the other two watches. The selection set the comparison viewer's defaults. The game files stayed unchanged.

**Handoff**

> Compare the hour and minute hands together from the front and at an angle. Match their finish when they serve the same visual role. Preserve purposeful differences that help the player distinguish functions.

A rule such as “always choose A” would fail on the other watches in the very same comparison. The letters refer to local candidates. The visible relationship between the hands is what transfers.

*Records held in the project* · `WATCH_CHRONO_READABILITY.md` and `WATCH_BUILD_STANDARD.md` §2.

## 3. A target loses its authority

**Record · Calibre 93.** An archived roadmap suggested roughly 9,000 triangles as an initial target for a new inspection model, with exceptions for necessary detail. It excluded a blanket retrofit of the existing collection. The later build standard explicitly rules out applying that number as a universal cap.

The later T91 inspection model used 76,358 triangles. A worn or dropped instance used 1,166. Neither number tells you how long a frame took to render.

**Handoff**

> Identify the view, visible parts and movement first. Compare candidates at matching camera settings. Preserve the assembly reference, verify the exported motion and measure frame time in the intended runtime before making a performance claim.

Keep the earlier target in the archive. If the next platform needs a hard limit, measure that workload and propose a limit for that platform. Adopt it only after verification passes and the human design owner explicitly accepts that revision and scope.

*Records held in the project* · `ROADMAP_RC2_ARCHIVE.md`, `WATCH_BUILD_STANDARD.md` §3 and [the T91 integration case](../case-studies/Calibre93/README.md).

---

**Try removing one sentence.** Take the exception out of any handoff above. What would the next agent be able to break while still obeying the words that remain?

[Try a fresh-session exercise](../exercises/README.md) · [Write a handoff](../templates/README.md)
