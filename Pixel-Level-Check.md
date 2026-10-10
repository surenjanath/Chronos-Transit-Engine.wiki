# Pixel-level check

## The problem

Kepler's pixels are four arcseconds across and its apertures hold several of them. A faint eclipsing binary a
few pixels from the target dims the total light in the aperture slightly, on a perfect schedule. In the light
curve that is indistinguishable from a small planet crossing the target. It is the most common impostor.

## The idea

During a real transit, light is lost at the position of the target star. During a neighbour's eclipse, light is
lost at the position of the neighbour. So take a picture out of transit, take a picture in transit, and
subtract. The difference is a picture of where the light went missing.

## What Chronos does

For each Kepler star it reads the target pixel files for quarters 3 to 10 from MAST. For each quarter:

1. Average the frames taken in transit, and the frames taken just before and after each transit.
2. Subtract: out-of-transit minus in-transit. This is the **difference image**.
3. Find the flux-weighted centre of the difference image, and the centre of the star out of transit.
4. Record the offset between them, and how far the brightest difference pixel is from the star.

Across quarters the offsets are combined, weighted by how well each was measured, and their scatter from quarter
to quarter gives the significance.

Four numbers go to the classifier:

| | |
|---|---|
| Offset | Distance between where light was lost and where the star is, in pixels |
| Significance | That offset against its quarter-to-quarter scatter |
| Peak distance | Distance of the brightest difference pixel from the star |
| Quarters | How many quarters could be measured |

A detail that mattered: the centre of the difference image is computed from signed pixel values. Clipping
negative pixels to zero, which looks harmless, biases the centre towards the middle of the stamp.

## Does it help?

On a pilot of 298 stars the pixel offset alone separated planets from false positives better than the
light-curve centroid, and the two disagreed usefully: each caught false positives the other missed.

In the full model, by cross-validation on training stars:

| | Without pixels | With pixels |
|---|---|---|
| AUC | 0.9955 | 0.9961 |
| Planets called planets | 96.5% | 97.1% |
| Planets confident enough for the queue | 90.6% | 92.7% |

On held-out stars it lifted confirmed planets called from 327 to 330 of 331.

## In a live run

For a Kepler target the pixel files are fetched during the run (up to 90 seconds). If they cannot be fetched,
the four values are left missing and the classifier carries on without them. TESS and K2 targets have no pixel
check yet.

## What it is not

A full difference-image analysis fits the telescope's point-spread function and compares the result against a
catalogue of neighbouring stars (Bryson et al. 2013). This is a reduced version: a centroid, eight of seventeen
quarters, no catalogue. It will do less well in crowded fields.
