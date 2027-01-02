---
title: "Electrical & Switching"
aliases: [u-setup-  switchboards, circuit-legs, switching-map]
tags: [u-setup, electrical, switching, lighting, smart-home]
created: 2027-01-01
updated: 2027-01-02
status: evergreen
---

[[index|← Back to Home Overview]] · [[false-ceiling-lighting|False Ceiling Lighting]] · [[smart-home-automation|Smart Home & Automation]] · [[plans-drawings|Plans & Drawings]]

# Electrical, Switching & Circuit Schedule

Whole-flat electrical execution, switchboard layout, circuit-leg zoning, `16A` power allocation, modular switchgear, and Day-1 electrician commissioning rules for Unit B4206, anchored to builder `electrical-b6` drawings and the signed 20-Dec-2026 Homz 2D docket. Ceiling drops, fixture coordinates, pelmets, and Chip-on-Board (COB) brand selection live in [[false-ceiling-lighting]]; smart relay and fan hardware matrices live in [[smart-home-automation]].

---

## 1. Core Electrical & Switching Laws

* **Zero New Masonry Switchboxes:** Reuse all existing `electrical-b6` 50 mm Galvanized Iron (GI) backboxes throughout the flat with zero wall chasing. Keep only Homz's contracted `2D` joinery points (`KT NW 6M` fridge side-panel shift `p. 12`, Lobby robot bay `CP` `p. 9`, Utility Janitor `CP` `p. 13`, and Microwave `CP` `p. 12`).
* **Day-1 Smart Scope (`100%` Normal Relay Mode):** Deploy **`6× Shelly 2PM Gen4 + 4× Shelly 1PM Mini Gen4`** (`10` active `16 mm` modules / `16` channels + `1+1` hot spares via Singapore carry-back) across Social Spine, Kitchen, Dining Sit-Out, BR-01 Study, and MBR `S1` (Matter-over-Wi-Fi to owned Echo Dot; Zigbee OFF; zero neon switches on `SW`). Set **`Power-On State = OFF`** on all `10` relays for 3 AM Diesel Generator (DG) safety. Dining Pendant runs `Philips WiZ` `3000K` (`Last State 45%`) behind `DN 8M` `2PM` ch2; Drawing `Velar` gets `1× WiZ E27`; MBR sconces run rockers (`L + N + SW`) + `WiZ GU10` (`Last State 20%`).
* **3-Phase Safety & 2-Way Boundary:** Only **two** smart+2-way loops exist: (1) `DN 8M ↔ KT NW 6M` (feed entire loop + relay from **one tagged Dining MCB**, ferrule-tagged in `KT NW 6M`, with **Dining + Kitchen lighting MCBs on the exact same phase at the DB** to prevent 415V hazard), and (2) `BR-01 E 8M ↔ N 3M` (`2×` East Desk COBs on one single BR-01 MCB, zero cross-phase risk). Keep MBR & BR-02 2-way links pure mechanical.
* **BLDC Fans & Non-Dim COBs:** Keep all `47` COBs, `4` art gimbals, and the Drawing SW lantern non-dimmable ON/OFF. Wire all `4` Brushless Direct Current (BLDC) ceiling fans on **1-way master isolators** with analog wall regulators bypassed completely (zero 2-way fan toggles that drop Wi-Fi or trigger startup beeps).
* **Protection & Wiring Standard:** Fit Type A/F `30 mA` Residual Current Circuit Breakers (RCCBs) and a primary **Type 2 `40 kA` DB Surge Protection Device (SPD)** per [[gotchas-and-tips#2-electrical-grid-surges--inverter-pcb-protection]]. Use `Polycab Green Wire+` / Finolex `FR-LSH` (`1.5 / 1.0 sq mm`), `20 mm` HMS rigid PVC saddled to slab (`<1 m` flex whips, `300 mm` cutout slack), genuine `WAGO 221` lever connectors, room-isolated neutrals at every switchbox, and zero relays above gypsum.

---

## 2. Whole-Flat Switchboard, Circuit & Power Schedule (`electrical-b6` + `dekho` Audited)

[**Open Interactive Switching & Lighting Simulator**](https://samarsodhi.github.io/project-u/static/visualizer/b4206-switching-simulator.html?v=25) *(click any room, switchboard, or rocker to test Day-1 scenes, 2-way links, and mood circuits).*

![Unit B4206 False Ceiling Switching, Circuit Legs & Smart Relay Map](assets/decor/b4206-switching-map.png)

| Builder Board (`electrical-b6`) | Day-1 Hardware | Switch Slots (S1 = Closest to Door) & Execution Rules |
| :--- | :--- | :--- |
| **Drawing Entry `8M` + NE `6M`** | `2× Shelly 2PM Gen4` + `1× WiZ E27` | **Entry `8M`:** **S1** `2×` Foyer COBs (`2PM #1` ch1) · **S2** `4×` Lounge COBs (`2PM #1` ch2, clean 1-way) · **S3** SW Brass Lantern (`2PM #2` ch1) · **S4** `2×` Carpet Gimbals (`2PM #2` ch2) · **S5** External `MD` light (delete `2M` reg + redundant `MD` socket -> `3M` blank). **SE `6M`:** Clean socket/purifier point (no 2-way traveler stuffing `DR 8M`). **NE `6M`:** `Velar` arc lamp (`WiZ E27`). |
| **Living SW `6M*` + SE `3M`** | `1× 2PM Gen4` (`SW 6M`) + `1× 1PM Mini` (`SE 3M`) | **SW `6M*`:** **S1** `3×` North Walkway COBs (`2PM` ch1, 1-way) · **S2** `3×` South Sofa COBs (`2PM` ch2) · **S3** **Puja Walk-In** (`1× 4000K` COB + `4000K` Mirror Halo on **`1M` Panasonic neon indicator**, routed via `+300 mm` ceiling; keep neon strictly off Shelly `SW`; `*`tape clear of `2.3 m` sofa; never North low TV wall). **SE `3M`:** **S1** `2×` North Art Gimbals (`1PM Mini`). Keep `Anchor 230V` ding-dong on builder foyer bell point (mount owned `Tapo` cam `8 ft+` above `MD`). |
| **Dining SE `8M` + Sit-Out `4M`** | `1× 2PM Gen4` (`8M`) + `1× 1PM Mini` (`4M`) | **SE `8M`:** **S1** `4×` Dining COBs (`2PM` ch1, **2-way ↔ Kitchen NW `6M` S4** on **one Dining MCB**, ferrule-tagged in `KT NW 6M`, Dining+Kitchen MCBs on **same phase at DB**) · **S2** Dining Pendant (`2PM` ch2 Normal Mode + `WiZ` `3000K` `Last State 45%`). Delete `2M` reg -> `2M` blank. **Sit-Out `4M`:** **S1** `2×` IP65 on **`1× 1PM Mini Gen4`** (sunset schedule `6:30–10:30 PM`). |
| **Lobby North `6M` + Vanity Bay** | Mech `6M` + `1× 1PM Mini` (Vanity Bay) | **Verified North wall (not West):** Keep `LB N 6M` **100% relay-free & cool** beside stiff `20A` `G2` wires: **S1** Vanity `3000K` Mirror Halo (pull physical `1.0 sq mm` `SW` leg to **`1× Shelly 1PM Mini Gen4`** in dry upper Vanity driver bay on same MCB; or Lobby West `2M` if tight) · **S2** Lobby `1×` COB (mech) + BR-03 Bath light + `150 mm` exhaust + `G2` (pop plate Day 1; `1M 20A SP` neon if needed). **Robot Bay:** High (`>= 600 mm`) IP44 `6A` socket (`"KEEP ON"`). |
| **Kitchen NW `6M` + E `6M` + Power** | `1× Shelly 2PM Gen4` + Existing `16A` | **NW `6M`** (Homz `2D p. 12` Fridge side-panel shift inside enclosed `>= 50 mm` metal/FR box): **S1** Under-Cab `4000K` (`2PM` ch1, hardwired) · **S2** `6×` COBs (`2PM` ch2) · **S3** `900 mm` BLDC Fan 1-way isolator (bypass reg -> `2M` blank) · **S4** 2-Way Dining COBs (tagged Dining MCB; **same phase as Kitchen MCB at DB**). **E `6M`:** **S1** Utility IP65. **Existing Heavy Points (`electrical-b6`, zero new chased boxes):** Reuse builder's `5` existing `16A` boxes (`2× 3M` West wall: assign 1 dedicated breaker for `3.6 kW` oven, `P1` for Fridge; `6M P1/P2` SE wall; `4M` East hob/Induction Domino) + `KT E 2M` high chimney point (tap a high surface spur at `2,400 mm` AFF inside chimney loft for `Heiman` PNG gas alarm, `"KEEP ON"`) + `KT S 3M` (`LG RO`) + Homz `2D p. 12` Microwave `CP`. |
| **Utility Power & Janitor** | Existing `P3/P4` + `G3` + `2D` `CP` | Retain builder **`UT W 6M` (`P3/P4`)** twin `16A` Washer & Dryer box in place (drop appliance cords through a clean `50 mm` rear cutout/grommet in the `665 mm` quartz folding slab if `P3/P4` sits above slab — zero box relocation or extra isolator boxes) + reuse existing builder **`UT W G3`** for Steam Iron + Homz `2D p. 13` internal Janitor `CP` (`Dyson V15` dock, `1,400 mm` AFF). |
| **Puja, Linen & MBR Suite** | `1× 1PM Mini` (`MB E 4M S1`) + Mech 2-Way | **Puja Walk-In:** Blank builder low `PJ 4M` inside `W1`; controlled from **`LV SW 6M` `S3` (`1M` neon indicator)** — tape sofa reach Day 1 (if sofa blocks reach, add `₹80` inner-frame switch). **Linen:** **S1** `6W–9W` `4000K` bulkhead on builder ceiling point (confirm existing builder switch Day 1; else plain ₹80 inner-frame switch); `Flint 2`/`DRC-100A` DC-UPS on dedicated labeled MCB. **MBR Entry `4M`:** **S1** Alcove COB + **NE Dresser `4000K` Mirror Halo + `4000K` Gold Glass LED** (1-way on **`1× 1PM Mini Gen4`**, kills forgotten dresser light via Goodnight; hairdryer in MBR Bath `4M` or East `6M`) · **S2** **`2×` East COBs (`E700`, 2-way ↔ `R 8M S2`)** · **S3** **`4×` Bed/Wardrobe COBs (`W700/W2000`, 2-way ↔ `R 8M S3`)** · **S4** Builder `FL`. **L `4M`:** **S1** Left Sconce (`L+N+SW` + `WiZ GU10` `Last State 20%`). **R `8M`:** **S1** Right Sconce (`WiZ GU10` `Last State 20%`) · **S2** 2-way `2E` COBs · **S3** 2-way `4W` COBs · **S4** Smart+ Fan 1-way isolator (`7M/8M`; pop plate Day 1 for `<= 1` socket). **East `6M+2M+2M`:** `Beryl AX` + `Coway`. **Balcony `4M`:** **S1** `2×` IP65. |
| **BR-01, BR-02, BR-03 & 4× Baths** | `1× 2PM Gen4` (`B1 E 8M`) + Mech Rest | **BR-01 (`N 3M ↔ E 8M`):** **S1** `2×` East Desk COBs (`E700`, 2-way -> `E 8M` **`2PM` ch1** on single BR-01 MCB) · **S2** `4×` West/Center COBs (`W700/W1900`, mech 2-way) · **S3 (`N 3M`)** `FL`; **`E 8M`** adds **S3** Bookshelf `3000K` LED (**`2PM` ch2**, 1-way) · **S4** `1,200 mm` BLDC Fan (1-way); `E 4M` for desk (`ScreenBar Pro`); pull **ceiling Cat6** from West `RJ45` to East desk. **BR-02 (`SE 8M ↔ SW 4M`):** **`SE 8M`:** **S1** `5×` COBs (1-leg 2-way ↔ `SW 4M S1`) · **S2** North Niche `3000K` LED · **S3** `1,200 mm` BLDC Fan (1-way); **`SW 4M`:** **S1** 2-way COBs · **S2** `Henka` sconce (**tape daybed clear of `SW 4M`**); NW sconce on inline switch; blank buried `FL`. **BR-03 (`SW 4M`, `SE 8M`):** Strip socket from `SW 4M` Day 1 (`SE 8M`/North `6A` for `Coway`): **S1 `~7 m 3000K` Wash (default!)** · **S2 `2×` East Palki COBs (`E1750`)** · **S3 `3×` West Sangat COBs (`W1200`)** · **S4 Glass Bay `3000K` LED**; delete `SE 8M` reg; blank North coax & buried `FL`. **4× Baths (`G1/G2/G4/G5`):** Pop 1 plate Day 1; buy **`1M 20A SP` neon** only if builder used `2M` and ganged exhaust with bath light. |

---

## 3. Circuit-Leg Split Rationale (2-Leg vs. 1-Leg Design)

*Rule: Because all 47 ceiling COBs are non-dimmable ON/OFF, split a room into 2 legs only when two daily sightlines or activities run independently. Keep 1 leg where uniform light is needed or a separate task/mood fixture handles low-light use, preventing switch-hunting and wasted builder box modules (`3M/4M/6M/8M`).*

| Room | Ceiling Legs | Primary Design Rationale |
| :--- | :--- | :--- |
| **Drawing + Foyer** | `2 legs` (`2 Foyer + 4 Lounge`) | Answering the door for deliveries or shoes lights only the entry zone without blasting the formal lounge. |
| **Living Room** | `2 legs` (`3 N Walkway + 3 S Sofa`) | Keeps the 3 sofa COBs OFF during TV viewing while lighting the North passage to kitchen, dining, and bedrooms. |
| **Master Bedroom (MBR)** | `2 legs` (`2 East + 4 Bed/Wardrobe`) | Prevents pillow glare for a sleeping partner when someone walks to the bath or dresser; Alcove COB sits on a separate 3rd leg. |
| **BR-01 Study / Guest** | `2 legs` (`2 East Desk + 4 West/Center`) | Gives clean Work-from-Home (WFH) desk lighting for calls without over-lighting the guest bed behind the camera. |
| **BR-03 Gurudwara** | `2 legs` (`2 East Palki + 3 West Sangat`) | Supports quiet daily Paath over the Palki without flooding the West wardrobe and seating zone; cleaning or gatherings turn on all 5. |
| **Dining Room** | `1 leg` (`4 COBs`, 2-way to Kitchen) | One table fills the room so half-lighting looks lopsided; low-light meals run on the dimmed `3000K` Pendant leg (`S2`), saving a switch slot and relay channel. |
| **Kitchen** | `1 leg` (`6 COBs`) | Cooking around knives and gas needs uniform, shadow-free light; late-night water runs already use the separate `4000K` Under-Cabinet LED leg (`S1`). |
| **BR-02 Kabir's Room** | `1 leg` (`5 COBs`, 2-way to Bed) | Built for a 6-year-old's muscle memory with one clean entrance rocker; study and bedtime already use dedicated lamps (`Henka`, `Semer`, niche LED). |
| **Lobby, Puja Walk-In & MBR Alcove** | `1 leg` (`1 COB` each) | Single-fixture zones cannot split; each runs on one dedicated or ganged leg. |

---

## 4. Modular Switchgear, Blank Plates & Electrician Day-1 Gates

### A. Panasonic Modular Switchgear BOM (Laxmi Electricals, North Gate)
Builder plates are **Panasonic two-tone** (brushed metallic silver frame + matte graphite modules). Builder foot-lamp (`FL`) boxes exist in MBR Entry, BR-01 Entry, BR-02 East (buried), and BR-03 West (buried); **Lobby has zero builder `FL`**.
* **`10×` `2M` Blanks:** Covers all `8` deleted analog fan regulators (Drawing, Living, Dining, Kitchen, MBR, BR-01, BR-02, BR-03) + deleted `MD` socket + BR-03 North TV coax.
* **`1×` `4M` Blank + `2×` `FL` Blanks:** Blank buried low `PJ 4M` inside Puja `W1` plus buried BR-02 East and BR-03 West wardrobe `FL` boxes (zero masonry wall punching).
* **`1×` `1M 6A/10A` Indicator Switch:** Matching Panasonic 1-way neon/LED indicator switch for `LV SW 6M` `S3` (ganged Puja COB + `4000K` Mirror Halo; flags forgotten light behind hidden door).
* **`2×` `3000K` `1W–2W` Louvered Step Lights:** Fit open builder `FL` boxes in MBR Entry and BR-01 Entry.
* **Conditional Items (Verify Day 1 First):** `1× ₹80` plain surface 1-way switch for Linen inner wood frame (only if builder light is unswitched behind `Hidden Doors 1`; same fallback for Puja if sofa blocks `LV SW 6M`), and **`1M 20A SP` (single-pole) indicator** switches for bath geysers (`G1/G2/G4/G5`) only if builder used `2M` switches and ganged `150 mm` exhaust with bath light.

### B. Electrician Day-1 Commissioning & Rough-In Checklist
* [ ] **Polarity, Protection & Conduit:** Scan `FR-LSH` QR holograms; run a Day-1 phase/neutral polarity audit (zero switched neutrals causing COB ghosting); fit Type 2 `40 kA` DB SPD + Type A/F `30 mA` RCCB/RCBO; saddle `20 mm` HMS rigid PVC to slab (`<1 m` flex whips, `300 mm` slack at every cutout, genuine `WAGO 221`, perimeter wire dressing inside `50 mm` GI boxes, zero relays above gypsum).
* [ ] **Pop Plates & Verify Site Clearances:** Pop plates Day 1 on `MB R 8M` (confirm `<= 1` socket for both MBR `2E+4W` 2-ways + moved BLDC fan isolator), `B1 N 3M` (`3` switch slots for BR-01 `2E+4W` + `FL`), `B3 SW 4M` (strip any builder socket for `S1–S4`), `LB N 6M` + Lobby West `2M` (route physical `1.0 sq mm` `SW` wire to upper Vanity bay `Shelly 1PM Mini`), and `1` bath plate (`G1–G5`). Verify `CJB` location (Drawing NE vs. Linen Store), Drawing East wall MCB (`2D p. 3`), `LV SW 6M` reach past the `2.3 m` Family Sofa, BR-02 daybed clearance off `SW 4M`, and Linen light switch.
* [ ] **DB Phase Lock, Mood Drops & Door Camera Prep:** Wire Dining↔Kitchen 2-way on **one tagged Dining MCB** AND put **Dining + Kitchen lighting MCBs on the exact same phase at the DB**. Pull neutrals to all boxes and `L + N + SW` (same MCB) to Dining pendant canopy and L/R MBR bedside boxes. Retain builder `230V` bell circuit on `Anchor` ding-dong (`1` spare Foyer DB DIN slot reserved for future video bell) and drill one concealed `8–10 mm` lintel pass-through above Main Door before painting if owned `Tapo` camera is plug-in DC.
* [ ] **Heavy Power, Joinery Boxes & Low-Voltage:** Assign `1` dedicated West `3M` Kitchen breaker for the `3.6 kW` oven; tap a high surface spur off `KT E 2M` at `2,400 mm` AFF inside chimney loft for the `Heiman` PNG gas alarm (`"KEEP ON"`). Fit an enclosed `>= 50 mm` metal/FR box on the Fridge side-panel (`KT NW 6M`) and high (`>= 600 mm`) IP44 cover on Homz's Lobby robot `CP`. Hardwire Kitchen under-cabinet and wardrobe 230V LED drivers to wall switches (ban touch/wave sensors). Pull BR-01 ceiling Cat6 from West `RJ45` to East desk, put `Flint 2`/`DRC-100A` DC-UPS on a dedicated labeled MCB, and align all `3` cassette VRV controllers at `1,400 mm` AFF.
* [ ] **Commissioning & Laminated Schedules:** Carry full SG Shelly kit (`7× 2PM + 5× 1PM Mini`, incl. `1+1` spares); bench-test `1× WiZ E27 + 1× Atomberg` before bulk fans/bulbs; lock **`Power-On State = OFF`** & **Matter-over-Wi-Fi only (Zigbee OFF)** on all `10` active relays; paste laminated circuit schedules inside DB and switchbox lids.
* [ ] **Preserve Dummy Conduits:** Never let painters skim plaster over builder dummy electrical/data conduits or junction boxes; fit matching Panasonic blanking plates and log photo measurements before wall closing.