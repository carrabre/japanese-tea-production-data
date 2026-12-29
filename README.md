# Japanese Tea Production, Matcha Leaf & Export Data (1926–2026)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/carrabre/japanese-tea-production-data/blob/main/notebooks/japanese_tea_100_years.ipynb) [![Release v2026.12.17](https://img.shields.io/github/v/release/carrabre/japanese-tea-production-data?color=275d3b)](https://github.com/carrabre/japanese-tea-production-data/releases/latest)

Official Japanese green tea production, matcha-leaf (tencha) output, Kyoto auction price ratios, and monthly powdered green tea exports — compiled into clean, documented English/Japanese CSV & JSON files with row-level source URLs.

- **100 years of national aracha output & tea farmland (1926–2025)** from Japan's Ministry of Agriculture, Forestry and Fisheries (MAFF) Crop Statistics (作物統計) on [e-Stat](https://www.e-stat.go.jp/)
- **Prefecture-level annual production, first-flush output, plucked area & cultivated area (2015–2025)** — capturing **Kagoshima overtaking Shizuoka** as Japan's #1 producer (`30,000 t` vs `24,100 t` in 2025)
- **Five-prefecture preliminary 2026 first-flush (ichibancha) & 2026 tea area comparisons** (kept separate from finalized annual tables)
- **Japan surveyed tencha (raw matcha leaf) output (2008–2025)** — quadrupled from `1,452 t` to `6,278 t`, with Kagoshima (`2,670 t`) now ahead of Kyoto (`989 t`) and Shizuoka (`875 t`) combined
- **49-year Kyoto first-harvest tencha-to-sencha auction price ratio (1977–2025)** — hit a record `5.20×` in 2025 (`¥17,124/kg` vs `¥3,294/kg`)
- **Monthly powdered & other green tea exports (Jan–Oct 2025 vs 2026)** — weight `+7.5%` (`6,889 t → 7,403 t`) vs value `+72.6%` (`¥44.6B → ¥77.0B`)

**Interactive explorer, methodology & live tables:** [prefecturestea.com/data/japanese-tea-production](https://www.prefecturestea.com/data/japanese-tea-production)  
**Pre-verified 100-year analysis notebook:** [`notebooks/japanese_tea_100_years.ipynb`](notebooks/japanese_tea_100_years.ipynb) ([Open in Colab](https://colab.research.google.com/github/carrabre/japanese-tea-production-data/blob/main/notebooks/japanese_tea_100_years.ipynb)) · **Quick exploration notebook:** [`notebooks/explore_japanese_tea_data.ipynb`](notebooks/explore_japanese_tea_data.ipynb)  
**Practice reading Japanese tea labels:** [prefecturestea.com/japanese-tea-label-quiz](https://www.prefecturestea.com/japanese-tea-label-quiz) · **Frictionless Data descriptor:** [`datapackage.json`](datapackage.json)  
**Monthly Ministry of Finance matcha export price index (HS `0902.10.000`):** [prefecturestea.com/matcha-price-per-kg](https://www.prefecturestea.com/matcha-price-per-kg) · [October 2026 monthly report](https://www.prefecturestea.com/matcha-price-per-kg/october-2026) · [Interactive matcha tin price checker](https://www.prefecturestea.com/matcha-price-checker) · [2026 Matcha Price Shock data story](https://www.prefecturestea.com/stories/matcha-price-shock-2026)  
**All 19 tea prefectures grouped by region, with cultivars and harvest timing:** [prefecturestea.com/japanese-tea-regions](https://www.prefecturestea.com/japanese-tea-regions) · **Matcha guide with the 2025 tencha survey figures:** [prefecturestea.com/japanese-matcha-guide](https://www.prefecturestea.com/japanese-matcha-guide)

---

## Quickstart (DuckDB & Python)

Query directly from raw GitHub URLs with **DuckDB** (zero local download):

```sql
SELECT year, prefecture, aracha_tonnes, plucked_area_ha
FROM 'https://raw.githubusercontent.com/carrabre/japanese-tea-production-data/main/data/japanese-tea-production.csv'
WHERE scope = 'prefecture' AND prefecture IN ('Kagoshima', 'Shizuoka') AND year >= 2020
ORDER BY year DESC, aracha_tonnes DESC;
```

Or load with **pandas**:

```python
import pandas as pd
url = "https://raw.githubusercontent.com/carrabre/japanese-tea-production-data/main/data/monthly-powder-exports.csv"
df = pd.read_csv(url)
print(f"Weight YoY: {(df['2026_kg'].sum() / df['2025_kg'].sum() - 1) * 100:+.1f}%")
print(f"Value YoY:  {(df['2026_thousand_jpy'].sum() / df['2025_thousand_jpy'].sum() - 1) * 100:+.1f}%")
```

---

## Visual Highlights

![A Century of Japanese Green Tea (1926-2025): Shrinking Fields, and Kagoshima Overtaking Shizuoka](charts/01-kagoshima-overtakes-shizuoka-1926-2025.png)

![Japan's Powdered Green Tea Exports Grew 7.5% by Weight — and 72.6% by Value](charts/02-matcha-export-value-vs-weight-2025-2026.png)

![Japan's Matcha-Leaf Output Quadrupled — Kagoshima Beats Kyoto + Shizuoka Combined](charts/03-japan-tencha-boom-2008-2025.png)

**Press & briefing downloads (`v2026.12.17`, `CC-BY-4.0`):** [8-Slide 2026 Matcha Shortage Deck (PDF)](https://github.com/carrabre/japanese-tea-production-data/releases/download/v2026.12.17/2026-matcha-shortage-carousel.pdf) · [2026 Matcha Shortage Explainer Graphic (PNG)](https://github.com/carrabre/japanese-tea-production-data/releases/download/v2026.12.17/07-matcha-shortage-2026-explainer.png)

---

## Files Included

| File | Rows | Scope & Coverage |
| --- | ---: | --- |
| [`data/japanese-tea-production.csv`](data/japanese-tea-production.csv) | 269 | Finalized annual aracha, first-flush, plucked area & cultivated area: national `1926–2025` + prefectures `2015–2025` |
| [`data/japanese-tea-production.json`](data/japanese-tea-production.json) | — | Structured JSON bundle with units, notes, source links, and separate `firstFlush2026Preliminary` block |
| [`data/ichibancha-2026.csv`](data/ichibancha-2026.csv) | 5 | Separate preliminary 2026 vs 2025 first-flush (`ichibancha`) comparisons for Shizuoka, Kagoshima, Mie, Kyoto & Saitama |
| [`data/tea-cultivation-area.csv`](data/tea-cultivation-area.csv) | 48 | National + prefecture tea cultivation area (`ha`): 2020 full survey vs preliminary 2026 (`31,900 ha` national) |
| [`data/tencha-production.csv`](data/tencha-production.csv) | 17 | National surveyed tencha (raw matcha leaf) output in tonnes (`2008–2025`, industry federation surveys) |
| [`data/tencha-change.csv`](data/tencha-change.csv) | 8 | Prefecture-level tencha output comparison (`2024` vs `2025`) |
| [`data/kyoto-tencha-sencha-price-ratio.csv`](data/kyoto-tencha-sencha-price-ratio.csv) | 49 | Kyoto Prefecture first-harvest tencha ÷ sencha average price ratio (`1977–2025`, Table 3) |
| [`data/monthly-powder-exports.csv`](data/monthly-powder-exports.csv) | 10 | Monthly world powdered & other green tea exports (`Jan–Oct 2025` vs `2026`, kg & thousand JPY) |
| [`notebooks/japanese_tea_100_years.ipynb`](notebooks/japanese_tea_100_years.ipynb) | — | Pre-verified Colab/Jupyter notebook with embedded charts analyzing Kagoshima vs. Shizuoka (1926–2025), 2026 export shock, and Kyoto 49-year tencha/sencha price ratio |
| [`notebooks/explore_japanese_tea_data.ipynb`](notebooks/explore_japanese_tea_data.ipynb) | — | Compact starter notebook for quick data loading |
| [`datapackage.json`](datapackage.json) | — | Frictionless Tabular Data Package manifest (`v2026.12.17`) |

---

### Core CSV Columns (`data/japanese-tea-production.csv`)

| Column | Meaning |
| --- | --- |
| `year` | Crop year |
| `scope` | `national` or `prefecture` |
| `prefecture`, `prefecture_ja` | Prefecture name in English and Japanese (`Japan` / `全国` for national rows) |
| `aracha_tonnes` | Aracha (crude, unrefined tea) output in metric tonnes |
| `first_flush_aracha_tonnes` | First-flush (`ichibancha`) aracha in metric tonnes |
| `plucked_area_ha` | Hectares actually plucked (`摘採実面積`) |
| `cultivated_area_ha` | Hectares of tea fields (`栽培面積`) |
| `share_of_national_aracha_pct` | Prefecture share of the national aracha figure (calculated from MAFF values) |
| `source_url` | Direct e-Stat download URL for the production table |
| `cultivated_area_source_url` | Direct e-Stat download URL for the separate cultivated tea area table (added in `2026.12.16`) |

---

## Methodology & Data Notes

- **Annual vs. preliminary separation:** All 269 finalized annual rows in `data/japanese-tea-production.csv` remain separate from preliminary 2026 first-flush comparisons (`data/ichibancha-2026.csv`) and preliminary 2026 tea area (`data/tea-cultivation-area.csv`).
- **Survey coverage:** In main-prefecture survey years, the national aracha total is a MAFF estimate; `2020` was an all-prefecture survey year. A missing prefecture-year means the prefecture was not surveyed, not that output was zero.
- **Long-run national series:** Excludes Okinawa from `1944–1973` and includes Amami Oshima from `1955`, per MAFF table notes.
- **Powdered green tea customs scope:** Japan Customs HS `0902.10-100` and `0902.20-100` (`粉末状`) cover matcha alongside other powdered green teas; unit-value shifts reflect both price increases and product mix.
- **Derived metrics:** Shares, percentage changes, and price ratios are calculated from the official tables and are not official MAFF statistics.

---

## Related Open Tools & Companion Repositories (`CC-BY-4.0` Suite)

- **Daily Japan Tea Map Quiz (Guess Today's Mystery Tea Prefecture):** [prefecturestea.com/daily-japan-tea-map-quiz](https://www.prefecturestea.com/daily-japan-tea-map-quiz)
- **Caffeine Half-Life & Sleep Cutoff Calculator:** [prefecturestea.com/caffeine-half-life-calculator](https://www.prefecturestea.com/caffeine-half-life-calculator)
- **Daily Caffeine Higher or Lower — Zero-Kanji 5-Round Game:** [prefecturestea.com/daily-caffeine-quiz](https://www.prefecturestea.com/daily-caffeine-quiz)
- **All Free Japanese Tea Tools & Zero-Tracking Embeds:** [prefecturestea.com/japanese-tea-tools](https://www.prefecturestea.com/japanese-tea-tools)

| Repository | Format & Deliverables | Interactive Companion |
| :--- | :--- | :--- |
| **[`carrabre/japanese-tea-production-data`](https://github.com/carrabre/japanese-tea-production-data)** *(this repo)* | 100-year MAFF tea production, tencha output, Kyoto price ratios & export CSV/JSON + Colab notebook | [Data Explorer](https://www.prefecturestea.com/data/japanese-tea-production) · [Embed Charts](https://www.prefecturestea.com/embed/tea-production-chart) |
| **[`carrabre/japan-tea-regions-geo-data`](https://github.com/carrabre/japan-tea-regions-geo-data)** | 19 verified Japanese tea prefectures as RFC 7946 GeoJSON/CSV/JSON, 14-row Shincha harvest calendar & PNG/PDF atlas (`CC-BY-4.0`, [`v1.0.0`](https://github.com/carrabre/japan-tea-regions-geo-data/releases/tag/v1.0.0)) | [Interactive Tea Map](https://www.prefecturestea.com/japanese-tea-map) · [Daily Map Quiz](https://www.prefecturestea.com/daily-japan-tea-map-quiz) · [Embed Map](https://www.prefecturestea.com/embed/japan-tea-map) |
| **[`carrabre/caffeine-half-life-and-sleep-data`](https://github.com/carrabre/caffeine-half-life-and-sleep-data)** | EFSA 2h/4h/8h caffeine half-life decay matrix, 31-drink bedtime cutoff CSV/JSON, Python 3 CLI & PNG/PDF wall chart (`CC-BY-4.0`, [`v1.0.0`](https://github.com/carrabre/caffeine-half-life-and-sleep-data/releases/tag/v1.0.0)) | [Half-Life Calculator](https://www.prefecturestea.com/caffeine-half-life-calculator) · [Embed Half-Life](https://www.prefecturestea.com/embed/caffeine-half-life) |
| **[`carrabre/japanese-tea-brewing-and-caffeine-data`](https://github.com/carrabre/japanese-tea-brewing-and-caffeine-data)** | Verified brewing, caffeine, cultivar & matcha latte CSV/JSON + printable kitchen cheat-sheet PNG & PDF | [Brew Calculator](https://www.prefecturestea.com/japanese-tea-brew-calculator) · [Caffeine Calculator](https://www.prefecturestea.com/japanese-tea-caffeine-calculator) · [Embed Caffeine](https://www.prefecturestea.com/embed/caffeine-calculator) |
| **[`carrabre/japanese-tea-kanji-anki`](https://github.com/carrabre/japanese-tea-kanji-anki)** | 91-card Japanese tea label kanji Anki deck (`.apkg`) + CSV/TSV/JSON | [Label Quiz](https://www.prefecturestea.com/japanese-tea-label-quiz) · [Label Decoder](https://www.prefecturestea.com/japanese-tea-label-decoder) |
| **[`carrabre/japan-konbini-tea-pocket-guide`](https://github.com/carrabre/japan-konbini-tea-pocket-guide)** | 13 verified PET bottle teas JSON/CSV + `1080×1920` lock-screen PNG & printable pocket PDF | [Bottled Tea Guide](https://www.prefecturestea.com/learn/japanese-bottled-tea-guide) |
| **[`carrabre/coffee-to-matcha-21-day-taper`](https://github.com/carrabre/coffee-to-matcha-21-day-taper)** | Printable 21-day coffee-to-matcha taper tracker PDF, visual checklist & caffeine CSV | [Switch Planner](https://www.prefecturestea.com/coffee-to-matcha-switch-planner) · [Half-Life Calculator](https://www.prefecturestea.com/caffeine-half-life-calculator) |
| **[`carrabre/japanese-green-tea-cafe-operations-kit`](https://github.com/carrabre/japanese-green-tea-cafe-operations-kit)** | US wholesale Kyushu sencha spec (1 kg MOQ split 500 g each, tasting credit, 2-business-day CA dispatch), lb/kg yields, 1–5 gal cold-brew & FDA compliance (`CC-BY-4.0`) | [Wholesale Hub](https://www.prefecturestea.com/wholesale) · [Embed Calculator](https://www.prefecturestea.com/embed/wholesale-calculator) |
| **[`carrabre/prefectures-tea-mcp`](https://github.com/carrabre/prefectures-tea-mcp)** | Free zero-key MCP server, CLI & Agent Skill for caffeine half-life, brewing, kanji & MAFF stats (`MIT`) | [All Tools & Embeds](https://www.prefecturestea.com/japanese-tea-tools) · [`llms.txt`](https://www.prefecturestea.com/llms.txt) |

**Free Printables & Machine-Readable Index on Prefectures Tea:** [Printable Tea Charts](https://www.prefecturestea.com/printable-tea-charts) · [Printable Japan Maps](https://www.prefecturestea.com/printable-japan-map) · [Seamless Japanese Patterns](https://www.prefecturestea.com/japanese-patterns) · [All Interactive Tools](https://www.prefecturestea.com/japanese-tea-tools) · [MAFF Open Data Explorer](https://www.prefecturestea.com/data/japanese-tea-production) · [`llms.txt`](https://www.prefecturestea.com/llms.txt) · [`ai-catalog.json`](https://www.prefecturestea.com/.well-known/ai-catalog.json)

*Embeddable chart query options on [`/embed/tea-production-chart`](https://www.prefecturestea.com/embed/tea-production-chart): `?chart=kagoshima-shizuoka`, `?chart=matcha-exports`, `?chart=tencha-boom` (pure server-rendered SVG, zero cookies/analytics).*
---

## License & Citation

Original Japanese government statistics (MAFF `作物統計` via e-Stat, Kyoto Prefecture Tea Survey) are published under Japan's [Public Data License 1.0 (PDL 1.0)](https://www.digital.go.jp/resources/open_data/public_data_license_v1.0), which is compatible with **CC BY 4.0**. Trade tables are compiled from the [Japan Tea Export Promotion Council](https://nihon-cha.or.jp/export/reference/).

Processed and compiled by [Prefectures](https://www.prefecturestea.com). If you use this dataset or charts, please credit the original Japanese statistical agency and link to `https://www.prefecturestea.com/data/japanese-tea-production`.

```bibtex
@dataset{prefectures_japan_tea_production_2026,
  author    = {{Prefectures}},
  title     = {Japan Green Tea Production, Tencha Output, Kyoto Auction Ratios and Powdered Exports (1926--2026)},
  year      = {2026},
  version   = {2026.12.17},
  url       = {https://www.prefecturestea.com/data/japanese-tea-production},
  note      = {Compiled from MAFF Crop Statistics (e-Stat), Kyoto Prefecture Tea Survey, and Japan Tea Export Promotion Council}
}
```

Corrections and additional e-Stat table requests are welcome via GitHub issues.
