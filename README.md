# WhatFliesWhere airport data

A dataset of 3,095 airports worldwide with IATA and ICAO airport codes, latitude and longitude, and each airport's destinations, airlines and weekly flights. Counted from the flights airlines have on sale, for Nov 26-Dec 2, 2026. Free to use with credit under CC BY 4.0.

- Home: https://whatflieswhere.com/data
- DOI: https://doi.org/10.5281/zenodo.24569009 (this version, 2026.11)
- File: `airports.csv`, 3,095 rows, UTF-8
- License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit WhatFliesWhere and link to https://whatflieswhere.com/data.

## Columns

| Column | What it holds |
|---|---|
| `iata` | The airport's IATA code. |
| `icao` | Its ICAO code. |
| `name` | Its name. |
| `city` | The town or city it serves. |
| `country_code` | Its country, as a two-letter ISO 3166-1 code. |
| `latitude` | Latitude, in decimal degrees. |
| `longitude` | Longitude, in decimal degrees. |
| `nonstop_destinations` | Airports it flies to without a stop: flying now, or starting or resuming later. |
| `through_only_destinations` | Airports reached from it only on a flight that stops on the way, on the same plane. |
| `countries_served` | Countries of its nonstop destinations, its own included. |
| `airlines` | Airlines flying its nonstop routes. |
| `weekly_departures` | Nonstop flights leaving it in the seven days from as_of. |
| `seasonal_destinations` | Nonstop destinations not flown all through the schedules checked: seasonal routes, and routes that start or end in that time. |
| `longest_route_km` | Great-circle distance of its longest nonstop route, in kilometers. |
| `as_of` | The day the counts are for, the first of the seven days weekly_departures counts. |
| `page` | Its page on WhatFliesWhere, which lists every destination with its airlines, days and times. |

## How it's counted

The counts come from the flights airlines have on sale: which days each route flies over the coming months, and each flight's times. They count the way each airport's page on WhatFliesWhere does: a route that starts or resumes later is in `nonstop_destinations`, and a route between seasons is not. A flight that stops on the way without a change of plane is counted apart, in `through_only_destinations`, when nothing flies there without a stop.

A route counts only once a check of its schedule has confirmed it. Airport pages also list routes not confirmed yet, so a page can show more destinations than its row here. Those are 2.5% of the routes the pages list, most of them in Russia and China.

## Not in the file

Which airports each one flies to, the airlines' names, flight times and fares. Each airport's page lists its destinations with their airlines, days and times.

## About WhatFliesWhere

WhatFliesWhere shows the flights from every airport, with their airlines, days, times and aircraft: https://whatflieswhere.com. AI assistants can read the same schedules from its MCP server: https://mcp.whatflieswhere.com/mcp

## Contact

To report a wrong count or ask about the data, email hello@whatflieswhere.com.

## Cite

WhatFliesWhere (2026). Airport data, as of Nov 26, 2026. Version 2026.11. https://doi.org/10.5281/zenodo.24569009

## Changes

- 2026-11: First release.
