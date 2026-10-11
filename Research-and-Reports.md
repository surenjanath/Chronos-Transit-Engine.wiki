# Research and Reports

Two things added on 11 October 2026: a **Research** page that turns the survey's list of unlisted signals into something you can work through in the browser, and a **report** for any finished run.

## The Research page

`/research/` lists every surveyed signal that

1. is in none of NASA's Kepler tables for its star (Objects of Interest, and the Q1–Q12, Q1–Q16, DR24 and DR25 detection lists), at its own period, at a multiple or fraction of a listed period, or at 2:3 / 3:2 of one, and
2. the classifier calls a planet.

Each row shows the signal's period, depth, S/N, size if it is a planet, the classifier's probability, and what NASA does list on that star. **Pass first checks** hides signals with something obvious against them:

- the only object NASA lists on the star is a false positive, or NASA lists nothing there
- the single transits disagree with each other (event χ² above 10)
- it is the strongest signal on the star yet not the catalogued one
- its period is within 5% of a listed object's, or at a whole multiple or fraction of it

Passing those checks is not evidence for a planet. With nothing there, the engine reports a further signal on about 2 of every 105 stars, so a survey of thousands of stars is expected to produce dozens of false ones.

## Investigate

**Investigate** starts two runs in the background (a few minutes):

1. the whole light curve of the star, blind;
2. the same light curve with every transit of the star's *other* signals cut out (half a duration of margin either side), so the signal in question becomes the strongest thing in the data.

The second run is an ordinary run: detrending, period search, fit, every false-positive test, the pixel-level check, the classifier. The signal's page then shows what the survey saw, why it is on the list, and the full analysis with its charts. From the command line: `manage.py isolate_signal RUN PERIOD`.

A signal measured this way usually scores a higher S/N than it did as a further signal, because the main-signal analysis fits it more carefully. The two numbers are not measured the same way; neither is wrong.

## The report

Every finished run has a **Generate report** button (run page, signal page). The report is laid out for A4 in the application's own type and charts:

| Section | What it holds |
|---|---|
| Summary | The finding in plain sentences, the engine's verdict, and, unless NASA lists it as confirmed, a statement that this is not a confirmation |
| Verdict and numbers | Class probabilities, period, depth, size, duration against the expected one, orbit, temperature, epoch |
| The star | Temperature, radius, mass, how much data, NASA's objects on the star and whether the period matches one |
| The dip | Folded transit; fitted model against binned data with residuals |
| The search | Periodogram; detrended light curve |
| Is it something else? | Odd/even, half an orbit later, depth of each transit, and a table of every test with what was measured and which way it points |
| Transit by transit | Every transit stacked; what the classifier relied on |
| How this was made | Run id, data, settings, classifier and its held-out score, audit-trail hash |

**Download PDF** prints the page with a headless Chrome, Chromium, Edge or Brave when the machine has one (`CTE_BROWSER` names another binary). Without one, open the report and use the browser's Print → Save as PDF; the page is the same.

The pixel-level test is reported as "no shift seen, but the test is weak at this depth" below about 150 ppm, where the difference image is noise-limited. A confirmed planet of the same depth gives an equally noisy answer.

## Example

The report on the 11.146-day signal on Kepler-783 is in the repository: `docs/reports/kepler-783-11.146d.pdf`. Analysed on its own it comes out at 87 ppm, S/N 13.7, 93.5% planet with the pixel and centroid checks included, and no test counting against it. Odd and even transits differ by 2.5σ (109 and 64 ppm), below the 3σ line but worth a second look. It remains a candidate signal.
