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

## Data packet, transit timing, statistical validation

**Data packet.** Every finished run can be downloaded as a zip: `summary.json` (target, ephemeris, transit parameters, host star, every vetting measurement, classifier verdict, NASA's objects on the star, run id and audit hash), `folded_transit.csv` (time from mid-transit in days, flux, error: the form TRICERATOPS and DAVE take), `transit_times.csv` when transits can be timed, and `validation.json` when TRICERATOPS has been run.

**Transit timing** (`cte/ttv.py`). The fitted transit shape is slid across each well-covered transit to find its mid-time; the times are compared with the best constant period, and the residuals searched for a sine wave, with its false-alarm chance from 200 shuffles. A transit is only timed when it stands at least 3 times above the noise on its own. In a test, a 20-minute wave injected into synthetic data is recovered at 19.4 minutes; the same data without it gives no detection.

**Statistical validation** (`manage.py validate RUN`, `tools/triceratops_validate.py`). TRICERATOPS (Giacalone et al. 2021) weighs the transit against every way a star in or near the aperture could imitate it. It runs in its own Python 3.11 environment, reads the packet, uses the Kepler pipeline's own apertures for four quarters, and repeats the calculation five times because the result is a Monte Carlo estimate. Field stars come from Gaia DR3 through a direct, time-limited query (the job queue TRICERATOPS uses by default hung on a busy archive).

### Kepler-783, 11.146 days

| | Result |
|---|---|
| False-positive probability (FPP) | 7.4% ± 0.4% over 5 runs |
| Part owed to known nearby stars (NFPP) | 0.10% ± 0.01% |
| Usual thresholds | validated: FPP < 1.5% and NFPP < 0.1%; likely planet: FPP < 50% and NFPP < 0.1% |
| Class by those thresholds | **not validated**: the FPP is above 1.5%, and the NFPP sits on the 0.1% line (four of five runs just above it) |
| Where the probability goes | planet on the target 72%; planet on the target, which has an unseen bound companion 21%; planet on an unseen bound companion 7.3%; eclipsing-binary scenarios together under 0.1% |
| With the multi-planet factor of 50 (Lissauer et al. 2012) | FPP 0.15%; the NFPP is unchanged |
| Timing of the candidate itself | not measurable: each transit stands 1.5 times above the noise |
| Timing of Kepler-783 c | 127 transits timed, 11.1 minutes of scatter, no wave (best fit 5 minutes, 73% chance of noise) |

Nearly all of the 7.4% is one scenario: a planet, but orbiting an unseen companion star bound to the target. No high-resolution imaging was used, and imaging is what rules that scenario out. Eclipsing binaries are essentially excluded. The flat timing of planet c neither supports nor counts against the candidate: at a period ratio of 1.58 the expected pull is below what 11-minute timing can show.
