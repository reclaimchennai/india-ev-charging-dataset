# India EV Charging Stations - a single merged dataset

[![On GitHub's Eye View](https://img.shields.io/badge/on-GitHub's_Eye_View-39d0ff)](https://johnnythetank.github.io/githubs-eye-view/#layers=india-ev-chargers)

A deduplicated, geo-located dataset of **30,601 public EV charging stations across India**, compiled from twelve independent sources and reconciled into one record per site. Every station carries coordinates; 15,170 are confirmed by two or more sources.

**Live map: [ev.reclaim.city](https://ev.reclaim.city)** - **Interactive dashboard: [reclaimchennai.github.io/india-ev-charging-dataset](https://reclaimchennai.github.io/india-ev-charging-dataset/)**

![India EV charging map](images/site-map.jpg)

Compiled 1 December 2026 - 30,601 stations - 34 states and union territories - 224 operators - 12 sources.

---

## What is in here

| File | Rows | Description |
|------|------|-------------|
| [`data/charging_stations.csv`](data/charging_stations.csv) | 30,601 | The full dataset, one row per station. |
| [`data/charging_stations.json`](data/charging_stations.json) | 30,601 | The same records as JSON, with structured connector arrays. |
| [`dashboard.html`](dashboard.html) | - | A self-contained analytics dashboard. Also [live here](https://reclaimchennai.github.io/india-ev-charging-dataset/). |

The dashboard is also published as pictures and tables below.

### Column reference (CSV)

| Column | Meaning |
|--------|---------|
| `name` | Station name as published by the source. |
| `operator` | Charge-point operator / network brand. |
| `network` | Platform or back-end the station runs on, where known. |
| `state`, `district`, `city` | Administrative location (state/district assigned by point-in-polygon against India admin boundaries). |
| `address`, `postcode` | Street address where published. |
| `lat`, `lng` | WGS84 coordinates. Present for 100% of rows. |
| `connectors` | Connector types with power/count, e.g. `CCS2@60kW; Type2@7kW`. |
| `max_power_kw` | Peak power at the station, where published. |
| `ac_points`, `dc_points`, `n_points` | Charge-point (gun) counts by current, where published. |
| `access` | Access codes (public / restricted) as provided by the source. |
| `pricing` | Tariff string where published, e.g. `Rs 14/kWh`. |
| `phone`, `url` | Contact details where published. |
| `sources` | Which sources list this station (after dedup), e.g. `MG eHUB; Ather Grid`. |
| `n_sources` | Number of independent sources that list it. |
| `last_updated` | Most recent source timestamp for the record. |

Power, connector and tariff detail is present for roughly 47% of stations - the two large aggregator feeds, Ather Grid and chargeMOD are location-only and do not publish it. Those figures describe only the stations that report it.

---

## Sources

Twelve independent sources were merged. Each is attributed; see [SOURCES.md](SOURCES.md).

| Source | Type | Stations listed |
|--------|------|-----------------|
| Kia / Numocity | Aggregator platform | 17,239 |
| MG eHUB | Operator app network | 10,558 |
| ChargeZone | Aggregator platform | 9,288 |
| Ather Grid | Operator app network (OEM) | 3,472 |
| Bolt.Earth | Operator app network | 3,270 |
| chargeMOD | Charging platform (incl. KSEB, Kerala) | 2,001 |
| OpenChargeMap | Community, open API | 1,847 |
| OpenStreetMap | Crowd-sourced, Overpass | 536 |
| Electriva | Operator network | 515 |
| BESCOM EV Mithra | State-utility app (Karnataka) | 192 |
| MeeTicket | State vendor (Telangana) | 77 |
| Relux Electric | Operator network | 67 |

Stations checked in person are added as a field survey source (currently 1: Panjab University UIET, Chandigarh, a Zenergize 60 kW DC and 22 kW AC site seen on 21 November 2026). Sites overlap across sources, so the listed counts sum to more than the merged total. 55,331 raw records collapsed to 30,601 unique stations - 24,730 duplicates and out-of-scope records removed by spatial deduplication and cleaning.

---

## The dataset at a glance

### How it compares to the official national count

Government counts of operational Public Charging Stations (PCS): 16,348 at March 2024 (BEE), about 26,367 by April 2025, and 29,277 by mid-2025 (Ministry of Power). This dataset finds **30,601** - about 105% of the mid-2025 figure, above every published official count, and above the March-2024 count in 29 of 34 states.

![Coverage vs official count](images/dashboard-reality-check.png)

### Where the stations are

Maharashtra leads, followed by Kerala, Karnataka and Tamil Nadu. Kerala rises to second on the state utility KSEB's public chargers, listed through chargeMOD. The top eight states hold roughly two-thirds of all chargers.

| State / UT | Stations | Per million people | Official PCS (Mar 2024) |
|------------|---------:|-------------------:|------------------------:|
| Maharashtra | 4,034 | 31.7 | 3,083 |
| Kerala | 3,238 | 90.1 | 958 |
| Karnataka | 2,831 | 41.5 | 5,130 |
| Tamil Nadu | 2,631 | 34.1 | 643 |
| Uttar Pradesh | 2,435 | 10.2 | 583 |
| Gujarat | 1,934 | 26.7 | 476 |
| Rajasthan | 1,853 | 22.7 | 500 |
| Telangana | 1,732 | 45.3 | 483 |
| Madhya Pradesh | 1,351 | 15.4 | 341 |
| Haryana | 1,299 | 42.5 | 377 |
| Andhra Pradesh | 1,218 | 22.8 | 327 |
| NCT of Delhi | 1,070 | 49.2 | 1,886 |
| West Bengal | 818 | 8.2 | 318 |
| Punjab | 780 | 25.4 | 158 |
| Odisha | 671 | 14.4 | 198 |

The full 34-row table (every state and UT, with per-capita density) is in the dashboard:

![Every state and UT](images/dashboard-state-table.png)

### Operators

224 distinct operators appear. The leaders split into oil PSUs (near-100% DC, flat Rs 14/kWh), conglomerates (Tata, Jio-bp, Adani) and pure-play CPOs (ChargeZone, Statiq, Bolt). Ather Grid, the scooter maker's own fast-charge network, is the second-largest by site count; its locator publishes location only, so its power and tariff fields are mostly blank. KSEB (Kerala State Electricity Board) enters the top ten with 1,163 sites; its listing carries no power or connector detail. ChargeZone's station count is an upper bound - its B2C app aggregates roaming partners.

| Operator | Type | Stations | Guns | DC share | Median kW | Rs/kWh | States |
|----------|------|---------:|-----:|---------:|----------:|-------:|-------:|
| ChargeZone | Pure-play CPO | 8,020 | 2,165 | 39% | 60 | 22 | 34 |
| Ather Grid | Pure-play CPO | 3,008 | 86 | 67% | 25 | - | 27 |
| Statiq | Pure-play CPO | 2,405 | 1,031 | 92% | 60 | 23 | 30 |
| Tata Power | Conglomerate | 2,388 | 4,735 | 63% | 25 | 21 | 30 |
| HPCL eCharge | PSU oil | 2,197 | 4,101 | 98% | 30 | 14 | 27 |
| Bolt.Earth | Pure-play CPO | 2,069 | 2,439 | 80% | 3.3 | - | 23 |
| eDrive BPCL | PSU oil | 1,231 | 2,001 | 99% | 30 | 14 | 25 |
| KSEB | State utility | 1,163 | 108 | - | - | - | 2 |
| Jio-bp Pulse | Conglomerate | 1,128 | 4,844 | 51% | 60 | 24 | 27 |
| Adani Total Energies | Conglomerate | 864 | 986 | 71% | 30 | 26 | 26 |
| EFi | Pure-play CPO | 570 | 24 | 34% | 3.3 | - | 29 |
| ChargeMOD | Pure-play CPO | 502 | 253 | 61% | 60 | 21 | 21 |

![Operators](images/dashboard-operators.png)

### Speed, capacity and connectors

Among stations that publish power, DC fast (25-60 kW) dominates, built around the CCS2 connector. Of 35,421 charge points whose current type is published, 62% are DC.

![Speed, capacity and connectors](images/dashboard-speed-connectors.png)

### Tariffs

Across 10,451 priced stations the median is Rs 21/kWh. The distribution is bimodal: a wall at exactly Rs 14 (the subsidised oil-PSU tariff) and a private-CPO market at Rs 21-26.

![Tariffs](images/dashboard-tariffs.png)

### Provenance

![Provenance](images/dashboard-provenance.png)

---

## Method

- **Merge.** 55,331 raw records collapsed to 30,601 by spatial deduplication: sites within 150 m treated as one when closer than 75 m (25 m for the chargeMOD, Electriva and Relux Electric feeds) or when name/operator agree; every non-null field and connector kept from the richest source.
- **Cleaning.** Junk power values nulled (ceiling 400 kW), test and commissioning units removed, and a small number of out-of-land or out-of-country coordinates relocated or dropped against India admin boundaries.
- **Geocoding of admin units.** State and district assigned by point-in-polygon against India administrative boundaries.
- **Cross-verification.** 15,170 stations (50%) appear in two or more independent sources.

### Caveats

- Power, connector and tariff detail is missing for about 53% of stations (the two aggregator feeds, Ather Grid and chargeMOD are location-only).
- ChargeZone's total includes B2C roaming aggregation and is an upper bound.
- `status` and tariff fields are point-in-time snapshots from each source.
- Counts are stations (sites), not individual guns, unless a column says otherwise.
- Per-capita figures use IIPS district population projections (2024) and exclude states under 1 million people.

---

## License and attribution

Data is released under the **Open Database License (ODbL) 1.0** (see [LICENSE](LICENSE)). You may share and adapt it, with attribution, and must keep derivative databases open under the same terms.

Attribution: *EV Charge India dataset - ev.reclaim.city*, incorporating data from MG eHUB, BESCOM EV Mithra, ChargeZone, Kia/Numocity, Ather Grid, chargeMOD, Electriva, Relux Electric, Bolt.Earth, OpenChargeMap (openchargemap.org), OpenStreetMap (OpenStreetMap contributors, ODbL) and MeeTicket. Official counts from data.gov.in / BEE / Ministry of Power. Population from IIPS projections.

### How to cite

> EV Charge India (2026). *India EV Charging Stations - a merged dataset of 30,601 public charging stations.* ev.reclaim.city.

Maintained by Reclaim Chennai. Issues and corrections welcome.
