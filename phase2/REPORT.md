# USTEC PHASE II - DATA RECEIPT & DIGEST

Run: phase2_digest.py (python 3.12.14) at 2026-11-30 10:18:08 UTC. Input dir: `/workspace/USTEC`. Files found: 11.

## MANIFEST

| file | bytes | md5 | rows | first bar | last bar | tf | claimed | actual | symbol |
|---|---|---|---|---|---|---|---|---|---|
| CCMonthCapture USTEC D1 20121219-20261130.csv | 192611 | f117245e78a0a7e910aca30e9f945790 | 3438 | 2012-12-19 22:00:00 | 2026-11-29 22:00:00 | d1 | 2012-2026 | 2012-12-19 22:00:00 .. 2026-11-29 22:00:00 | USTEC(NAS) |
| CCMonthCapture USTEC D1 20210101-20261130.csv | 13811 | cb60d258bb006516cd522b5e5c2679b2 | 237 | 2026-01-01 22:00:00 | 2026-11-29 22:00:00 | d1 | 2021-2026 | 2026-01-01 22:00:00 .. 2026-11-29 22:00:00 | USTEC(NAS) |
| CCMonthCapture USTEC h1 20190422-20261130.csv | 2517805 | 471caf3ab3abc17b206978be42cd4de4 | 44442 | 2019-04-22 04:00:00 | 2026-11-30 09:00:00 | h1 | 2019-2026 | 2019-04-22 04:00:00 .. 2026-11-30 09:00:00 | USTEC(NAS) |
| CCMonthCapture USTEC h4 20140708-20261130.csv | 972794 | a4cab0db3aff791ee5af1a64725a25d9 | 17574 | 2014-07-08 13:00:00 | 2026-11-30 06:00:00 | h4 | 2014-2026 | 2014-07-08 13:00:00 .. 2026-11-30 06:00:00 | USTEC(NAS) |
| CCMonthCapture USTEC t100 20210101-20211231.csv | 15358048 | cdbfc097caba6cc24360b1e8580b110b | 278338 | 2021-01-03 23:00:53 | 2021-12-31 18:59:24 | t100 | 2021 | 2021-01-03 23:00:53 .. 2021-12-31 18:59:24 | USTEC(NAS) |
| CCMonthCapture USTEC t100 20220101-20221231.csv | 20251976 | 3f6becb9f14ebabd212efd355c7277a8 | 366895 | 2022-01-02 23:00:31 | 2022-12-30 21:55:54 | t100 | 2022 | 2022-01-02 23:00:31 .. 2022-12-30 21:55:54 | USTEC(NAS) |
| CCMonthCapture USTEC t100 20230101-20231231.csv | 15540700 | 809c473cec0e08eb4b52819612622ece | 281491 | 2023-01-02 23:00:23 | 2023-12-29 21:50:35 | t100 | 2023 | 2023-01-02 23:00:23 .. 2023-12-29 21:50:35 | USTEC(NAS) |
| CCMonthCapture USTEC t100 20240101-20241231.csv | 21901768 | c529c37c7182063c8b8e144e8f081051 | 374921 | 2024-01-01 23:00:24 | 2024-12-31 21:58:14 | t100 | 2024 | 2024-01-01 23:00:24 .. 2024-12-31 21:58:14 | USTEC(NAS) |
| CCMonthCapture USTEC t100 20250101-20251231.csv | 29006591 | ffa16beb6b98db5127aec04fc658014f | 514214 | 2025-01-01 23:00:27 | 2025-12-31 21:58:17 | t100 | 2025 | 2025-01-01 23:00:27 .. 2025-12-31 21:58:17 | USTEC(NAS) |
| CCMonthCapture USTEC t100 20260101-20261130.csv | 35246594 | 318d657c0e76ed167e33946f1392d2df | 638565 | 2026-01-01 23:00:28 | 2026-11-30 10:08:12 | t100 | 2026 | 2026-01-01 23:00:28 .. 2026-11-30 10:08:12 | USTEC(NAS) |
| CCMonthCapture USTEC t750 20210101-20261130.csv | 18305490 | ca3ed8b2764f3d170343fa85e28d2cb8 | 327218 | 2021-01-03 23:01:23 | 2026-11-30 07:58:45 | t750 | 2021-2026 | 2021-01-03 23:01:23 .. 2026-11-30 07:58:45 | USTEC(NAS) |

- **d1**: 3438 rows (2 files), 2012-12-19 22:00:00 .. 2026-11-29 22:00:00; overlap 236/237 identical, 1 conflicts.
- **h1**: 44442 rows (1 file), 2019-04-22 04:00:00 .. 2026-11-30 09:00:00; overlap 0/0 identical, 0 conflicts.
- **h4**: 17574 rows (1 file), 2014-07-08 13:00:00 .. 2026-11-30 06:00:00; overlap 0/0 identical, 0 conflicts.
- **t100**: 2454424 rows (6 files), 2021-01-03 23:00:53 .. 2026-11-30 10:08:12; overlap 0/0 identical, 0 conflicts.
- **t750**: 327218 rows (1 file), 2021-01-03 23:01:23 .. 2026-11-30 07:58:45; overlap 0/0 identical, 0 conflicts.
- **UNDER-DELIVERY vs filename**: CCMonthCapture USTEC D1 20210101-20261130.csv claims 2021-2026 but actual coverage starts 2026-01-01 (head missing 5+ years).

## FORMAT

- CCMonthCapture USTEC D1 20121219-20261130.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture USTEC D1 20210101-20261130.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture USTEC h1 20190422-20261130.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture USTEC h4 20140708-20261130.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture USTEC t100 20210101-20211231.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture USTEC t100 20220101-20221231.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture USTEC t100 20230101-20231231.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture USTEC t100 20240101-20241231.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture USTEC t100 20250101-20251231.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture USTEC t100 20260101-20261130.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture USTEC t750 20210101-20261130.csv: 7 fields date,time,O,H,L,C,V confirmed

## INTEGRITY

- **d1**: wrong-field-count 0; OHLC violations 0; duplicate ts 0; non-monotonic 0; zero-range 7; zero-volume 0.
- **h1**: wrong-field-count 0; OHLC violations 0; duplicate ts 0; non-monotonic 0; zero-range 2; zero-volume 0.
- **h4**: wrong-field-count 0; OHLC violations 0; duplicate ts 0; non-monotonic 0; zero-range 15; zero-volume 0.
- **t100**: wrong-field-count 0; OHLC violations 0; duplicate ts 0; non-monotonic 0; zero-range 0; zero-volume 0.
- **t750**: wrong-field-count 0; OHLC violations 0; duplicate ts 0; non-monotonic 0; zero-range 0; zero-volume 0.
- **overlap conflicts (both readings, none silently picked)**: 1
  - 2026-11-29 22:00:00: CCMonthCapture USTEC D1 20121219-20261130.csv O=26792.30000 H=27121.90000 L=26726.30000 C=26969.80000 V=269581 vs CCMonthCapture USTEC D1 20210101-20261130.csv O=26792.30000 H=27121.90000 L=26726.30000 C=27054.40000 V=235063

## GAPS & SEAMS

Timezone evidence (finest timeframe t100): UTC: session-open days (first bar after a >6h gap) start at 21:00-23:59 in 99% of cases; the 21/22 split flips with US DST (EDT/EST), matching the 21:00/22:00 UTC session boundary (histogram in receipt.json).
- d1 (thr 60.0h): weekend 568, holiday 17, UNEXPLAINED 1.
- h1 (thr 6.0h): weekend 392, holiday 7, UNEXPLAINED 5.
- h4 (thr 10.0h): weekend 594, holiday 11, UNEXPLAINED 4.
- t100 (thr 6.0h): weekend 308, holiday 5, UNEXPLAINED 1.
- t750 (thr 6.0h): weekend 308, holiday 5, UNEXPLAINED 1.
  - UNEXPLAINED 2019-12-30 22:00:00 -> 2021-01-03 22:00:00 (8880.0h)
  - UNEXPLAINED 2020-03-09 03:00:00 -> 2020-03-09 13:00:00 (10.0h)
  - UNEXPLAINED 2020-03-15 22:00:00 -> 2020-03-16 13:00:00 (15.0h)
  - UNEXPLAINED 2020-03-18 05:00:00 -> 2020-03-18 13:00:00 (8.0h)
  - UNEXPLAINED 2020-12-31 18:00:00 -> 2021-02-01 00:00:00 (750.0h)
  - UNEXPLAINED 2025-11-28 06:00:00 -> 2025-11-28 13:00:00 (7.0h)
  - UNEXPLAINED 2014-09-26 05:00:00 -> 2014-09-26 17:00:00 (12.0h)
  - UNEXPLAINED 2020-03-09 01:00:00 -> 2020-03-09 13:00:00 (12.0h)
  - UNEXPLAINED 2020-03-15 21:00:00 -> 2020-03-16 13:00:00 (16.0h)
  - UNEXPLAINED 2020-12-31 18:00:00 -> 2022-01-02 22:00:00 (8812.0h)
  - ... 2 more unexplained gaps in receipt.json
- holiday gaps by name: Christmas x17; New Year's Day x16; Good Friday x8; National Day of Mourning (Carter) x3; Independence Day x1
- hole map **d1**: 898 zero-bar days (incl. 613 Fridays - this timeframe has no Friday bars in part of its range): 2012-12-24, 2012-12-31 ... (full map in receipt.json)
- hole map **h1**: 29 zero-bar days: 2021-01-03..2021-01-08, 2021-01-10..2021-01-15 ... (full map in receipt.json)
- hole map **h4**: 316 zero-bar days (incl. 48 Fridays - this timeframe has no Friday bars in part of its range): 2014-07-13, 2014-08-10 ... (full map in receipt.json)
- hole map **t100**: 5 zero-bar days: 2022-12-25, 2023-01-01 ... (full map in receipt.json)
- hole map **t750**: 6 zero-bar days: 2022-12-25, 2023-01-01 ... (full map in receipt.json)
- weekend seams: 1573 total across timeframes, mean |drift| 0.18%, worst 5:
  - [h1] 2025-04-04 20:00:00 -> 2025-04-06 22:00:00 close 17331.50000 reopen 16776.80000 drift -554.70000 (-3.20%)
  - [h4] 2025-04-04 17:00:00 -> 2025-04-06 21:00:00 close 17331.50000 reopen 16776.80000 drift -554.70000 (-3.20%)
  - [h1] 2020-02-28 21:00:00 -> 2020-03-01 23:00:00 close 8557.90000 reopen 8316.70000 drift -241.20000 (-2.82%)
  - [h4] 2020-02-28 18:00:00 -> 2020-03-01 22:00:00 close 8557.90000 reopen 8316.70000 drift -241.20000 (-2.82%)
  - [h1] 2022-02-25 21:00:00 -> 2022-02-27 23:00:00 close 14195.10000 reopen 13824.70000 drift -370.40000 (-2.61%)

## BAD TICKS

- **d1**: 728 flagged bars (delta_close x551; wick x514; C x11; H x3). Full rows in anomalies.csv.
- **h1**: 252 flagged bars (delta_close x209; wick x128). Full rows in anomalies.csv.
- **h4**: 584 flagged bars (delta_close x486; wick x307; C x14; H x4). Full rows in anomalies.csv.
- **t100**: 19 flagged bars (delta_close x17; wick x7; H x2). Full rows in anomalies.csv.
  - CCMonthCapture USTEC t100 20220101-20221231.csv 2022-02-25 21:57:07 O=14194.20000 H=14196.30000 L=13796.90000 C=13796.90000 V=100 [delta_close 2.80%; wick 2.89%]
  - CCMonthCapture USTEC t100 20220101-20221231.csv 2022-05-23 20:58:21 O=12050.70000 H=12050.80000 L=11867.10000 C=11869.20000 V=100 [delta_close 1.50%]
- **t750**: 30 flagged bars (delta_close x27; wick x15; H x2). Full rows in anomalies.csv.

## CROSS-VALIDATION

- same-timeframe overlaps: d1 236/237 identical
- daily H/L t100 vs d1, printed-day: 1526 days, H match 50 (3.3%), L match 67 (4.4%)
- daily H/L t100 vs d1, session-day: 1528 days, H match 1420 (92.9%), L match 1454 (95.2%)
- daily H/L t100 vs h4, printed-day: 1528 days, H match 252, L match 237
- daily H/L t100 vs h4, session-day: 1269 days, H match 153, L match 192
- daily H/L h4 vs d1, session-day: 2688 days, H match 2020 (75.1%), L match 1971 (73.3%) - h4 grid is offset from the d1 day stamp, both readings reported

## CALIBRATION DIGEST

(per-year tables shown for 2021+; full history incl. pre-2021 in receipt.json. Cost tiers for USTEC: base 1.0000, stress 2.0000 per unit = 1.00000/2.00000 pips, as % of avg bar range.)

### d1 (reference bars/day ~n/a; ref ticks/day ~n/a (no tick file this run))

- d1: cross-validation/synthetic frame; per-year table and 2021+ stats in receipt.json.

### h1 (reference bars/day ~n/a; ref ticks/day ~n/a (no tick file this run))

- h1: cross-validation/synthetic frame; per-year table and 2021+ stats in receipt.json.

### h4 (reference bars/day ~n/a; ref ticks/day ~n/a (no tick file this run))

- h4: cross-validation/synthetic frame; per-year table and 2021+ stats in receipt.json.

### t100 (reference bars/day ~n/a; ref ticks/day ~n/a (no tick file this run))

| year | bars | days | bars/day | ticks/day | min/bar | avg rng | med rng | avg rng % | base % | stress % |
|---|---|---|---|---|---|---|---|---|---|---|
| 2021 | 278338 | 311 | 895.0 | 89498.0 | 0.98 | 6.0581 | 5.0 | 0.04 | 16.51 | 33.01 |
| 2022 | 366895 | 310 | 1183.5 | 118353.0 | 0.75 | 8.18207 | 6.9 | 0.06 | 12.22 | 24.44 |
| 2023 | 281491 | 308 | 913.9 | 91393.0 | 0.82 | 6.12314 | 5.2 | 0.04 | 16.33 | 32.66 |
| 2024 | 374921 | 313 | 1197.8 | 119783.0 | 0.67 | 6.65576 | 5.5 | 0.03 | 15.02 | 30.05 |
| 2025 | 514214 | 311 | 1653.4 | 165342.0 | 0.53 | 7.60394 | 5.9 | 0.04 | 13.15 | 26.3 |
| 2026 | 638565 | 286 | 2232.7 | 223274.0 | 0.45 | 9.01595 | 7.3 | 0.03 | 11.09 | 22.18 |

- hourly bar density (00-24, printed hours): 00:85606 01:90689 02:75644 03:65078 04:55261 05:69874 06:74151 07:96339 08:103823 09:90330 10:84096 11:89927 12:107653 13:151039 14:186024 15:182010 16:165860 17:155689 18:152703 19:157356 20:100546 21:22713 22:35511 23:56502
- dead hours: none; top hours: 14,15,16,19,17,18
- Feb-Mar 2026: peak H 25915.50000 @ 2026-02-03 07:58:26; max close 25914.00000 @ 2026-02-03 07:57:34; max bar range 327.60000 @ 2026-03-23 11:04:56; max |dC| 1.33% @ 2026-03-23 11:04:56; March trough close 22788.30000; drawdown from max close 12.06%.
### t750 (reference bars/day ~n/a; ref ticks/day ~n/a (no tick file this run))

- t750: cross-validation/synthetic frame; per-year table and 2021+ stats in receipt.json.


## PHASE II READINESS

- t500 ABSENT: MA layer not runnable; t500 exports required.
- t100 2021-01-03..2026-11-30: entry layer READY (2454424 bars), but faithful-transpose cells NOT runnable - t500 MA layer absent, t500 exports required.
- not present in this run: t300, t500. t300 would be derivable from t100 (groups of 3, phase calibrated by sweep) if t100 present; t750 from t1 ticks (groups of 750) where tick coverage exists; neither is derivable from a coarser bar file alone.
- present extra timeframes enabling cross-validation: t750, h4, d1. NOT present in this run: t300.
- No strategy backtest in this run - receipt and digest only; the strategy grid is a separate, later prompt.

## METHOD

- Tool: `phase2_digest.py` (python 3.12.14, stdlib only): `python3 phase2_digest.py <input_dir> [--instrument I --spread-base B --spread-stress S --pip P --synth-t500] [--out DIR]`; artifacts written next to the data; raw files read-only (in-memory copies).
- Parse: CSV, delimiter/header auto-detected; dates YYYY.MM.DD/YYYY-MM-DD/YYYY/MM/DD/YYYYMMDD; times HH:MM[:SS[.fff]]; bar files = 7 fields date,time,O,H,L,C,V (time,date auto-swapped); tick files = 4 fields date,time,bid,ask (ms timestamps) summarized as tick reference only. Bar timestamps are OPEN times, printed as-is; close-time = next bar open; last bar of each file open-ended.
- Symbol gate per file: median price outside the USTEC range (>=200) => SUSPECT wrong symbol, excluded from merge, both readings reported. Refs: XAUUSD ~1798->~4500s; GBPJPY ~124-220; EURUSD ~0.8-1.6.
- Merge per timeframe: dedupe by timestamp across files; overlaps compared bit-for-bit on printed OHLCV; conflicts reported with both readings (first file kept for stats, count disclosed). Integrity: field count != 7; H < max(O,C) or L > min(O,C); duplicate/non-monotonic timestamps; zero-range; zero-volume.
- Gap threshold per timeframe = max(6h, 2.5x median inter-bar gap). Class: weekend = Thu/Fri/Sat -> Sun/Mon 40-80h (intraday DST-adjusted 48-50h: 49h + Sun-Fri UTC offset, 4h EDT / 5h EST); holiday = span covers a computed US federal holiday 1998-2026 (Good Friday via computus, observance shifts, + 2025-01-09); else UNEXPLAINED (each listed). Hole map: zero-bar dates in [first,last] excl. Saturdays + listed holidays.
- Bad ticks (instrument-scaled, % of price): |dClose| > 1.5% of prev close (across_gap if gap > threshold), wick (H-L) > 2.5% of close, H or C == next session's reopen open (3dp) after such a gap (feed-contamination class). All flagged -> anomalies.csv; nothing deleted or fixed.
- Cross-validation: same-timeframe overlap equality; t500 = groups of 5 consecutive t100 (all 5 phases swept from file start, exact OHLCV + span); t300 = groups of 3; t100/t750 vs groups of 100/750 t1 ticks (mid and bid); daily H/L of finest frame vs h4/d1 under BOTH day definitions: printed date and DST-aware session day (open 22:00 UTC EDT / 23:00 UTC EST); --synth-t500 builds t500 from t100 groups of 5 phase 0, marked SYNTHETIC (on XAUUSD native t500 matched phase 3, 375380/375380 exact, so synthetic phase-0 grid is not bit-identical to the native chart).
- Digest: per-year bars/day, implied ticks/day = bars/day x tick size, median min/bar, avg/median range and % of close; cost ratio = spread / avg range (base 1.0, stress 2.0 per unit = 1.0/2.0 pips); hourly density on printed hours; Feb-Mar 2026 blowoff/crash metrics; weekend seam drift = reopen - prior close. Timezone: session-open first-bar hour histogram of finest timeframe vs the 21:00/22:00 UTC boundary (DST-shifting).
- Budget: REPORT.md hard-capped at 15 KB (long lists truncated here; full detail in receipt.json / anomalies.csv). Prices 2dp, percentages 2dp, timestamps full date+time as printed

[truncated at 15 KB budget; full detail in receipt.json / anomalies.csv]
