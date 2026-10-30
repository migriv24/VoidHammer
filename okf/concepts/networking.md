---
type: Concept
title: Networking (moved here from Void Maiz)
description: "Since 2026-10-17 the family's networking code is Void Hammer's: reaching devices (sockets, LAN facts, the multicast lock, the radios) and the sync engine over Void Palabra (Network, LanSession, RnsSession, the radio bridge). What moved, what stayed in Void Maiz, how the move kept every host's build unchanged, how Palabra is consumed, and what a second phase finishes."
resource: net/CMakeLists.txt
tags: [status:current, audience:all, confidence:verified]
timestamp: 2026-10-17T00:00:00Z
---

# Networking

**The author, 2026-10-17:** *"we can begin having hammer be the networking
stuff and remove it from maiz, so that maiz becomes more pure. But be very
careful with this. Be sure things are using palabra correctly as well. Make
sure that maiz maintains the functionality it had before, but with void hammer
now being a big part of it."*

## The line

| owner | what | where |
|---|---|---|
| **Void Hammer** | **reaching devices**: sockets, LAN facts and join codes, Android's multicast lock, the radio holiday (Bluetooth LE, Wi-Fi Direct) and its stand-in; **the sync engine** that runs a Void Core document over Void Palabra (`Network`), its LAN session (`LanSession`), its Reticulum session (`RnsSession`), the radio bridge; and the hardware ([cells](/concepts/cells.md), the field kit) | `VoidHammer/net/` |
| **Void Maiz** | **what networking looks like** in an application: presence and surfaces, marks, claims, wires as runes, the share filter, the session panels (`netview`), Allomone's `present` | `voidmaiz/presence.hpp`, `claims.hpp`, `netview.hpp`, `wires.hpp` |
| **Void Palabra** | **what crosses**: sync, merge, the stream envelope, Reticulum | `../VoidPalabra` |
| **Void Chisme** | **watching and managing** a running network | `../VoidChisme` |
| **the application** | **who may join, and what may leave the device** | each host |

This replaces Void Maiz's line of 2026-09-22 ("Void Maiz owns reaching a
device"), which the author moved here. The narrower line Void Maiz drew on
2026-09-18 (Q30: *Void Maiz owns what networking looks like, Palabra owns what
networking is*) is unchanged and now describes Void Maiz exactly.

## What moved

| file | from | to |
|---|---|---|
| `lan.hpp`, `lan.cpp` | `voidmaiz_lan` | `voidhammer_reach` |
| `radio.hpp`, `radio.cpp`, `radio_loopback.cpp` | `voidmaiz` (base) and `voidmaiz_lan` | `voidhammer_reach` |
| `net.hpp`, `net.cpp`, `lanlink.hpp`, `lanlink.cpp`, `rnslink.hpp`, `rnslink.cpp`, `rnsradio.hpp`, `rnsradio.cpp` | `voidmaiz_net` | `voidhammer_net` |
| `lan_smoke`, `net_smoke`, `lanlink_smoke`, `radio_smoke`, `rnslink_smoke` | Void Maiz's tests | `VoidHammer/net/tests`, same test names |
| [lan transport](/concepts/lan-transport.md), [radios](/concepts/radios.md), [field network](/concepts/field-network.md) | Void Maiz's OKF | this bundle (pointer pages left behind) |

## How nothing broke

The rule is the one the Allomone extraction set on 2026-08-29: *an extraction
whose first act is breaking its adopters' builds has failed at the thing it was
for.* So the move changed **where the code lives and nothing else**:

- **The names did not change.** Everything is still `maiz::LanSession`,
  `maiz::Network`, `maiz::radio()`. Renaming to a `hammer::` namespace is Q10,
  for when hosts have moved their includes.
- **The old headers forward.** `voidmaiz/lanlink.hpp` (and the other five) now
  contain one `#include "voidhammer/lanlink.hpp"`.
- **The old targets remain.** `voidmaiz_lan` and `voidmaiz_net` are interface
  targets that link `voidhammer_reach` and `voidhammer_net`; the base `voidmaiz`
  links `voidhammer_reach`, because `radio.hpp` used to be in the base and a
  host that used it while linking only `voidmaiz` keeps compiling.
- **The same flags travel**: `VOIDMAIZ_RETICULUM=1` is still defined for hosts
  that test it (beside a new `VOIDHAMMER_RETICULUM=1`); `VOIDMAIZ_HAVE_NET` /
  `VOIDMAIZ_HAVE_RNS` are still set in Void Maiz's scope.
- **Hammer is optional, as Palabra always was.** Without `../VoidHammer`, Void
  Maiz, its UI and its own tests build, and networking is absent with a message.

**Measured on the day of the move**, against baselines taken just before it:

| | before | after |
|---|---|---|
| Void Maiz | 26/26 (27 registered) | **26/26** (27 registered; the five networking tests built from Hammer) |
| Interaction Combinators, desktop | builds; duo selftest all ok | **builds; duo selftest all ok** |
| Interaction Combinators, Android (NDK r28) | — | **links**, from `libvoidhammer_net.a` and `libvoidhammer_reach.a`; the sync engine's symbols present |
| Void Hormiga | builds; 55/56 (the known `reduce_conformance` red) | see the log |

The one red in both columns (`reduce_conformance`) is the known gap in the C++
reducer (cases 17–25), unrelated to networking.

## Void Palabra, consumed correctly

Checked during the move, against Palabra's own CMakeLists ("consumed two ways")
and its log through 2026-10-05:

- **As a target, never a copied source list**: `add_subdirectory`, then
  `voidpalabra::voidpalabra` and `voidpalabra::reticulum`.
- **One cJSON per process**: Palabra's own is switched off
  (`VOIDPALABRA_VENDOR_CJSON=OFF`) and Void Maiz's is linked. The three copies
  (Void Maiz's, Palabra's, Void Core's) are **byte-identical, cJSON 1.7.18**, so
  Palabra compiling against its header and linking Maiz's code is sound.
- **Added once**: Void Maiz now adds Palabra only if no parent did (Void Hormiga
  adds it after Void Maiz with the same guard).
- **Reticulum on MSVC**: requested everywhere; Palabra switches its Reticulum
  companion off under MSVC itself (the vendored crypto needs GCC or Clang), and
  `voidhammer_net` builds without `RnsSession` there.
- **Newest Palabra work is in use**: the 2026-10-05 pipes (Reticulum interfaces
  whose packets the host carries) are what the radio bridge uses, and its two
  tests pass against them.
- **Not yet exercised**: Palabra's entropy source on iOS (it gained an Android
  path on 2026-10-04); the iOS build does not link Palabra yet.

## Phase 2 (not done)

1. **Names**: `maiz::` → `hammer::` for the moved code, with re-exports, once
   both hosts include `voidhammer/*` (Q10).
2. **The Java crossing**: the radio holiday and the multicast lock still call
   `MaizActivity` / `MaizRadio.java`, which ship from Void Maiz's `android/java`
   (the one Java an APK carries). Moving `MaizRadio.java` here, and how an APK
   script picks up two Java directories, is to design.
3. **Hosts adopt the new names**: `voidhammer_net` and `voidhammer/*.hpp`
   directly; then the aliases in Void Maiz can go.
4. **A standalone Hammer build**, and **a public repository** so Void Maiz's CI
   can clone it (until then CI builds Void Maiz without networking and says so).
5. The library work the field network needs: a discovery seam (Q7), the room
   host (Q8), Android socket binding to the Wi-Fi network, thumbnails-first
   files.
