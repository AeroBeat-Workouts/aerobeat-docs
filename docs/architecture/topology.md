# Repository Topology

AeroBeat is a polyrepo: many small repos, each with one job. They fall into four groups.

1. **The game** runs in the browser. `aerobeat-web-assembly` composes the `aerobeat-web-*` packages into the `<aero-game>` web component.
2. **The server** runs on AWS. `aerobeat-bsgen-service` is the API and chart generation pipeline.
3. **Vendor repos** each wrap one outside provider behind an AeroBeat interface.
4. **Support repos** hold the website, end-to-end tests, art, themes and these docs.

```mermaid
flowchart TB
  subgraph game["Game (browser)"]
    A["aerobeat-web-assembly"]
    P["aerobeat-web-* packages"]
    WV["aerobeat-web-vendor-*"]
    WA["aerobeat-web-api"]
  end
  subgraph server["Server (AWS)"]
    S["aerobeat-bsgen-service"]
    V["aerobeat-vendor-aws / -cognito / -stripe / -youtube"]
  end
  A --> P
  P --> WV
  A -. "planned" .-> WA
  WA --> S
  S --> V
```

The dotted line is planned: `aerobeat-web-api` exists, but the game does not call it yet.

## The vendor rule

Product code never talks to an outside provider directly. It talks to an interface that AeroBeat defines. A vendor repo implements that interface for one provider.

| Provider | Browser vendor repo | Server vendor repo |
| :--- | :--- | :--- |
| BeatSaver | `aerobeat-web-vendor-beatsaver` | none; the service has a small built-in BeatSaver adapter |
| MediaPipe (pose tracking) | `aerobeat-web-vendor-mediapipe` | none |
| Amazon Cognito (sign-in) | `aerobeat-web-vendor-cognito` | `aerobeat-vendor-cognito` |
| Stripe (payments) | none; checkout and portal pages come from the API | `aerobeat-vendor-stripe` |
| AWS (S3, DynamoDB, Lambda) | none | `aerobeat-vendor-aws` |
| YouTube (yt-dlp) | none | `aerobeat-vendor-youtube` |

Swapping a provider means writing a new vendor repo and changing one composition line. Records that matter to AeroBeat, such as athletes and their tiers, stay in AeroBeat's own tables.

## What changed from the Godot topology

The Godot prototype used six "core lanes" (`aerobeat-input-core`, `aerobeat-feature-core`, `aerobeat-content-core`, `aerobeat-asset-core`, `aerobeat-ui-core`, `aerobeat-tool-core`) plus many addon repos installed with GodotEnv. That structure is retired. The ideas carried over as separate `aerobeat-web-*` packages. The [Repository Map](repository-map.md) shows which web repo replaced which Godot repo.

The layout inside each repo is in the [Repo Structure Reference](repo-structure-reference.md).
