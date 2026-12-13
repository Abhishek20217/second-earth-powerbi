# Second Earth: Where Should the Telescope Look First?

Power BI report built for the Power BI Dataviz World Championships 2027, Preliminary Round 2.

Contest entry: https://community.fabric.microsoft.com/discussions/pbi_contestsgallery/second-earth-where-should-the-telescope-look-first/5466948

![The Shortlist](world-championship-entry/screenshots/02-shortlist.png)

## The question
Which confirmed exoplanets are the most promising Earth-like candidates, and how much does that ranking depend on the assumptions behind it?

## What the report shows
- NASA Exoplanet Archive snapshot (15 November 2026): 6,470 confirmed planets around 4,862 stars
- 188 orbit inside their star's habitable zone; 21 of those are rocky-sized (0.5 to 1.6 times Earth's radius); 18 remain after excluding disputed planets
- None of the 18 orbits a Sun-like star (5,300 to 6,000 K); all orbit cooler stars
- 78 rocky-sized planets cannot be assessed because their habitable-zone status is unknown

## Design decisions
- Score = similarity to Earth + strength of evidence + distance reach (default weights 35 / 35 / 30), adjustable by the viewer
- Ranking tested across 15 weightings; each planet shows its rank range and how often it makes the top five
- Measured values score highest on evidence; estimates and limits score less; missing values score zero
- Distance reach falls to zero at 1,000 parsecs (about 3,260 light-years)
- Planets with unknown zone status are listed separately, not guessed into the zone
- Disputed planets are excluded by default; a toggle on The Shortlist brings them back

## Pages
- The Census: what has been found, how, and when
- The Shortlist: ranked candidates with adjustable weights and radius limit
- Planet Dossier: drill-through page explaining one planet's score
- Method: filtering steps, data completeness and missing-data rules

## Model
Star schema: FactPlanet (6,470 rows), DimStar (4,862), DimDiscovery (139), DimYear (35), plus a disconnected RefSolarSystem table (8). Measures are in world-championship-entry/model/measures.tmdl; the full model definition (tables, calculated columns, calculated tables, relationships) is in full-model.tmdl.

## Screenshots
![Census](world-championship-entry/screenshots/01-census.png)
![Drill-through](world-championship-entry/screenshots/05-drillthrough.png)
![Planet Dossier](world-championship-entry/screenshots/03-dossier.png)
![Method](world-championship-entry/screenshots/04-method.png)

## Limitations
This ranks what the data supports. It is not a claim that any planet is habitable: atmosphere and surface conditions are not in the dataset.

## How to open
Download world-championship-entry/SecondEarth_Abhishek_Ramprasad.pbix and open it in Power BI Desktop.

## Versions
- world-championship-entry/: the report as submitted, unchanged
- portfolio-version/: redesigned post-contest version (coming soon)

Data: NASA Exoplanet Archive.
