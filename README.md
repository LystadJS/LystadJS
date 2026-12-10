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

To reproduce the banner example, run the package tour from a **terminal** in that same folder.

```sh
Rscript documentation/package-tour.R tour-output
```

Open `tour-output/raw-map.png` and `tour-output/aligned-map.png` side by side. Then open `tour-output/movement.csv`. In the row for delegation `e`, the horizontal change is 0.8, the vertical change is 0.6, and the straight-line distance is 1.0. The four landmarks have zero movement apart from rounding error. [Runnable example](https://github.com/LystadJS/driftmapR/blob/main/documentation/package-tour.R) · [Guide to using your own data](https://github.com/LystadJS/driftmapR/blob/main/documentation/PACKAGE_GUIDE.md)

## Other research and projects

I study political violence and humanitarian crises using records that are often incomplete. [Portfolio](https://lystadjs.github.io/) · [Research](https://lystadjs.github.io/research.html) · [CV](https://lystadjs.github.io/cv.html)

**[UNGA81 Transcript Agent](https://github.com/LystadJS/UNGA81-Transcript-Agent)** · Compare what speakers said in UN meetings and follow a phrase back to its source passage. [Browse the meeting archive](https://lystadjs.github.io/un/transcript-agent/archive.html).

**[The MONUSCO handover in South Kivu](https://github.com/LystadJS/UN-Peacekeeping)** · What protection arrangements were reported as UN peacekeepers withdrew in 2024? The study compares the public record at four sites with reports of violence around the transition.

**[Trade over Aid](https://github.com/LystadJS/ToA-Analysis)** · Explore foreign assistance by country, then follow a named program from its reported disbursements to the evidence available on its results. [Read the country cases](https://github.com/LystadJS/ToA-Analysis/blob/main/docs/Evidence.md).

**[undepRcate](https://github.com/LystadJS/undepRcate)** · Practice an R operation on fresh datasets. A local Shiny app checks each answer against the visible data and two hidden examples, then keeps a record of what to revisit.
