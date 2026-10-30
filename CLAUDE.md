# Void Hammer — agent instructions

You are working on **Void Hammer**, a dictionary of hardware and a library of
tutorials in one learnable format, with flashing, prices and bulk planning,
built on **Void Core** (`../VoidCore`) and **Void Maiz** (`../VoidMaiz`), and
since 2026-10-17 **the family's networking** (moved from Void Maiz: `net/`).
Founded 2026-10-17. Phase 0: concept, plus the networking library. This project will eventually
have its own agent; until then, sessions may be shared with other Void work.

## Ground rules

1. **OKF first.** `okf/` is the source of truth for design and for content.
   Read `okf/index.md` before doing anything. Every session that changes design,
   content or code records it in `okf/log.md`.
2. **Write in the Hammer format** (`okf/concepts/format.md`). One kind per
   document (Device, Firmware, Tool, Vendor, Kit, Tutorial, Guide, Explanation,
   Research); facts in fields; every guide step says what you should see and
   what to do if not; risks before the step, never after.
3. **Every figure says where it came from and how sure we are**
   (`vendor` / `reviewed` / `measured`). A vendor's claim is never stated as a
   fact. Anything that ages (prices, models, firmware versions) is dated.
4. **A price is a dated claim from a source**, never "the price". No scraping
   of marketplaces; official APIs and people's observations only.
5. **Flashing is an effect.** It is never automatic, never done by an agent
   without a person's grant for that run, always logged, and the old firmware
   is kept where the tool allows.
6. **Every gesture is a command** (the family's founding commitment): following
   a guide, choosing a vendor, flashing, all go through the dispatcher.
7. **Share through Void Maiz, not through Void Hormiga.** What Hammer and
   Hormiga both need climbs into Void Maiz once both have code that needs it
   (`okf/concepts/family.md`).
8. **Upstream messages, not upstream edits.** Needs for Void Core, Void Maiz or
   any sibling go into a uniquely titled message file in the recipient's root:
   `MESSAGE_FOR_<RECIPIENT>_<sender>-<topic>-<YYYY-MM-DD>.md`.
9. **Safety is content.** Radio bands legal per region, battery limits for
   travel, electrical hazards: said in the guide, before the step.
10. **Networking compatibility is a promise.** `net/` is built from Void Maiz's
    CMake, and Void Maiz keeps forwarding headers and alias targets
    (`voidmaiz_lan`, `voidmaiz_net`) for Interaction Combinators and Void
    Hormiga. Any change here is verified by building both hosts and running
    their tests before it is committed (`okf/concepts/networking.md`). The
    code keeps its `maiz::` names until Q10 is decided.
11. **The author decides.** Open decisions go to `okf/developer_questions.md`
    with a lean.
