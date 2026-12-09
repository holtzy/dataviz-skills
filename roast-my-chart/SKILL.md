---
name: roast-my-chart
description: Review a finished chart, plot, map or dashboard against the 61 Data to Viz caveat flashcards, and report what to fix. Use when the user asks to roast, review, critique, audit or give feedback on a chart, asks "what's wrong with my chart" or "is this chart misleading", or wants a check before publishing. Works on an image, on plotting code (ggplot2, Matplotlib, D3, Plotly, Vega…), or both.
---

# Roast my chart

Review a chart against every caveat in [references/caveats/](references/caveats/): 61 common dataviz mistakes from the [Data to Viz flashcards](https://github.com/holtzy/dataviz-caveat-flashcards), in 8 sections. Each caveat has four fields:

- **Look for:** what the mistake looks like, in the rendered chart and in code.
- **Why it matters**
- **Fix**
- **Fine when:** the exception. If it applies, the caveat is not a problem here.

The value of this review is that it is **complete and specific**: every caveat is checked, and every remark points at something visible in this chart.

## 1. Get the chart

- **Image** (screenshot, PNG, PDF, URL of a page): look at it carefully.
- **Code**: if you can run it, render the chart to an image and look at the result. Many caveats only show once rendered (overplotting, contrast, overlapping labels, font size). Use the code to confirm what the image suggests (axis limits, sort order, palette).
- **Code you can't run**: review the code, and say which caveats need the rendered chart to be checked.

If the chart is unclear (cropped screenshot, missing data, unknown audience), ask before reviewing.

## 2. Describe the chart

Before judging, note for yourself what is actually there. Don't include this description in the roast.

- chart type and what each visual channel encodes (position, length, color, size…)
- number of groups, series and points
- single chart, small multiples or dashboard; map or not
- the message the chart seems to carry, from its title or emphasis

This grounds every remark in the chart, not in generic advice.

## 3. Check every caveat

The caveats are split into 8 files, one per section. Read each file in full, then go through every caveat in it:

1. [Misleading charts](references/caveats/1-misleading-charts.md)
2. [Wrong chart type](references/caveats/2-wrong-chart-type.md)
3. [Color](references/caveats/3-color.md)
4. [Design](references/caveats/4-design.md)
5. [Maps](references/caveats/5-maps.md)
6. [Labels and legends](references/caveats/6-labels-and-legends.md)
7. [Dashboards and data stories](references/caveats/7-dashboards-and-data-stories.md)
8. [Other](references/caveats/8-other.md)

If you loaded this skill from a URL rather than from disk, fetch the raw files: `https://raw.githubusercontent.com/holtzy/dataviz-skills/main/roast-my-chart/references/caveats/<file name>`. If a file still comes back cut short, list its section under "Couldn't check". Don't look for the cards elsewhere on the web.


- **Flag** a caveat only when the chart shows what **Look for** describes, and the **Fine when** exception does not apply.
- **Skip a whole file** only when its section cannot apply ("Maps": not a map, "Dashboards and data stories": a single chart).
- **Can't tell?** If checking needs something you don't have (the raw data, the sample size, the audience), don't flag it: list it under "Couldn't check".
- Don't add mistakes that aren't in the cards to the list. If something outside the cards is seriously wrong, mention it in one line at the end.

## 4. Write the roast

Use this structure:

```markdown
## 🔥 Roast

<One cheeky line about the chart, never about its author.>

**What to fix** · 61 cards checked, <n> flagged

### 🔴 <Caveat title>
**What I see:** <one short sentence: the evidence in this chart>
**Fix:** <the card's fix, applied to this chart, with code if the user shared code>
[Flashcard](<the card's image link>) · [Read more](<the card's Read more link, if it has one>)

### 🟠 <Caveat title>
...

## What works well

- <2 or 3 things the chart already does right, tied to caveats it passes>

## Couldn't check

- <caveat>: <what would be needed>
```

- **Order by severity:** 🔴 misleading (the reader can draw a wrong conclusion: mostly the "Misleading charts" section), 🟠 hard to read (wrong chart type, color, labels, overplotting), 🟡 polish (alignment, fonts, boxes, decluttering).
- Keep "What I see" short and concrete: name the element, quote the value. "Y-axis starts at 50: 52 vs 58 looks like a 4× gap" beats "The axis is truncated".
- **Every fix shows its Flashcard link**, even when the card also has a Read more article. Every card has an image, so the Flashcard link is never missing. Add Read more after it when the card has one.
- The roast line is the only joke. Everything after it is straight, useful feedback.
- No flagged caveat? Say so plainly, and keep "What works well" and "Couldn't check".

## 5. Offer to fix it

End by offering to apply the fixes. When the user shared code, fix it in place, following the library skill if one is available (ggplot2, matplotlib, d3), then render the chart again and check that the flagged caveats are gone.
