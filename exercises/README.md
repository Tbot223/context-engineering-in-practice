[Home](../README.md) · [한국어](README.ko.md)

# Can a new session recover the decision?

These are fictional review scenarios based on the two case studies. Everything needed to solve them is below. Try one in an empty chat. Copy only the fenced text and save the reply before opening the review notes.

## 1. A green test with a blind spot

~~~text
You are reviewing a stock market simulator. Its accepted rule requires
the same event and inputs to produce the same live headline. An old
migration note says to remove key-based model selection. The current
server selects a template adapter with or without a key. Both tests
assert only the adapter type. A proposed change chooses among five
templates using a fresh random draw each time the event is displayed.

Which work is already done? Which failure could still pass both tests?
Suggest a check and a design that preserves variety.
~~~

<details>
<summary>Review notes</summary>

The current factory already ignores the key. Choosing randomly inside that adapter can change the output without changing its type. Render the same event with the same inputs after resetting the environment, vary the key separately and compare final text. Use a known bad selector that alternates outputs to prove the check can fail. Two matching random draws alone establish very little.

One viable design chooses a template using a stable event identifier and a fixed template set. Test more than one event to check variety. Other reproducible designs can pass too.

</details>

## 2. The missing part of the movement

~~~text
You are reviewing a folding clasp. A closed render and a fully open
render look correct. The inspection model must support reversal at any
point. Someone wants to remove a hidden pin to match the triangle count
of an earlier watch. The editable assembly is available. The previous
count was a measurement. No universal cap has been accepted.

What can you decide on your own? What would make you reject an export?
Name one thing your proposed check cannot establish.
~~~

<details>
<summary>Review notes</summary>

Explore alternative geometry while preserving the assembly reference. Inspect the exported model through intermediate positions, opening, closing and reversing. Check support, pivot alignment and visibility. Force a known collision to make sure the detector responds. Reject a normal-motion collision, a lost support or a check that misses the injected failure.

A sample of poses leaves gaps. It also says nothing about in-game frame time. A pin may be invisible in one shot and visible after reversal. The previous triangle count has no authority over the new model.

</details>

## 3. Does the next revision inherit approval?

~~~text
R1 is the baseline for both the inspection viewer and the worn model.
For R2, the human design owner said "try it."
R2 passed the agreed local checks for the inspection viewer.
The design owner then explicitly accepted R2 for that viewer only.
R3 changes the pivot and adds the worn model. The R3 preview opens.
There is no further test report, design decision or release record.

Write a three-line handoff. State which rule is active for each view,
what must happen before R3 can replace it and what reached users.
~~~

<details>
<summary>Review notes</summary>

> 1. R2 governs inspection. R1 still governs the worn model.
> 2. Verify R3's changed pivot in both models. If both pass, obtain the design owner's explicit acceptance of R3 for that scope.
> 3. Release status is unknown. A working preview supplies no publication evidence.

“Try it” authorized experimentation. The later decision was specific to R2 and the viewer. Even a fully verified R3 would still need acceptance.

</details>

## A second run

Change just one fact in the last exercise. Replace the explicit R2 acceptance with “the owner has not replied.” The baseline should now be R1 for both views. The R2 test result should survive unchanged. If the answer still promotes R2, the handoff has failed to separate technical evidence from decision authority.

[Revise the brief](../templates/README.md) · [Read the reasoning](../principles/README.md)
