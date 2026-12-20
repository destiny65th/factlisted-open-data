# Factlisted open data

Open data published by [Factlisted](https://factlisted.com/): checked facts about local businesses in 33 countries, and our research on how many local businesses publish their prices online.

Listing on Factlisted is free, and no business can pay to be listed or to move up. Methodology: https://factlisted.com/methodology/

## Files

| File | What it is |
|---|---|
| `price_transparency_25_countries_2026-12-17.csv` | Main study: 1,740 randomly sampled local business websites in 25 countries; 331 (19%, 95% interval 17–21%) showed at least one price of their own. Read 17 December 2026. A lower bound. Report: https://factlisted.com/reports/local-business-price-transparency-2026/ |
| `price_transparency_by_country_2026-12.csv` | Country study: 300 random local business websites per country in 28 countries, read 17–19 December 2026, with 95% intervals. Close figures may not differ in a meaningful way. |
| `checked_businesses_europe_2026-12-20.csv`, `checked_businesses_rest_of_world_2026-12-20.csv` | The businesses shown on Factlisted's lists (up to 5 per city and sector): name, website, phone, postcode, date the facts were read, the company or licence number the business states, and a published price where two independent readings agreed and a second visit confirmed it. |

## Column notes (checked businesses)

- `country_set`: country code; `ch_fr`, `be_fr`, `ca_fr` are the French-language sets of those countries.
- `company_or_licence_number`: as stated on the business's own website. Where an official register could be read, Factlisted pages say whether the number was found on it.
- `price_*`: empty means the business did not publish a price on the pages we read. `price_is_from` = the price was written as "from".

## Licence and citation

Factlisted's own tables are licensed **CC BY 4.0** (see `LICENSE`). Please cite: *Factlisted (2026), factlisted.com*, with the file name and date. Business names, websites and prices belong to the businesses themselves.

Corrections: corrections@factlisted.com · Press: press@factlisted.com

Published by Roys Branded Bargain FZ-LLC (RAKEZ, United Arab Emirates).
