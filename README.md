<picture>
  <source media="(max-width: 600px)" srcset="./assets/masthead-small.svg">
  <img alt="John S. Lystad — Statistics and computational social science. Four ASCII landmarks rotate and translate into alignment. A fifth point retains a one-unit displacement." src="./assets/masthead.svg" width="100%">
</picture>

I study political violence and humanitarian crises using records that are often incomplete. I also build tools for the parts of research I want to check for myself, from measuring change between statistical maps to tracing a claim about a UN debate back to the speaker’s words.

[Portfolio](https://lystadjs.github.io/) · [Research](https://lystadjs.github.io/research.html) · [CV](https://lystadjs.github.io/cv.html)

## When a map rotates, what actually moved?

My R package [driftmapR](https://github.com/LystadJS/driftmapR) compares two-dimensional maps fitted at different times. In this synthetic example, the second map has been rotated and shifted. Four points serve as fixed landmarks. Line them up, and the movement of the fifth point, *e*, becomes visible.

<p>
  <img src="./assets/map-raw.svg" width="320" alt="Before alignment, the four landmarks form the same shape in two different positions. Point e appears inside each shape.">
  <img src="./assets/map-aligned.svg" width="320" alt="After alignment, all four landmarks coincide. Point e moves from (1, 1) to (1.8, 1.6).">
</p>

Each grid square represents one unit. The enlarged view shows *e* moving **one unit** after alignment. The [runnable R example](https://github.com/LystadJS/driftmapR/blob/main/documentation/package-tour.R) includes the five starting coordinates and checks the recovered distance.

## Selected projects

**[UNGA81 Transcript Agent](https://github.com/LystadJS/UNGA81-Transcript-Agent)** · Compare what speakers said in UN meetings and follow a phrase back to its source passage. [Browse the meeting archive](https://lystadjs.github.io/un/transcript-agent/archive.html).

**[The MONUSCO handover in South Kivu](https://github.com/LystadJS/UN-Peacekeeping)** · What protection arrangements were reported as UN peacekeepers withdrew in 2024? The study compares the public record at four sites with reports of violence around the transition.

**[Trade over Aid](https://github.com/LystadJS/ToA-Analysis)** · Explore foreign assistance by country, then follow a named program from its reported disbursements to the evidence available on its results. [Read the country cases](https://github.com/LystadJS/ToA-Analysis/blob/main/docs/Evidence.md).

**[undepRcate](https://github.com/LystadJS/undepRcate)** · Practice an R operation on fresh datasets. A local Shiny app checks each answer against the visible data and two hidden examples, then keeps a record of what to revisit.
