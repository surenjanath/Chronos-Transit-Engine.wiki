# The System View

Every finished run and every investigated signal has a view of the whole planetary system, modelled on NASA's Eyes on Exoplanets: a dark window onto the star, its planets' orbits, and the planets going round.

## What it shows

| Element | Meaning |
|---|---|
| Star | Coloured by its temperature (orange for cool dwarfs, yellow-white for Sun-like stars, blue-white for hot ones) |
| Solid orbit | A confirmed planet in the NASA Exoplanet Archive |
| Dashed orbit | A candidate: one in NASA's list, or one this engine found (drawn in orange) |
| Ringed planet | The body selected; by default, the signal the run is about |
| "You are N light-years from Earth" | The host's distance from the archive |
| Side panel | Size against Earth and its size class, distance from the star in AU and kilometres, length of its year, temperature, mass when measured, where it sits against the habitable zone, and whether its position today is known |

Orbit sizes are to scale with each other. Planet discs are enlarged, or they would be invisible.

## Controls

- **Planet / System / Star.** System shows the orbits. Planet puts the selected planet beside Earth and Neptune (or Jupiter, for large ones), to scale. Star puts the host beside the Sun, to scale and in its own colour.
- **Habitable zone.** Shades the ring where a planet could keep liquid water: from 1.107 to 0.356 of Earth's sunlight (Kopparapu et al. 2013, runaway greenhouse to maximum greenhouse). The view zooms out to fit it.
- **Compare to our Solar System.** Adds the orbits of Mercury, Venus and Earth at the same scale.
- **Rate.** Days per second, from 15 minutes to 50 days.
- Click a planet's label, or the star's, to select it.

## Where the numbers come from

- **Confirmed planets**: period, orbit size, radius, mass, temperature, transit time and period uncertainty from the archive's Planetary Systems table (the same data as the Map).
- **NASA candidates**: period and radius from the Objects of Interest; orbit size from Kepler's third law with the star's mass.
- **This engine's candidate**: period, radius and orbit size measured by the run; transit time from the run.
- **Temperature**, when the archive gives none: equilibrium temperature for the albedo the run assumes (0.3).
- **Size class**: under 1.25 Earth radii terrestrial, under 2 super-Earth, under 6 Neptune-like, otherwise gas giant.

## Position today

Phase 0 is a transit: the planet in front of the star, towards us (the bottom of each orbit as drawn). A planet is placed where it is today only when its last measured transit and its period uncertainty put the accumulated drift under a twentieth of an orbit. For others the panel says "not known" and the planet is started from its last measured transit, which is correct for the Kepler years but not for today.

A link can open the view in a given state: `#system=planet`, `#system=star`, `#system=hz,sol`.

The printed report carries one still frame of the system and a table of every body in it.

## On the Map

The Map page has the same view for every planetary system in the archive. Select a star on the map, use "Show on map" in either table, or type a star or planet name in the search box: the system opens above the map, and a planet found by name is the one selected. "Where it is on the map" scrolls down to the star's place in the Galaxy; "Close" clears the selection.

What differs from a run's view:

- Every planet shown is a confirmed one from the archive; there is no engine candidate.
- A planet with a measured year but no measured orbit size, or the other way round, has the missing one worked out from Kepler's third law and the star's mass, and the panel says so. A planet with neither is not drawn and is named under the view.
- A star with no measured temperature and radius (a pulsar, for instance) has no habitable zone and is drawn pale.
- Planet masses of a hundred Earths or more are given in Jupiters.

## The clock

The Rate slider is paced to the system: at its middle, the innermost planet goes round in eight seconds, whether its year is eighteen hours or fifty-seven years. The readout says how much time passes per second.
