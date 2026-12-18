# U.S. Home Water Treatment Cost Index (2026)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25367806.svg)](https://doi.org/10.5281/zenodo.25367806)

Open-data CSV dataset combining 50-state water hardness and EPA UCMR5 PFAS activity with verified equipment price ranges and a modeled 10-year treatment-cost range for a typical 3-person municipal household.

- **Full Interactive Study, Methodology & State Planner:** [HomeWaterIndex — U.S. Home Water Treatment Cost Index & 10-Year Planner](https://homewaterindex.com/data/water-treatment-cost-index)
- **State Hardness & EPA UCMR5 PFAS Study:** [HomeWaterIndex — 50-State Water Hardness & EPA UCMR5 PFAS Index](https://homewaterindex.com/guides/us-water-hardness-pfas-by-state)
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

## Files

| File | Rows | Description |
| :--- | ---: | :--- |
| `us-water-treatment-cost-index-2026.csv` | 50 | State hardness (GPG/ppm), USGS tier, EPA UCMR5 PFAS activity tier, treatment flags, salt use, and modeled 10-year cost range |
| `water-treatment-equipment-index.csv` | 5 | Verified Dec 2026 equipment price ranges, certification status, annual consumables, 10-year reference, and source URLs for the softener, RO, and whole-house filter models used in the model |

## Primary Data Sources

1. **U.S. Geological Survey (USGS) Water Hardness Classification:** state-level municipal and groundwater ranges mapped to soft / moderately hard / hard / very hard tiers (`mg/L as CaCO3`; 1 GPG = 17.1 mg/L).
2. **U.S. EPA Fifth Unregulated Contaminant Monitoring Rule (UCMR5) Occurrence Data & PFAS National Primary Drinking Water Regulation (2024):** finalized UCMR5 dataset (final data 2026) and 4.0 ppt PFOA/PFOS MCL framework used to assign state PFAS activity tiers. State tiers are transcribed from the published HomeWaterIndex 50-state study (updated 2026-12-16).
3. **Verified manufacturer pricing (2026-12-16):** SoftPro Elite, SpringWell SS1, Aquasana SmartFlow RO, Waterdrop G3P800, and SpringWell CF1 official pages.

## Cost Model Assumptions

- **Household:** 3 people, municipal water, 75 gallons/person/day.
- **Softener stage (included when state average hardness ≥ 7.0 GPG):** `$1,367–$1,600` equipment + `$750` plumber installation + salt. Salt formula: `people × 75 × 365 × GPG ÷ 3,000 grains/lb`, priced at `$7.50` per 40-lb bag, over 10 years.
- **PFAS/POU stage (included when state UCMR5 PFAS activity tier is High or Moderate–High):** certified under-sink RO; `$225–$999` equipment + `$0–$250` install allowance + `$95–$125/yr` replacement filters.
- **Excluded:** optional whole-house catalytic carbon filter for chlorine/chloramine (SpringWell CF1 `$1,092–$1,365`), water testing, private-well treatment (iron/sulfur/bacteria), permits, and plumbing loop changes.
- **Thresholds:** softener prefilled at ≥ 7.0 GPG; under-sink RO prefilled only for High or Moderate–High state PFAS tiers. Other tiers are test-first because local water systems vary.

## Key Findings (2026 Snapshot)

- **Highest modeled 10-year core cost:** Indiana (`$5,401–$7,125`), New Mexico (`$5,360–$7,084`), Arizona (`$5,324–$7,048`), Texas (`$5,186–$6,910`), Florida (`$5,119–$6,843`).
- **27 states** average at least 7 GPG and trigger the softener stage; **30 states** fall in High or Moderate–High PFAS tiers; **15 states** trigger both.
- **8 states** trigger neither routine stage on state averages alone: Alaska, Arkansas, Hawaii, Mississippi, Oregon, Tennessee, Vermont, and Washington — always verify your own CCR and UCMR5 result before ruling out treatment.
- Softener salt use scales with hardness: at 14.8 GPG and 3 people, salt use is about `10.1 bags/yr` (`$760` over 10 years at `$7.50/bag`).

## File Schema (`us-water-treatment-cost-index-2026.csv`)

| Column | Description |
| :--- | :--- |
| `state` / `abbr` | U.S. state |
| `hardness_gpg` / `hardness_ppm` | State average hardness (grains per gallon; mg/L as CaCO3) |
| `usgs_tier` | USGS hardness classification |
| `epa_ucmr5_pfas_activity` | State PFAS activity tier from the 50-state USGS/EPA UCMR5 study |
| `softener_needed` | `true` when state average hardness ≥ 7.0 GPG |
| `pfas_stage_needed` | `true` when state PFAS tier is High or Moderate–High |
| `treatment_path` | Core treatment path under the model thresholds |
| `salt_bags_per_year` / `salt_cost_per_year_usd` | Estimated 3-person household salt use and annual cost |
| `ten_year_cost_low_usd` / `ten_year_cost_high_usd` | Modeled 10-year core treatment cost range (USD) |
| `cost_rank_low` | Rank by low-end 10-year cost (1 = highest) |

## File Schema (`water-treatment-equipment-index.csv`)

| Column | Description |
| :--- | :--- |
| `id` / `name` | Equipment slug and model name |
| `category` / `role` | Equipment category and modeling role (softener stage, PFAS/POU stage, optional whole-house filter) |
| `price_label` / `price_low_usd` / `price_high_usd` | Dated price range as published and parsed numeric bounds (USD, Dec 2026) |
| `certification_status` | Certification listing status verified December 2026 |
| `annual_consumables` / `ten_year_reference` | Annual consumable notes and 10-year reference cost framing |
| `last_verified` / `source_url` | Verification date (`2026-12-16`) and official product/source URL |

## Limitations

State averages are not household, utility, or ZIP-code measurements. UCMR5 results cover public water systems sampled under the rule, not private wells. Local contaminants (lead service lines, arsenic, nitrate, radon, localized PFAS plumes) can change the treatment plan. This dataset is a budget-planning tool, not medical advice or a lab result.

## Citation

> HomeWaterIndex (2026). *U.S. Home Water Treatment Cost Index & 10-Year Planner (2026)* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25367806 — Full study: https://homewaterindex.com/data/water-treatment-cost-index
