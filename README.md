# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T10:50:00+11:00`
- **Published (Sydney):** `2027-01-01T10:48:47.057538+11:00` (**`+-227s`** before interval start)
- **SHA-256 Digest:** `b49ecd670a9f206cd99241100366dba07de6ada4adffc6ffbd62ded3f4239948`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-1050.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -5.93 | **-1.99** | -6.4 / -2.5 / 4.2 | +0.0 MW | +0.0 MW |
| **QLD1** | -5.38 | **-5.00** | -8.8 / -5.3 / -0.2 | +0.0 MW | +0.0 MW |
| **SA1** | -176.00 | **-144.88** | -217.9 / -145.0 / -68.5 | +0.0 MW | +0.0 MW |
| **TAS1** | -21.10 | **-21.85** | -32.9 / -21.9 / -10.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -19.99 | **-21.80** | -35.0 / -21.6 / -8.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6316` (`v3`: 825 · `v4`: 1516 · `v5`: 3975)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,531,683.75` vs AEMO Baseline `A$2,091,088.06` (**+440,595.69**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,484,380.37` vs AEMO Baseline `A$2,047,004.34` (**+437,376.03**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,020.51` vs AEMO Baseline `A$71,899.96` (**-8,879.46**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,547,638.70` (`498.1 MWh`) vs AEMO Baseline `A$2,121,857.95` (`505.8 MWh`) (**+425,780.75**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.82 | 9.15 | -22.7% |
| QLD1 | 10.84 | 8.07 | -25.6% |
| SA1 | 26.41 | 21.37 | -19.1% |
| TAS1 | 19.37 | 13.50 | -30.3% |
| VIC1 | 22.43 | 16.11 | -28.2% |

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
