# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T03:10:00+11:00`
- **Published (Sydney):** `2026-12-31T03:02:12.923514+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `7c65019475d61f97be231c812b22f22a2a37c7515ef9134c548263b4cd793b08`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-0310.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 121.95 | **115.83** | 107.5 / 115.8 / 124.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.08 | **106.55** | 99.5 / 106.2 / 114.6 | +0.0 MW | +0.0 MW |
| **SA1** | 115.72 | **117.55** | 105.5 / 116.8 / 132.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 107.94 | **104.32** | 95.4 / 104.7 / 111.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 114.67 | **111.26** | 101.8 / 111.0 / 121.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5966` (`v3`: 825 · `v4`: 1516 · `v5`: 3625)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,390,478.81` vs AEMO Baseline `A$1,968,864.08` (**+421,614.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,346,074.44` vs AEMO Baseline `A$1,927,509.65` (**+418,564.79**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,116.13` vs AEMO Baseline `A$68,906.28` (**-8,790.15**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,398,818.89` (`419.0 MWh`) vs AEMO Baseline `A$2,005,377.26` (`583.9 MWh`) (**+393,441.63**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.08 | 9.28 | -23.2% |
| QLD1 | 11.02 | 8.18 | -25.7% |
| SA1 | 26.88 | 21.73 | -19.1% |
| TAS1 | 19.86 | 13.62 | -31.4% |
| VIC1 | 23.22 | 16.68 | -28.2% |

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
