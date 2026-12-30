[Home](../README.md) · [한국어](project-briefs.ko.md)

# Project-specific instructions

Pair one block with the [working brief](README.md). These are short reconstructions of the project guidance. Check them against the decisions in force on the revision you are changing. The proposed tasks at the end of each section are practice scenarios.

## HSG · When an order is canceled twice

~~~text
Find the actual server entry point and trace the command to the component
that commits it. Check whether the UI reads the backend, a mock or a
placeholder. Read the accepted decision governing the affected domain.
Retire completed migration tasks from the active plan.

Keep market rules testable without HTTP, storage or a live provider.
The application coordinates work through ports. Choose implementations
at the entry point. Use the owning domain's public operations when a
change crosses boundaries.

Represent money, prices and quantities in the project's integer units.
Use the injected clock and control tick randomness. Preserve the order
of events at the tick boundary. Keep queries free of settlement effects.
Treat server balances and positions as authoritative.

Choose the smallest change that fits the existing boundaries. For a
changed port, compare the relevant in-memory and database behavior.
Report which paths actually ran. Show how the system behaves on a
retry and when a fill lands just before a cancellation.

If the design must change, propose a successor decision and state which
part of the old one it would replace. Preserve the existing record.
Apply the new rule only after it passes verification and the human
design owner explicitly accepts that revision and scope.
~~~

**Practice task.** A buy order for 10 units fills 4 before a cancellation arrives twice. The second cancellation must release nothing extra. Under a simplified policy that reserves 100 per unit and charges no fees, 600 of the original reservation corresponds to the remaining 6 units. Verify the ledger, position, remaining quantity and available balance together. In a real implementation, obtain the reservation and fee policy from the active contract.

*Basis* · HSG's project overview, backend architecture, testing and code quality plans, and its decision records. [See a case from the same project](../case-studies/HSG/README.md).

## Calibre 93 · When a watch changes hands

~~~text
Identify the working source, assembly reference, export candidate and
installed build. Confirm which one the player actually runs. Keep any
accepted manual edits recoverable before regenerating assets.

Separate model code from the serial of a physical watch. Keep the watch's
state, each survivor's collection history and the world's allocation
records distinct. Rebuild the display from those facts. Opening a view
must not quietly issue a new serial or commit a repair.

On completion, the host or server must recheck the owner, the exact
watch and the required conditions. Test two watches of one model, a
transfer, a late completion, a retry and a save reload. Record which
conditions were simulated and which ran with real game clients.

For geometry, establish support, axes and travel before detail. Derive
inspection and world models from the editable assembly. Choose the
simplification method. Inspect the actual exports in motion, including
reversals. Include a known interference as a control. Compare equivalent
views and report performance only for the environment measured.

Recommend the candidate and explain any tradeoff. Retain the baseline
until the candidate passes verification and the human design owner
explicitly accepts that revision and scope.
Record any publication and installed-build comparison separately.
~~~

**Practice task.** A player begins servicing watch A, then transfers it while retaining an identical-looking watch B. Complete the old request twice. Compare state immediately after the transfer with state after each late response. Neither watch should change, neither player should lose materials and neither history should gain a completed repair.

*Basis* · Calibre 93's watch build standard, service and transfer notes, and export checks. [See the clasp case](../case-studies/Calibre93/README.md).
