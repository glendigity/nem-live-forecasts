# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T07:15:00+11:00`
- **Published (Sydney):** `2027-01-01T07:07:52.022132+11:00` (**`+128s`** before interval start)
- **SHA-256 Digest:** `9b95f0a710a416d284464fdd6b2ba9273f403db534d05533141ccd31cbbe4d0b`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-0715.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 33.91 | **23.81** | 11.2 / 24.0 / 36.1 | +0.0 MW | +100.0 MW |
| **QLD1** | 29.59 | **18.60** | 3.6 / 18.9 / 32.9 | +0.0 MW | +0.0 MW |
| **SA1** | 34.33 | **14.61** | -4.3 / 14.7 / 33.4 | +100.0 MW | +100.0 MW |
| **TAS1** | 72.43 | **68.61** | 53.7 / 69.8 / 79.4 | +100.0 MW | +100.0 MW |
| **VIC1** | 34.33 | **19.33** | 4.1 / 19.1 / 35.4 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6278` (`v3`: 825 · `v4`: 1516 · `v5`: 3937)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,506,657.40` vs AEMO Baseline `A$2,076,353.44` (**+430,303.96**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,459,878.83` vs AEMO Baseline `A$2,032,651.58` (**+427,227.25**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,674.60` vs AEMO Baseline `A$71,618.11` (**-8,943.52**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,513,519.53` (`130.9 MWh`) vs AEMO Baseline `A$2,100,104.51` (`337.7 MWh`) (**+413,415.01**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.86 | 9.16 | -22.8% |
| QLD1 | 10.87 | 8.09 | -25.6% |
| SA1 | 26.36 | 21.42 | -18.7% |
| TAS1 | 19.38 | 13.48 | -30.5% |
| VIC1 | 22.51 | 16.17 | -28.2% |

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
