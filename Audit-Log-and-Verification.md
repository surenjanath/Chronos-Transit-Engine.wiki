# Audit log and verification

## The audit log

Every stage of every run writes one line of JSON: a timestamp, a level, the module, a message, and the numbers
that stage produced. For a run you can read back the number of points rejected, the detrending window, the
periodogram peak, the fitted depth, each vetting measurement, both sets of probabilities and the disposition.

Each record carries a sequence number and a SHA-256 hash of itself chained to the hash of the record before it:

```
hash(n) = SHA-256( hash(n−1) + record n )
```

Change, remove or reorder any line and every hash after it stops matching. The run page has a button that
re-checks the chain. Records are checked against the schema before they are written; an invalid record stops
the run rather than entering the log.

When two processes write the same log, each takes a lock on the file and picks up the chain from the last line
on disk, so the chain cannot fork.

## The acceptance checks

`python manage.py verify`, or the Validation page.

| Check | Limit | Measured |
|---|---|---|
| Period recovered | error below 1 part in 10,000 | 4.6 × 10⁻⁵ over 12 targets |
| Transit depth | within 5% | 3.25% over 8 injections |
| Planet radius | within 10% | 3.78% |
| Classifier | AUC ≥ 0.96, PR-AUC ≥ 0.88 on real held-out stars | 0.997, 0.993 |
| Log integrity | every record valid, every chain intact | |
| Physics sanity | textbook cases | 3 of 3 |
| Golden targets | known planets must come out right | 12 of 12 |
| Injection and recovery | 98% at S/N ≥ 10; 4% below 4.5 | |

**Golden targets** are real, well-known systems run end to end from archive photometry: WASP-12 b from TESS,
Kepler planets, and six of TRAPPIST-1's seven planets. They guard against a change that improves an average
while breaking a case everyone knows.

## Blind benchmark

`python manage.py benchmark` gives the pipeline only the photometry of held-out stars. It must find the period,
measure the signal and classify it, and is then scored against the labels. This tests the whole chain; the
classifier's own scores start from a known period and so test only the last step.

## Champion and challenger

When automation retrains, the new model replaces the current one only if it scores no worse on the fixed
held-out stars. Every training run is recorded with its scores.
