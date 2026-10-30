---
type: Device
title: Intel N100 / N150 mini PC (a category)
description: "A class of small fanless or quiet x86 computers: a field kit's brain with more headroom than a Raspberry Pi, at a few watts more. A category entry: models vary widely in idle draw."
tags: [status:draft, audience:all, confidence:asserted]
timestamp: 2026-10-17T00:00:00Z
category: mini-pc
cpu: Intel N100 or N150 (4 cores, 6 W TDP)
power: {input: "usually a 12 V or 19 V barrel (model-specific)", idle_w: "~5.5-6.5 at the wall for good units; up to ~14 reported"}
confidence: reviewed
sources: [minipclab-power-guide, lowendtalk-eq12, starryhope-n100]
checked: 2026-10-17
used_in: [field-kit-hall]
---

# Intel N100 / N150 mini PC

- **Idle draw varies by model and power supply**: one wall-meter guide measured
  about 6 W for good units (a Beelink EQ14 with an N150: 6.2 W); another review
  of a different unit reported 14 W. Measure the one you buy.
- **A TDP is not a power draw**: the 6 W figure says the chip can run without a
  fan, not what the box draws.
- **x86 and an SSD**: the brain's software builds and runs as on a desktop, and
  the desktop application can run there as the session host until the room
  host exists.
- **Power input is usually a barrel**: from a PD bank, through a trigger cable
  at the voltage the unit's label states, if the bank offers it.
