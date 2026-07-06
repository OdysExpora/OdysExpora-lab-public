# Meridian

**A cognitive learning intelligence system for Indian K-12 students.**

Built by [OdysExplora](https://github.com/OdysExpora-labs).

---

## The Problem

Every Indian parent-teacher meeting ends the same way: *"they need to focus more."* That's not an answer — it's an admission that nobody has actually read how the child learns. Test scores tell you where a student ended up. They tell you nothing about how they got there, or what to fix.

Meridian reads the process, not just the outcome — starting at the level of the pen.

## What It Is

Meridian is a five-layer system that captures how a student writes, filters that signal on-device, and turns it into something a teacher and a parent can actually act on.

```
Student Tablet (L1 + L2, edge)  →  Cloud (L3 + L4)  →  Teacher / Parent Dashboards (L5)
```

| Layer | Function |
|---|---|
| **L1 — Data Capture** | Stylus signal: pressure, stroke velocity, tilt, hesitation, corrections. Runs entirely on-device. |
| **L2 — Intelligent Funneling** | On-device filtering of raw signal down to high-value behavioral events before anything leaves the device. |
| **L3 — Pattern Recognition** | Cloud-side detection of mistake patterns by subject, topic, and time; longitudinal and cohort-level trends. |
| **L4 — Insight & Psychology** | Maps behavioral patterns to a per-student learning profile — feeds the Holistic Assessment Framework (HAF). |
| **L5 — Dashboards** | Real-time intelligence for teachers, async reports and plain-language insights for parents. |

## Current Status

Pre-prototype, active build. Current phase is **stylus-only** — camera and microphone are in the full Prototype 1 target scope but are sequenced later, once the stylus pipeline is validated end-to-end. Cloud-side inference for now; on-device ML is the target architecture as the hardware layer matures.

This repo (and the org) reflect ongoing, incremental work — commits, architecture decisions, and hardware research are published as they're produced, not staged for a reveal.

## Hardware Target

- Wacom EMR digitizer protocol
- RK3566 / RK3568-class SoC
- Built for real classroom conditions: extended daily use, wide ambient temperature range, multi-year deployment lifecycle

## Stack

Native Kotlin + TensorFlow Lite on-device. Cloud pipeline on a Kafka-based streaming architecture. Chosen deliberately over cross-platform frameworks, which don't hold up on this hardware class.

## Data & Privacy

Built against India's DPDP Act 2023 from the architecture up, not bolted on. Design principle: if raw signal is corrupted or exposed, everything downstream — including what reaches a parent — is wrong. That's treated as a child-safety issue, not a UX issue.

## Repo Structure

See individual repos under [OdysExplora-labs](https://github.com/OdysExpora-labs) for architecture docs, hardware research, and active development.

## Contact

Keshav Sharma — CTO & Co-Founder
