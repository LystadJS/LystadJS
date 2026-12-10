<picture>
  <source media="(max-width: 600px)" srcset="./assets/globe-small.svg">
  <img src="./assets/globe.svg" width="100%" alt="Computational statistics. A curled, stippled cat breathes beside a violet globe, then wakes and swats it back into motion.">
</picture>

I study political violence and humanitarian crises. When a pattern changes in the data, I want to know whether something changed on the ground or in what people were able to record. I build statistical tools to compare observations over time, find structure in high-dimensional data, and work out what we can still learn when records are incomplete.

[Portfolio](https://lystadjs.github.io/) · [Research](https://lystadjs.github.io/research.html) · [CV](https://lystadjs.github.io/cv.html)

<picture>
  <source media="(max-width: 600px)" srcset="./assets/masthead-small.svg">
  <img alt="Two synthetic maps align on four landmarks. The amber point ends one map unit from its original position." src="./assets/masthead.svg" width="100%">
</picture>

## driftmapR · What moved between two maps?

My work at the UN motivated me to build [driftmapR](https://github.com/LystadJS/driftmapR), an R package for comparing statistical maps over time. Suppose I want to know which delegations changed how they spoke about humanitarian access between two sessions. I could make a map for each session, placing delegations with similar language close together. The difficulty is that the second map can come out sideways or upside down even if every delegation says exactly the same thing. Putting the maps side by side can make every delegation look as though it moved.

driftmapR lines up the maps and measures how far each point moved relative to a set of landmarks. The animation above uses five fictional delegations. Four keep their positions relative to one another. Once their circles line up, the fifth point, shown in amber, still sits **one map unit** from where it began. In a speech study, that would give me a concrete place to look next. I would reread that delegation’s statements from both sessions to see what changed in the language and whether it bears on policy.

### How it works

1. **Make a map for each period.** Start with two coordinates for each delegation, or supply the measurements behind them. For instance, you might count how often each delegation discusses a set of topics. Principal component analysis (PCA) summarizes the main patterns of variation in those measurements along two axes. Classical multidimensional scaling (MDS) can start with distances between pairs of delegations and place them on a page. Both are forms of *dimension reduction*. Neither requires you to label delegations as allies or opponents beforehand.
2. **Choose what should line up.** Pick delegations you have reason to treat as stable landmarks, or use all the delegations present in both maps as a collective reference. The package shifts, rotates, or flips the second map to get the closest fit. This is called *Procrustes alignment*. If your landmarks move together, their shared movement becomes part of the reference.
3. **Read the remaining movement.** For each delegation observed in consecutive sessions, you get its starting position, ending position, and distance traveled on the aligned map. If a delegation misses a session, the package leaves that gap open. You can sort the distances to choose speeches for a closer read or plot the paths to see who moved in a similar direction.

Two related questions come up when using these maps. If you have already **clustered** the delegations, the same group might be called “1” in one session and “3” in the next. driftmapR matches the groups by who belongs to them. If you want to know **how sensitive a distance is to the measurements you used**, the package can resample comparable measurement units and rebuild the maps, using the same draw across sessions. This paired bootstrap gives a descriptive range across refits. Its interpretation depends on which units you can reasonably resample together.

### Download it and try the example

Use R 4.1 or later. Download and unzip the [source repository](https://github.com/LystadJS/driftmapR/archive/refs/heads/main.zip). Open R in the extracted folder that contains both `documentation/` and `driftmapR/`, then run the following commands.

```r
install.packages(c("ggplot2", "clue"))
install.packages("driftmapR", repos = NULL, type = "source")
library(driftmapR)
```

<img src="./assets/editorial-series.svg" width="100%" alt="Monthly recorded Islamic State attacks in Iraq and Syria from November 2015 to June 2021, with two Bayesian baselines over December 2017 to March 2018.">

## Violence at the End of Time · Eschatology and the Islamic State

What happens after the Islamic State tells readers that events foretold for the end of time are close at hand? I study how the group wrote about the end times in its Arabic newsletter, *al-Naba*, and whether recorded violence in Iraq and Syria changed in the months that followed. The distinction I care about is timing. A writer can invoke a prophecy without suggesting that it is about to come true.

### How the study works

1. **Read the passage in context.** I look for passages that present a foretold event as approaching. Across 68 publication months from October 2015 through May 2021, I identified six months with such a passage. A page that text-recognition software fails to read can hide a relevant passage, so I check coverage against the original pages.
2. **Compare months with similar histories.** For each publication month, I count incidents in the following calendar month that the Global Terrorism Database attributes solely and without uncertainty to the Islamic State in Iraq or Syria. I give more weight to comparison months with similar prior activity and timing. With only six qualifying months, it matters whether any of the other months offers a credible comparison.
3. **Follow one editorial series over time.** Eight installments appeared between November 23, 2017, and February 22, 2018. I use an *interrupted time series* to ask how the recorded counts during the corresponding outcome period compare with the pattern projected from earlier months. Other events can change that pattern too. A difference alone cannot establish that readers acted on the newsletter.

### What the projections show

Each dot is one month of recorded attacks in Iraq and Syria. The line follows all 68 months, from November 2015 through June 2021. The shaded window marks December 2017 through March 2018, when the study compares recorded counts with two projections of the earlier trend. The solid and dashed blue lines show the median expected counts under the 68-month and 28-month fits. Their ribbons show 95% credible intervals for those expected counts.

The choice of history matters. In March 2018, the database recorded 76 incidents. The model fitted to all 68 months put the median baseline at 108. The model using the 28 months around the series put it at 65. The same observation falls below one projected baseline and above the other.

[Project repository](https://github.com/LystadJS/Violence-at-the-End-of-Time)

<img src="./assets/south-kivu-handover.svg" width="100%" alt="Monthly recorded civilian deaths in one-sided violence in South Kivu, January 2021 through December 2025. A dashed line marks completion of MONUSCO’s withdrawal on June 30, 2024.">

## The MONUSCO withdrawal · Who protected civilians after the handover?

When UN peacekeepers left South Kivu in the Democratic Republic of the Congo, who took over their patrols, and what happened to civilians afterward? I trace the handover at four sites and compare those accounts with five years of recorded violence across the province. A ceremony can tell us who received a base. To understand what that meant for nearby communities, I look for evidence of who went out on patrol and which places they reached.

### How the study works

MONUSCO ended its provincial operations on April 30, 2024, and completed its withdrawal on June 30. Individual facilities changed hands on their own schedules. I follow Kamanyola, Bunyakiri, Kavumu Airport, and Sange through UN reports, local reporting, and field interviews published by other researchers. The public record documents some patrols after the transfers, but leaves gaps in how often they ran and how far they reached. [Handover dates](https://github.com/LystadJS/UN-Peacekeeping/blob/main/evidence/milestones.csv) · [Public evidence register](https://github.com/LystadJS/UN-Peacekeeping/blob/main/evidence/public_records.csv)

### What the timeline shows

Each dot counts civilian deaths recorded that month in South Kivu in events the Uppsala Conflict Data Program classifies as *one-sided violence*, meaning an organized actor used lethal force against civilians. The dashed line marks completion of the provincial withdrawal. From July through December 2024, the recorded toll averaged **3.5 deaths per month**, compared with **7.2** in the same calendar months of 2021–2023. February 2025 then reached **56**, the highest monthly count in the series.

Those figures describe a change in the recorded toll. They cannot tell us how many people would have died had the peacekeepers stayed. The study also examines ACLED reports of civilian targeting, which can capture incidents in which nobody was reported killed. [Study and reproduction instructions](https://github.com/LystadJS/UN-Peacekeeping) · [Technical appendix](https://github.com/LystadJS/UN-Peacekeeping/blob/main/appendix.qmd)

## Other research and projects

**[UNGA81 Transcript Agent](https://github.com/LystadJS/UNGA81-Transcript-Agent)** · Compare what speakers said in UN meetings and follow a phrase back to its source passage. [Browse the meeting archive](https://lystadjs.github.io/un/transcript-agent/archive.html).

**[Trade over Aid](https://github.com/LystadJS/ToA-Analysis)** · Explore foreign assistance by country, then follow a named program from its reported disbursements to the evidence available on its results. [Read the country cases](https://github.com/LystadJS/ToA-Analysis/blob/main/docs/Evidence.md).

**[undepRcate](https://github.com/LystadJS/undepRcate)** · Practice an R operation on fresh datasets. A local Shiny app checks each answer against the visible data and two hidden examples, then keeps a record of what to revisit.
