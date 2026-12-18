# Hospital Readmissions Explorer

An interactive site that turns a Medicare data file into plain-language answers about hospital readmissions, for 3,055 US hospitals and six conditions.

**[Open the live site](https://proftohire-arch.github.io/hospital-readmissions-explorer/)**

![National story page](preview.png)

## The problem

Medicare publishes how each hospital's readmissions compare with what was expected. The file is a table of ratios, footnotes and hidden values that most patients, reporters and board members can't use directly.

## What I built

| Page | Question it answers |
|---|---|
| National story | What is happening across the country? |
| Dashboard | How do states, conditions and hospitals compare? Filters, drill-down and CSV export. |
| Find a hospital | How is this hospital doing? |
| Board brief | What should managers look at first? Prints on one page. |
| Methodology | How is each number worked out, and what can't the data say? |

## Findings

- 83.2% of hospitals with a published result were above expected for at least one condition (2,358 of 2,833).
- Hip and knee replacement is where hospitals differ most.
- The share of results above expected runs from 17.1% in North Dakota to 65.4% in New Jersey. State still explains at most 9% of the variation for any one condition.
- 36.1% of possible results are missing, so the site shows why instead of treating them as zero.

## Decisions worth explaining

- **No trend or forecast.** The file covers one period, so either would be invented.
- **No link drawn between hospital size and results.** Discharge counts are hidden when readmissions are few. That can create a pattern by itself.
- **Small samples are marked.** States with fewer than 30 results are left out of headlines.
- **Estimates are labeled.** Estimated readmissions above or below expected are my calculation, not a CMS number.

## How it was checked

The page has a built-in self-test that compares its calculations with numbers computed separately in Python (pandas and SciPy). All 138 checks pass. [Run it yourself](https://proftohire-arch.github.io/hospital-readmissions-explorer/?selftest).

Browser tests covered search, filters, printing, and layouts at 360, 768 and 1280 pixels wide. They ran in Chromium only.

## How it was built

The site is one HTML file made with plain HTML, CSS and JavaScript. It uses no libraries and makes no network requests, so it loads quickly and works offline. The charts are custom SVG and canvas. Python (pandas and SciPy) prepares the CMS data and recalculates the results separately, so errors in the page's own calculations show up.

## Run it locally

Download `index.html` and open it in a browser.

## Data and limits

Source: [CMS Hospital Readmissions Reduction Program, FY 2026](https://data.cms.gov/provider-data/dataset/9n3s-kdb3). Discharges from July 1, 2021 to June 30, 2024.

- A ratio above 1.0 does not mean a hospital was penalized.
- The file has no confidence intervals, so results close to 1.0 may not be real differences.
- This project is not affiliated with CMS. It is not medical advice and should not be the only basis for choosing a hospital.
