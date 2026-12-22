# NSW pokies venue losses — modelled estimates

**Live:** https://k-dhingra.github.io/nsw-pokies-venue-losses/

$9.7 billion was lost on pokies in NSW in one year. The government doesn't
publish how much was lost at each venue, so I modelled it. Browse/search
each venue at the live link above; downloadable estimates are in
`venue_estimates_annual.csv`.

## How it was built

NSW publishes totals by LGA and rankings for every venue — by total profit
and by profit per machine — but no venue dollars. Victoria publishes the
dollars. I used Victoria's venue-level distribution as a starting shape,
calibrated it to NSW's own published totals and rankings, and rescaled so
every LGA matches its published total exactly. The estimates reproduce
NSW's published venue rankings to within a handful of places (median rank
miss 6–7 places for clubs, 4 for hotels).

Checked on Victoria: hiding its venue dollars and reconstructing them from
rankings, machines and LGA totals, median error was 1.0% (even-per-machine:
20.0%). That is reconstruction, not forecasting — NSW venue dollars carry
wider intervals, widest for the mega-clubs.

## Caveats

Venue figures are modelled estimates with intervals, not published figures.
LGA and state totals are the government's own. Takings include visitors —
this is where money was lost, not what local residents lost. Clubs
Sep 2025–Aug 2026, hotels Oct 2025–Sep 2026.

## Sources

Liquor & Gaming NSW quarterly reports and premises list; Victorian Gambling
and Casino Control Commission venue expenditure; ABS ERP 2025 and Census
2021 (CC BY 4.0); basemap Overture/OSM.

If gambling is causing harm, help is available: GambleAware 1800 858 858.
