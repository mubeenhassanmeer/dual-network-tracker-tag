# Project plan — Dual-Network Smart Tracker Tag

## 1. Goal
A small coin-cell Bluetooth tag (≈ 25–30 mm) with no GPS, SIM or internet. It only broadcasts BLE beacons. Phones on the Apple Find My network (and later Google Find Hub) pick up the beacon, attach their location, encrypt it with the tag's public key and upload it. Only the owner can decrypt. Target battery life: ≥ 1 year on one CR2032.

Two tracks:
1. **Research track:** open-source firmware on a Nordic nRF52 module, own PCB, self-hosted tools to read reports.
2. **Product track:** certified ODM white-label or own design certified through Apple MFi and Google Find Hub — a dual-network (iPhone + Android) tag.

## 2. Research summary
- **Find My offline finding:** the tag advertises a rotating public key; finder devices encrypt their GPS fix with it and upload; the owner fetches reports by hashed key and decrypts locally. End-to-end encrypted.
- **AirTag hardware:** Nordic nRF52832 (BLE + NFC), Apple U1 UWB, speaker, CR2032 ≈ 1 year. AirTag 2 uses the nRF52840.
- **Android:** Google Find Hub network (Fast Pair extension). Dual-network tags exist; Nordic's nRF54L15 supports both.
- **Prior art:** OpenHaystack (TU Darmstadt), macless-haystack, heystack-nrf5x, openhaystack-zephyr.

## 3. Hardware (tag v1)
| Item | Target |
|---|---|
| Size | ≤ 30 mm round (v1), ≤ 26 mm (v2), ≤ 8 mm thick |
| Power | 1 × CR2032, no regulator (nRF52 runs 1.7–3.6 V) |
| Battery life | ≥ 12 months at 2 s advertising, 0 dBm |
| I/O | 1 button, 1 piezo buzzer, optional LED (not fitted) |
| Programming | SWD pads for a pogo-pin jig |
| Optional v2 | Accelerometer (motion wake), NFC "found item" pad |

Circuit: CR2032 holder → P-MOSFET reverse protection → 47 µF + 100 nF buffer → nRF52832 module (PCB antenna) · button to GPIO · piezo via N-MOSFET from PWM · SWD pads · battery voltage read internally.

PCB rules: 2 layers, 1.0 mm FR-4, antenna at the board edge with full keep-out, battery on the bottom, ground pour with stitching vias, one-sided SMD assembly.

## 4. Firmware behaviour
| Feature | Spec |
|---|---|
| Advertising | 2000 ms default (1000–4000 ms), 0 dBm |
| Key rotation | Small key set, 15 min to 24 h — for privacy, never to evade detection |
| Status byte | Battery level |
| Button | Short press: beep 2 s · long press: beep 10 s |
| Low battery | Below 2.4 V: slower advertising, daily beep |
| Sleep | System ON idle with RTC, unused GPIOs disconnected |
| Watchdog | 60 s |

Power budget (estimate): advertising ≈ 4–6 µA + sleep ≈ 2 µA → ≈ 6–8 µA → realistic 1.5–2 years on 220 mAh.

## 5. Phases
| Phase | Work | Done when |
|---|---|---|
| 0 | Network proof with off-the-shelf board | One decrypted location report |
| 1 | nRF52832 firmware | Button, buzzer, battery status, key rotation working |
| 2 | Power measurement and tuning | ≤ 10 µA average |
| 3 | Custom PCB | DRC clean, boards ordered |
| 4 | Enclosure + 2-week field log | ≥ 80 % of days with a report |
| 5 | App polish | Notifications, history, multi-tag |
| 6 | Dual-network research | Find My + Find Hub on nRF54L15 |

## 6. Product path
| Path | What | Pros | Cons |
|---|---|---|---|
| A. White-label | Certified ODM tag, own brand and packaging | Fast, low capital, certified | Low differentiation |
| B. Own certified design | Apple MFi + Google Find Hub certification | Own IP, dual-network | Months of certification, company required |
| C. Own network | BLE / LoRa gateways for fleets and campuses | Full control, B2B | Not for consumer lost-item tags |

Targets to beat current local products: ≥ 12-month battery, louder buzzer, published water rating, dual-network.

Checklist: company registration → D-U-N-S → MFi enrolment / Google partner contact → PTA type approval → warranty and support.

## 7. Guardrails
1. Anti-stalking: own belongings only; no stealth features; buzzer and button so finders can identify the tag.
2. No private keys or account credentials in the repository.
3. Non-certified use of Apple's network is research only; products use certified paths.
4. Every part and footprint verified against datasheets before ordering.
5. PTA approval for sale; covert tracking of people is illegal under PECA 2016.
