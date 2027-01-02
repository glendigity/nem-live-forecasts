# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T17:00:00+11:00`
- **Published (Sydney):** `2027-01-02T16:53:46.239515+11:00` (**`+74s`** before interval start)
- **SHA-256 Digest:** `f0f35369718c1677c0fc493fa3743088753486c563eb0f7f6d7b18c93b35025c`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-1700.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 38.95 | **36.19** | 20.3 / 35.9 / 53.3 | +0.0 MW | -100.0 MW |
| **QLD1** | 35.54 | **29.69** | 5.4 / 29.3 / 56.0 | -100.0 MW | -100.0 MW |
| **SA1** | -351.25 | **-228.84** | -399.4 / -213.3 / -100.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -15.01 | **-26.39** | -48.7 / -27.0 / -1.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -50.11 | **-34.19** | -51.6 / -35.5 / -12.8 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6628` (`v3`: 825 · `v4`: 1516 · `v5`: 4287)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,625,444.50` vs AEMO Baseline `A$2,147,911.80` (**+477,532.70**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,576,025.07` vs AEMO Baseline `A$2,102,181.46` (**+473,843.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,548.91` vs AEMO Baseline `A$74,825.49` (**-9,276.58**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,641,573.98` (`796.8 MWh`) vs AEMO Baseline `A$2,177,006.95` (`731.3 MWh`) (**+464,567.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.50 | 8.91 | -22.6% |
| QLD1 | 10.50 | 7.83 | -25.4% |
| SA1 | 26.23 | 21.39 | -18.4% |
| TAS1 | 18.99 | 13.27 | -30.1% |
| VIC1 | 21.96 | 15.64 | -28.8% |

---

## Independent Verification

Every 5-minute JSON receipt in `receipts/` is paired with a signed DigiCert RFC-3161 `.tsr` proof. Verify any interval offline:
```bash
openssl ts -reply -in receipts/YYYYMMDD/seal-YYYYMMDD-HHMM.tsr -text | grep -E 'Time stamp|Message data'
```

## Methodology

- **Public data only:** Uses strictly pre-gate-closure NEMWEB public feeds (`DispatchIS`, `DispatchSCADA`, `P5MIN`, `PredispatchIS`; unit-confidential constraint rows excluded).
- **Apples-to-apples benchmark:** Both strategies control an identical `100 MW / 200 MWh` battery (85% round-trip efficiency, `A$10/MWh` discharge wear, `A$1/MWh` slippage) with zero manual overrides.
- **Automated settlement:** Settled every 30 minutes against official `DispatchIS` actuals. Only strictly pre-outcome intervals count toward the scorecard.

## 30-Day Shadow-Mode Pilots

Interested in benchmarking **NEM PricePredict** against your incumbent autobidder on your own BESS or VPP asset specs? Email **glen.maisey@gmail.com**.
