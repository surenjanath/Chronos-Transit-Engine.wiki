# Chronos Transit Engine

Chronos finds planets in starlight. It takes a star's brightness over time from NASA's Kepler, K2 or TESS
missions, searches it for the small regular dips a planet makes when it crosses its star, measures the planet,
and decides whether the dip is a planet, an eclipsing binary star, or noise.

On 1,515 Kepler stars it was never trained on, it tells planets from everything else with an AUC of 0.997,
calls 330 of 331 NASA-confirmed planets a planet, and keeps 1,087 of 1,094 other signals out of its
high-confidence queue. The [paper](https://github.com/surenjanath/Chronos-Transit-Engine/blob/main/docs/paper.md)
has the full measurement.

## Start here

| If you want to… | Read |
|---|---|
| Understand the whole path from light curve to verdict | [[How It Works]] |
| Know how the planet / binary / noise decision is made | [[The Classifier]] |
| See every number the classifier looks at, and why | [[Measurements]] |
| Understand the check on Kepler's raw pixels | [[Pixel Level Check]] |
| Know what it was trained on and how the test was kept fair | [[Data and Training]] |
| See the measured accuracy and what limits it | [[Results]] |
| Know how it looks for a second or third planet, and how that was tested | [[Searching for More Planets]] |
| Get a verdict from a few numbers, with no light curve | [[Signal Check]] |
| Use the trained model, or build on it | [[The Trained Model]] |
| Install it and run the commands | [[Running It]] |
| Trust a result: audit trail and self-tests | [[Audit Log and Verification]] |
| Use the map of planetary systems | [[The Map]] |
| Know what it cannot do | [[Limits and FAQ]] |
| Know whether it has found anything NASA has not | [[Where the Engine and NASA Disagree]] |
| See what changed and what was tried and dropped | [[What Changed]] |
| Look up a term | [[Glossary]] |

## The idea in one picture

```
 light curve ──► clean ──► search for a repeating dip ──► fold on the period
                                                             │
                 ┌───────────────────────────────────────────┤
                 ▼                                           ▼
        five neural networks                      57 measurements
        look at the dip's shape                   (odd/even, secondary eclipse,
                 │                                 centroid, pixels, star, …)
                 └──────────────┬────────────────────────────┘
                                ▼
                        boosted trees weigh it all
                                ▼
              P(planet)   P(eclipsing binary)   P(noise)
                                ▼
        vetting queue (P ≥ 0.9) · manual review · false-positive suspect
```

## The trained model

The trained model ships with the repository and is installed on first start: clone, run `./run.sh`, and it
classifies with the full model straight away. See [[The Trained Model]]. Code and model are under the MIT licence.
