---
blessed: 2026-07-10
amended: 2026-07-12
owner: Jonathan Bouren
locked: true
projects:
  - 3rdrider — smart-glasses copilot; feeds billing + inventory
  - tenetrix-insight (SmartBadge/BadgeMedia) — deployed phone app; multi-feature clinical tool
  - sw-billing-integrations (working title) — billing app
  - chekov (working title, "Check Off") — inventory management
  - medical-simulation — ONE product, two modes; repos: haptic-mirror (field mode, real-environment AR) + MedSim-Game (Tenetrix Intervention — game mode, virtual world)
---

# PORTFOLIO — Strandworks / Tenetrix

> Conflict order: PORTFOLIO > project VISION > SPEC > everything else.
> Project VISIONs may REFERENCE gates defined here; they never restate them.
> On contradiction, agents obey this file for immediate decisions AND file a
> Conflict Report for the owner. This file changes only via the dictation
> ritual with the owner's BLESSED token.

## The venture

Strandworks is the general LLC under which all work and development happens,
across this and multiple other projects. **Tenetrix** is the medical brand: an
intelligence-driven workforce multiplier covering hands-on care, modern
approaches to documentation, and creative new methods of education, simulation,
and user experience — including earning continuing medical education credits
through online gaming simulations. Modern problems require modern solutions;
Tenetrix aims to be at the forefront of bridging the gap between medical care
and emerging technology.

## The ecosystem (independent apps, one shared brain)

| Product | Role |
|---|---|
| **Tenetrix Insight** (SmartBadge / wt. BadgeMedia) | Deployed phone app; deep multi-feature clinical tool; home of the vetted calculator section |
| **3rdrider** | Smart-glasses copilot for patient interactions; feeds billing + inventory |
| **SW Billing Integrations** (wt.) | Billing app; receives from Insight + 3rdrider |
| **Chekov** ("Check Off", wt.) | Inventory management; receives from Insight + 3rdrider |
| **Medical Simulation** (one product, two modes; the line is the WORLD, not headcount) | A digital human powered by digital physiology — living, feeling, interactive, unscripted patients, photorealistic down to anatomically correct internal structure. **Field mode** (haptic-mirror repo): a management dashboard builds scenarios in the providers' real environment through AR glasses — agency-run group training with certification credit. **Game mode** (MedSim-Game repo; product name **Tenetrix Intervention**): RPG-style co-op medical game in a virtual world — character progression, CME at licensure level, enterprise clients insert their own facilities and protocols. Commercial ladder: free individual tier → paid modules → enterprise suite with licensure/cert credit. Codebases stay separate unless the owner approves consolidation via Intake |

Every app is designed to operate independently. An app that cannot function
without a sibling violates portfolio canon.

## The shared brain (design principle, not a shared codebase)

Two shared assets: the **digital physiology** and the **shared training data**.
The flywheel: every scenario run in the Medical Simulation product — solo or
team mode — records human-identical patient/provider interactions and
interventions that train 3rdrider's treatment recognition; users' choices,
treatments, and documentation are charted, training the charting systems and
growing the ML corpus. The simulation product is the training-data engine for
the clinical tools.

## The Orchestration Fabric (operational brain)

`strandworks-ops` runs the standing multi-agent Orchestration Fabric that
builds and maintains every project in this portfolio (VISION blessed
2026-07-12). The orchestrator is a **swappable role**, not a vendor — Fable 5
fills it now; the company is never hard-coded to one LLM. Inside a project's
blessed VISION+SPEC the fabric works autonomously (build → adversarial review →
merge) under graduated owner oversight; a hard floor keeps over-ceiling spend,
anything external/public, and all canon changes behind the owner's token. See
`strandworks-ops/VISION.md`. Project VISIONs do not restate this; they inherit
it.

## Cross-project gates

| Gate | Condition | Status |
|---|---|---|
| Military application research branch | Owner token only, as technology/hardware mature | PARKED |
| Game-mode AR (Tenetrix Intervention on glasses) | Steam Frame glasses availability — field mode is already AR by design | WAITING |
| Spatial-safety / scene-assist / combat-assist app | Owner token only; owner note (2026-07-12): warrants a closer look as development progresses | PARKED |
| Liaison-dashboard genericization | Unified Solutions exit (2026-07): make data, dashboard, gathering mechanism, and criteria completely agnostic; reusable for future projects/jobs; no Unified assumptions remain | RECORDED WORK |
| haptic-mirror thaw triggers | Old "Unified Liaison + Schedule A" trigger DEAD; identity restated at vision bless 2026-07-12 (team mode of Medical Simulation); spatial-safety PARKED above | RESOLVED 2026-07-12 |

## IP boundary

Everything in this portfolio is Strandworks LLC / Jonathan Bouren's
intellectual property. No third-party claims. This declaration predates any
future employer's or partner's development team touching any component.

## Audience rules

`owner/` directories in any project are owner-facing strategy — dev agents
never read them. Conflict order as stated in the header, everywhere.

## Decision rights

Only Jonathan changes this file, only via the dictation ritual with the
BLESSED token after an implications read-back.

## Bless log

| Date | Event | Read-back acknowledged |
|---|---|---|
| 2026-07-10 | Initial bless (dictated live; fragments reassembled after input-loss incident) | yes — BLESSED |
| 2026-07-12 | Amendment: haptic-mirror + MedSim-Game merged into ONE Medical Simulation pillar (team/solo modes); Conflict C3 resolved; thaw-trigger gate closed; spatial-safety app PARKED with review note; flywheel widened to both modes | yes — BLESSED |
| 2026-07-12 | Amendment 2: modes relabeled FIELD (real environment) / GAME (virtual world) — the line is the world, not headcount; game-mode product named **Tenetrix Intervention** (its VISION blessed same day); AR gate relabeled | yes — BLESSED |
| 2026-07-12 | Amendment 3: added the Orchestration Fabric (operational brain) — swappable-orchestrator (vendor failover), autonomy inside blessed scope under graduated oversight, hard floor on spend/external/canon; sits above project VISIONs in conflict order | yes — BLESSED |
