# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T04:00:00+11:00`
- **Published (Sydney):** `2027-01-02T03:52:12.303187+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `72cbda6188337a17c4d0f134369b7e35166ce437174f98771a187f81cead8aed`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-0400.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 66.20 | **62.94** | 57.3 / 63.2 / 67.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 56.80 | **56.96** | 52.5 / 57.0 / 61.4 | +0.0 MW | +0.0 MW |
| **SA1** | 79.36 | **76.91** | 67.3 / 76.8 / 86.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 93.96 | **86.66** | 73.5 / 87.2 / 98.4 | +100.0 MW | +0.0 MW |
| **VIC1** | 94.35 | **88.43** | 78.1 / 88.5 / 98.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6492` (`v3`: 825 · `v4`: 1516 · `v5`: 4151)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,570,738.30` vs AEMO Baseline `A$2,107,286.95` (**+463,451.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,522,501.82` vs AEMO Baseline `A$2,062,558.61` (**+459,943.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$64,017.86` vs AEMO Baseline `A$72,828.74` (**-8,810.89**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,596,056.76` (`605.9 MWh`) vs AEMO Baseline `A$2,151,886.77` (`698.8 MWh`) (**+444,169.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.64 | 9.00 | -22.7% |
| QLD1 | 10.65 | 7.95 | -25.4% |
| SA1 | 26.23 | 21.22 | -19.1% |
| TAS1 | 19.07 | 13.34 | -30.1% |
| VIC1 | 22.21 | 15.84 | -28.7% |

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
