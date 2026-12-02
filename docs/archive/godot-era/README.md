# Godot-era archive

These pages describe AeroBeat's **earlier Godot prototype**: a desktop game built in Godot 4 with GDScript, a Python MediaPipe camera sidecar, GodotEnv addon packages, and a planned mod.io catalog of free and premium "workouts".

That is not the product today. AeroBeat is now a **browser game** (the `<aero-game>` web component) with a chart generation service on AWS. For what exists now, start with [AeroBeat status, November 2026](../../architecture/status-2026-11.md).

## Why keep these pages

They record research and decisions that may still be useful: the GodotEnv dependency rules, the mod.io and premium-content policy work, the account and retention phasing, and the Godot repo layout. Nothing here was deleted; pages were moved here on 2026-11-30 so they stop reading as current.

## How to read them

- Repo names such as `aerobeat-input-core`, `aerobeat-tool-api`, `aerobeat-feature-boxing` and `aerobeat-assembly-community` are Godot repos. Most have a web successor; see the [Repository Map](../../architecture/repository-map.md).
- "Workout package", `song-package.yaml`, mod.io curation and platform-store purchases describe plans that the web product did not adopt.
- Some pages were already marked historical or superseded before the move. Their own warnings still apply.
- A few pages (marked "earlier version" in the list below) were rewritten for the web product. The archive keeps the Godot-era text; the live page has the same file name under `docs/`.

## Pages

### Architecture

- [Account, Identity, and Entitlements Strategy](architecture/account-identity-and-entitlements.md) (earlier version)
- [Account and Retention Feature Phasing](architecture/account-retention-phasing.md)
- [Audio Architecture & Latency Strategy](architecture/audio.md)
- [Backend API Specification](architecture/backend_api.md) (earlier version)
- [Cloud Baker Architecture](architecture/cloud_baker.md)
- [Coding Style Guide](architecture/coding-style.md)
- [Content Lane Implementation Phases](architecture/content-lane-implementation-phases.md)
- [Content Repo Shapes: current contract notes](architecture/content-repo-shapes.md)
- [AeroBeat GodotEnv Clean-Break Removal Policy](architecture/godotenv-clean-break-removal-policy.md)
- [AeroBeat GodotEnv Convention Contract](architecture/godotenv-convention-contract.md)
- [GodotEnv Installed Addon Dirtiness Research](architecture/godotenv-installed-addon-dirtiness-research.md)
- [GodotEnv Migration Audit](architecture/godotenv-migration-audit.md)
- [AeroBeat GodotEnv Phase 1 Execution Packet](architecture/godotenv-phase-1-execution-packet.md)
- [AeroBeat Phase 2 Pilot Packet — `aerobeat-feature-boxing`](architecture/godotenv-phase-2-pilot-boxing-packet-2026-04-18.md)
- [AeroBeat Godot Version Audit](architecture/godot-version-audit-2026-04-18.md)
- [Input Pipeline (Provider Pattern)](architecture/input.md)
- [MediaPipe Camera Input Model Decision (Superseded Historical ADR)](architecture/mediapipe-camera-input-model-decision-2026-05-04.md)
- [AeroBeat mod.io Tag Mapping](architecture/modio-tag-mapping.md)
- [Multiplayer Strategy](architecture/multiplayer.md)
- [AeroBeat Package Dependency Research](architecture/package-dependency-research.md)
- [Premium Workout Governance](architecture/premium-workout-governance.md)
- [Repository Map (The Rigs)](architecture/repository-map.md) (earlier version)
- [Directory Structure Reference](architecture/repo-structure-reference.md) (earlier version)
- [Security Strategy](architecture/security.md) (earlier version)
- [State Management](architecture/state-management.md)
- [Telemetry & Data Privacy](architecture/telemetry.md)
- [Unit Testing Strategy](architecture/testing.md) (earlier version)
- [Tool Architecture & API](architecture/tool.md)
- [UGC API Manager Topology](architecture/ugc-api-manager-topology.md) (earlier version)
- [UGC Distribution Executive Summary](architecture/ugc-distribution-executive-summary.md)
- [UGC Distribution Strategy](architecture/ugc-distribution-strategy.md)
- [UGC Hybrid Integration Architecture](architecture/ugc-hybrid-integration-architecture.md)
- [UGC & Modding Architecture](architecture/ugc_modding.md)
- [UI Architecture (Atomic Design)](architecture/ui-ux.md)
- [V1 Account and Retention Behavior](architecture/v1-account-retention-behavior.md)
- [V1 UGC Submission and Review Policy](architecture/v1-ugc-submission-and-review-policy.md)
- [Development Workflow](architecture/workflow.md)
- [Workout Creation Tools Architecture](architecture/workout-creation-tools-architecture.md)
- [Workout Creation Tools CLI Surface](architecture/workout-creation-tools-cli-surface.md)
- [Workout Creation Tools Implementation Order](architecture/workout-creation-tools-implementation-order.md)
- [Workout Creation Tools Import Format Matrix](architecture/workout-creation-tools-import-format-matrix.md)
- [Workout Package Storage and Discovery](architecture/workout-package-storage-and-discovery.md)

### Game design

- [Supporter Perks & Benefits](gdd/economy/supporter_perks.md)
- [View Modes & Optimizations](gdd/gameplay/view-modes.md) (Portal View and Track View; moved here on 2026-12-01)
- [Community Edition](gdd/releases/community.md)
- [Policing Content](gdd/user-content/policing-content.md)

### Guides

- [Creating Custom Avatars](guides/avatar_creation.md)
- [Contributing Workflow](guides/contributing_workflow.md) (earlier version)
- [Feature Development Guide](guides/feature_development.md)
- [Skins in the Current Docs Slice](guides/skins.md)

### Legal

- [Refund & Cancellation Policy](legal/refund_policy.md)

### API placeholder pages

- [Assembly (Community)](api/assembly/community/index.md)
- [Assembly API](api/assembly/index.md)
- [Prototype Assets](api/assets/prototypes/index.md)
- [Input Core Contracts](api/core/index.md)
- [Boxing Feature](api/features/boxing/index.md)
- [Flow Feature](api/features/flow/index.md)
- [Gamepad Input](api/inputs/gamepad/index.md)
- [Joycon Input](api/inputs/joycon-hid/index.md)
- [Keyboard Input](api/inputs/keyboard/index.md)
- [MediaPipe Native Input](api/inputs/mediapipe_native/index.md)
- [Camera Input (PC)](api/inputs/mediapipe_python/index.md)
- [Mouse Input](api/inputs/mouse/index.md)
- [Touch Input](api/inputs/touch/index.md)
- [XR Input](api/inputs/xr/index.md)
- [Backend Api](api/tools/api/index.md)
- [Tools API](api/tools/index.md)
- [Athlete Settings](api/tools/settings/index.md)
- [UI Core](api/ui/core/index.md)
- [UI-Kit Community](api/ui/kit-community/index.md)
- [UI-Shell Desktop Community](api/ui/shell-desktop-community/index.md)
- [UI-Shell Mobile Community](api/ui/shell-mobile-community/index.md)
- [UI-Shell Web Community](api/ui/shell-web-community/index.md)
- [UI-Shell XR Community](api/ui/shell-xr-community/index.md)
