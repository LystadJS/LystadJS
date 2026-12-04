<picture>
  <source media="(max-width: 600px)" srcset="./assets/masthead-small.svg">
  <img alt="John S. Lystad — Statistics and computational social science. Missing data and partial identification. Among 20 binary outcomes, 8 yes, 6 no, and 6 missing imply a yes share of 40–70%. Recovering two yes and two no outcomes narrows the bounds to 50–60%." src="./assets/masthead.svg" width="100%">
</picture>

I study political violence and humanitarian crises using records that are often incomplete. I also build tools for the parts of research I want to check for myself, from measuring change between statistical maps to tracing a claim about a UN debate back to the speaker’s words.

[Portfolio](https://lystadjs.github.io/) · [Research](https://lystadjs.github.io/research.html) · [CV](https://lystadjs.github.io/cv.html)

## Selected projects

**[UNGA81 Transcript Agent](https://github.com/LystadJS/UNGA81-Transcript-Agent)** · Compare what speakers said in UN meetings and follow a phrase back to its source passage. [Browse the meeting archive](https://lystadjs.github.io/un/transcript-agent/archive.html).

**[driftmapR](https://github.com/LystadJS/driftmapR)** · My work at the UN motivated me to build this R package for comparing maps across time. It measures how far each point moves after the maps are aligned.

<details>
<summary>Worked example: Which delegation’s speeches should I reread?</summary>

Suppose I’m comparing what delegations said about humanitarian access in two sessions. I can map each delegation’s language in each session, but fitting those maps separately can rotate or shift the whole picture. I want to know which delegation moved **relative to the others** before I go back to the speeches.

This example uses the [package tour’s synthetic data](https://github.com/LystadJS/driftmapR/blob/main/documentation/package-tour.R), with A–E standing in for fictional delegations. After alignment on A–D, E moves from (1.0, 1.0) to (1.8, 1.6). These fields from [`measure_drift()`](https://github.com/LystadJS/driftmapR/blob/main/driftmapR/man/measure_drift.Rd) summarize E’s movement in the first session’s map units.

| entity | time_from | time_to | dx | dy | distance |
|:------ | --------: | ------: | --: | --: | -------: |
| e | 1 | 2 | 0.80 | 0.60 | 1.00 |

That one-unit displacement flags E’s two statements for a closer read. The passages themselves are where I would check what changed in the language and whether it bears on policy.

</details>

**[The MONUSCO handover in South Kivu](https://github.com/LystadJS/UN-Peacekeeping)** · What protection arrangements were reported as UN peacekeepers withdrew in 2024? The study compares the public record at four sites with reports of violence around the transition.

**[Trade over Aid](https://github.com/LystadJS/ToA-Analysis)** · Explore foreign assistance by country, then follow a named program from its reported disbursements to the evidence available on its results. [Read the country cases](https://github.com/LystadJS/ToA-Analysis/blob/main/docs/Evidence.md).

**[undepRcate](https://github.com/LystadJS/undepRcate)** · Practice an R operation on fresh datasets. A local Shiny app checks each answer against the visible data and two hidden examples, then keeps a record of what to revisit.
