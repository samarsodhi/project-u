---
title: "Wi-Fi & Internet"
aliases: [u-setup-networking, networking-setup, networking, u-networking]
tags: [u-setup, networking, wifi]
status: evergreen
created: 2026-10-10
updated: 2026-12-31
---

[[index|← Back to Home Overview]]

# Wi-Fi & Internet

Master technical specification for whole-home low-voltage data infrastructure: 100% GL.iNet ecosystem using the owned GL.iNet Flint 2 gateway (OpenWrt, dual-WAN failover) + owned GL.iNet Beryl AX in 1-click Wired AP mode, direct utilization of builder pre-wired in-wall Cat6 room drops, zero external switches, zero ceiling cuts, and inline DC battery backup.

### Locked Architectural Constraints (Non-Negotiable)
* **Zero Ceiling Penetrations:** Prohibit cutting gypsum ceiling boards or pulling overhead conduits for ceiling APs. Ceiling cavities remain reserved exclusively for VRF copper, lighting, and fire sprinklers.
* **Builder In-Wall Cat6 Utilization:** Connect stationary endpoints (Study WFH dock, Master Beryl AX AP, optional future streaming box at Drawing TV wall) directly into the pre-installed Panasonic RJ45 wall plates at 1,000 Mbps. Mount the **`TP-Link Tapo H200` Sub-GHz Leak Hub** (and optional Phase-2 `Home Assistant Green`) inside the ventilated Linen Store equipment shelf beside `Flint 2` (0.5 m Cat6 patch + inline DC buck off the `Mean Well DRC-100A` DC-UPS for 0 ms DG backup).
* **Zero External Switches:** Ban standalone PoE and leaf switches. The owned Flint 2 router's 6 integrated Ethernet ports (2× 2.5GbE WAN/LAN + 4× 1GbE LAN) patch all active wired drops directly (`Tapo H200` sits on the shelf via LAN 1; Study, Master AP, and Kabir/Drawing drops patch to remaining ports). At the Drawing TV console, the Sony 65" TV (capped at 100 Mbps Ethernet) and Sonos Arc Ultra run cleaner over 5 GHz Wi-Fi 6 + HDMI eARC.
* **Local-First OpenWrt Standard:** Reject cloud-dependent mesh systems (Deco, Eero) requiring mandatory vendor cloud logins and telemetry. All routing, WireGuard VPN (900 Mbps), and AdGuard Home DNS run locally.

---

## Equipment & Infrastructure Matrix

| Need | Tier 1: High-Quality VFM | Tier 2: High-Quality Unconstrained | Top Failure Mode & Reddit Insight |
| :--- | :--- | :--- | :--- |
| **Wi-Fi Coverage & Nodes** | **[Recommended]** **Owned GL.iNet Flint 2 Gateway + Owned GL.iNet Beryl AX in Wired AP Mode** (₹0 cash outlay / ₹8,500 benchmark, 8.6 durability, 8.9 overall; wired Gigabit backhaul over builder Cat6) | **Owned GL.iNet Flint 2 Gateway + 2nd GL.iNet Flint 2 Wired AP** (4×4 MU-MIMO heatsink AP, 9.0 durability, 7.2 VFM at $1.71\times$ benchmark, 8.6 overall, ~₹14,500) / [Ubiquiti UniFi Cloud Gateway Ultra (`UCG-Ultra`) + Wired UniFi U6+ / U6 Mesh](https://store.ui.com/) (~₹26,500) | Consumer mesh pucks force cloud logins, and first-gen `UniFi Express (UX)` units run $>65^\circ\text{C}$ and lag under local controller load (`r/Ubiquiti`). Tier 1 (Owned Flint 2 + Beryl AX wired AP) wins at ₹0; upgrade to a 2nd Flint 2 only if a far-corner 5 GHz dip is observed. |
| **Network Switching** | **[Recommended] Direct GL.iNet Flint 2 Integrated 6-Port Switch (2× 2.5GbE + 4× 1GbE, ₹0, Zero External Switches, 8.8 durability, 9.5 VFM, 9.0 overall)** / [TP-Link TL-SG105 5-Port Metal Gigabit Switch](https://www.amazon.in/dp/B000BC7QMM) (₹999–₹1,399, optional) | [Netgear GS308 8-Port Unmanaged Metal Gigabit Switch](https://www.amazon.in/dp/B07PFYM5MZ) (9.0 durability, 7.2 VFM, 8.6 overall, ₹1,599–₹1,899) / [TP-Link TL-SG108 8-Port Metal Gigabit](https://www.amazon.in/dp/B00A121WN6) (₹1,499) | Sony Bravia `X90CH` Ethernet is capped at 100 Mbps (slower than 5 GHz Wi-Fi), and wiring one Sonos speaker while others use Wi-Fi triggers STP broadcast loops on OpenWrt. Keep TV and Sonos on Wi-Fi 6, patch `Tapo H200` (and future Phase-2 `Home Assistant Green`) directly on the Linen Store shelf (DC-UPS backed), and leave the Drawing TV wall port ready for a future streaming box. |
| **Network Backup UPS** | **[Recommended]** [Mean Well DRC-100A DIN-Rail DC-UPS](https://www.google.com/search?q=Mean+Well+DRC-100A+India) (Keep `SVR1` at **13.5V–13.6V float** for SLA charging + **mandatory inline 12V 5A synchronous buck regulator on CH1**, 4.5A continuous CH1 load, true 0ms DC transfer, 9.0 durability, 9.0 VFM, 8.9 overall, ₹3,950–₹4,350) + 12V 7Ah AGM/SLA Battery (Exide/Amaron, ₹1,200; ₹5,150–₹5,550 total) | [TalentCell 12V LiFePO4 DC Power Bank & Buffer Supply](https://www.google.com/search?q=TalentCell+12V+LiFePO4) (~₹8,500; 3,000+ cycle life, 10-year lifespan, pure DC pass-through, 9.3 durability, 7.4 VFM at $1.65\times$, 8.6 overall) | Consumer 12V 2A/3A mini-UPS units (Cuzor/Resonate) trip internal BMS during peak 48W quad-core bursts on Flint 2 (requires 12V 4.0A). Disqualify DRC-60A (CH1 capped at 2.8A) and `APC Smart-UPS SMT750I` (₹21,500 at $3.87\times$ fails $\text{VFM}_2 \ge 3.0$ and dumps AC-DC-AC heat inside cabinet). |
| **Ethernet Patching** | **[Recommended] Builder Pre-Wired In-Wall Cat6 (₹0)** + [Cat6 Molded Patch Cords 0.5m ×6](https://www.amazon.in/dp/B00HEM613W) (8.8 durability, 9.2 VFM, 8.9 overall, ₹900) | [Molex PowerCat 6 Patch Leads](https://www.molex.com/) (9.2 durability, 6.7 VFM at $2.0\times$, 8.6 overall, ₹1,800) / [Ubiquiti UniFi Thin Patch Cables](https://store.ui.com/) (₹1,500) | Bulk 305m drums are obsolete since rooms are already cabled. Punch down room drops into RJ45 plugs or a compact 6-port bracket inside the low-voltage DB. |
| **Primary Internet** | **[Recommended]** [Pioneer Broadband 300 Mbps](https://www.pioneerelabs.com/) (Tower B resident top pick for fastest support turnaround, ~₹1,000–₹1,300/mo) / [ACT Fibernet 300–500 Mbps](https://www.actcorp.in/) (Low latency routing in Kokapet/Financial District, 8.8 durability, 9.0 VFM, 8.8 overall, ~₹1,050–1,500/mo) | [ACT GIGA 1 Gbps Fibernet](https://www.actcorp.in/) (1 Gbps wired throughput, 5TB FUP, 9.0 durability, 5.6 VFM at $2.35\times$, 8.3 overall, ₹2,999/mo) / [Airtel Xstream Fiber 1 Gbps VIP](https://www.airtel.in/) (Priority SLA, 3.7 VFM at $3.14\times$, ~₹3,999/mo) | Single-ISP downtime halts work-from-home; verify physical fibre drop into Tower B distribution frame before move-in and request ISP bridge mode on ONT to avoid Double-NAT on Flint 2. |
| **Backup Internet Line** | **[Recommended]** [Secondary Wired Fiber ISP (ACT Fibernet or Airtel Xstream 100 Mbps into Flint 2 WAN2)](https://www.airtel.in/) (True diverse wired fiber failover via OpenWrt `mwan3`, 9.0 durability, 8.6 VFM, 8.8 overall, ~₹799/mo + GST) | [Airtel Xstream Fiber 300 Mbps Symmetric Secondary](https://www.airtel.in/) (Higher-tier secondary SLA, 9.0 durability, 6.2 VFM at $1.88\times$, 8.3 overall, ₹1,499/mo) | **Floor 42 Cellular Dead-Zone Gate (Olympus Tower B Field Check):** Disqualify 5G phone USB-tethering failover indoors because Tower B shear walls kill cellular signal above Floor 30 (residents must step onto balconies for calls). Run **two independent wired fiber ISPs** (e.g., Pioneer WAN1 + ACT or Airtel WAN2) into Flint 2 and enable **Wi-Fi Calling** on all family phones. |

---

## Port Map & Deployment Architecture

### 1. Hardware Port Mapping (Flint 2 Direct-Patch Architecture)
* **Flint 2 Router (GL-MT6000):**
  * *WAN 1 (2.5 GbE):* Primary ISP (Pioneer Broadband or ACT Fibernet GPON ONT in bridge mode).
  * *WAN 2 (2.5 GbE):* Secondary wired fiber failover (ACT or Airtel 100 Mbps; mandatory above Floor 30 where indoor cellular signal drops).
  * *LAN 1 (GbE):* Linen Store Shelf — Direct 0.5 m Cat6 patch to **`TP-Link Tapo H200` Sub-GHz Leak Hub** (powered via DC buck off `Mean Well DRC-100A` DC-UPS for 0 ms DG backup; slot also fits Phase-2 `Home Assistant Green` if added; Drawing TV console Sony 65" & Sonos Arc Ultra run on 5 GHz Wi-Fi 6 + HDMI eARC).
  * *LAN 2 (GbE):* Wall Drop — Master Bedroom (Owned GL.iNet Beryl AX in 1-click Wired AP mode).
  * *LAN 3 (GbE):* Wall Drop — Study / Guest Room (WFH workstation dock + Brother `HL-B2180DWB` laser printer over wired Ethernet or 5 GHz Wi-Fi with static DHCP reservation on Flint 2).
  * *LAN 4 (GbE):* Wall Drop — Kabir Room (Study desk / future PC drop).

### 2. Network Commissioning & Quality Checklist
* **Central Media DB & Homz Linen Store Shelf Gate:** The Flint 2 ($280 \times 220 \times 180\text{ mm}$ with antennas), ISP GPON ONT, `TP-Link Tapo H200` (and future Phase-2 `Home Assistant Green`), and 12V 4.5A DC-UPS (`Mean Well DRC-100A` + 12V 7Ah battery / `TalentCell LiFePO4`) cannot fit inside the shallow 100mm recessed metal `CJB` box in the lobby wall (and metal enclosures act as a Faraday cage). Instruct Homz to frame a **ventilated wooden equipment shelf ($450\text{ mm W} \times 350\text{ mm D} \times 350\text{ mm H}$ with louvered vents, a 50mm cable grommet into the `CJB`, and dual 6A sockets)** inside the adjacent Linen Store / Lobby cabinet. Terminate the 4 builder in-wall Cat6 home-runs into RJ45 plugs or a 6-port keystone bracket inside the `CJB` and patch active drops directly into Flint 2 LAN ports 1–4. Keep the `Reolink` plug-in doorbell chime `>= 1.5 m` away from `Flint 2` in the foyer/living zone.
* **8-Pin Gigabit Verification:** Builders often punch only 4 of the 8 pins (limiting speeds to 100 Mbps). Test each room's shuttered RJ45 jack with an 8-LED network tester to confirm 1000 Mbps Gigabit continuity. Verify cable jacket text reads pure copper Cat6.
* **Pre-Installed Room Outlets:** Each room features a builder-installed **2-module Panasonic combo plate (1× shuttered RJ45 Cat6 + 1× Coaxial TV)** in matching metallic silver / matte black finish. If streaming exclusively, the coaxial jack can be replaced with a second RJ45 module without altering wall masonry.
* **Fast Transition (802.11k/v/r) Roaming:** Match SSID, WPA2/WPA3-Personal security passphrase, and encryption cipher across both Flint 2 and the secondary AP. Enable 802.11k/v/r in OpenWrt / LuCI and configure non-overlapping 5 GHz channels (e.g., Channel 36 on Flint 2, Channel 149 on Master AP) to eliminate co-channel interference.