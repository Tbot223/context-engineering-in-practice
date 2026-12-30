[Home](../../README.md) · [한국어](README.ko.md)

# Calibre 93 · What the closed clasp hides

Calibre 93 is a watch mod for Project Zomboid. In the development build, a player inspecting the T91 can open its clasp and reverse it halfway. A pin hidden in the closed watch can catch a link as the bracelet unfolds.

Imagine handing a coding agent one line from an earlier review.

> The team selected the T91 inspection mesh at 72,760 triangles.

The agent could turn that observation into a budget and trim every later export to fit. Give it the next review too, and it can see why the count went up.

## What changed

| T91 geometry | Triangles | Scope |
| --- | ---: | --- |
| Assembly reference | 221,092 | Retained for checking how the parts fit |
| Selected inspection candidate | 72,760 | Earlier optimization comparison |
| Integrated inspection model | 76,358 | Development build, excluding the separate caseback view and variable serial digits |
| Worn or dropped watch | 1,166 | One instance in the game world |

The extra 3,598 triangles went into crown guards (1,930), pivot holes and end link supports (1,654), and a recess for the serial number (14). The earlier GPU measurements came from a standalone renderer. The integrated model's in-game frame rate needs a separate test.

## A check that can fail

The closed pose concealed interference between a pin and the bracelet. After the fix, the recorded Blender check reloaded 21 exported part groups. Across 201 sampled poses and 5,078 pair checks it found no intersections between groups. Forcing the clasp open with the catches still engaged produced collisions on both sides. That control shows the check could catch this particular failure. The gaps between sampled poses remain untested.

These are project records from `WATCH_DAYTONA_OPT.md` (measurements), `WATCH_DAYTONA_GAME.md` (integration changes) and `fold-blender.log` (export check). The review process follows `WATCH_BUILD_STANDARD.md` §§2, 3 and 5.

## Suggested handoff for the next bracelet

> Preserve the assembly reference and pivot locations. Choose where to simplify. Compare both exports under the same camera and lighting. Check the full opening and closing path, including a mid-motion reversal. Repeat with the catches held shut. If normal motion collides or the forced fault goes undetected, hold the change.
>
> Return before-and-after views, triangle counts for each use, collision results and any untested conditions. Recommend a candidate. Keep the existing baseline until the candidate passes verification and the human design owner explicitly accepts that revision and scope. Track release separately.
