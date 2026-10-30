---
type: Device
title: Old laptop as a brain (a category)
description: "A used x86-64 laptop running the Hammer brain image: free or cheap, with a built-in battery that acts as a UPS and a screen for setup and monitoring, at the cost of more power and weight than a Raspberry Pi."
tags: [status:draft, audience:all, confidence:asserted]
timestamp: 2026-10-17T00:00:00Z
category: computer
requirements:
  cpu: 64-bit x86 (roughly 2015 or newer)
  battery: still holds a charge
  ethernet: built in, or USB 3 for a gigabit adapter
  charging: USB-C PD preferred; a barrel laptop needs a matching 20 V PD trigger cable
power: {idle_w: "~3-15 lid closed (anecdotal); measure"}
os: the Hammer brain image (Debian-based), installed from a USB stick
confidence: asserted
sources: [lemmy-homeserver-threads, ostechnix-lid-close]
checked: 2026-10-17
used_in: [cell]
---

# Old laptop as a brain

- **Its battery is the best feature**: when a power bank is swapped or runs
  out, the brain keeps the room's work alive. Check the battery's health before
  relying on it.
- **Its screen is the second**: set up, watch Void Chisme's monitor, and fix
  things in the field without another computer.
- **Keep it awake with the lid closed**: in `/etc/systemd/logind.conf`, set
  `HandleLidSwitch=ignore` and `HandleLidSwitchDocked=ignore`, then restart the
  login service (the Hammer image will do this).
- **Heat**: laptops are designed to cool with the lid open. Closed in a bag, it
  may throttle or cook; give it air.
- **Power from a bank**: a USB-C PD laptop charges from a 60 W or larger PD
  bank. A barrel-charged laptop needs a USB-C PD trigger cable set to its
  voltage (usually 19–20 V) with the right plug, and a bank that offers 20 V.
- **Ethernet**: if there is no port, a USB 3 gigabit adapter.
- **Installing the image erases the disk.** Copy anything wanted off it first.
