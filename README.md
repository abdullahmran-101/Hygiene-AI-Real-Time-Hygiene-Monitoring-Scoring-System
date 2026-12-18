<p align="center">
  <img src="assets/banner.png" alt="Hygiene AI banner" width="100%">
</p>

# Hygiene AI

> Existing CCTV streams in, a live hygiene index and heatmap per zone out.

A freelance client project that turns the CCTV cameras a place already has into a live hygiene score. It counts only **hand and foot touches inside zones drawn on the camera view**, combines them with detected cleaning events, and gives every zone a score and a heatmap. Alerts to the right team are the next phase.

*Freelance client work, no public repo.*

---

## Table of Contents

1. [At a Glance](#at-a-glance)
2. [Tech Stack](#tech-stack)
3. [How It Works](#how-it-works)
4. [Zones](#1-zones)
5. [Two-Stage Pipeline](#2-two-stage-pipeline)
6. [Hand and Foot Events](#3-hand-and-foot-events)
7. [Contamination Index and Cleaning](#4-contamination-index-and-cleaning)
8. [Alerts (P1 Plan)](#5-alerts-p1-plan)
9. [Two Camera Views (P1 Plan)](#6-two-camera-views-p1-plan)
10. [Pose Model Distillation](#pose-model-distillation)
11. [Configuration and Settings Registry](#configuration-and-settings-registry)
12. [Data Layer and API](#data-layer-and-api)
13. [Testing](#testing)
14. [Roadmap](#roadmap)
15. [Live Simulation](#live-simulation)

---

## At a Glance

- Hands and feet only, **never torso, hips or knees**
- Heat grows with how long something stays, blue to red
- ~18k images pseudo-labelled to distil a smaller pose model
- More than 900 automated tests
- 132 versioned settings with audit history
- Minimum dwell for an event: 1 s

## Tech Stack

| Area | Technology |
|---|---|
| Language | Python |
| API | FastAPI (REST + live updates) |
| ML framework | PyTorch |
| Detection | YOLO (person detector) |
| Pose | RTMW / MMPose |
| Inference format | ONNX |
| Primary store | MongoDB |
| Cache / write buffer | Redis |
| GPU compute | RunPod |
| Frontend (web team) | Next.js |

---

## How It Works

![Hygiene AI pipeline](assets/architecture.png)

```
CCTV stream
   │
   ▼
Stage 1: light YOLO person detector (downscaled frame)
   │   person in or next to a zone?
   ├── no  → skip (idle frames cost nothing)
   ▼ yes
Stage 2: pose estimation on native-resolution zone crop
   │
   ▼
Hand / foot keypoints → projected through surface / floor plane
   │
   ▼
Contact rules (dwell, per-surface minimums, occlusion handling)
   │
   ▼
Hand event → adds to contamination index per zone cell → heatmap
   │
Cloth / mop detector → resets only the cells actually covered
```

---

## 1. Zones

Users draw each zone directly on the camera view and pick its **type** from a dropdown. The type fixes which contacts count: hands on counters, feet on floors, never torso, hips or knees.

Each zone carries:

- **Type**: decides which body parts count
- **Surface**
- **Material** with a confidence value. Below **0.70** confidence the material stays *unconfirmed*
- **Wet or dry** state
- **Sensitivity** S1 to S4, which sets the alert threshold

Example zones from the demo: **A** prep counter, **B** sink edge, **C** pass counter.

## 2. Two-Stage Pipeline

1. A **light person detector** (YOLO) scans the downscaled frame.
2. **Pose estimation** runs on a **native-resolution zone crop**, and only when someone is in or next to a zone.

Idle frames cost nothing, which keeps GPU use low across many cameras.

![Person detection and pose crops](assets/two-stage-pose-crop.png)
*Stage 1 detects people (person 0.96, person 0.94). Stage 2 runs pose only on the zone crops, at 5-8 fps.*

## 3. Hand and Foot Events

Only hands and feet count, and only inside a marked zone.

- A **wrist** over a zone for about a second becomes a **hand event**, projected through the surface plane.
- **Ankles** go through the floor plane.
- A **torso, elbow, hip, knee**, or a **wrist outside the zone** never counts.
- An **occluded wrist** marks that time as *unobserved* rather than guessing.

Contact rules use dwell time, per-surface minimum durations and occlusion handling.

Sample event log from the simulation:

```
> object on A picked up after 12 s
> brush over A, 0.5 s under 1 s, no event
> object taken from B after 10 s
> wrist occluded on B, interval unobserved
> brush over B, 0.6 s under 1 s, no event
> wrist outside the marked zone C: no event
> object placed on C: its cells start to heat
! hand event C: dwell 1.3 s, hover counted (single view)
> torso over B for 1.8 s: not a hand or foot, no event
```

![Hand and foot rules in the simulation](assets/hand-foot-rules.png)
*Zones A (prep counter), B (sink edge) and C (pass counter). Torso, hips and knees are ignored, and a wrist outside the zone is not counted.*

## 4. Contamination Index and Cleaning

- Events add to a **contamination index per zone cell**, drawn as a heatmap.
- Heat starts under every hand and object; a **longer stay means hotter** (blue to red).
- A **cloth or mop detector** marks cleaning, and **only the cells it actually covered reset**. A floor can therefore read, for example, *72% mopped*.

![Heatmap and mop detection](assets/heatmap-mopping.png)
*Zone B shows a contamination index of 100, A and C are at 0, and the floor zone reads 75% mopped after a zero-shot mop detection (0.81).*

## 5. Alerts (P1 Plan)

When the index crosses the zone's **S1 to S4** threshold:

1. One alert opens.
2. It is routed to the right team.
3. It closes once cleaning is detected in that zone.

Planned routing: **WhatsApp, Teams, SMS and e-mail**, with roles, tenants and SLA reports.

## 6. Two Camera Views (P1 Plan, Best Effort)

A second camera angle can measure how high a fingertip is above the surface, to tell a **hover from a touch**. If it does not beat the single view, the **single view stays**.

---

## Pose Model Distillation

To run cheaper in production, a smaller hand and foot pose model was distilled:

- **Teacher:** RTMW3D-X pseudo-labelled about **18k images**
- **Student:** RTMW-l fine-tuned on **48 keypoints**
- **Delivery:** shipped as an **ONNX drop-in**, switchable by config

## Configuration and Settings Registry

All behaviour is driven by a **versioned registry of 132 settings** with **audit history**, so changes are traceable and reversible.

## Data Layer and API

- **Per-user data isolation**
- **MongoDB** as the primary store
- **Redis** as a cache that **buffers writes during outages**
- **REST and live-update API** consumed by the web team's **Next.js** frontend

## Testing

More than **900 automated tests** cover contact rules, dwell logic, occlusion handling, the settings registry and related components.

## Roadmap

- [x] Zone drawing and typing
- [x] Two-stage detection and pose pipeline
- [x] Hand and foot event rules
- [x] Contamination index, heatmap and cleaning reset
- [x] Distilled pose model (ONNX)
- [ ] Alert lifecycle with WhatsApp, Teams, SMS, e-mail routing
- [ ] Roles, tenants and SLA reports
- [ ] Best-effort two-camera height check (hover vs touch)

## Live Simulation

The project page includes an interactive 3D simulation (*drag to orbit*) with zones A, B and C, a live readout (hand events, minimum dwell, hovers counted as touch) and an event log, showing how the rules decide what counts.

---

*Built by me as a freelance project.*
