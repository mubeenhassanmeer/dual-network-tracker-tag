# Dual-Network Smart Tracker Tag (AirTag-style, iPhone + Android)

**Find your keys, bag or bike — on any phone, without GPS, SIM or charging for a year.**

A coin-cell Bluetooth tag that is located by the millions of phones around it. Nearby phones hear its beacon, attach their own location, encrypt it and upload it; only the owner can decrypt where the tag is. The goal: one tag that works with both **Apple Find My** and **Google Find Hub**.

**Status:** 🚧 In progress · research, architecture, hardware spec and product plan complete · prototype phase next
**Role:** Sole designer — research, hardware, firmware plan, product strategy

---

## The need and the gap
- Smart trackers are a **~USD 0.7 billion market in 2025, growing 9–13 % a year** ([Grand View Research](https://www.grandviewresearch.com/industry-analysis/smart-tracker-market-report), [Mordor Intelligence](https://www.mordorintelligence.com/industry-reports/smart-tracker-market)).
- In Pakistan, **about 91 % of phones run Android and only about 9 % run iOS** ([Statcounter, Aug 2026](https://gs.statcounter.com/os-market-share/mobile/pakistan)).
- Yet local trackers on sale are mostly **iPhone-only** Find My tags. Most of the market cannot use them.
- **The gap:** a dual-network tag with ≥ 1-year battery, a loud buzzer and published specs.

## Use cases
Keys and wallets · bags and luggage · bikes and motorcycles · pets' collars · tool kits and equipment · shipment and asset tracking for small businesses.

## How it works
```
[Tag: BLE SoC + CR2032] --beacon every ~2 s--> [Any nearby phone]
                                                   | encrypts its GPS fix with the tag's public key
                                                   v
                                     [Apple Find My / Google Find Hub network]
                                                   ^ owner fetches and decrypts reports
                                     [Owner's phone or web app: map + history]
```
- End-to-end encrypted: the network never sees the location in plain text.
- Rotating keys protect the owner's privacy.
- **Anti-stalking by design:** buzzer and button so anyone who finds the tag can identify it; no features that evade unwanted-tracking alerts.

## Core tech and components
| Block | Choice |
|---|---|
| SoC | Nordic nRF52832 module (prototype) → nRF54L15 / nRF52840 (dual-network product) |
| Power | 1 × CR2032, no regulator, 47 µF burst buffer, reverse-polarity MOSFET |
| I/O | Tactile button, ~4 kHz piezo buzzer, SWD test pads |
| PCB | 2-layer, Ø ≤ 30 mm, strict antenna keep-out |
| Firmware | BLE advertising, key rotation, battery status, low-power sleep, watchdog |
| Target | ≥ 12 months battery (estimated 6–8 µA average → 1.5–2 years) |

## Budget
| Item | Cost |
|---|---|
| Prototype tag (per unit, small batch) | ≈ PKR 1,000–1,500 |
| PCB + assembly order (5–10 pcs) | ≈ USD 15–25 + shipping |
| Dev kit for dual-network work (nRF54L15) | ≈ PKR 6,000–19,000 |

## Plan and deliverables
| Phase | Deliverable | Pass criterion |
|---|---|---|
| 0 | Network proof with an off-the-shelf board | First location report received |
| 1 | Tag firmware | Beeps on press, reports carry battery status, keys rotate |
| 2 | Power optimisation | Measured ≤ 10 µA average (≥ 1 year projected) |
| 3 | Custom PCB (KiCad) | DRC clean, antenna keep-out verified, boards ordered |
| 4 | Enclosure + field test | ≥ 80 % of days with a report in urban use, over 2 weeks |
| 5 | Dual-network research | Find My + Find Hub advertising on nRF54L15 |
| 6 | Product path | Certified ODM samples or own design through Apple MFi and Google certification; PTA approval |

Details: [docs/PROJECT_PLAN.md](docs/PROJECT_PLAN.md)

## Status
- [x] How Find My / Find Hub offline finding works; teardown research
- [x] Hardware spec, power budget, firmware behaviour
- [x] Commercial strategy (white-label vs own certified design)
- [ ] Phase 0 network proof
- [ ] Firmware, PCB, field test

## Legal and ethics
For tracking your own belongings only. Selling RF devices in Pakistan needs PTA type approval; covert tracking of people is illegal. Commercial units must use certified Apple MFi / Google Find Hub paths.

---
*Part of [Muhammad Mubeen Hassan's](https://github.com/mubeenhassanmeer) robotics portfolio.*
