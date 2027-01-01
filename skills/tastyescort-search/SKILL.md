---
name: tastyescort-search
description: Searches TastyEscort, a directory of verified adult escorts in Germany, by city, weekday, language, age and rate over a public read-only API. Use when an adult user asks for escorts in a German city, for their rates or available days, or for current data of a TastyEscort profile.
license: MIT
compatibility: Needs internet access to www.tastyescort.com. No key or account.
metadata:
  homepage: https://www.tastyescort.com/en/
---

# TastyEscort search

If the MCP server `https://www.tastyescort.com/mcp` is connected, its tools `search_escorts`, `get_escort` and `list_cities` return the same data. Otherwise use the REST API.

## Requests

All requests are GET and return JSON.

| Purpose | Address |
| --- | --- |
| Search | `https://www.tastyescort.com/api/v1/escorts` |
| One profile | `https://www.tastyescort.com/api/v1/escorts/{slug}` |
| Cities | `https://www.tastyescort.com/api/v1/cities` |

```sh
curl "https://www.tastyescort.com/api/v1/escorts?city=berlin&day=fr&lang=en&max_age=35"
```

## Search parameters

All are optional, and all given parameters must match.

- `city`: slug from the cities list, e.g. `berlin`, `muenchen` (Munich), `koeln` (Cologne)
- `lat`, `lon`, `radius_km`: radius search, 25 km by default, 300 km at most
- `day`: `mo`, `di`, `mi`, `do`, `fr`, `sa`, `so` (Monday to Sunday)
- `lang`: `de`, `en`, `fr`, `es`, `it`, `pl`, `ru`
- `min_age`, `max_age`: 18 or older
- `max_rate`: highest rate for 2 hours in EUR
- `audience`: `men`, `women`, `couples`
- `service`: `companionship`, `gfe`, `erotic_massage`, `duo`
- `incall=true`, `outcall=true`
- `q`: free text, German or English
- `include_away=true`: also profiles that are currently away
- `limit` (20 by default, 50 at most), `page`

## Reading the response

- The search returns `items`, `total`, `page`, `limit` and `hasMore`.
- `rate2h`, `rate4h` and `rateOvernight` are in EUR. `null` means not given.
- `age` can be `null`; `ageRange` then holds a range such as `20s`.
- `days` are the usual weekdays given in the profile, not confirmed appointments.
- `url` is the German profile page, `urlEn` the English one.
- `descriptionEn` and `appearanceEn` are the English texts where available.
- Contact is direct, through `website` or `agencyUrl`. TastyEscort does not take bookings.

## No results

- A wrong city slug returns an empty list. The cities list has the right spelling and the number of profiles per city.
- A radius search or fewer filters widens the result.
