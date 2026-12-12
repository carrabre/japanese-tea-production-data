# Japanese Tea Production Data (MAFF)

Japan's green tea output by prefecture, compiled from the Ministry of Agriculture, Forestry and Fisheries (MAFF) Crop Statistics (作物統計) published on [e-Stat](https://www.e-stat.go.jp/).

- **National aracha output, 1926–2025** (100 years)
- **Prefecture-level aracha output, first-flush output, plucked area and cultivated area, 2015–2025**
- Each row links to the exact e-Stat source table it came from

Interactive charts, methodology and key findings: **https://www.prefecturestea.com/data/japanese-tea-production**

## Files

| File | Contents |
| --- | --- |
| [`data/japanese-tea-production.csv`](data/japanese-tea-production.csv) | One row per year × scope (`national` or `prefecture`) |
| [`data/japanese-tea-production.json`](data/japanese-tea-production.json) | Same data, plus units, notes and attribution |

### CSV columns

| Column | Meaning |
| --- | --- |
| `year` | Crop year |
| `scope` | `national` or `prefecture` |
| `prefecture`, `prefecture_ja` | Prefecture name in English and Japanese (`Japan` / `全国` for national rows) |
| `aracha_tonnes` | Aracha (crude, unrefined tea) output in tonnes |
| `first_flush_aracha_tonnes` | First-flush (ichibancha) aracha in tonnes |
| `plucked_area_ha` | Hectares actually plucked (摘採実面積) |
| `cultivated_area_ha` | Hectares of tea fields (栽培面積) |
| `share_of_national_aracha_pct` | Prefecture share of the national aracha figure, calculated by us |
| `source_url` | e-Stat download for the source table |

## Notes on the data

- In main-prefecture survey years, the national aracha total is a MAFF estimate; 2020 was an all-prefecture survey year.
- The set of surveyed prefectures changes over time. A missing prefecture-year means it was not surveyed, not that production was zero.
- Long-run national figures exclude Okinawa from 1944 to 1973 and include Amami Oshima from 1955, per MAFF table notes.
- Shares and percentage changes are our calculations from the MAFF figures.

## License and attribution

Source: 「作物統計」(農林水産省 / Ministry of Agriculture, Forestry and Fisheries of Japan), processed and compiled by [Prefectures](https://www.prefecturestea.com). Licensed under the [Public Data License 1.0 (PDL1.0)](https://www.digital.go.jp/resources/open_data/public_data_license_v1.0), which is compatible with CC BY 4.0.

If you use this data, please credit MAFF as the source and link to https://www.prefecturestea.com/data/japanese-tea-production.

Corrections are welcome via issues.
