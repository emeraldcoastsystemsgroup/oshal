# Architecture Index

## Current native architecture

The **[native kernel manual](../kernel/README.md)** contains reviewed current
[architecture and deployment](../kernel/native-kernel.md),
[execution](../kernel/execution.md), [security/data](../kernel/security-and-data.md),
[package contracts](../kernel/application-contract.md),
[operations](../kernel/operating-model.md) and [graphics](../kernel/diagrams/README.md).
Read its [process flows](../kernel/processes/README.md) for the path from a request
to an actual result. The maintained kernel source is private; the manual is public.

## Historical architecture collection

The collection below documents older source-runtime designs and proposals in
their original context. In particular, the numeric compiled-kernel/WASM track is
a different subject from the current native workspace kernel. Follow the current
manual above for native responsibilities and deployment.

## Purpose

This folder collects architecture documents that explain OSHAL using the same control-plane and feature-flow framing used in the old any-bot runtime.

The guiding model is:
- OSHAL is the control plane and runtime shell
- the agent adapter executes inside that shell
- tools, MCP, RAG, memory, and personalization are framework-governed capabilities
- UI surfaces expose and persist that capability state

## Current Documents

### Core Runtime
- [core-feature-inventory.md](./core-feature-inventory.md)
  - current source-backed capability inventory: users, authorization, execution, providers,
    harnesses, tools, connectors, A2A, nodes, monitoring, data, learners, profiles, UX and
    package contracts. Separates platform/shared engines/resident applications from package
    boundaries, maps actual Rust sources with explicit verification limits, and generates
    skill, feature-directory and full ADR coverage from
    [the curated records](./core-feature-inventory.json).
- [clean-kernel/](./clean-kernel/README.md)
  - DRAFT design series (2026-09-17): a language-neutral specification of what oshal should be if
    designed again from what this project has learned. Goals, principles, keep / copy / re-architect /
    drop triage of today's platform, target architecture (one admission door, kernel object model,
    build-enforced dependency graph, versioned package SDK), requirements with acceptance criteria,
    and the dated measurements behind the verdicts. Phase 0 after ADR-121; does not reopen that ADR's
    numeric-kernel decision. Its defect claims are verified and partly corrected in
    [the repair triage](../backlog/clean-kernel-repair.md) — read that before sizing any work from it.
- [data-model/](./data-model/README.md)
  - generated schema diagrams for every database: core Postgres tables by domain, the TimescaleDB
    and SQLite stores, the ownership + RLS contract every table follows, and how each application
    package's `SCHEMA.md` is produced (`scripts/generate-schema-docs.js`), plus
    [data-model/explorer.md](./data-model/explorer.md) — the live operator surface at
    `/data-model` (tables, relationships, shared objects, app integrations, store inventories)
- [experience-shells.md](./experience-shells.md)
  - as-built notes for the ADR-164 experience layouts (Studio, Jarvis, Orbit, Commons, the Home,
    Little Monsters and Business homebases, the central assistant): the routes, the caller-scoped
    contracts each screen reads, what is deliberately absent, device-local preferences and the
    registered verification
- [simple-chat.md](./simple-chat.md)
  - one plain text screen, opt-in everywhere: the simple chat contract, the assessment of every platform and
    application text screen against it, the opt-in design (`/simple` and OSHAL Node's Simple chat) and the phases
- [global-search-deep-link-contract.md](./global-search-deep-link-contract.md)
  - the per-source deep-link contract for `/api/search` (which URL each result kind opens, which kinds
    declare no surface and why), the adapter-owned isolation rules, and the measured before/after
    pg_trgm latency numbers with an honest reading of which index carried which win
- [platform-shared-services.md](./platform-shared-services.md)
  - as-built reference for the cross-cutting services every app rides on (budgets, connector write-actions, global search, LLM-judge, persona-evals, notifications, data export/delete, queue DLQ, bot-node auth, run tracing) from the 2026-07 gap-list build
- [ticket-workflow-view-spec.md](./ticket-workflow-view-spec.md)
  - the ticket-as-workflow read model behind the cockpit Workflow tab (`GET /api/v1/tickets/:ticketId/workflow`):
    what the owner- and application-scoped projection returns, how graph-gate receipts are correlated,
    what it deliberately does not claim, and the execution invariants later slices must meet
- [core-runtime-overview.md](./core-runtime-overview.md)
  - fastest architecture read for reviewers who only need the core runtime
- [OSHAL-agent-runtime-design-and-implementation-plan.md](./OSHAL-agent-runtime-design-and-implementation-plan.md)
  - full target runtime design and corrected responsibility boundary

### "Layer" means five different things in this codebase

The word is overloaded, and two of the senses sit next to each other in the same prompt-assembly
path, which is where the confusion actually costs something. Each sense below is distinct, all five
are load-bearing somewhere, and **none of them is being renamed** — this repository does not rename
for taste. Read this before using the word in a document, an identifier or a persona.

| Sense | Where it is defined | What it means |
|---|---|---|
| **FSD layers** | [CLAUDE.md](../../CLAUDE.md) "Feature-Sliced Design", and the section directly below | The import direction `app/ → pages/ → features/ → entities/ → shared/`. A compile-and-lint boundary, nothing to do with prompts. |
| **Persona composition layers** | [`persona-layer-composer.ts`](../../src/features/agent-management/services/persona-layer-composer.ts) (`PersonaLayerType`), table `persona_layers` | The closed six-value union `platform \| host \| tenant \| role \| session \| task` with integer precedence, assembled into one prompt. **This is the sense meant by "persona layer".** |
| **Memory layers** | [`memory-layer-service.ts`](../../src/features/memory/services/memory-layer-service.ts) | The three non-swarm memory tiers above durable task history: checkpoints, per-agent local memory, and knowledge-memory document metadata for retrieval. |
| **Slash-command instruction layers** | [`SlashCommandGenerator.js`](../../any-bot/server/services/SlashCommandGenerator.js) | Static and dynamic custom-instruction fragments, split so each concern stays independently maintainable. A file-generation concept, not a prompt-assembly one. |
| **Layer 0/1/2/3/4** *(historical)* | [layer0-provider-framework.md](./layer0-provider-framework.md), [layer1-tools-framework.md](./layer1-tools-framework.md) | **Historical build-phase numbering**, kept because the documents are still accurate about providers and tools. It is not a runtime hierarchy and nothing dispatches on it. |

The trap worth naming: the tools framework's "Layer 1" and a persona composition layer are unrelated,
and a reader who assumes otherwise will look for tool authorization inside the prompt text. Tool
availability is resolved separately from `agent_tools.auth_mode` and handed to the runtime as a
binding; it is never prompt text.

### Layer Architecture
- [layer0-provider-framework.md](./layer0-provider-framework.md)
  - provider config, model selection, secrets, and runtime provider resolution
- [layer1-tools-framework.md](./layer1-tools-framework.md)
  - tool registry, switch framework, selector composition, and verification
- [dynamic-bot-tool-runtime-plan.md](./dynamic-bot-tool-runtime-plan.md)
  - detailed implementation plan for dynamic tool registration, dynamic bot registration, schema-driven `/config/`, and switch-framework/runtime parity
- [deployable-agent-contract.md](./deployable-agent-contract.md)
  - canonical definition of done for new agents
  - covers routing, runtime path, config, knowledge, smoke tests, and operator handoff

### Swarm Orchestration
- [complex-ticket-reference-executive-summary.md](./complex-ticket-reference-executive-summary.md)
  - plain-English answer to: what the legacy sibling does better, what OSHAL does better, and what to fix first
  - best first read if you want the comparison without the dense process maps
- [swarm-processing-design-contract.md](./swarm-processing-design-contract.md)
  - current authoritative swarm-processing contract
  - defines the functional, technical, and architectural rules the code is expected to meet
  - **updated 2026-03-21:** now includes complex-ticket governance contract, role responsibilities, mandatory parity targets, and target process flow
- [swarm-orchestration-process-flow.md](./swarm-orchestration-process-flow.md)
  - canonical swarm architecture rules, process flow diagrams, API surface, agent roster, and adapter pattern
  - covers both direct ticket submission and Plane intake paths through the current 7-phase pipeline
  - **updated 2026-03-21:** now includes target complex-ticket lifecycle with multi-round governance, regression flows, handover flows, queue-manager background path, and target API/database additions
- [linkedin-content-swarm-workflow.md](./linkedin-content-swarm-workflow.md)
  - target queue-backed LinkedIn content workflow using mesh handoffs to email, research, drafting, approval, and publishing agents
- [complex-ticket-process-ascii.md](./complex-ticket-process-ascii.md)
  - current OSHAL complex-ticket baseline through the queue-manager-driven path
  - focuses on workspace seeding, 7 phases, prompt composition, and files written today
- [reference-sibling-complex-ticket-process-ascii.md](./reference-sibling-complex-ticket-process-ascii.md)
  - reference map of the stronger legacy sibling queue-manager process
  - captures the richer governance shell: rounds, handovers, approvals, circuit breakers, and parent assembly
- [complex-ticket-reference-gap-plan.md](./complex-ticket-reference-gap-plan.md)
  - direct comparison of current OSHAL versus the reference process
  - staged improvement plan for bringing OSHAL closer to reference-grade process robustness
- [multi-week-build-readiness-plan.md](./multi-week-build-readiness-plan.md)
  - focused plan for moving from strong ticket execution to multi-week product delivery
  - centers on research-first planning, persistent program state, milestone tracking, and built-product completion
- [swarm-execution-pipeline.md](./swarm-execution-pipeline.md)
  - the as-built swarm execution pipeline, verified against live E2E tickets
- [swarm-subsystems.md](./swarm-subsystems.md)
  - deep reference for the swarm subsystems; companion to swarm-execution-pipeline.md
- [swarm-pipeline-architecture.md](./swarm-pipeline-architecture.md)
  - pipeline architecture diagrams (Session 18 era)
- [swarm-container-topology.md](./swarm-container-topology.md)
  - container topology for the swarm runtime
- [ticket-workspace-and-routing-contract.md](./ticket-workspace-and-routing-contract.md)
  - the two runtime contracts operators must be able to trust: ticket workspaces and routing
- [knowledge-owner-routing-config-checklist.md](./knowledge-owner-routing-config-checklist.md)
  - execution checklist for ADR-083 (route Jarvis tasks via the queue manager's bid call-out to
    knowledge owners); 16-bot readiness matrix + per-phase config actions (online / tools / declarations)
- [jarvis-architecture-and-flow.md](./jarvis-architecture-and-flow.md)
  - the as-built Jarvis picture with Mermaid diagrams: component architecture, one-turn sequence
    (converse vs file-one-ticket), the ADR-083 call-out routing lanes, durable bot-node result
    delivery, delayed-work-only typed visual materialization/Discussion replay, mobile response
    containment, ambient listening boundaries, and the knowledge-owner roster
- [jarvis-native-background-wake.md](./jarvis-native-background-wake.md)
  - the as-built Windows OSHAL Node wake-only companion: exact local grammar, microphone ownership,
    short-lived OIDC Jarvis handoff, privacy invariants, verification, and the still-open signing,
    physical-device, macOS, and Linux release work

#### Jarvis release-evidence cutoff (2026-07-11)

- The final automated baseline is 219 passing Vitest tests across 18 suites and 29 passing
  Playwright tests across the three Jarvis rich-response, response-stage, and audio-lifecycle files.
- The phone-width browser checks include a `320x568` reply with a long unbroken token and an equally
  hostile visual caption. Neither grows the document, clips past its response container, shifts the
  controls, or changes page scroll height when the reply arrives.
- The OSHAL Node package build and Windows in-memory wake-grammar smoke passed. That smoke uses
  synthesized audio; it does not open or validate a physical microphone.
- Provider-intent routing is a bounded weather/priority-inbox phrase guard, not a general semantic
  router. Redacted live runs passed both a named-US-location request and “weather where I live” →
  bounded city clarification/follow-up → weather worker → trusted NWS record → fact-locked SVG →
  plain-yes reveal/Discussion replay, including owner-only artifact reads. Unsupported locations and
  unrecognized paraphrases retain the normal handoff/model behavior.
- Gmail reads are bounded to `newer_than:1d`, at most 25 messages, and at most six priority rows in
  the visual summary. No seeded OSHAL Gmail worker-to-visual E2E has been completed.
- Physical assistive-technology, device/microphone, Windows signing/SmartScreen, and speaker
  calibration remain manual/open gates. Provider records cross a trusted control-plane boundary;
  they are not cryptographic attestations from NWS or Gmail.

### Current Update Slice
- [chat-agent-profile-runtime-architecture.md](./chat-agent-profile-runtime-architecture.md)
  - exact architecture for the new dedicated chat-agent profile persistence path
  - how the update affects `/chat`, selector composition, prompt assembly, and startup manifest generation
- [end-to-end-runtime-architecture.md](./end-to-end-runtime-architecture.md)
  - full runtime path from UI -> control plane -> persistence -> session artifacts -> Cline-backed execution
  - ties together provider, tools, MCP, memory, RAG, and agent-profile flow in any-bot-style control-plane language
- [operator-runtime-view.md](./operator-runtime-view.md)
  - shortest operator-facing architecture document
  - explains the main moving parts, persisted data, and failure lookup points
- [deployment-runtime-topology.md](./deployment-runtime-topology.md)
  - Docker Compose and Kubernetes deployment/runtime topology
  - includes the deploy-ready testing checklist for runtime verification
- [remote-client-architecture.md](./remote-client-architecture.md)
  - endpoint-side remote client that runs a local MCP server on a PC or Mac
  - describes the Headscale + A2A + local MCP bridge used for remote endpoint control

### Feature & Data-Plane Architecture

- [maker-reference-library.md](./maker-reference-library.md)
  - the `maker-references` RAG collection the engineering bots cite: the fixed field set every
    open build is recorded with, the one command that adds a build from its URL plus a note (and
    updates rather than duplicates on a re-run), the licence rule that derives `not-to-copy`
    instead of trusting a declaration, and the citation contract whose review an uncited answer
    fails
- [native-compiled-kernel.md](./native-compiled-kernel.md)
  - why compiling the control plane buys nothing (it is I/O-bound: 4-5ms of JS against LLM
    dispatches of 2-120s) and why the ADR-116 indicator layer was the one worth porting — the
    Rust→WASM kernel's boundary/bit-parity/optional-by-construction decisions, the measured 5-7x with
    its variance caveat, and the installable-app track that needs no compiled language. Code + its
    own docs live in [`native/`](../../native/README.md)
- [platform-capability-flows.md](./platform-capability-flows.md)
  - code-backed Mermaid maps for ticket/DLQ lifecycle, Workflow Studio, remote nodes, connectors, A2A, diarization, security/ops, and scheduling, with explicit validation boundaries
- [alert-triage-and-consolidation-spec.md](./alert-triage-and-consolidation-spec.md)
  - functional SPEC (target, not as-built): noise gate → consolidation → bundling → dispatch gates
    for the intelligent-processing self-healing intake, mined from the retired SRE platform's
    production-proven behavior and its documented traps (ADR-069 §2a source); done-when in BACKLOG
- [operating-fluency-spec.md](./operating-fluency-spec.md)
  - functional SPEC (proposed, not as-built): why work stalls without anything breaking —
    125 refusal reason codes with no surface that aggregates them, and 45 catch blocks that
    return a bare false. Stages a durable refusal store (the ADR-125 treatment, one layer up),
    separates "denied" from "could not determine", makes a refusal carry its remedy, and only
    then makes concierge coverage a manifest contract; pressure points P1-P8 carry done-when
- [connectors-and-graph-architecture.md](./connectors-and-graph-architecture.md)
  - connector runtime + personal knowledge graph architecture
- [connectors-tenant-isolation.md](./connectors-tenant-isolation.md)
  - connectors hub and per-user token isolation (as-built)
- [world-read-head-and-stream.md](./world-read-head-and-stream.md)
  - the world layer's pre-aggregated HEAD vs its running STREAM (as-built): why the feature rollup
    made reads slower by landing in the stream it replaced, the exact-mean `sum/count` contract the
    trading gate depends on, and why `materialized_only=false` is a correctness setting
- [model-gateway.md](./model-gateway.md)
  - LLM model-gateway governance layer
- [human-in-the-loop.md](./human-in-the-loop.md)
  - approval gates plus super-admin / dev access
- [personal-data-change-impact.md](./personal-data-change-impact.md)
  - personal-data schema + ticketed broker change impact (ADR-056/057)
- [admin-console.md](./admin-console.md)
  - admin console surface and contracts
- [edge-agent-architecture.md](./edge-agent-architecture.md)
  - the OSHAL edge bot-node (ADR-047): device-resident agent embedding Home Assistant Core
- [devops-cockpit-connectivity.md](./devops-cockpit-connectivity.md)
  - DevOps cockpit (ADR-040): Phase-1 Vault broker console (shipped) + the topology-discovery / node-deploy / specialist / connectivity-matrix design that identifies the connectivity choices per environment
- [workflow-studio-framework.md](./workflow-studio-framework.md)
  - Workflow Studio: design-time canvas + executable publish on the graph engine
- [token-chase-capture-and-debugger-spec.md](./token-chase-capture-and-debugger-spec.md)
  - Token Chase capture + debugger build spec (first shippable slice of ADR-046)
- [spatial-mapping-pose-persistence.md](./spatial-mapping-pose-persistence.md)
  - ADR-111 follow-on: pose persistence (increment A) + RF coverage overlay (increment B) SHIPPED per
    this spec; drone relocalization still forward-looking. Research-verified formats, frames, and
    honesty guardrails
- [spatial-capture-playbook.md](./spatial-capture-playbook.md)
  - make a 3D map with the gear you have: the import lane (iPhone/iPad LiDAR, depth cameras, drone →
    `.ply`/`.splat`, no GPU) vs the reconstruct lane (video→3DGS), per-device steps + honest caveats
- [embodied-mobile-manipulator-hardware.md](./embodied-mobile-manipulator-hardware.md)
  - ADR-151 companion (design, nothing built): the rolling six-foot arm — statically stable base with
    the battery as ballast, 8.5–10 in hub motors + corner casters (why not 5 in), move-low/rise-to-work
    lift, the stability budget the sim and the capability manifest share, real parts, staged assembly
- [embodied-buy-decision.md](./embodied-buy-decision.md)
  - what the `embodied` simulation proves before any drone is bought (measured, with the test that
    proves each claim), what it cannot prove, what must be true first (S4 hand-carried mapping, the
    propeller curve, the safety class), and the recommendation: recon-mini after S4
- [embodied-recon-drone-hardware.md](./embodied-recon-drone-hardware.md)
  - ADR-151/152 companion (design, nothing built): the recon drone we print ourselves — the sensor
    requirements the 0.4.0 sim wrote (upward and nadir rangers, 12 m ring, pad fiducial, registration
    every 2 m), the 3-D vs 2-D sensor-set decision with the sim's measured verdict on each, momentum-
    theory propulsion sizing (6 in, 750 g, 4S 1500 mAh), every structural part printable on a 220 mm
    bed, mass budget, electronics with ArduPilot + Pi Zero node, what aero-lab's propeller work must
    deliver, S1–S9 bring-up
- [drone-relay-link-hardware.md](./drone-relay-link-hardware.md)
  - ADR-155 companion (design, nothing built): the drone-to-drone radio for relay chains — an ESP32-C6
    on the flight controller's spare UART (relay-only drones) or as the Pi's radio bridge, the vendor
    facts that constrain it, ArduPilot left stock with the companion as its ground station, two layers of
    protection per hop, the range test that replaces the catalog rows, R1–R5 bring-up
- [drone-relay-expansion.md](./drone-relay-expansion.md)
  - ADR-155 companion (design; the sized parts built in `drone-relay` 0.2.0): relay postures — hover or
    perch, what a perch saves (about 15 relays in rotation → about 5) and costs (Fresnel height or the
    ground exponent); the control plane out of band (LoRa direct: reach, heartbeat air time, what the
    controller gains); proxy replies, queued commands and store-and-forward; couriers for bulk data;
    trees, lattices, two bases, two radios per relay; where computing lives in the chain
- [kernel-vs-app-packages.md](./kernel-vs-app-packages.md)
  - what is Tier-0 kernel (always-on: 4 DBs + Redis + Vault + code-server + diarization + the
    controller/API + 19 default bots) vs. what a Tier-2 app package declares; the cross-app
    ref-counted `dependencies.apps` rule vs. kernel-skill `uses[]`; known manifest violations to
    fix; and the anti-drift checklist so core DBs/queue/default bots are never declared as app
    dependencies and no "minimal" swarm gets invented (ADR-085/036/038)
- [platform-feature-catalog.md](./platform-feature-catalog.md)
  - the platform feature catalog derived from codebase inspection, ADRs, and live validation
- [facebook-bot-credential-management.md](./facebook-bot-credential-management.md)
  - Facebook bot credential-management spec
- [078-argo-batch-proveout-status.md](./078-argo-batch-proveout-status.md)
  - ADR-078 Argo batch prove-out status: what was scaffolded, what was live-validated, what
    changed after adversarial review, and which cluster/terraform pieces remain absent
- [three-orphan-boundary-decisions.md](./three-orphan-boundary-decisions.md)
  - evidence packet for three orphan-code boundary decisions that need operator judgment rather
    than blind deletion

### Plans & Historical (kept for context; see docs standard on as-built vs plan docs)

- [little-monsters-on-oshal-plan.md](./little-monsters-on-oshal-plan.md)
  - original Little Monsters sprint plan (as-built note at top points to current docs)
- [outcome-first-delivery-framework.md](./outcome-first-delivery-framework.md)
  - outcome-first triage framework for incoming work
- [phase-12-last-mile-project-plan.md](./phase-12-last-mile-project-plan.md)
  - phase-12 last-mile project plan

## Recommended Reading Order

1. `OSHAL-agent-runtime-design-and-implementation-plan.md`
2. `layer0-provider-framework.md`
3. `layer1-tools-framework.md`
4. `deployable-agent-contract.md`
5. `complex-ticket-reference-executive-summary.md`
6. `swarm-processing-design-contract.md`
7. `swarm-orchestration-process-flow.md`
8. `linkedin-content-swarm-workflow.md`
9. `complex-ticket-process-ascii.md`
10. `reference-sibling-complex-ticket-process-ascii.md`
11. `complex-ticket-reference-gap-plan.md`
12. `multi-week-build-readiness-plan.md`
13. `chat-agent-profile-runtime-architecture.md`
14. `end-to-end-runtime-architecture.md`
15. `operator-runtime-view.md`
16. `deployment-runtime-topology.md`
17. `remote-client-architecture.md`

The reading order is the core-runtime spine only; the sectioned index above is the complete
inventory (feature/data-plane and plan-era docs are deliberately not in the spine).
- [swarm-administration.md](swarm-administration.md) — who may administer a swarm and how applications get into one: swarm root and the single synchronous operator-gate chokepoint, the multi-registry App Loader, the three authorization axes and why they stay separate, the constraints that are expensive to rediscover, how to verify it on a box, and the open threads.
