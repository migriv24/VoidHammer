---
type: Device
title: TP-Link Omada EAP650 (ceiling mount)
description: "A business ceiling access point (Wi-Fi 6, '250+ concurrent clients' per vendor) that accepts 12 V DC as well as PoE and runs standalone without a controller: build D, the most capacity per unit, on a light stand."
tags: [status:draft, audience:all, confidence:asserted]
timestamp: 2026-10-17T00:00:00Z
category: access-point
wifi: {standard: wifi6, bands: [2.4, 5]}
power: {input: ["802.3at PoE", "12 V DC"]}
clients_claimed: "250+"
management: [standalone web interface, Omada controller]
confidence: vendor
sources: [omada-eap650-page, omada-eap-power-faq]
checked: 2026-10-17
used_in: [field-kit-room-d]
caution: "the EAP650-Desktop variant has a different power profile; do not mix their specifications"
---

# TP-Link Omada EAP650 (ceiling mount)

- **Designed for rooms full of people**, which travel routers are not.
- **12 V DC input** means a field kit needs no PoE injector: a 12 V battery or a
  PD bank with 12 V and a trigger cable powers it directly. (If PoE is ever
  needed, 12 V-to-48 V 802.3af/at injectors exist; many cheap "12 V to PoE"
  units are not standard PoE, so check.)
- **It is only an access point**: a kit still needs a router for DHCP, DNS and
  the probe answers (a Beryl AX does).
- **Standalone mode** works without Omada's controller, but coordinated roaming
  between two of them wants the controller.
- No standalone-mode client limit was found; "250+" is the general figure.
- Draw: not confirmed for this model in the research; plan ~12 W and measure.
