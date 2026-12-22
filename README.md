# Factlisted open data

Open data published by [Factlisted](https://factlisted.com/): checked facts about local businesses in 33 countries, and our research on how many local businesses publish their prices online.

Listing on Factlisted is free, and no business can pay to be listed or to move up. Methodology: https://factlisted.com/methodology/

## Files

| File | What it is |
|---|---|
| `price_transparency_25_countries_2026-12-17.csv` | Main study: 1,740 randomly sampled local business websites in 25 countries; 331 (19%, 95% interval 17–21%) showed at least one price of their own. Read 17 December 2026. A lower bound. Country rows are given only for the 11 countries with at least 80 websites in this sample; the other 14 are in the total, and every country has its own 300-site figure in the country study. Report: https://factlisted.com/reports/local-business-price-transparency-2026/ |
| `price_transparency_by_country_2026-12.csv` | Country study: 300 random local business websites per country in 28 countries, read 17–19 December 2026, with 95% intervals. Close figures may not differ in a meaningful way. |
| `checked_businesses_europe_2026-12-20.csv`, `checked_businesses_rest_of_world_2026-12-20.csv` | 33,441 businesses shown on Factlisted's lists in 33 countries (up to 5 per city and sector): name, website, the Factlisted page that lists it, date the facts were read, the company or licence number the business states, and a published price where two independent readings agreed and a second visit confirmed it. |

## Column notes (checked businesses)

- `country_set`: country code; `ch_fr`, `be_fr`, `ca_fr` are the French-language sets of those countries.
- `factlisted_url`: the list page where the business appears, with its phone, sources and the date each fact was read.
- `company_or_licence_number`: as stated on the business's own website. Where an official register could be read, Factlisted pages say whether the number was found on it.
- `price_*`: empty means the business did not publish a price on the pages we read. `price_is_from` = the price was written as "from".

## What is and is not in this file

Phone numbers and postcodes are not included. Many listed businesses are sole traders, so their contact details stay on the Factlisted page (with its source and date) rather than in a bulk file. Opening hours, languages and other facts are also on the page.

## What is left out for licence reasons

The letting-agent lists for Gent and Leuven (Belgium, 10 businesses) are not in this file: their candidates were first found through OpenStreetMap, whose licence (ODbL) does not allow republishing under CC BY. They stay on factlisted.com. Every other row was found through the sources in `SOURCES.md` and checked on the business's own website.

## Sources

See `SOURCES.md`: where candidate businesses were found, and which data come from the businesses' own websites or from official registers.

## Earlier datasets (Zenodo DOIs)

- Dental prices, Madrid: https://doi.org/10.5281/zenodo.24950498
- Vet prices, UK: https://doi.org/10.5281/zenodo.24993400
- Funeral prices, UK: https://doi.org/10.5281/zenodo.25240367
- Solicitor prices, England and Wales: https://doi.org/10.5281/zenodo.25240567

## Updates

New dated files are added as lists are re-checked (about monthly); older files stay so citations keep working. Each update is a tagged release.

## Licence and citation

Factlisted's own tables are licensed **CC BY 4.0** (see `LICENSE`). Please cite: *Factlisted (2026), factlisted.com*, with the file name and date (`CITATION.cff` has the details; GitHub shows a "Cite this repository" button). Business names, websites and prices belong to the businesses themselves.

Corrections, or a business that wants its entry removed: corrections@factlisted.com · Press: press@factlisted.com

Published by Roys Branded Bargain FZ-LLC (RAKEZ, United Arab Emirates).

## Correction, 22 December 2026
The two checked-business files were corrected to match factlisted.com after the 22 December 2026 re-check: 7,684 rows of businesses that are no longer listed were removed (outside the city, wrong trade, same owner twice, or under two checked facts), 135 names were corrected to the name on the business's own site, 36 prices that were not prices were cleared, and one personal tax number was removed. File names are unchanged.
