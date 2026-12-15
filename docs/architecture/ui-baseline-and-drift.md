# Shared UI baseline and drift prevention

AeroBeat's mockups and game must use the same shared UI implementation. A new change builds on the approved design; it must not silently replace unrelated screens or layout choices.

## Design authority

Build mockups with sample data and the real `aerobeat-web-ui` menu-kit, screens and SDK. Painted images and game screenshots do not define the design. Keep the Derrick-approved reference set in that repository's `.plans/approved-baseline`; change the approved baseline only with Derrick's approval.

The directory name alone does **not** establish approval. Its December 14 README explicitly labels the local sample captures as candidates for Coordinator review, not approved references or deployed game results. Record which revision and states Derrick actually accepted before using a candidate as a comparison target. A sample-host pass is not game acceptance.

## Preserve these decisions

- Home shows the Playlist of the Day cover above an unlabeled strip of the previous nine daily playlists. A circled check marks completed playlists.
- Show every navigation destination when space permits. Use More only when the screen is too narrow.
- During gameplay, song video replaces cover art in the **right song panel**, not the center of the playfield.
- Keep pending choices separate from accepted behavior. For example, the candidate README still records the right-panel metadata choice as awaiting Derrick; do not infer approval from an image.

## Review and delivery

Diff each round against the approved reference and reject unrequested changes before showing Derrick. Two Leads independently check baseline parity, aspect ratio, distortion and VR legibility. Inspect flat and VR output; a readable desktop mirror alone does not prove physical headset readability.

Before promoting to Latest, compare end-to-end screenshots with the approved baseline. Then exercise the actual feature as an athlete in **both latest-ui and the Latest game**. Shared source checks, sample captures and internal integration results remain in-progress evidence until those user paths work. This process does not authorize a release, promotion or physical-device session.

The December 14 candidate notes also identify a missing staged shared toast: menus should temporarily replace the top navigation bar and restore it on timeout; gameplay should use that style, height and sky position while following the playfield. That requirement is not evidence the toast is implemented.

## Sources and related guidance

- `aerobeat-web-ui/.plans/approved-baseline/README.md`: candidate scope, reproduction and explicit evidence gaps.
- `aerobeat-web-ui/.plans/2026-12-08-shared-menu-screens.md`: approved decisions, implementation and intake history.
- The AeroBeat delivery skill: current shared baseline policy and two-Lead review requirement.
- [Menu design](menu-design.md), [verification standard](../operations/verification-standard.md) and [release process](../operations/release-process.md): product state and delivery boundaries.
