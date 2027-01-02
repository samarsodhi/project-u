---
title: "Air, Water & Cleaning"
aliases: [u-setup-air-water, air-water-setup, air-water, u-air-water]
tags: [u-setup, air-water, robotics]
status: evergreen
created: 2026-10-10
updated: 2027-01-02
---

[[index|← Back to Home Overview]]

# Air, Water & Cleaning

Master technical specification for whole-home environmental wellness: 5 dedicated True HEPA purifiers, optical NDIR CO₂ monitoring, walk-in closet dehumidification, water hardness treatment, and the robot vacuum-mop vanity bay.

---

## 1. Air Quality & Purification Matrix

| Need | Tier 1: High-Quality VFM | Tier 2: High-Quality Unconstrained | Top Failure Mode & Reddit Insight |
| :--- | :--- | :--- | :--- |
| **Purifiers ×5 (Bedrooms & Public)** | **[Recommended]** [Coway Airmega 150 (`AP-1019C`)](https://www.amazon.in/dp/B08GJ57MKL) (CADR 303 m³/h, slide-out washable nylon pre-filter, 8,500-hr Green HEPA H13, 7-yr motor warranty, 8.8 durability, ₹14,999 ea) | [Coway AirMega Storm (`AP-1516D`) / Airmega 300 (`AP-1515G`)](https://cowayindia.in/) (CADR 492–575 m³/h, dual-suction BLDC motor, dual washable pre-filters, ₹29,900–₹34,900 ea) | Coway 150 has zero oscillation failure points; vacuum washable pre-filter every 15 days. Disqualify US-import `Coway 250` (no official India filters) and `Coway Aim AP-0623B` (`r/AirQuality`: oscillation base clicks after 3–6 mo and motor hums on nightstands). |
| **CO₂ Monitor (Master BR)** | **[Recommended — SG Carry]** [SwitchBot Meter Pro (CO₂ Monitor)](https://www.switch-bot.com/products/switchbot-meter-pro-co2-monitor) (Swiss Sensirion NDIR sensor, passive glare-free LCD, 12-mo 2× AA primary battery, local BLE, 8.4 durability, 8.5 overall, **`₹7,185 ($77)` / `S$100` SG carry** via Lazada/Horme/iShopChangi vs. `₹11,979` Desertcart IN) | [Aranet4 HOME Wireless Indoor CO₂ Monitor](https://aranet.com/en/home/products/aranet4-home) (Latvian NDIR laboratory precision, passive E-Ink, 2-yr AA primary battery, 9.5 durability, 3.3 VFM at $3.26\times$ price, 8.2 overall, ~₹23,500 / €199) / [AirGradient ONE Open-Source Monitor](https://www.airgradient.com/) (~₹18,500) | Disqualify monitors with internal Li-Po rechargeable pouches (swelling hazard from 24/7 charging). SwitchBot and Aranet4 operate on standard AA dry cells with zero internal fans. Perform quarterly 10-minute outdoor fresh-air calibration on SwitchBot to reset baseline NDIR drift. |
| **Walk-In Closet Humidity Control** | **[Recommended]** **Master Suite Daikin VRV Dry Mode Protocol + 15mm Door Undercut** (₹0 hardware; pulls 1.5–2.0 L/hr condensate; keep door cracked during monsoons) + 2× Absorba 800ml Desiccant Boxes in shoe drawers (9.0 durability, 9.2 VFM, 9.0 overall, ~₹800) | **Tier 2: None justified ($\text{VFM} < 3.0$)** — Lock Tier 1 | Standalone compressors (`Origin Novita ND 298` ₹24.5k–₹28.5k, `Honeywell 10L` ₹21,990; $>25\times$ cost, `1.0 VFM`) dump warm exhaust (raising closet temp 2°C–3°C) and closet lacks a 6A socket. Daikin VRV pulls 1.5–2.0 L/hr externally with zero heat penalty. Reject `Eva-Dry E-500` (saturates in 48h) and heating rods (silk fire risk). |

---

## 2. Water Quality & Treatment Matrix

| Need | Tier 1: High-Quality VFM | Tier 2: High-Quality Unconstrained | Top Failure Mode & Reddit Insight |
| :--- | :--- | :--- | :--- |
| **Water Quality Testing** | **[Recommended]** [IHS Lab Hyderabad: General Potability Test (Physical + Chemical + Bacteriological)](https://ihs.org.in/lab/wqt.html) (Covers complete borewell/municipal potability baseline, 8.8 overall, ₹2,400) / [Equinox Labs Basic Drinking Water IS 10500 Panel](https://www.google.com/search?q=Equinox+Labs+Basic+Drinking+Water+IS+10500+Panel) (NABL accredited, ₹2,200) | [Eurofins / SGS India Comprehensive Heavy Metals & Pesticides Suite](https://www.google.com/search?q=Eurofins+%2F+SGS+India+Comprehensive+Heavy+Metals+%26+Pesticides+Suite) (ICP-MS trace metal & pesticide analysis, 4.5 VFM at $2.8\times$ price, 8.3 overall, ₹6,800) | Sampling stagnant plumbing sediment skews test; run taps for 5 minutes before bottle collection to sample true high-rise reservoir chemistry. |
| **Water Softening & Scale Control** | [BSH / 3M Inline Polyphosphate Filter](https://www.bosch-home.in/) on Washer Cold Inlet (~₹1,800) + [Kent 5.5L Point-of-Use Bathroom Softener](https://www.kent.co.in/) (True cation-exchange resin, manual salt regeneration, 8.0 durability, 9.0 VFM, 8.2 overall, ₹12,500–₹14,950; ~₹15,300 total) | **[Recommended]** [ZeroB Nano Soft Automatic Water Softener](https://www.zerobonline.com/) (Food-grade ion-exchange resin, automated brine regeneration, 8.6 durability, 6.4 VFM at 2.03× price, 8.3 overall, ₹27,000–₹35,200) | Disqualify "3M WFS-050" (phantom model not in 3M's catalog). Shower cartridges (WaterScience) do not soften water or reduce dissolved Ca2+/Mg2+. True ion-exchange resin removes scale minerals; at live street pricing (~₹31,100 avg vs ~₹15,300 Kent + inline), `ZeroB Nano Soft` clears $\text{VFM}_2 \ge 3.0$ (`6.4 VFM`) and wins Overall (`8.3` vs `8.2`). |

---

## 3. Floor Robotics & Spot Care Matrix

| Need | Tier 1: High-Quality VFM | Tier 2: High-Quality Unconstrained | Top Failure Mode & Reddit Insight |
| :--- | :--- | :--- | :--- |
| **Robot Vacuum & Mop (Dining Vanity Bay)** | [Dreame L50 Ultra CE](https://www.amazon.in/dp/B0GX5HFRHZ) ([Dreame India Store](https://in.dreametech.com/products/l50-ultra-ce)) (Dual 180 RPM spinning rotary mops, auto-empty, ₹53,999 sale / ₹64,999 reg) + [Dreame Official Direct Water Hookup Kit](https://in.dreametech.com/) (~₹9,999, plumbed to dining vanity 1/2" cold feed + 32mm drain, 8.2 durability, 8.8 VFM, 8.5 overall, ₹63,998–₹74,998) | **[Recommended]** [Roborock Qrevo S Pro](https://www.amazon.in/dp/B0GLGGYRH9) (₹75,169 Keepa 90d median / ₹89,990 Roborock India; **Robot: `353 × 350 × 96.5 mm`** [`13.78×13.90×3.80"`], **Dock: `340 W × 487 D × 519 H mm`** [`13.39×19.17×20.43"`], `~265 mm` upper tank tower; dual 200 RPM spinning mops, LiDAR, detachable 1-piece washboard tray, 8.8 durability, 8.4 VFM at $1.17\times$ under $k=2.5$, 8.8 overall) / *Edge Upgrade:* [Qrevo Edge](https://roborockindia.com/) (₹1,34,990, 8.3 overall) | Dual rotating mops (180–200 RPM) required for vitrified tile scrubbing; reject passive drag pads. Disqualify `Ecovacs` (map drift) and `Dreame L50s Pro Ultra` (100°C boiler scales solenoids). `r/Roborock` field check: solenoid leaks can pool unseen under the dock (Error 13 IR corrosion)—use a thin waterproof mat and OEM cleaner only. Inside the `2D p. 9` vanity (`390 mm` clear W × `450+20 mm` D, `210 mm` floating gap under `545 mm` Slab-2 quartz), the `~265 mm` tower clears the closed shutter and the `96.5 mm` robot clears the `210 mm` gap, but top-lift tanks need `~800 mm` H (vs. `692–710 mm` under counter)—leave `~400 mm` cord slack + PTFE foot sliders to slide the dock out `~250 mm` for refills. |
| **Spot Cleaning (Owned)** | **[Recommended]** **Retain Owned Dyson V15 Detect Total Clean Extra** (₹0; Fluffy Optic laser head, hair screw tool, spare HEPA filters) + [Kärcher WD 3 V-17 Wet & Dry Vacuum](https://www.amazon.in/dp/B07YDJ5W6F) (For balcony soil/water, 8.4 durability, 8.8 overall, ₹5,699–₹6,999) | **Tier 2: None justified ($\text{VFM} < 3.0$)** — Lock Tier 1 | Disqualified phantom `Dyson Gen5detect` (no India launch) and `Miele Triflex HX2` (6.8 BIFL score; latch failure). `Miele Complete C3` (₹44,000–₹54,990 at $7.1\times$) fails the $\text{VFM}_2 \ge 3.0$ gate (`1.0 VFM`). Owned Dyson V15 + Kärcher WD 3 covers all dry and wet/dry needs. |

### Floor Robotics Scope Boundary & Audit Lock

* **Mandatory Architecture & Selection Gates:**
  1. **De-Marketed Suction Threshold (5,000–7,000 Pa):** 25k Pa marketing claims rejected; airflow and roller agitation govern hard vitrified tile pickup. Owned Dyson V15 covers deep-pile rugs.
  2. **Mandatory Automated Wet Mopping (Active Dual Rotary Mops):** Passive trailing drag pads and dry-only vacuums are strictly disqualified. The machine must feature active counter-rotating spinning mops (180–200 RPM) with automated dock-side pad washing and hot-air drying to clean glazed vitrified tile across `2,880 sft` SBUA (`plans-drawings.md`).
  3. **Lipid Emulsification (50°C–55°C or Detergent Dosing):** 50°C–55°C warm water or detergent injection required for kitchen tadka/oil residue. 80°C+ scalding claims rejected due to rapid calcification and dock sludge acceleration.
  4. **Washboard Sump Hygiene:** Either a fully detachable 1-piece washboard tray (Roborock architecture) or an automated plumbing hookup kit (direct drain) to prevent anaerobic wastewater sludge.
  5. **Firmware Stability:** Rock-solid LiDAR SLAM navigation; ECOVACS permanently disqualified due to phantom map drift.
  6. **Monsoon Anti-Mildew (Hot-Air Drying $\ge 45^\circ\text{C}$):** Mandatory hot-air pad drying to prevent sour bacterial odors.

* **Explicit Non-Requirements (Locked Against Re-Audit Disqualification):**
  1. **Dock Mop-Detachment Not Required:** Living room 12–15mm wool rug is protected via app boundary ("No-Mop Zone") and spot-cleaned using the owned Dyson V15. Mechanical dock-side mop-dropping mechanisms introduce failure-prone moving parts and are explicitly omitted from selection gates.
  2. **Ultra-Low Profile ($\le 8\text{ cm}$) Not Required:** Standard 9.7–10.3 cm LiDAR turret height clears all Unit B4206 floating consoles (designed at $\ge 200\text{ mm}$ floor clearance). Retractable laser turrets add unneeded mechanical complexity.
  3. **40 mm Extreme Obstacle Climbing (EasyLeap) Disqualified:** Unit B4206 has flush single-level floors ($\le 10\text{ mm}$ transitions). Motorized 40 mm climbing wheels (`Dreame EasyLeap` on L50s Pro Ultra) aggressively mount low-profile dining chair sleds and cantilever rails, causing high-centered stranding that cannot be toggled off in firmware. Standard $\le 20\text{ mm}$ chassis wheels are mandated.