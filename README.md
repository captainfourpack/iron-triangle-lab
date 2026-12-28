# Iron Triangle Trade-off Lab

An interactive page that shows the project trade-off between scope, budget, timeline, and quality.  Move a slider and the others give way, because there are only so many priority points to spend: 150 in the triangle, and 300 in the square and PMBOK modes.  Any one line can hold up to 100.

- Triangle mode: three sliders, with quality as a score set by the weakest corner.
- Square mode: quality gets its own slider, with a floor that warns about technical debt.
- PMBOK mode: the six competing constraints from the PMBOK Guide.  Scope, budget, timeline, quality, and resources get sliders, and risk is worked out from them.
- Locks, Waterfall and Agile presets, and real-world scenario cards.

Add `?embed` to the address for a short version that fits inside another page.

One static `index.html`, no build step and no dependencies.  Open it in a browser, or serve the folder with any static host.

**Future idea:** the commentary is scripted.  It could become AI-written feedback later, which needs a small backend to keep the API key off the page.

Built by Marcus Andrews with Claude Code.
