---
title: "Audio & Entertainment"
aliases: [u-setup-audio, audio-setup, audio, u-audio]
tags: [u-setup, audio, av, tv]
status: evergreen
created: 2026-10-10
updated: 2026-12-25
---

[[index|← Back to Home Overview]]

# Audio & Entertainment

Master technical specification for whole-home wireless audio and entertainment: Dolby Atmos soundbar (drawing room 65" TV on West wall), multi-room standalone music (Sonos Era 300), zero speakers in BR-03 Gurudwara, and concealed AV cabling.

---

## Audio & AV Equipment Matrix

| Need | Tier 1: High-Quality VFM | Tier 2: High-Quality Unconstrained | Top Failure Mode & Reddit Insight |
| :--- | :--- | :--- | :--- |
| **TV Display (Drawing West)** | **[Recommended & Owned] Sony Bravia 65" 4K LED (`XBR-65X90CH`)** (₹0; universal dual-voltage 100V–240V 50/60Hz verified on internal APS-435 PSU board; direct 230V connection via Indian cord; 8.6 durability, 8.9 overall) | [Sony XR-65A95L QD-OLED](https://www.sony.co.in/) (Self-lit QD-OLED, heatsink panel, 9.0 durability, ₹3.60L–₹3.90L) / [LG 65" G4 OLED](https://www.lg.com/in/) (Micro Lens Array heatsink panel, 5-yr panel warranty, ₹2.30L–₹2.50L) | Sony X900H/X90CH eARC handshake dropouts resolved by setting Audio Output to eARC Auto and Pass-through mode. Direct 230V internal board eliminates step-down transformer hum and console heat. |
| **TV Soundbar (Drawing) (decided)** | **[Recommended & Owned]** [Sonos Arc Ultra](https://www.amazon.in/dp/B0F633F2W2) (Black, delivered Wed, Oct 21, 2026; Sound Motion 9.1.4 Atmos, eARC to Sony 65", 9.2 durability, 9.2 overall, ₹0 / ₹99,999 MRP benchmark) | [Sennheiser AMBEO Soundbar Plus](https://www.sennheiser-hearing.com/en-IN/p/ambeo-soundbar-plus/) (7.1.4 virtualization, 8.8 durability, ₹99,990) / [Samsung HW-Q990D](https://www.samsung.com/in/audio-devices/soundbar/q990d-black-hw-q990d-xl/) (11.1.4 Wireless Atmos, dual HDMI 2.1 4K@120Hz pass-through, 8.5 durability, ₹89,990–₹94,990) | Samsung HW-Q990D wireless satellite backhaul clashes with 5GHz home Wi-Fi; Sonos Arc Ultra provides zero-satellite architectural integration. Mount with $\ge 150\text{ mm}$ clearance below TV for upward drivers; route eARC via 50mm in-wall conduit. |
| **Drawing Room Music** | **[Recommended]** **Retain Owned Sonos Era 300** (₹0 / ₹38,249 sale benchmark; ₹44,999 MRP) standalone on sofa plinth / [Audio Pro Addon C10 MkII Multi-Room Speaker](https://www.google.com/search?q=Audio+Pro+Addon+C10+MkII+Multi-Room+Speaker) (Scandinavian audiophile AirPlay 2, ₹39,900) | [Dual Sonos Era 300 Stereo Pair](https://avstore.in/products/sonos-era-300) (Add 2nd Era 300 for true wide spatial stereo stage, ~₹38,249 incremental sale price) | Pairing Era 300 as TV surrounds permanently disables Bluetooth and 3.5mm line-in; keep standalone in Drawing room for music fidelity. Disqualified KEF LSX II LT (5.5 BIFL score; proprietary inter-speaker cable and app failures). |
| **BR-03 Sacred Space** | **[Recommended & Locked Governance] Zero Speakers / Zero Audio Equipment** (₹0; sacred protocol mandates complete acoustic silence, reverence, and zero electronic playback hardware inside the Gurudwara) | None (Ban all smart speakers, voice assistants, Bluetooth dongles, and wired hi-fi hardware in BR-03) | Electronic playback devices and microphones breach sacred sanctity. Maintain pure acoustic silence; human recitation only. |
| **Balcony & Portable Sound** | [JBL Charge 5](https://www.jbl.com/) (IP67 waterproof/dustproof, 40W, 20-hr battery, 7.7 durability, 9.2 VFM, 8.2 overall, ₹14,999) / [JBL Xtreme 4](https://www.jbl.com/) (IP67, tool-free replaceable `Battery 400`, 8.8 durability, ₹24,999) | **[Recommended]** [Sonos Move 2](https://avstore.in/products/sonos-move-2) (24-hr user-replaceable battery pack, stereo acoustics, Auto Trueplay, native Sonos multi-room sync with owned `Arc Ultra`, IP56, wireless base, 9.0 durability, 5.3 VFM at 2.55× price, 8.3 overall, ₹38,249 at AVStore/Croma) | Disqualified `Sonos Roam 2` (4.5 BIFL score; 0V deep-discharge lockup). At live street pricing (₹38,249 vs ₹14,999 `JBL Charge 5`), `Sonos Move 2` clears $\text{VFM}_2 \ge 3.0$ (`5.3 VFM`), clears $\ge 8.0$ durability (`9.0` vs `7.7` glued-cell `Charge 5`), and wins Overall (`8.3` vs `8.2`). |
| **TV Cabling & Mounting** | **[Recommended]** [Rife / Brateck Heavy-Duty Cold-Rolled Steel VESA 400×400 Tilt TV Wall Mount](https://www.rifeindia.com/) (75kg load, 2.0mm SPCC steel, 8.8 durability, ₹2,499) + [Honeywell Certified HDMI 2.1 eARC Cable (`HC000013/HDM/2M`)](https://www.amazon.in/dp/B08HRG2MB5) (48 Gbps braided, 2m, ₹1,299; ₹3,798 total) | **Tier 2: None justified ($\text{VFM} < 3.0$)** — Lock Tier 1 | `r/hometheater`: budget tilt mounts sag if riding near weight limits; 75kg cold-rolled steel gives 3× margin on 65" Sony. `Vogel's` (₹14,900+, `5.37×` bundle) & `Sanus VLT7` (~₹35k) fail $\text{VFM}_2 \ge 3.0$ (`1.0 VFM`). Mandate 50mm internal PVC conduit with sweeping elbows in Homz TV panel. |

---

## Architectural & Site Integration Requirements
* **Homz Drawing TV Unit Coordination (West Wall):** Drop the faux-marble `4929 LU` panel and black accent boxes. Finish West TV wall (left of Main Door `MD`) in `Royale Glitz Ultra Matt (0765)` (optional mineral limewash) to kill North window sidelight reflections. Mount monolithic floating credenza (`424 1D Cinnamon Hickory`, `2,300 mm` unbroken top) on M10 expansion French cleats at `345 mm` FFL (`220–250 mm` if `E.P.` clears). Run a 50mm smooth-bore internal PVC conduit from TV bracket to cabinet interior.
* **Atmos Acoustic Envelope:** Mount the 65" Sony TV with $\ge 150\text{ mm}$ clear vertical gap above the console deck. Isolate the Sonos Arc Ultra ($1,178\text{ mm}$ wide) on the front deck with zero decorative clutter so upward Sound Motion Atmos channels stay 100% unobstructed.
* **Sacred Room Silence (BR-03 Gurudwara):** Strictly zero speakers, microphones, or audio electronics in BR-03. Reverent acoustic silence maintained throughout.