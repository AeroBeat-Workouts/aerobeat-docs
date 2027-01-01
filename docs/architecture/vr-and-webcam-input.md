# VR and Webcam Input

AeroBeat has two ways to play: a **webcam** in front of the athlete, or a **VR headset** in the browser. Both end up producing the same thing for the judge: two equipment poses (one per hand) at a moment in song time. The judge, scoring and charts are shared. Only the input path and the room geometry differ.

<a id="current-release-and-december-21-source-boundaries"></a>

## Current release and January 1 source boundaries

Stable **0.1.2** includes the shared menu and hosted flat/VR paths. The old webcam-only 0.0.158 snapshot is not current deployment truth. 0.1.3 was skipped after a physical Quest failure; build40 must not promote. Private 0.1.4 was an earlier review candidate, not stable; newer Latest work and the separately frozen candidate must not inherit its results. Read [release state](../operations/release-process.md#current-release-state) for exact artifacts and current acceptance limits.

### Calibration — approved browser-local policy, integration in progress

The December 11 policy keeps genuine measured calibration **in this browser only**, separately for webcam and VR. It is not loaded from or saved to an account. A valid local profile should skip measurement after entry; Settings or in-game Recalibrate clears only the current mode, preserves the other and opens calibration with Back. Switching webcam/VR requires a page refresh, not an in-app mode swap. Historical remote metrics are ignored; this change does not authorize deleting old server data.

A completed genuine measurement must survive lowered arms, an aborted rehold and brief tracking loss. Explicit remeasurement belongs on the calibration screen: VR uses both controllers with trigger or grip during the one-second T-pose, and Continue remains explicit. Retaining measured dimensions is not permission to invent fresh tracking, controller identity or live readiness.

Native source `4dcd5966` preserves committed geometry/status. Input source `862f506` adds `setCalibrationCaptureEnabled(false)`: it blocks new initial, recovery and healthy T-pose measurements, but preserves saved restoration, live tracking and the measured checklist used for T-pose-to-Pause. Permission changes clear unfinished accumulation, so re-enabling requires a full real hold. Browser-store source `82f4ae2c` removes account adapters and adds current-mode clearing.

The earlier assembly `190ff7b6` / UI `a8682cc` / Input `862f506` emulated XR suite **failed overall (16 of 17 checks passed)**: its requested 60 ms stimulus lasted 303.6 ms, outside the unchanged 40–80 ms guard. That failure is historical, not a measurement of the current build.

On December 14 at **6:40 PM ET**, the owner records installed Latest game `933ab006` / SDK `e65d844d` passing **208/208 recorded-camera checks**. Both the header and Settings calibration entries required a fresh measurement and explicit Continue. Only the shared countdown appeared before Playing; Pause also worked. Explicit Calibrate must remeasure even when the browser has a saved profile; ordinary returning entry remains distinct. SDK Confirm placement now uses measured shoulder reach, but actual comfortable reach, text contrast, XR parity and physical camera/headset acceptance remain separate. Earlier RC4 human results do not clear the new policy. See the [current shared-screen/calibration plan](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/blob/menu-integration/.plans/2026-12-11-shared-screens-release-candidate.md).

### Mouse browsing and VR menu input — December 16 installed checks

Mouse is a browsing-only option beside Webcam and VR. It must not request camera permission or start a workout; the same restriction notice replaces calibration and blocks attempted starts. Resetting input through the host's Demo options must clear the remembered input choice, not account data.

The newer guest checks on Latest Demo `index-De5KhHIn` and game `integration-B-kMRZb_` reached Preview without camera requests, denied Workout and remembered Mouse through reload. Build-number and emulator resets returned immediately to setup and remained there after reload. Fresh QA reviewed both notices and reset captures; no page errors were observed. Dismissing the notice and signed-in account-data preservation were not exercised. This clears the earlier game reload failure for these builds, not Mouse gameplay or every reset path.

Installed IWER (emulated Quest 3) checks also supersede the earlier failed grip probe. On Demo `index-De5KhHIn` Artist and game `integration-DKjt9m9u` Search, right squeeze moved results 0–7 to 4–11 without activation; trigger restored the first results and opened Preview. Off-menu squeeze grabbed and released the same theme object on both hosts. Fresh QA inspected the captures and traces. This is not physical Quest or angular-velocity acceptance. See the [current shared-screen/input findings](https://github.com/AeroBeat-Workouts/aerobeat-web-ui/blob/main/.plans/2026-12-08-shared-menu-screens.md).

### Webcam menu controls — installed wrist navigation, partial mode evidence

The approved controller adds three tracked-webcam modes using the same shoulder-relative mapper: **Two-Hand Hold** (default, both pointers agree, 520 ms), **Point & Swipe** (either arm points, then a rapid downward movement on the target; holding never selects), and **One-Hand Hold** (either wrist, 780 ms). Mode changes, stale/lost wrists and exits reset pending gestures. Swipe uses actual measurement timestamps, not render ticks. The validated preference is device-local and belongs in Settings → Camera Menu Controls, not calibration.

The controller's 187 focused source checks do not by themselves establish installed gesture support. Later, installed game `2f8fff37` / SDK `69fe76f` passed both recorded-webcam wrist-choice, tracking-loss, re-arm and reload checks (42/42). A separate run navigated to Search using left-arm selection and opposite-hand confirmation (41/41), without a click. Fresh review confirmed those captures. This establishes bounded installed wrist navigation, not every mode, a right-led game journey, detector accuracy or physical comfort. Mouse, touch, VR, gameplay and calibration behavior must remain unchanged. See the [controller plan](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/blob/menu-integration/.plans/2026-12-09-webcam-menu-pointer.md) and [installed navigation evidence](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/blob/menu-integration/.plans/2026-12-11-shared-screens-release-candidate.md).

### VR hit haptics — source correction, physical symptom unresolved

Native Great judgements use `result: "hit", tier: "great"`; reading `result` as the grade sent the wrong strength. The correction requests strength **1.0 for Great**, **0.7 for other hits**, for the existing **60 ms**, using the resolved event's required physical hands. Misses, ignored and shadow events stay silent; the existing post-advance boundary and native deduplication prevent repeated pulses. No queue, rate limit or longer pulse is introduced.

This establishes a source dispatch defect, not the complete cause of intermittent no-feel on Quest. Renderer actuator-promise handling and real left/right/repeated/chord hits, misses, reconnect and Pause/Resume still require their owning checks. Controlled WebXR actuator ports are not physical haptic acceptance. See the [haptics diagnosis and scope](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/blob/menu-integration/.plans/2026-12-09-vr-hit-haptics.md).

### December 13 Flow90 — corrected local evidence, visibility still failing

The renderer owner's corrected local Flow90 build (`integration-C2uGD3Nk.js`) checked six cuts across three songs: 252 of 252 warning checks passed, with a 43.2 m track and signed endpoint tolerances. All 46 expected note IDs had positive alpha, including unchanged ordinary notes and variant notes around turns. This establishes note presence in that local run, not unobscured icons or continuous visibility of every base note.

Visibility still fails in that baseline: Aqua glass depth writes obscure lettering, and the old HUD overlaps an arrow. A live Flow90 attempt stopped before playback on a package-hash mismatch; corrected local evidence is not live acceptance.

**December 14 local baseline:** Root completed four-song Flow90 and Flow360 runs, covering 35 and 37 turns respectively. Loaded selections matched stored package bindings, and both tracks measured 43.2 m. These runs used the old renderer and UI; ordinary-note presence and matching warning IDs do not prove uninterrupted visibility in both eyes. A musical rest in the source chart is not itself a renderer dropout.

Local Mixed90/360 playback then reproduced the unequal-depth defect: Flow measured **43.200 m**, Boxing **29.135 m**. Warning and switch traces matched authored events, but those traces do not clear the visible sign/HUD overlaps or target continuity. Keep the combined-candidate hold. After integration, compare approaching Mixed targets before and after turns, equal track depth in both modes and clear warning text in both eyes. Before closing, exercise the athlete route from latest-ui into the Latest game; fresh combined artifact review and physical coverage remain separate. Knee behavior remains held. See the [renderer lane-mix evidence and remaining failures](https://github.com/AeroBeat-Workouts/aerobeat-web-renderer/blob/0076be2/.plans/2026-12-11-vr-lane-mix-regressions.md).

**December 16 Latest inclusion, not visual clearance:** game `f2d0e975` / renderer `1091ced` includes departing-lane turn signs at 75% of mode-sign size, retention of the departing lane through its last note, and Boxing glass matching Flow's 2.52 m width. These source fixes supersede the older candidate's geometry, but the owner keeps both-direction visual checks, final-note visibility and equal widths at the same calibration open for headset review. Installation alone does not clear the overlaps or continuous target visibility. See the [dated renderer handoff and open headset checks](https://github.com/AeroBeat-Workouts/aerobeat-web-renderer/blob/c55678b/.plans/2026-12-11-vr-lane-mix-regressions.md).

### December 17: local stereo video and adaptive-chart corrections

A local stereo comparison isolated far-track breaks to Aqua's near-water surface, not a narrower physical lane. Latest `7b195811` and the local candidate both use a **2.52 m** track. The earlier wide image came from a single-eye capture default; there is no matched Latest gameplay projection measurement. Local renderer `3f71c18` raises the glass from 1 to 10 mm above water, below the 12 mm platform. Fresh reviewers found continuous glass across both eyes in the lyric-video and New Divide captures, with panel tops aligned within three pixels and the native video aspect preserved. A turned view still crops the score and the song title is small. These are sampled local IWER results, not Latest installation or physical-headset flicker clearance.

Separately, local adaptive-chart work now changes future notes and scoring at a safe phrase boundary while retaining earlier events and fixed turn/stance times. Review caught a Boxing punch admitted on a locked turn; Gameplay `8aa62ca` rejects that unsafe change before mutation and permits a later safe boundary. Focused source and rebuilt-artifact checks passed. An earned Auto change during an actual athlete run remains unverified; neither source tests nor synthetic adaptive inputs clear that check. See the [December 17 renderer and adaptive-chart evidence](https://github.com/AeroBeat-Workouts/aerobeat-web-renderer/blob/357a257/.plans/2026-12-11-vr-lane-mix-regressions.md).

### December 18: installed sign layout, bounded clearance and setup gap

The approved layout places the shared turn and mode signs just above the playfield, behind approaching arrows and sabers. The center video aligns with the side-panel tops and preserves aspect within a 704 × 224 outer bound. Earlier raised-sign and overlapping-video candidates are superseded, not alternative current layouts.

On Latest game **`38192d20`** (`integration-CJQbEF7S.js`), a signed-out synthetic Mixed/full-circle IWER fixture showed advancing video and approaching notes in four Turn Right and four Boxing samples. The captured eye showed about **8 pixels** between video and both signs, with no page errors. This is bounded installed emulation evidence using forced synthetic options, not an ordinary Guest entitlement path, all-direction visibility or physical-headset clearance. A separate normal Guest check on `93459c1b` reached Flow Preview with Mix, Boxing and lane changes locked.

The real-song Pro 860 recording on `38192d20` showed nine turn and two Boxing observations with matching placement and arrows passing in front, but no center video. Its failed ratio assertion used the moving eye rather than the fixed design pivot; that failure does not establish a sign-size defect. Fresh review of the combined recordings remains open. Separately, the local setup-retry patch (`7cc73d8d`) passed focused checks and reached automatic Guest XR Home, but its `finishInputSetup` path was still absent from `38192d20`; do not describe it as installed setup acceptance.

Auto remains unverified for an **earned** chart change: neither of the two recorded runs achieved the two consecutive sections of at least six counted notes and 85% weighted accuracy required for a rise. Staying on Easy in those runs does not demonstrate a broken swap or prove that swaps work. No threshold or lane-width change was justified. See the [December 18 renderer, setup and Auto record](https://github.com/AeroBeat-Workouts/aerobeat-web-renderer/blob/4ec9dd8/.plans/2026-12-11-vr-lane-mix-regressions.md).

### December 19: setup now checked; Boxing and Preview limits remain

The earlier setup gap is superseded for signed-out XR on Latest game **`cb7c1d51`**: measured setup returned automatically to Home, then controller-selected Search remained active with 12 results and no page errors. Fresh review passed that bounded journey. Home was still black. Signed-in ordering remains source-only; this does not clear the full Home design or physical calibration comfort.

The shared countdown now uses the far-end world sign for both initial start and manual resume. Latest game `7e6b9bf2` included the correction; local stereo review found readable digits and clear video in sampled frames. That is source/installed inclusion plus local emulation, not a physical-headset acceptance result.

A separate signed-out recorded-camera replay on Latest game **`f4a4ce77`** scored all six attempted Boxing punches, but also **all ten unattempted notes** in the sampled interval. The earlier movement gate was not shipped: it suppressed real punches as well as idle hits. Do not describe the current ungated build as a false-hit fix. Contact-ring review showed the left ring brighten on reach and dim afterward while the right stayed dim. No Hop comparisons used the same authored note and unchanged event schedule; they show lower note presentation, not score parity. Native Premium Preview checks for No Hop on both Latest athlete paths remain unproven.

As of December 19 at **2:59 PM ET**, the calibration test-driver repair was queued, not integrated. The separate Preview test still assumed one press cycles difficulty, while the current interaction opens a chooser and requires selecting the level. Further runs were held by the Coordinator; a source diagnosis is not a successful Preview journey or permission to retry. See the [dated setup, countdown, Boxing and Preview evidence](https://github.com/AeroBeat-Workouts/aerobeat-web-renderer/blob/c021df6/.plans/2026-12-11-vr-lane-mix-regressions.md).

### December 20: Guest driver journeys and video; Early Spawn held

The December 19 calibration-driver queue and Preview hold above are historical. After the Coordinator lifted that hold, the shared driver was corrected to open the difficulty chooser and select a level, exercise the disabled BeatSaver provider without consumption or Premium, and use the actual Premium fixture. Flat readiness and emulated Quest Pause drivers also landed. The renderer owner records Latest game **`85efea75`** passing **378/378 overall**, including **242/242 flat**; the separate emulated Quest Pause journey passed **299/299** through Resume, Exit, Results and Home in one XR session. These are reported automated Guest results, not physical-device or signed-in Premium acceptance.

VR gameplay video now occupies the shared sign position with its bottom aligned to the sign's bottom; taller video grows upward and fades for turn/mode signs. Webcam gameplay replaces the cover with video. On Latest game **`b9178733`** (`integration-DmrJFTTZ.js`, UI `d101000`, renderer `ba7833b`), signed-out synthetic-media checks observed decoded moving frames in the webcam panel and video fade/restore around a Boxing sign in IWER, with 243 samples and no page errors. The decoded frame check matters because playback uses a fresh Blob URL. Local independent review covered both eyes and webcam; this is bounded synthetic Guest playback, not account/Pro or headset proof.

The later AR-switch correction ends VR before requesting AR, with a tap fallback and direct AR startup. Latest Game `f8213242` / UI `6045760` included it; the installed Guest check stayed in VR with no AR request or session end. That verifies the Guest lock, not a successful signed/Pro transition. The exit toast remains local-fixture evidence. Installed emulated keyboard checks later passed 183/183, including a corrected readable Genre query; looking down exposes the full keyboard. Neither check is physical Quest acceptance. See the [December 20 publisher input checkpoints](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/blob/4190143f/.plans/2026-12-11-shared-screens-release-candidate.md).

**Historical December 20 hold (superseded by the December 22 update below): Early Spawn was review-only.** Assembly `b2e07d15` on `review/c19-tus4o` with renderer `7f557cc` puts notes, bombs and walls near the far edge while preserving contact times and the wall interval. Local source tests and built-game captures support the sampled placement; exact onset and wall exit remain source checks, and VR captures show notes only. The proposed **0.90× score factor was not yet approved**. As of December 20 at **5:31 AM ET**, the owner was parked awaiting Derrick's decision through the Coordinator. That checkpoint did not authorize integration, a Latest claim or either Latest Premium Preview-to-play journey. See the [dated driver, video and Early Spawn decision record](https://github.com/AeroBeat-Workouts/aerobeat-web-renderer/blob/516b6da/.plans/2026-12-11-vr-lane-mix-regressions.md).

### December 21: driver closures and installed keyboard/tooltip checks

The renderer steward closed the two completed automated driver tasks on December 20: flat `aed57e5c` passed **242/242**, and emulated Quest Pause `87d71b1f` passed **299/299**. Those closures do not close the related assembly integration tasks or authorize a repeated journey. At that dated checkpoint, Early Spawn remained parked for Derrick's score-factor decision; the later approval and installed replay below supersede that hold. Neither Latest Premium Preview-to-play journey gains clearance from these driver results. Source: the locally inspected renderer owner plan at `173ada6`, dated December 20 **8:10 PM ET**.

December 21 installed keyboard checks passed **216/216**, including all 14 drag, save, type, reopen and fallback checks. The later tooltip placement puts VR tips above controls and below navigation tabs. Installed Game IWER passed **230/230**, including all 14 grip checks; sampled Enter AR, Search and Genre tips cleared their controls with the correct panel angle. Owner desktop and phone Guest checks also passed. Oversized tips retain the old fallback when neither edge fits; that fallback was not seen in these checks. None of this is physical headset, AR-transition or full-workout acceptance.

At the **December 21, 3:40 PM ET** cutoff, Latest was frozen for Derrick's workout at Game **`3ad0baae`**, Demo **`25020b3e`**, UI **`6d6c58c`**. The publisher's later local queue was not installed at that cutoff. These input observations come from the locally inspected publisher plan at `c6237a85`, authored December 21 **3:39 PM ET** within the cutoff; this local attribution is not a public reference.

### December 22: Early Spawn installed; physical checks remain separate

Derrick approved **0.90× scoring** and a one-line Preview tip on December 21. Early Spawn is now included on Latest: the owner verified Game **`8f7a0670`**, `integration-Y7te_Ufv.js`, at **10:38 PM ET**. Guest Preview showed the locked control beside No Hop, the tip “Notes, obstacles and bombs appear farther away, giving you more time to react.” and a separate “0.9× score” line. This supersedes the earlier review-only hold; it is not permission to activate Premium on a Guest account.

The single authorized synthetic replay observed the flat note, bomb and wall by **4.705 seconds**, versus absent through **5.550 seconds** with Early Spawn off. In simulated VR they appeared at **4.438 versus 14.007 seconds**. All three fronts matched at **15.10458 seconds**; the wall rear cleared signs and video by **0.50 and 0.55 world units** in VR. Flat stills were not synchronized and sign/video clearance was measured in VR only. Fresh independent review found no blocking issue. The owner closed `tus4o`; the external issue stays in review/QA until release. Premium activation and physical-headset checks remain for Derrick's playtest.

At the historical December 22 cutoff, Game **`06b64673`**, Demo **`79957cc5`**, shared UI **`efdc0303`** and renderer **`f1c9ad8b`** were installed. Guest Avatar A/B Flow and Boxing passed on Game IWER and Demo flat/IWER; Game flat failed with three saber texture errors. The December 23 update below supersedes that hold and staged-only state, not the physical-device limits. Preview scale and Home captures do not prove gameplay fit or final human art acceptance. See the [current release state](../operations/release-process.md#current-release-state).

Sources: locally inspected renderer owner plan at **`11936256`**, December 21 **11:22 PM ET**, and publisher owner plan at **`226a0584`** plus dated December 22 observations through **3:36 PM ET**. These are explicit local attributions, not public commit links. No new product run was performed for this documentation update.

### December 23: late textures corrected; bounded input and memory checks

The publisher's December 22 paired offline flat and stereo checks forced late saber loads: three texture errors on each baseline became **zero on each candidate**, with all three maps retained on both wrists. Independent review found no actionable regression. Game **`d13f84f0`** / UI **`1d31aa1f`** then shipped at **5:17 PM ET** and passed a guarded Guest Home → Preview check. This supersedes the older staged-only and unresolved late-load summaries; it is not a physical Quest or final art approval.

Direct VR/AR transitions succeeded in offline checks, with release-to-request measurements of **71 and 18 ms**. Those checks did not exercise ordinary menu picking or live persistence. A later combined fixture showed the VR switch but partly cropped its orbs; the forward view did not establish the turned destination. Do not turn either observation into complete AR or physical-controller acceptance.

On December 23, Game **`cb027843`** included Gameplay **`7b3b78c0`** bounded pose retention. Offline desktop and emulated VR Flow each reached **147 judgments** and scored without page errors, but low frame rates and many misses do **not** prove Quest stall removal. Boxing remained a supplier fixture gap on both builds. Game **`dbb4eecc`** then included Content Authoring **`5beab77c`**: with 201 stored packages, emulated VR crossed songs without page errors, and the import worker peaked at **26.1 MB versus 202.9 MB** on its supplier baseline. Independent review confirmed the transition, not the cause or removal of a physical Quest stall.

The publisher subsequently recorded the **`50e15cd6`** installed Guest check passing at **3:23 PM ET**. Video-border correction **`ec01788a`** / UI **`9232a019`** shipped at **3:26 PM ET**, with all four served files matched. Three source checks and independent staged VR review found playing video filled the panel without inner blue margins. This supersedes the earlier pending Guest/staged-video checkpoint, not physical-headset acceptance. Further saber work was not established installed within the cutoff. Source: locally inspected publisher plan **`749f2187`** through **3:16 PM ET**, plus later-recorded owner observations at **`9e78fb58`** reporting the in-window **3:23/3:26 PM ET** results. The **3:59 PM ET** restart/performance entry is outside this pass. No new product run was performed for this documentation update.

### December 24: rows, hand input and webcam Boxing on Latest Game

Latest Game **`4267c66f`** installed the Flow row and ±60° changes at **12:14 PM ET**. Saved 45° settings moved to 60°; 30° and 75° stayed unchanged. Staged camera and emulated VR Flow and Boxing each scored for 74–75 seconds. Fresh review found no persistent regression, although a passing VR note briefly overlapped the score. The installed Guest hero opened Preview; Time and Calories stayed inert, five assets returned HTTP 200 and no page errors occurred.

Earlier hand-input step **`0df1cb30`** passed 66 targeted checks and an integrated emulated pinch-to-Preview journey. Its staged trace recorded 24 pose batches and 24 radius batches, with zero individual joint reads over 2.19 seconds. Independent review and installed Guest checks passed. These are bounded input and inclusion results, not physical hand-tracking comfort or a headset speed measurement.

After Winter **`d99a70f9`** shipped at **1:39 PM ET**, webcam Boxing **`beb7a474`** shipped at **2:34 PM ET**. Both matched all four served hashes and passed installed Guest Home → Preview. Boxing's independent reviewer inspected eight captures and scoring: camera Boxing scored **14,450 over 138 judgments**, and all four camera/emulated VR mode checks scored for about 75 seconds. A brief note/score overlap remained. These short synthetic checks are not complete songs, four-song PotD runs or physical-device acceptance. Webcam Flow **`b0291bb5`** / Flow **`a4fc3db6`** remained next, not installed, at this pass's cutoff.

The earlier playback investigation used a silent local song and offline API on `4267c66f`: 16 judgments, 900 points and an advancing 3.03–11.01 second audio clock. Derrick confirmed the incident was on the separate knee tuning page; the Coordinator cleared publishing at **1:34 PM ET**. That bounded Guest check does not prove live-service music, audible output or saved knee behavior. Almost haptics and reach changes were also included in earlier December 24 Game steps, with integrated camera/emulated VR scoring and independent review; no physical vibration or measured score-gain claim follows.

Source: locally inspected publisher owner plan **`a6d194f7`**, through its December 24 **3:11 PM ET** checkpoint, within the frozen **3:40 PM ET** cutoff. The prior pass's excluded December 23 restart/performance entries are historical inputs to this update, not fresh physical acceptance. No new product run was performed for this documentation update.

### December 25: installed timing, setup and equipment; bounded physical AR result

The previous cutoff's queued webcam Flow **`b0291bb5`** shipped on December 24 at **3:43 PM ET**, with four served hashes matched, installed Guest Preview and fresh eight-frame review. Camera Flow scored **6,750 over 153 judgments**; four staged synthetic mode checks were still playing at 75–76 seconds. VR Flow **`59283e7f`** followed at **4:31 PM ET**, with installed Guest verified at **4:54 PM ET**; VR punch **`972efca4`** shipped at **5:13 PM ET**, with Guest verified at **6:12 PM ET**. These separate steps do not establish complete songs, physical timing or cross-build acceptance.

Lane/Ghost **`12ce69c2`** subsequently shipped with installed Guest checks. In sampled silent Mixed360 emulation, TURN RIGHT and double arrows remained legible through **92,464 ms**; the **93,232 ms** frame was post-hit/pre-cut, not after the lane change, and the new lane was centered by **94,939 ms**. That is not continuous visibility or physical-headset proof. Later Mix capture startup and first-song binding fixes were installed separately; only a unit check exercised sibling rebinding.

One physical boundary did pass: the owner reports a write-blocked Quest 2 run on **`a6533cc+`** at December 24 **7:55 PM ET** entering immersive AR in **738 ms**, with two views and no spatial-data prompt or first-view timeout, versus the earlier 15.1-second timeout. This narrow AR-start result does not clear gameplay, haptics, all headsets or subsequent builds.

December 25 Setup **`6b38d827`** / UI **`e3a6afab`** was installed at **5:34 AM ET**. Seven simulated device profiles passed, including enabled Touch reached by a real swipe/click on the portrait tablet fixture and emulated headset VR startup. These are simulated devices, not physical tablet or headset results. The camera calibration test stand-in was repaired separately in **`6cc11c08`** at **10:10 AM ET**; passing its left/right/Seated assertions is test-coverage repair, not a new calibration feature.

Latest's controller equipment then changed in separate reviewed steps: centered grip **`0ed26e58`**, textured hilt **`14edb159`**, Straight **0°** rotation **`95b698b4`** at **12:08 PM ET**, and **1.5× gloves `9851a34e`** at **12:50 PM ET**. Installed Guest and short silent emulated VR Flow checks passed for each. The last scored **34,750 points and 147 judgments at 70 seconds**, with zero errors. The standalone tuning page's corrected Straight 0° defaults are not new Latest tuning controls. Physical angle, comfort, performance and exported recording checks remain separate.

Source: locally inspected publisher plan **`b5677750`**, including December 24's previously excluded **3:43 PM ET** installation and December 25 observations through **3:39 PM ET**, within the frozen **3:40 PM ET** cutoff. This is owner-evidence documentation, not a new product run.

### December 26: installed exit, hazard and webcam transition corrections

The December 25 input updates above have newer, separately reviewed descendants. Game **`71182796`** installed on December 25 at **6:29 PM ET** and passed three emulated VR exits without resize: 90°, 180° and a turned full-circle lane returned Home and Start facing forward. This supersedes the earlier missing-Home-after-exit defect for those sampled emulated paths, not physical headset acceptance.

The subsequent hazard correction **`9cf838ab`** installed on December 25 at **10:07 PM ET**. A matching served-copy emulated check recorded one wall-contact entry, one exit and **zero false releases**, versus 33 previously. Its separate recovery check still failed at 299 ms (16/17 overall); the owner's sampling explanation is not a passing result. Radio countdown/song-change and warm-up fixes later installed separately. Silent staged Radio tests exercise those paths, but do not establish signed installed Radio playback or physical haptic acceptance.

Webcam **`85f215ad`** installed December 26 at **12:10 AM ET** after six transition tests and fresh review. A simulated-camera three-song check showed the camera and T-pose card before song one, neither at either change, and all three songs finishing without page errors; its first calibration attempt timed out. Installed Guest and a short emulated VR Flow check passed. The three-song evidence is staged simulation, not a physical webcam or installed-playlist pass.

Texture correction **`32dac54a`** / renderer **`4422eeb3`** installed at **1:12 AM ET**. Forced loading takeover checks and installed short emulated Flow and Boxing reported no texture or page errors. These bounded results do not clear every later texture issue, final equipment design, physical controller comfort or complete-song coverage. Latest subsequently reached cover-cache Game **`315b1cf87`** / UI **`2135851`**, bundle **`tHogg2ub`**, at **10:48 AM ET**; phone Preview remained staged/restacked, not installed, at the cutoff.

Source: locally inspected publisher plan **`84f7b833`**, through December 26 **3:32 PM ET**, within the frozen **3:40 PM ET** cutoff. This documentation performed no product test. Current real-headset measurements and explicit unmeasured areas are maintained separately in [Quest 2 performance](../operations/quest2-performance.md); short synthetic scoring checks are not fps or PotD acceptance.

### December 27: fresh webcam calibration and signed-screen rotation installed

The earlier staged phone Preview state is superseded by later Latest installations. Webcam recovery now shows a Back panel only while calibration is stalled, keeps it through rotation, returns to the input chooser and removes it when tracking recovers. The replacement **`552875a10`** / UI **`7332d18`**, bundle **`ButtjGd2`**, installed at **11:08 AM ET** after independent review and staged mode checks. Installed simulated-camera checks covered stalled Back, chooser, retry, rotation and late recovery at four browser sizes. These are not physical-camera results.

Signed-screen rotation then shipped separately at **12:01 PM ET** as **`f7b57d06f`** / UI **`b9398f4`**, bundle **`CkWnUKbb`**. Staged checks retained 8/8 portrait and 6/6 selectable landscape states, including Workspace and Retry after rotation. Seventeen desktop states outside the version label and six emulated VR panels matched the comparison. Installed Guest, short camera/emulated VR scoring and later Guest rotation checks passed. Synthetic signed fixtures do not prove genuine account access or physical devices.

Later webcam changes preserved the existing gameplay corrections and installed separately. Fresh T-pose **`0ee2da331`** installed at **2:49 PM ET** after the real test-account workout ended and sign-out was confirmed; it supersedes saved webcam calibration reuse on entry. The earlier browser-local policy above is historical for that webcam entry behavior, not permission to erase account data or change VR restoration. Latest then reached **`a710bfd47`** / UI **`1c38e6c`**, bundle **`BjmESxMs`**, at **3:18 PM ET**, with four served files matched. Installed Pro verification was still pending at the cutoff. Do not transfer earlier scoring, calibration or account results to this tuple.

VR playlist transitions were also corrected and installed separately as **`a505ac461`** / UI **`cbcabd2`**, bundle **`BAdnzpFk`**, at **3:43 AM ET**. The matching offline served copy completed three songs without visible interruption at either change; this was not a public-URL playlist run. A subsequent private chart-preparation candidate remained uninstalled and did not meet the Quest 2 target. Current measured transition hitches and the one-run comparison belong in the [Quest 2 performance table](../operations/quest2-performance.md), not a claim that song changes are hitch-free.

Source: locally inspected publisher plan **`2e2abe28`**, through December 27 **3:30 PM ET**, within the frozen **3:40 PM ET** cutoff. No product test was performed for this documentation.

### December 28: hand selection, portrait and offline browser paths installed

Latest Game reached **`a478cd636`** / UI **`a1b7375`**, Flow bundle **`DjdE9J5y`**, installed at **3:22 PM ET** after fresh review. All six public files matched. Both installed Flow checks passed: returning Left stayed silent, while changing to two arms produced the correct cue; both reached play. This supersedes the earlier phone early-Left startup stall for the tested descendant, not every physical-camera path.

Earlier overnight calibration **`94c50dc86`** / **`DaO3Q47J`** passed immediate Left and reload Right with 13 joints and no page errors. Silent synthetic Radio advanced **43.21 and 5.79 seconds** using normal Resume after held-T-pose pauses; this proves neither genuine entitlement nor live audible playback. Stereo VR and synthetic-Pro AR browser checks passed, not physical headset runs. Full-grid one-handed play had separately passed four installed webcam/emulated-stereo journeys, each 14/14 checks and 20/20 geometry checks. The later renderer guard checks passed **12/12**, with six first guards rated Great in emulated VR; desktop displayed the pose but did not score the holds.

Portrait camera options and the menu backdrop correction installed separately. Default/current/fill/tight/low retained the floor join, later high and invalid-input checks passed, and landscape/emulated XR stayed unchanged. A menu comparison reproduced unsolicited closing before the fix; the installed served-copy menu stayed open **24/24** phone-size checks. These are browser-size checks, not physical-phone acceptance. Synthetic webcam input-size experiments also installed: **`cvEdge=64`** calibrated at 64×36, while the default remained canvas-480 without a diagnostic readout. Recorded synthetic poses and timing are not real-camera heat or moving-wrist measurements.

Offline opening **`55c8ef085`** / **`Bf3EcSNb`** passed 27 installed assertions across desktop, phone-size and simulated VR: reopen disconnected, list downloads, play offline and restore Daily after reconnect. Its later worker update **`4962b9f0`** / **`RNDVOVGp`** passed the first ordinary online reopen with old storage retained, removed the old cached copy and reopened offline without retry. A later phone reconnect/Daily check initially remained missing; the separate installed **`CosVPlMQ`** phone rerun subsequently passed with a stand-in API. Do not transfer that synthetic service result to real account history or all future builds.

The installed next-song R5 worker check reached song two in simulated VR with a stand-in API and no page errors. It is not a full ordered playlist, Quest 2 speed result or PotD matrix cell. The separate live Boxing camera pose had the intended height and pitch, but was not a Boxing playthrough; the parent Boxing QA remains open.

Source: frozen publisher owner plan at **`cf036084`** plus its uncommitted observations through December 28 **3:32 PM ET**, within the **3:40 PM ET** cutoff. No product, browser or headset test was performed for this documentation.

### December 29: pointer play, camera controls and pacing installed; signed Boxing still open

Latest Game reached Assembly **`0c3fc1986`** / UI **`75b8974`**, renderer **`edd2f88`**, bundle **`BL5NeCJS`**, at **3:28 PM ET**. The Workout Interrupted, hand-colour and webcam-disconnect changes matched all 355 staged files and six public files. Their installed owner checks were scheduled after this pass's **3:40 PM ET** cutoff and remain pending here. No Demo change was reported.

Earlier pointer play **`9019815b2`** / **`CYQYgmpj`** passed four installed silent Guest workouts: Mouse Right/Left and emulated portrait split/Right scored hits without camera or calibration requests. Mouse Left and touch Right resumed with the HUD visible and scored new hits. Rapid taps on a physical phone remain unverified. Camera controls later installed as **`6a3b3a3fe`** / **`DXZ2dI5k`**; six installed checks covered phone-size, guarded phone, desktop, closer preset and unchanged defaults after recovery. These browser checks are not physical-camera acceptance.

Portrait HUD **`31b8e2e68`** / **`CsbG4KRA`** passed 15/15 installed checks, including three sizes, slider and unchanged landscape. Its successor **`f489e27d9`** / **`d4sowM6X`** passed 8/8 installed phone-size Flow/Boxing checks, retaining lane scaling and keeping Pause above nearby notes. Webcam pacing **`1dbc4e6c0`** / **`B_dJ0q7t`** separately ran 16 seconds of silent synthetic Boxing: drawing changed from 59.7 to 19.3 and back to 60 frames per second while updates stayed near 60. This is not a physical-phone performance measurement.

Moto **`c65bdc002`** / UI **`11c4ba9`**, bundle **`C-64CdYw`**, subsequently passed installed silent Guest checks at 412×810. The centered 3→2→1 countdown remained visible, tracking loss from 1 through the first beat and a later 3.6-second loss did not interrupt play, and live calibration changed from 18 to 28 before resuming. No page errors were reported. That bounded Guest result does not clear the separate signed webcam Boxing gate: earlier authorized runs timed out at sign-in, Between or Pause, with sign-out verified but **Miss, Good and Great untested**. The next run was scheduled for **3:45 PM ET**, outside this cutoff. A timeout alone does not establish a game defect. Physical Quest 2 Boxing remains unverified and waits for Derrick after January 5.

Derrick confirmed on December 29 that he can move the VR keyboard on his headset. Position memory remains open: dismiss and reopen it in the same VR session, then check that it returns to the moved position. The older 216/216 emulation result does not answer that physical-headset question.

Source: frozen publisher plan **`d668cbf9`**, through December 29 **3:28 PM ET**, event cutoff **3:40 PM ET**. No product, browser or headset test was performed for this documentation. Exact-build Daily playback is reported separately in [playback boundaries](playlists-and-curation.md); it does not certify the newer Latest tuple.

### December 30: signed Boxing passed; calibration and VR recovery installed

The previously pending December 29 checks now have owner results. At **3:56 PM ET**, signed paid webcam Boxing on **`BL5NeCJS`** showed legible Good, Great and Miss, with combo reset and verified sign-out. The earlier **3:45 PM ET** attempt paused before swings and does not count. Seven separate installed checks covered interrupted VR recovery and flat return, two camera-reconnection sizes, deliberate pause and both themes’ hand colours. VR was emulated; physical Quest 2 Boxing still waits for Derrick after January 5. Same-session keyboard position memory remains open.

On December 30, Latest progressed through Guest calibration/Add Song fixes, the **`b3cc0a117`** speed candidate, account changes, camera-error recovery and VR resume fixes. Camera recovery on **`a7b8c09fb`** passed **8/8** installed checks: desktop and phone-size webcam cases returned Home, and emulated VR/AR Retry and Back worked. VR recovery on **`fe3f53d8e`** passed **42** installed browser assertions across rejoin, turned lane, exit, reset and slow recovery, without page errors. These are bounded browser/synthetic-service checks, not physical-headset, real-account or complete-song proof.

Current Latest is **`fbb6a9afe`** / UI **`91dbfc872`**, entry **`D6S0ch0P`**, installed at **2:49 PM ET**. Nine installed silent emulated-VR turn checks passed on Half, Full and Off. Half/Full incoming entities enabled **3.2–43.2 ms** after warning start, with correct destination rotations and no missing samples through 250 ms after each cut. Entity enable times are not first visible pixels; Off was high above the lane in sampled images. This does not certify a physical Quest or full Daily.

Calibration centering and Camera Menu Controls remain **staged, not installed** on Game **`01557b706`** / UI **`eb909fabb`**, entry **`DODbb2dG`**. Desktop, phone-size and emulated VR reached Home; None was the default and Two-Hand Hold survived reload. The wrist-beaker capture stopped on load, so supplemental evidence, fresh no-extra-controls review and separate install GO remain required. No Daily or song playback was proved by that stage.

Source: publisher owner record within December 30 **3:40 PM ET**, latest observed entry **3:28 PM ET**. No product, browser or headset test was performed for this documentation. [Daily playback credit](playlists-and-curation.md) belongs to its exact earlier build, not this Latest tuple.

### December 31: blade-tip scoring and lane visibility; browser recovery still open

December 30’s staged calibration/menu package **`01557b706`** / **`DODbb2dG`** installed at **4:33 PM ET**, after the wrist-option evidence and independent review were complete. The earlier staged-only paragraph is historical. Later Flow scoring **`b1975e798`**, gameplay **`1171b283c`**, installed at **8:32 PM ET**. Installed checks observed three Great wrist flicks, three Great inverse reversals and three stationary wrong-direction results; all **51 replay judgments** matched. This is bounded silent replay evidence, not a physical-controller or complete-song result.

Current Latest subsequently reached **`0471f5427`** / UI **`fa5e2a0`** / renderer **`53aceab`**, entry **`BL7GgTNA`**, installed December 31 at **3:20 PM ET**. The combined New Year’s and Half/Full lane change passed signed staged emulated-VR hidden, fading and airborne checks. An extended Full sample captured all three states over **2,463 frames**. Signed frame analysis also confirmed falling height, with no early visibility across **1,677 Half and 6,358 Full icon samples**. The synthetic lane fixture is separate: its constant vertical position proves visibility/fade boundaries, not descent or workout timing. Installed Guest verification passed at **3:25 PM ET**: **36/36** checks across Hard af9 and Expert aa3 in flat and emulated VR, with the exact entry hash and zero page errors. These silent fixture checks are separate from the signed staged visual evidence and the overnight Daily; do not transfer the earlier build’s complete-playlist credit.

The reported Quest browser **Resume/Quit** problem remains unresolved. Derrick saw the browser-owned controls stop responding after pressing Meta during VR/AR and opening Review in a second tab. The automated HOME attempt ended XR before opening Review, so it did not reproduce the required live-session state or either physical click. No speculative fix was applied; the next step requires Derrick’s song-state clarification and separately approved physical Resume and Quit traces. Same-session keyboard position memory also remains open.

Standalone glove and knee tuners were updated separately without changing Latest Game. Glove recovery uses real hidden-tab, Resume and seek checks; hosted Guard-to-Idle and fresh calibration passed. Knee playback resumed after its coordinator fix, but screenshot timing, physical webcam feel, haptics and Quest performance remain separate gaps. These tools do not establish installed game strike acceptance.

Source: publisher owner record through December 31 **3:25 PM ET**, event cutoff **3:40 PM ET**. This documentation performed no product, browser or headset test. See [exact-build Daily playback](playlists-and-curation.md) and the [living Quest 2 performance table](../operations/quest2-performance.md) for their separately owned evidence.

### January 1: Webcam recovery and gloves installed; VR recovery checked separately

Latest Game reached **`2da200ec8`**, entry **`ede5aYLL`**, installed at **2:50 PM ET**. Incoming bombs and walls now follow the Half/Full note reveal rather than appearing early. Controlled staged emulated-VR checks found them hidden at **8,899 ms**, airborne and visible at **8,900 ms**, with landed opacity **0, 0.5 and 1** at **8,900, 9,075 and 9,250 ms**; Normal stayed unchanged. These are staged synthetic timing checks, not installed Guest hazard timing or physical-headset proof. Installed signed-out Guest passed **51/51** at **2:58 PM ET**: 36 standard Hard/Expert desktop/emulated-VR checks, six desktop recovery checks and nine VR recovery checks. Leaving VR held the song at **0:06** and re-entry resumed there, with zero page errors. A transient internal pause-timestamp warning cleared on restart; its separate follow-up remains open.

Webcam start recovery installed on Latest at **8:32 PM ET on December 31**, and separately on Live at **8:37 PM ET**. Radio recovery then reached Live **`577398238`** at **8:58 PM ET** and Latest **`bd7ea9d22`** at **9:13 PM ET**. Installed Guest checks passed on each exact package; a staged offline station-fetch failure recovered automatically in about **1.5 seconds** without manual Retry. Earlier repeated Expert AudioContext errors were not reproduced in five paired double-start checks per build; their cause remains unknown, not proved fixed by those passes.

Measured Webcam glove recovery shipped January 1 at **6:30 AM ET** on **`7a6ecba76`**, entry **`7xBQO15B`**. Fresh staged review checked actual wrist retraction, partial returns and settling; the rejected predecessor used null wrist histories and a timer, so its green focused tests were insufficient. Installed Guest Flow passed **36/36** separately. That does not establish signed-in Webcam Boxing acceptance, physical punch feel or lost-input timeout behavior, which remains source-only. Moto’s standalone synthetic Webcam Home comparison uses a smaller drawing buffer; no physical-phone performance result is claimed.

The broader browser-owned Meta/second-tab Resume/Quit report and physical same-session keyboard-position question remain separate from the bounded recovery check above. High VR notes cut off on Latest were reproduced; **`d90f7-on-3gz8v` / `7720723d0`** remained build-only at the source cutoff, with no installation authorized by this documentation. Source: frozen publisher owner record through January 1 **3:09 PM ET**, event cutoff **3:40 PM ET**. No product, browser or headset test was performed for this documentation.

The remaining sections retain older implementation detail unless individually dated; do not use them as a current release tuple or headset acceptance claim.

For the whole-product picture, read [Status (2026-11)](status-2026-11.md) and [Architecture overview](overview.md) first.

## Terms

- **Athlete:** the person playing.
- **Pose frame:** one set of body landmarks (nose, shoulders, elbows, wrists, optionally hips, knees and ankles) from one camera image. Coordinates are 0..1 across the camera image, plus a confidence per landmark.
- **T-pose:** standing with both arms straight out to the sides. AeroBeat uses it to measure the athlete before play.
- **Body grid:** a 4 column × 3 row grid locked to the athlete's body by the T-pose. Charts place notes in its 12 cells (and a finer 8 × 6 subgrid).
- **Judge space, world units (WU):** the coordinate space the judge scores in. It is body-relative, not screen pixels and not metres. Columns sit at X = 0, 1, 2, 3; shoulder height is Y = 1. Z is time, not depth: notes cross the Z = 0 hit plane at their beat time.
- **Equipment pose:** the `AeroResolvedEquipmentPose` record from `aerobeat-web-contracts`. It holds a role, a mode, a 3D anchor, a scale and a rotation (quaternion). Flow uses a saber; Boxing uses a glove, scored as a cylinder.
- **Play / Test:** Play is the normal scored mode. Test ("Visual Test") plays a song without a camera, unranked, for checking charts and visuals.
- **WebXR:** the browser standard for VR headsets. A page asks for an "immersive-vr" session; the headset then draws the page's 3D scene in stereo and tracks the head and hands.
- **IWER:** Meta's Immersive Web Emulation Runtime. It fakes a Quest 3 inside headless Chromium so VR tests run without a headset.

## How both inputs reach the same judge

The gameplay coordinator in `aerobeat-web-gameplay` does not know whether the input came from a webcam or a headset. On every frame it gets:

1. an **input snapshot**: calibration state, tracking-safety flags and the latest measured evidence (wrist and nose anchors with timestamps);
2. **two equipment poses**, one per hand;
3. a **media lease**: proof that this game owns the camera and/or audio.

It then sweeps each hand's path between samples (a smooth curve for position, slerp for rotation) and tests it against the notes in their timing window. Hits, misses, combo and score come out the same way for both inputs.

| Step | Webcam path (shipped) | VR path (on `main`) |
| :--- | :--- | :--- |
| Raw input | Camera frames, up to 15 per second | WebXR grip poses or hand joints, one per display frame (72–120 Hz) |
| Turn into body data | MediaPipe pose model in a Web Worker → pose frame | Not needed: the headset already gives 3D positions and rotations |
| Measure the athlete | Webcam T-pose held 2 s (`aerobeat-web-input`) | Controller T-pose held 1 s (`xrTposeCalibration`) |
| Map into judge space | Grid from wrist-to-wrist span | `xrPointToJudge` from metres, using a per-mode geometry |
| Equipment rotation | Inferred: saber from wrist position, glove from the next chart beat | Measured: the real controller or hand rotation |
| Hand into judge | Two equipment poses + evidence | The same two records, same contract |
| Media lease | Camera + audio | Audio only (`input: "xr"`) |

## Webcam input (shipped)

### The pipeline

1. **Camera.** `aerobeat-web-video` owns camera permission and the stream. Camera play needs HTTPS or localhost. Plain HTTP still works for Test, import and the library, but not for the camera.
2. **Pose model.** `aerobeat-web-cv` samples new video frames, at most 15 per second. It is "latest frame wins": while the model is busy, at most one frame waits, and a newer frame replaces it.
3. **Vendor.** `aerobeat-web-vendor-mediapipe` runs Google's MediaPipe Tasks Vision `1.0.1` with the **Pose Landmarker Lite (float16)** model. Nothing outside this repo sees MediaPipe types. The vendor maps MediaPipe `visibility` to AeroBeat `confidence`.
4. **The locked production profile** (`aerobeat-web-assembly/src/production-cv-profile.js`): MediaPipe on the CPU (`cpu-wasm`), running in a Web Worker, full-size input with no resize, 15 submissions per second. Detection confidence 0.4, presence 0.5, tracking 0.3. Only measured poses feed gameplay; predicted poses are diagnostics.
5. **Calibration and evidence.** `aerobeat-web-input` (`createAeroBodyGridService()`) turns pose frames into calibrated anchors and evidence.
6. **Equipment poses.** The assembly builds two equipment poses from the wrists and hands them to gameplay.

Camera video and pose data never leave the device.

**Real throughput.** The 15 per second figure is a ceiling, not a promise. On a desktop the measured rate was 14.7 poses per second with about 72 ms pose age on screen (`design/equipment-replay/LATENCY.md`). On phones a valid 60-second full-game run measured about 6.9 poses per second on CPU and 5.7 on GPU (WebGL). The GPU path is a private experiment, not the default.

### Calibration

The athlete holds a T-pose. `aerobeat-web-input` checks, on measured frames only:

- Seven upper-body landmarks (nose, both shoulders, elbows, wrists) each have confidence ≥ 0.5.
- Each wrist and elbow is within 0.35 × shoulder width of its shoulder vertically.
- Each shoulder–elbow–wrist angle is at least 130°.
- Knee-strike Boxing also needs both knees visible in the same frames.

In the original unsaved webcam flow, the pose is held for **2000 ms** and samples are averaged; the athlete measures again each session. That historical behavior is not the December 11 browser-local policy described above. Its saved-profile and remeasurement behavior still needs combined affected-build validation.

### Grid mapping

- The camera image is mirrored once: camera `(x, y)` becomes athlete `(1 − x, y)`, so the athlete's left hand is on the athlete's left.
- The grid is exactly as wide as the T-pose wrist span. Its height is ¾ of its width, so the 4 × 3 cells are square. It is centred on the shoulders.
- So **1 WU is a quarter of the athlete's wrist span**, about 0.4 m for an adult.
- Calibrated athlete coordinates map to judge space as `sx = 4x − 0.5`, `sy = 2.5 − 3y`.
- Mapping never clamps. A wrist outside the grid keeps its raw position and simply has no grid cell.

### Tracking loss

- After three failed frames in a row and 750 ms without the nose or a wrist, the loss gate trips.
- If a calibration exists, the input **freezes** the last anchors instead of pausing. The next good frame clears the freeze.
- Without a calibration, the run pauses and asks for a new T-pose.
- A change of camera, mirroring or image aspect invalidates the calibration.

### What the webcam cannot measure

- **Depth.** Equipment anchors are pinned to Z = 0.
- **Saber rotation.** It is inferred from where the wrist sits relative to the shoulder.
- **Glove rotation.** It is predicted from the next authored beat (straight, hook, uppercut or guard).

### Wrist pointing in the menu

The shared 3D menu (`aerobeat-web-assembly/src/menu`) is no longer branch-only. The bullets below describe its **older standalone wrist controller**, not the current native tracking integration. The shoulder-relative modes and their evidence limits are described [above](#webcam-menu-controls-installed-wrist-navigation-partial-mode-evidence).

- `src/menu/webcam.js` starts the same production CV service the game uses: MediaPipe in a Worker, CPU, Pose Landmarker Lite, the locked thresholds.
- Each wrist with confidence ≥ 0.5 becomes a 56 px disc on screen. The camera picture is cover-fitted to the canvas and mirrored.
- Either wrist **hovers** a target. **Both wrists** on one target arm it, and it selects after **520 ms**. Both must leave before it can fire again.
- A target that rises under a resting wrist must be left once before it can fire. This stops accidental selections.
- If no new pose arrives for 500 ms, both discs disappear instead of freezing.
- Mouse clicks and touch taps still select while the camera is on.
- The MediaPipe files must come from the page's own origin; the worker refuses other origins.

**Historical limitation:** this standalone controller mapped the whole camera picture onto the screen. The later native shoulder-relative controller above supersedes that mapping; do not infer its installed coverage from this older implementation.

## VR input (on `main`, not released)

All VR gameplay code is in `aerobeat-web-assembly` (`src/xr-equipment-source.js`, `src/index.js`) and `aerobeat-web-renderer` (`src/renderer-facade.js`). The work is tracked under epic Bead `aerobeat-web-assembly-m5ix`.

### Where it runs

- WebXR needs HTTPS. It runs in the Quest Browser and desktop Chromium. It does not run in iOS Safari.
- The **Enter VR** and **Play in VR** buttons appear only where immersive VR is available.
- VR is an extra mode. Webcam play stays the default and is unchanged.

### Entering VR

There are three entry points:

1. **Test → Enter VR.** Plays the selected song in Visual Test with controllers. It needs no camera and no calibration.
2. **Play in VR** (button under Start and Test). Enters VR, then starts real Play with no camera, no CV and no movement recording.
3. **The VR menu → Play.** The menu enters VR itself. Picking Play runs the song inside the menu's own scene and session (see [One VR session](#one-vr-session-from-menu-to-song)).

### Room setup and calibration

- The session uses the `local-floor` reference space, so the floor is at y = 0 and the head is at the athlete's real height. If the browser refuses it, it falls back to `local`.
- On the first head pose the view recentres. Shoulders are assumed 25 cm below the eyes, facing the head's direction.
- Play waits in "calibrating" with an in-world **"Hold a T-pose"** prompt. A controller T-pose counts when the arms are level, at least 1 m apart and below the eyes. Hold it for **1 s**, then the normal countdown runs.
- Calibration gives shoulder height, arm span, facing direction and body centre. `xrPointToJudge` then maps metres into judge WU. The judge rules and charts need no change.
- Rows stay tied to the athlete's own T-pose: row 1 is shoulder height.
- **Recalibrate** from the pause panel with a stick click.

### Play-space geometry per mode

The geometry is chosen per mode by `xrModeCalibration`. It applies only in VR.

| | Flow (Beat Saber style) | Boxing |
| :--- | :--- | :--- |
| Lane spacing | 0.6 m (Beat Saber's lane width) | Arm span ÷ 4 (about 0.4 m) |
| Row spacing | 0.6 m (our grid is uniform) | Same as lanes |
| Hit plane | 0.9 m ahead of the body (our choice) | 87.5% of arm reach ahead of the shoulders; reach = span ÷ 2 − 0.18 m (about 0.54 m for a 1.6 m span) |
| Equipment | Saber with the tip about 1 m from the grip | Glove anchored 6 cm forward of the grip |

Squat depth for weaves is not measured yet. Obstacles use the headset as the nose, so real head height already counts.

### Controllers and tracked hands

- **Controllers:** each grip pose (`XRInputSource.gripSpace`) gives a 6-degree-of-freedom pose per hand at display rate. Flow lays the blade along the grip's forward axis. Boxing uses the grip rotation directly.
- **Tracked hands:** when no controller is held for a hand, the tracked hand drives it. The palm centre (middle-finger metacarpal joint) gives the position. The wrist joint gives the rotation. A held controller always wins over the tracked hand (`xrMergeHandInput`).
- **Real rotation is kept.** Gameplay is given `xrIdentityEquipmentProjector`, so the judge slerps the real controller rotation between samples. The webcam path instead re-derives the saber rotation from position.
- **Timestamps:** samples are stamped with the XR frame-callback time, not `predictedDisplayTime`. A future timestamp would be rejected as negative age.
- **Haptics:** the hand that scored gets a 60 ms pulse (1.0 for a great hit, 0.7 otherwise). Hands have no haptics.

### VR rules

Derrick decided on 2026-11-30:

1. VR Flow scores in **3D**, using the saber's real collider volume against the note at its moving Z (Beat Saber style). Webcam Flow flattens the blade onto the grid plane.
2. **Punch reach counts** in VR Boxing. The coordinator accepts the measured controller depth (|z| ≤ 4 WU) for XR runs only.
3. Separate leaderboards only matter for athlete-versus-athlete comparison.

These rules apply only to runs started with `input: "xr"`. Webcam scoring is unchanged.

Other VR rules:

- A hand parked in the target through its whole window **misses**. VR Boxing needs a real punch.
- VR Play uses the **non-knee Boxing** chart, because controllers cannot strike with knees.
- **Scores are kept apart.** XR runs add `|input:xr` to their score partition key, so VR and webcam scores never mix.

### Tracking loss, pause and exit

- Controllers missing for more than 300 ms pause the run (`paused_tracking`) and ask for a fresh T-pose. Test keeps the last valid pair instead.
- **B or Y** pauses; **A or X** resumes. On the pause panel, B or Y leaves VR.
- Leaving VR mid-run pauses the run.

### In-world HUD

DOM elements are invisible inside a VR session. The renderer draws an in-world HUD instead (`setXrHud`): the T-pose prompt, the countdown numeral, score and combo, Paused and Song complete. It also shows a "Loading song" panel and fades in from black (`setXrFade`).

### How the renderer presents VR

- `startXrPresentation({rig, onFrame, onEnd})` hands the frame loop to PlayCanvas. The XR session's `requestAnimationFrame` drives it, because window animation frames stop inside an immersive session on Quest.
- While presenting, the assembly runs one display frame per XR frame. Nose parallax, the fixed camera, the responsive field of view and manual canvas sizing are suspended.
- The world is scaled from WU to metres by the calibration (for example 2.5 WU per metre when a cell is 0.4 m).
- In VR the renderer uses foveation, a 72 Hz target and no shadows.
- `endXrPresentation()` restores the flat camera, canvas size and window loop.

### One VR session from menu to song

A WebXR session belongs to one WebGL context. The first handoff design ended the menu's session and started a second one for the game, and Derrick's Quest 2 threw him out of VR. The fix is one continuous scene (Bead `m5ix.14`):

- The renderer's `attachHosted({ app, camera, parent })` builds the gameplay world under the menu's athlete rig, inside the menu's PlayCanvas app.
- `<aero-game>.playInHostedVr(host, playlist)` runs camera-free VR Play inside the menu's running session. It never calls `requestSession` again.
- The menu's `setHidden(true)` sinks its targets. The menu's sky and sea stay.
- `<aero-game>.endHostedPlay(reason)` ends the run without ending the session. The menu returns in VR with results. It fires `aerobeat-hosted-play-end`.
- The menu must be built with the game's PlayCanvas (`game.playcanvas`), so there is one engine copy.

### The VR menu

The menu's own VR mode (`src/menu/xr.js`) uses true scale: 1 world unit is 1 metre, and targets stand 1.5–2 m in front. Each controller or tracked hand casts a ray. Aim to hover; hold the trigger or pinch to arm; it selects after 520 ms, once per press. A world-space **Exit VR** pill sits just below the menu.

## Menu-integration branch

The `menu-integration` branch puts the real game behind the shared menu. It lives in a separate checkout, `aerobeat-web-assembly-menu-integration`. Plan: `.plans/2026-12-01-menu-integration.md`. Its review build is at https://www.aerobeat-workouts.com/review/integration/.

Input on that branch, as of 2026-12-01:

- **Mouse and touch** work everywhere in the menu.
- **Webcam wrists:** "Use camera" drives the menu. The menu's camera is stopped before gameplay takes the camera, then restarted after. Sharing one CV service is a later step.
- **Flat play** still needs the normal webcam T-pose.
- **VR:** Enter VR in the menu, then Play runs through `playInHostedVr` in the same session. Exit VR works in the menu and in gameplay.
- **VR playlist advance is not done.** A VR run ends after the first song (results show in VR). It waits on pooled hosted teardown (Bead `m5ix.20`). Flat play advances through the whole playlist.

## Map format implications

The audit `2026-11-30-map-format-webcam-vr-audit.md` asked whether stored charts are safe for VR. Short answer: yes, the expensive data is mode-neutral.

- **The source is plain Beat Saber format.** The chart service stores the generated map (minus audio) as `raw/<intermediateKey>.zip`. It keeps every note position, cut direction, bomb, wall and arc. See [Generated chart service API](generated-chart-service-api.md).
- **All webcam assumptions are in the cheap step.** Converting `raw/` into Flow and Boxing charts takes about 2 seconds of CPU. The results are cached as `converted/<chartKey>.json.gz` and can be rebuilt without the GPU or the audio (`reconvert()`).
- **Grid sizes are not in the charts.** Charts hold only cell numbers. Each input supplies its own calibration at play time.
- **Flow charts are VR-ready, with one distortion.** Crossed-hand note pairs are swapped to the same side at conversion (`swapCrossedFlowNotes`). Beat Saber players expect crossovers. See [BeatSaver Flow conversion](beatsaver-flow-v1-conversion.md).
- **Boxing charts are written for the webcam but playable in VR.** Rows set the punch type, targets stay in the centre columns, and punches are at least 360 ms apart. VR loses density, cut direction, bombs and edge columns. See [BeatSaver Boxing conversion](beatsaver-boxing-v1-conversion.md).
- **Webcam timing values are baked onto Boxing beats** (180 ms window, 150 ms freshness). They are harmless at VR frame rates.
- **Knee strikes** live in a separate Boxing-with-knees chart. VR plays the plain Boxing chart.
- **A VR chart variant is a CPU re-conversion,** not a new GPU generation. It needs a new converter profile with its own cache key.

Fixes the audit asked for before the large backfill (status not checked for this page):

1. Derive the converter version from the converter code, not the fixed `web-content-authoring@0.1.0`, and stamp it into each package.
2. Use one converter identity for precompute, backfill and production.
3. Store the full generation recipe (seed, weights hash, format, stars) on the catalog row.

## Testing

| What | Command (in `aerobeat-web-assembly`) | Notes |
| :--- | :--- | :--- |
| XR unit tests | `npm run test:unit` | Includes `test/xr-equipment-source.test.js`: synthetic 90 Hz swings through the real coordinator, T-pose, head-as-nose, per-mode geometry |
| VR end to end | `node scripts/e2e-vr-visual-test.mjs` | IWER Quest 3 on the built review page. Journeys: `test`, `play`, `hands`, `boxing`, `handoff`. `--local` serves `design/` locally with the public CSP |
| VR judge speed | `npm run perf:vr-judge` | Fails if scoring takes more than 8 ms per frame (p95) |
| Menu VR | `npm run test:xr` in a theme repo | Enter VR, look around, controller and hand rays, exit |
| Menu integration | `npm run test:e2e-integration` (branch) | Flat, touch, webcam (fake camera) and VR journeys |

The default E2E target is the public review page https://www.aerobeat-workouts.com/review/vr-visual-test/index.html. On Quest: Music → BeatSaver → import a song → Test → Enter VR.

Emulated headsets render only about 15 frames per second headless. A fast hook can then land its only in-window frames past the target. This does not happen at real headset frame rates.

See [Testing strategy](testing.md) for the general rules.

## Known issues and audit findings

As of 2026-12-01:

- **Not released.** No VR gameplay is in the live 0.0.158 game.
- **Limited real-headset proof.** Derrick has playtested on a Quest 2 and his fixes are in. The one-session menu-to-song handoff and the frame rate in the shared scene were proven only on the emulated headset as of 2026-11-30.
- **Goldens are candidates.** The VR golden screenshots (16–17 states) await Derrick's approval.
- **The shared scene has no gameplay photosphere.** The menu's sky and sea replace it.
- **The handoff E2E covers Flow only.** A Boxing playlist in the shared scene is not exercised.
- **Hand tracking drops out** on Quest during fast punches and when hands hide each other. Controllers are the primary VR input.
- **Quest CPU.** The swept judge keeps about 1.4 s of history per hand. At 90 Hz that is about 125 samples. Scoring was brought from p95 137 ms to 3.4 ms per frame on the benchmark, and the perf gate now guards it.
- **Webcam flow flattens the saber.** Webcam Flow judges the blade projected onto the grid plane. This is deliberate for webcam and is not used in VR.
- **Webcam phone tracking feels delayed.** Phones reach 6–7 poses per second; Derrick's phone tests found tracking still lags.
- **Webcam menu wrists are not calibrated** (see [Wrist pointing in the menu](#wrist-pointing-in-the-menu)).

## Planned work

- **Silent VR-versus-webcam routing** (2026-11-08 design): check `navigator.xr.isSessionSupported('immersive-vr')` while loading. A standalone headset browser would lead with Enter VR and skip the camera. A desktop with a tethered headset would show the webcam flow plus Play in VR. No such routing exists in code yet.
- **One CV service** shared by the menu wrists and gameplay.
- **Calibrated menu wrists** using the T-pose grid.
- **VR playlist advance** in one session (Bead `m5ix.20`), and a flat hosted mode so flat play also stays in the menu's world.
- **VR chart profiles:** a Flow profile that keeps crossovers, and a denser Boxing profile with timing left to play time.
- **Squat depth** measured in VR for weaves.

## Contradictions between sources

These were found while writing this page. They are listed so a reader trusts the code over stale text.

- **Worker or main thread.** The `aerobeat-web-cv` and `aerobeat-web-vendor-mediapipe` READMEs call the direct main-thread adapter the recommended default and the Worker "experimental". The locked production profile in `aerobeat-web-assembly` runs MediaPipe in a Worker. The production profile is what ships.
- **Confidence thresholds.** The vendor README gives 0.5 for detection, presence and tracking. Production uses 0.4 / 0.5 / 0.3.
- **Calibration timing.** The ADR `aerobeat-web-input/docs/decisions/calibrated-athlete-body-grid.md` says a 4000 ms hold and 500 ms loss. The input README and code use 2000 ms and 750 ms. The map-format audit also flags this ADR as stale.
- **VR calibration shape.** The 2026-11-08 design says VR calibration is "a quick height and reach check, not a T-pose". The built VR path uses a 1-second controller T-pose.
- **"Gameplay is camera only."** [Repository map](repository-map.md) and `aerobeat-docs/docs/gdd/concept.md` say this, and the concept lists controllers as out of scope. That is true for the live game. It is no longer true on `main`.
- **Iframe XR note.** The assembly README says AeroBeat never starts an XR session. The code on `main` now does.

## Sources

- aerobeat-web-assembly/.plans/2026-11-30-vr-gameplay-input-audit.md
- aerobeat-web-assembly/.plans/2026-11-30-map-format-webcam-vr-audit.md
- aerobeat-web-assembly/.plans/2026-11-08-playlists-and-hands-mode.md
- aerobeat-web-assembly/README.md
- aerobeat-web-assembly/package.json
- aerobeat-web-assembly/src/production-cv-profile.js
- aerobeat-web-assembly/src/xr-equipment-source.js
- aerobeat-web-assembly/src/index.js
- aerobeat-web-assembly/src/menu/README.md
- aerobeat-web-assembly/src/menu/xr.js
- aerobeat-web-assembly/design/REVIEW.md
- aerobeat-web-assembly/scripts/e2e-vr-visual-test.mjs
- aerobeat-web-assembly git log (Bead aerobeat-web-assembly-m5ix commits, 2026-11-30 to 2026-12-01)
- aerobeat-web-assembly-menu-integration/.plans/2026-12-01-menu-integration.md
- aerobeat-web-assembly-menu-integration/src/integration/app.js
- aerobeat-web-input/README.md
- aerobeat-web-input/docs/decisions/calibrated-athlete-body-grid.md
- aerobeat-web-cv/README.md
- aerobeat-web-vendor-mediapipe/README.md
- aerobeat-web-contracts/README.md
- aerobeat-web-gameplay/README.md
- aerobeat-docs/docs/gdd/concept.md
- aerobeat-docs/docs/architecture/repository-map.md
