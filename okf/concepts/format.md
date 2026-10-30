---
type: Concept
title: The Hammer format
description: "How every Void Hammer entry and guide is written, so learning gets easier with each one: four kinds of document that are never mixed (Diátaxis), guides written for action with recovery built in (Carroll's minimalism), facts in fields rather than prose, and steps that each say what you should see. An OKF profile, so Void Core's OKF engine validates it and FaultSack shows it."
tags: [status:planned, audience:all, confidence:asserted]
timestamp: 2026-10-17T00:00:00Z
---

# The Hammer format

The author wants *"our own format for the documentation to make it easier to
learn from."* Two bodies of work say what that means, and the format is built
on both rather than invented.

## What the research says

- **Four kinds of document, never mixed (Diátaxis).** Tutorials (learning by
  doing), how-to guides (getting a task done), reference (facts to look up) and
  explanation (understanding why) answer different needs, and the commonest
  failure is mixing them: a tutorial that stops to lecture, a reference page
  that tells a story. Canonical adopted it for all of Ubuntu's documentation.
- **Minimal, action-first instruction works better (Carroll).** John Carroll's
  research at IBM in the 1980s (*The Nurnberg Funnel*, 1990): people given a
  minimal manual finished real tasks faster and made fewer errors that cascaded,
  while reading far less. Its principles: start people on real tasks at once,
  cut reading to what the task needs, and **build error recognition and
  recovery into the instructions**.

Hardware is the domain where both matter most: a reader has one hand on a
cable, and a skipped check can cost a device.

## The kinds

Every document declares one `type` in its OKF front matter, and keeps to it:

| type | Diátaxis kind | answers | example |
|---|---|---|---|
| `Device` | reference | "what is this thing?" | GL.iNet Slate 7 |
| `Firmware` | reference | "what can I put on it?" | RNode firmware, OpenWrt |
| `Tool` | reference | "what do I flash with?" | esptool, picotool |
| `Vendor` | reference | "where do I buy?" | a distributor |
| `Kit` | reference | "what do I need, in what quantity?" | the field kit, Room tier |
| `Tutorial` | tutorial | "teach me" (a first project, with a safe outcome) | your first ESP32 |
| `Guide` | how-to | "get this done" | setting up a field kit |
| `Explanation` | explanation | "why is it like this?" | why phones need a carried network |
| `Research` | explanation, with sources | "what is known?" | off-grid collaboration |

## A reference entry: facts in fields

A `Device` keeps its facts in front matter fields, so they can be queried
("every board with LoRa and USB-C under 10 W") and compared, the way OpenWrt's
Table of Hardware does with its data entries. The body is short and only says
what the fields cannot: quirks, warnings, what owners report.

```yaml
---
type: Device
title: GL.iNet Slate 7 (GL-BE3600)
category: travel-router
radios: [wifi7-2.4, wifi7-5]
ram_mb: 1024
power: {input: usb-c-pd, max_w: 18}
ports: {ethernet: 2}
runs: [openwrt-based]
sources: [cnx-software-2025-03-04, gl-inet-product-page]
confidence: vendor        # vendor | reviewed | measured
checked: 2026-10-17
---
```

Every figure carries **where it came from and how sure we are**: `vendor`
(the maker says so), `reviewed` (an independent review), or `measured` (a
Hammer user measured it, with what). The page never states a vendor's figure as
a fact.

## A guide: steps that say what you should see

A `Guide` (and a `Tutorial`) always has the same parts, in this order:

1. **Goal**: one sentence, what will work at the end.
2. **You will need**: every device, tool, cable and file, each linked to its
   dictionary entry, with quantities. Nothing appears later that was not listed
   here.
3. **Before you start**: the irreversible or risky parts named up front
   ("this erases the router's settings").
4. **Steps**, each one:
   - **Do**: one action.
   - **You should see**: what tells you it worked.
   - **If not**: the likely cause and the fix (Carroll's error recovery, in
     the step, not in a troubleshooting appendix nobody reaches).
5. **Check**: the test that the whole goal works.
6. **Undo**: how to get back to where you started.

Steps carry ids, so a guide session (a person following it) logs `step 4 done`
as a command, and a resumed session knows where it was.

## Writing rules

- One action per step. A step that needs "and then" is two steps.
- Name the button as it is labelled on the screen, in **bold**.
- Every number has a unit and, if it came from somewhere, a source.
- Say why only when it changes what the reader does; put the rest in an
  `Explanation` and link it.
- Warnings go before the step they warn about, never after.
- Date anything that ages: prices, models, firmware versions.

## Why OKF

The format is an **OKF profile**: ordinary markdown with front matter, so Void
Core's OKF engine already parses, links, validates and queries it, FaultSack
already shows it, and an agent reads it as readily as a person. What the
profile adds (the types above, their fields, the guide's parts) is checked by a
validator Hammer will add to the engine's, the way Void Core's own honesty rule
is checked today.
