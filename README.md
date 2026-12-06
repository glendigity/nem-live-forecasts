# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-06T21:55:00+11:00`
- **Published (Sydney):** `2026-12-06T21:47:07.880760+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `520236d4e6f64a1f55b6255f7d09daa9b2965df5c6181a9938d0e732dd6ab7c7`
- **DigiCert Timestamp Proof:** `receipts/20261206/seal-20261206-2155.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 156.99 | **151.41** | 136.7 / 152.1 / 164.8 | +100.0 MW | +0.0 MW |
| **QLD1** | 134.41 | **139.79** | 126.1 / 140.5 / 151.9 | +100.0 MW | +0.0 MW |
| **SA1** | 68.52 | **67.40** | 48.5 / 66.3 / 89.8 | +100.0 MW | +0.0 MW |
| **TAS1** | 206.06 | **105.91** | 58.8 / 103.9 / 157.7 | +100.0 MW | +100.0 MW |
| **VIC1** | 223.74 | **111.63** | 70.5 / 107.2 / 164.3 | +100.0 MW | +100.0 MW |

---

_Awaiting first settled pre-outcome intervals._

---

## Independent Verification

Every 5-minute JSON receipt in `receipts/` is paired with a signed DigiCert RFC-3161 `.tsr` proof. Verify any interval offline:
```bash
openssl ts -reply -in receipts/YYYYMMDD/seal-YYYYMMDD-HHMM.tsr -text | grep -E 'Time stamp|Message data'
```

## Methodology & Shadow-Mode Pilots

- **Public data only:** Uses strictly pre-gate-closure NEMWEB public feeds (`DispatchIS`, `DispatchSCADA`, `P5MIN`, `PredispatchIS`; unit-confidential constraint rows excluded).
- **Apples-to-apples benchmark:** Both strategies control an identical `100 MW / 200 MWh` battery (85% round-trip efficiency, `A$10/MWh` discharge wear, `A$1/MWh` slippage) with zero manual overrides.
- **Automated settlement:** Settled every 30 minutes against official `DispatchIS` actuals. Only strictly pre-outcome intervals count toward the scorecard.
- **30-day shadow-mode pilots:** Interested in benchmarking this engine against your incumbent autobidder on your own BESS or VPP asset specs? Open an issue or reach out directly.
