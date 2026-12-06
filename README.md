# Podcast hosting prices and price changes, 2023 to 2026

Every plan and price for 12 podcast hosts plus Spotify for Creators, read off each host's own pricing
page. Also 21 verified price and plan changes since January 2023, each linked to Internet Archive
copies of the host's pricing page from before and after the change, so you can check any of them in
two clicks.

Maintained by [Podcast Host Lab](https://podcasthostlab.com/podcast-hosting-price-tracker/). The live
tracker is re-checked on the first of every month. There are no affiliate links in these files.

Archived on Zenodo: [doi.org/10.5281/zenodo.24250327](https://doi.org/10.5281/zenodo.24250327) (always
points to the newest version).

Hosts covered: Acast, Blubrry, Buzzsprout, Captivate, Castos, Libsyn, Podbean, RSS.com, Riverside,
Simplecast, Spreaker, Transistor, and Spotify for Creators.

## Files

| File | What's in it |
|---|---|
| `podcast-hosting-prices.csv` | 44 plans across the 13 services: month-to-month price, annual price per month, upload limit, number of shows, video support, and the pricing page each row came from |
| `podcast-hosting-price-changes.csv` | 21 verified price and plan changes, newest first, with the old and new prices and links to Internet Archive copies on either side |
| `castos-libsyn-price-history.png` | Chart of two entry-plan price stories: Castos going from $19 to $29 a month in November 2023 and back by April 2024, and Libsyn's 3-hour plan going from $7 to $12 in December 2025 |

## What changed in version 2026.12

No plan's price went up or down since version 2026.11. Three things did change:

- Transistor raised the allowances on all three plans in November 2026, at the same prices: 40,000,
  200,000 and 400,000 downloads a month, up from 20,000, 100,000 and 250,000. Its rows in the prices
  file now show the new allowances, and the change is in the changes file with a copy from either side.
- Blubrry's pricing page stopped showing annual prices, so the annual column is now blank on its plans.
  The monthly prices are the same. This is the newest row in the changes file.
- The Buzzsprout change from October 2026 now has its "after" Internet Archive copy.

## Columns

**podcast-hosting-prices.csv**

| Column | Meaning |
|---|---|
| `check_date` | The date the row was last read off the host's pricing page and written down. 2026-09-24 is the first full read. A later date means the host changed its pricing page and all of its rows were read again. See "How the prices are checked" |
| `host` | The hosting service |
| `plan` | The plan name as the host writes it |
| `monthly_billed_usd` | Price in US dollars a month when billed month to month. 0 means a free plan |
| `annual_billed_per_month_usd` | Price in US dollars a month when billed yearly. Blank means the host's pricing page shows no annual price |
| `upload_limit` | The plan's upload, storage, or download allowance, as the host states it |
| `shows` | Number of podcasts the plan allows. Blank means the pricing page doesn't say |
| `video` | Whether the plan hosts video: yes, no, or blank if the pricing page doesn't say |
| `source_url` | The pricing page the row was read from |

**podcast-hosting-price-changes.csv**

| Column | Meaning |
|---|---|
| `first_seen` | The earliest date the new price was seen, from an Internet Archive copy or from our own check |
| `host` | The hosting service |
| `plan` | The plan or plans that changed |
| `summary` | One sentence describing the change |
| `before` | The price or terms before the change |
| `after` | The price or terms after the change |
| `archive_snapshot_before` | Internet Archive copy of the pricing page before the change |
| `archive_snapshot_after` | Internet Archive copy after the change. Blank when the Internet Archive hasn't saved the page since |

## How the prices are checked

Each price is read off the host's own pricing page, with the monthly and annual switch checked both
ways. The first full read was on 2026-09-24, with corrections on 2026-09-25 and 2026-10-25. The tracker
is re-checked on the first of every month, and for this version every pricing page was read again on
2026-12-03. Prices are the list prices in US dollars as shown on each page.

Rows for Transistor and Blubrry carry the date 2026-12-03, because those two hosts changed their
pricing pages and their rows were read again. Every other row still carries 2026-09-24. Those pages
were read again on 2026-12-03 too, and their prices had not changed.

Past changes come from Internet Archive copies of each pricing page going back to January 2023. Each
change links the copies on either side of it. The newest one (Blubrry, December 2026) has only the
before copy in this release, because the Internet Archive had not saved that page again when it was
logged.

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
You can use, chart, and republish this data for any purpose. The only condition is credit: name
Podcast Host Lab and link to https://podcasthostlab.com/podcast-hosting-price-tracker/

## How to cite

Podcast Host Lab. (2026). *Podcast hosting prices and price changes, 2023 to 2026* (Version 2026.12)
[Data set]. Zenodo. https://doi.org/10.5281/zenodo.24250327

## Corrections

Spotted a price that has changed? Email hello@podcasthostlab.com and we'll check it and update the data.
