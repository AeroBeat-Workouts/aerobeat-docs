# Menu Themes and the Theme Kit

AeroBeat's new menu is a 3D place you stand in, not a flat screen. A **theme** decides what that place looks like: the sky, the ground, the glass the buttons are made of, and the small toys around you. Every theme shares the same screens, buttons and input rules. A theme only changes looks and motion.

This page explains the shared menu runtime, the two contracts a theme must meet, how to build a new theme, and the themes that exist. All facts are as of 2026-12-02 unless dated otherwise.

## Where things stand

**December 3 update:** stable 0.1.2 uses the shared 3D menu and its shipped themes. The next shared-kit migration is separate from that released menu; source code in a supplier or local 0.1.3 build is not proof of public acceptance. See [Release process](../operations/release-process.md) for deployed versions and [Menu design](menu-design.md) for current kit/adoption boundaries.

Frutiger Aqua `184f9d5` added `src/parts.js`, an optional `theme.parts` token supplier and `create(ctx)` factory. It supplies the approved glass/pill/bubble/ring appearance and flat content plates; the shared kit owns layout, native input and content replacement. Supplier disposal must preserve caller roots, textures and the runtime quad. `b6c09ce` preserves progress from current part flags. Its source checks use a null graphics device, so browser rendering and approved-reference fidelity remain the assembly owner's checks, not a claim made by this page.

### December 21 Latest theme intake — installed inclusion, bounded performance evidence

The December 11 Aero source/private-preview limits below are historical, not the current Latest inclusion state. Seasonal frames, Winter snow, focused cover art, Aero meadow/balloon work and beat-reactive effects are included in Latest. At the historical December 21 **3:40 PM ET** source cutoff, the publisher's **2:17 PM ET** workout freeze held Game **`3ad0baae`**, Demo **`25020b3e`** and shared UI **`6d6c58c`**. The December 22 update below supersedes that installed tuple; the queued changes were not installed at the earlier cutoff. This is Latest review intake, not RC or Live promotion or whole-game acceptance.

Earlier installed Guest Aqua emulation showed ten stereo captures without detached seasonal rims. Theme-picker source checks passed 16/16; isolated and installed combined Guest checks passed without writes. Owner local emulation used a **simulated beat clock and mock Pro**: Aqua shapes lift on ordinary beats only when enabled, while Fever acts in either setting; Winter lights and aurora brighten then return; Aero's selected rotor speeds up, air moves, and grass and distant blooms dip. New Year owner evidence covers beat reflections and workout fireworks, including three simultaneous Fever bursts and five triggered variants across four colors. Independent owner reviews passed, but these local mocked signals are not genuine signed workouts, full-playback or headset results.

Aero balloon evidence separately covers native trigger colors, retained Reactive choice, Fever rainbow and restoration. It does not clear all nine older music-interactivity behaviors, the unbound ripple or remaining audio hooks. Matched four-theme panel builds reduced wide texture uploads from 6/6/7/5 to one per theme and passed Settings-to-Home and angled emulation checks; **no reliable frame-time gain was measured for that panel change**. Scratch `38c957af` lacked shipped beat parents and was not a rollout candidate. The corrected Aqua `774f73d` and Winter `20b0bd2` pins subsequently shipped on December 20, followed by Aero `3bf54e0f`; their earlier intake holds are superseded.

The owner's separate physical Quest 3 comparisons found the v8 package change removed 12.9 seconds of reads and raised Home from 18 to 70 fps, **not steady 90 Hz**. A shader comparison reduced Aero's first Home render from 3,579 to 2,471 ms; the texture comparison was neutral (2,496 to 2,493 ms). These individual comparisons do not establish Winter performance, gameplay or sustained frame rate. The renderer now prefers 90 Hz with a 72 Hz fallback, not a measured guarantee. Original playback and remaining headset checks stay open.

December 21's installed cover-padding correction blends transparent padding with the existing panel draw. Routed public artwork on Winter matched the panel within two RGB levels flat and in both emulated eyes; natural square Winter art remained pixel-identical. The full 512 texture used two flat and four stereo draws. Demo evidence covers natural Home, not the routed artwork. These are bounded artwork checks, not a new theme-performance pass. Source: the publisher's dated intake record at locally inspected commit `c6237a85`, authored December 21 **3:39 PM ET**, within the cutoff; this local pin is attribution, not a public citation.

### December 22: Aqua and portal intake; interim equipped avatar on Latest

Aqua **`40c6d28`** shipped on December 21 at **11:51 PM ET**. Local Guest desktop and emulated Quest 2 checks passed; fresh installed comparisons showed no missing objects or holes in sampled forward views. Static captures do not verify head turns. Portal culling subsequently shipped in Game **`0b102039`**, renderer **`324cae0a`**: 35/35 tests plus For You passed, with bounded Home comparisons, **not an AR performance measurement**.

The equipped avatar is no longer only an unintegrated December 12 packet. Game motion shipped overnight, and the December 22 corrected renderer **`f1c9ad8b`** restored a **24 mm Flow blade radius** and closed the emitter. The publisher verified Game **`06b64673`**, Demo **`79957cc5`** and shared UI **`efdc0303`** at **1:16 PM ET**. Derrick allowed this interim improvement on Latest; avatar animation and final visual approvals remain separate.

At that dated cutoff, installed Guest A/B Flow and Boxing checks passed on Game IWER and Demo flat/IWER, while Game flat failed with three saber emission/base/metalrough texture errors. Static model GETs returned matching bytes, which did not exclude transient material loss. Independent review of 24 installed captures found narrow cyan blades and closed gloves; an end-on emulated sample showed only flecks. The later correction below supersedes the unresolved late-load state. Editor previews still cannot establish gameplay fit, physical Quest behavior or final human art acceptance; these docs authorize no rollback.

Source: locally inspected publisher owner plan at **`226a0584`** plus dated December 22 observations through **3:36 PM ET**. These are local attributions, not invented public commit links. The earlier December 12 evidence below remains historical and does not gain new immersive-headset or performance credit from Latest inclusion.

### December 23: late-load repair and installed video samples

The December 22 combined offline flat/stereo comparison forced late saber loading: **three baseline errors became zero per candidate**, with all three maps retained on both wrists. Independent review passed. The corrected Game **`d13f84f0`** / UI **`1d31aa1f`** shipped at **5:17 PM ET**, followed by a guarded Guest Home → Preview check. This is a bounded late-load repair, not final avatar, saber-design or physical Quest approval; later saber work remained queued at the December 23 cutoff.

On December 23, installed Game **`b6cf62dc`** was checked with Guest Alt Rock Rush → New Divide, offline media and synthetic chart/audio in IWER. Verified installed HTML/script digests and advancing video frames accompanied all four reviewed stills. Aqua had no unwanted white stroke (**112 → 152 frames**); Winter retained its bulbs (**65 → 98 frames**). Winter lights and a lower-right snowflake still overlaid the picture and were reported to the owners. These samples are not live-catalog or physical-headset proof. The later border-fill correction shipped as Game **`ec01788a`** / UI **`9232a019`** at **3:26 PM ET**, with all four served files matched. Three source checks and independent staged VR review found playing video filled the panel without inner blue margins. That fill correction does not establish removal of Winter's separate light/snowflake overlap.

The preceding Game **`50e15cd6`** installed Guest check passed at **3:23 PM ET**. The old Demo tuple above must not be read as the newer Game pins. Source: locally inspected publisher owner plan **`749f2187`** through December 23 **3:16 PM ET**, plus later-recorded observations at **`9e78fb58`** reporting **3:23/3:26 PM ET** results within this pass. The **3:59 PM ET** restart/performance entry is excluded. This documentation adds no new product test or performance acceptance.

### December 24: Winter contrast and equipment included; no general speed claim

Winter **`d99a70f9`**, with renderer **`12b8553a`**, shipped on Latest Game at **1:39 PM ET** after independent review of eight frames against four references. Red walls and pink rims stood out while targets remained readable. Staged camera and emulated VR Flow and Boxing scored; a missing selected-profile echo in the synthetic Boxing service was fixed in the driver, not the product. All four served hashes matched and installed Guest Home → Preview passed. This is bounded obstacle-contrast evidence, not clearance of every older Winter video overlap or physical-headset performance.

Replacement equipment shipped earlier as Game **`dd71a0ac`**, renderer **`f8e3260a`**, after camera/emulated VR Flow and Boxing, fresh review and installed Guest checks. It retained the intervening gameplay changes rather than using the rejected supplier pins. Later Game **`beb7a474`** retained Winter while installing webcam Boxing at **2:34 PM ET**. These inclusions do not grant final human saber/glove approval or transfer acceptance from Blender footage, static editor previews or a predecessor build.

Performance work remains measured by its actual boundary. The owner reports deferred-tile Quest 2 worst Search opening falling **398 → 161 ms** and Library **225 → 107 ms**, but scroll-in still peaked at **59–141 ms**: the zero-over-50-ms target is unmet. A separate renderer comparison measured **83.8 versus 84.0 fps**, with no measurable gain. Integrated short workouts and identical sampled images do not establish a general headset speedup. Later control-priority menu work remained in QA, not installed.

Source: locally inspected publisher owner plan **`a6d194f7`**, December 24 observations through **3:11 PM ET**, within the frozen **3:40 PM ET** cutoff. Demo, RC and stable release remain separate; this documentation performed no product test.

### December 25: sampled sign fixes, grip updates and measured menu improvement

The earlier control-priority menu queue shipped on December 24 as Game **`94902da9`** / UI **`0794688e`**. Fresh review checked desktop and emulated VR captures and controller presses; all 20 comparisons stayed within 5%, with a largest difference of **4.975%**. Installed Guest, Library and Search passed. The physical Quest 2 comparison reported worst Search opening **161 → 62.6 ms**, Library **107 → 67.6 ms**, and Home return **192 → 48.3 ms**. Search and Library still missed the **50 ms** goal. This is a bounded menu comparison, not sustained gameplay or whole-theme performance clearance.

Switch-sign renderer **`3d95c738`** shipped separately on Game **`da9d9ad6`** at **10:07 PM ET**, after fresh review of 12 sign images, 30 assertions and four short synthetic workouts. Winter's desktop tree still occluded the sign until the later **`a9359a44`** / renderer **`795840ac`** step, installed December 25 at **3:08 AM ET**. Eight before/after samples found both Winter signs clear of the tree with no visible emulated VR regression. Flow targets measured **3.6 m/s**, with a **2.52 m** wide, **42.3 m** lane in both views; Boxing lengths were **42.66/42.65 m**, with no matching target for a Boxing speed measurement.

Bomb feedback renderer **`3b7e91f5`** and saber-clash renderer **`23d05b78`** subsequently shipped in separate Game steps, with installed Guest and short silent emulated VR Flow checks. Forced emulated samples showed explosions and contact sparks; they do not prove physical feedback or headset performance. Equipment then gained a centered grip, hilt texture, Straight **0°** rotation and **1.5× gloves**, last installed in Game **`9851a34e`** at **12:50 PM ET**. Installed Guest and emulated Flow passed at **12:58 PM ET**. These are inclusion and sampled rendering/scoring results, not final human comfort or art approval.

The standalone saber tuning page corrected its defaults to Straight 0°, but adds no tuning controls to Latest. Review-index logo/sky previews are not Latest theme adoption. Source: locally inspected publisher plan **`b5677750`**, through December 25 **3:39 PM ET**, within the frozen **3:40 PM ET** cutoff. No product test was performed for this documentation.

### December 26: sky and Aero optimizations installed; headset follow-up remains

Sky draw-last **`81b4d76f`** installed on December 25 at **11:33 PM ET**, after staged checks and fresh review. Installed Guest and short silent emulated VR Flow passed; sampled Aqua lane and distant markings remained visible without sky occlusion. Publication was explicitly cleared without the physical Quest 2 theme-switch, AR and gameplay checks, which remain unverified. Do not transfer earlier per-theme measurements to a new installed build.

Aero optimization **`657a5df73`**, using theme **`e53c25a2`**, subsequently installed on Latest. It removes an unused **8 MiB** texture; the effect on Quest fps is **not yet measured**. Paired settled emulated Aero → Winter → Aero captures returned to populated Home with the correct skies. All 102 static requests passed; the strict console check still failed on five unimplemented synthetic API reads, also present on the comparison. Fresh review found no candidate-only regression. This resolves the earlier staging hold, not the physical-headset or console-cleanliness gaps.

Use the living [Quest 2 performance table](../operations/quest2-performance.md) for real-headset numbers, their dates and explicit “Never measured” areas. The t4ia3 performance lane owns all measurements and updates them after each headset run or live performance step. This garden pass reviewed its structure and wording without changing numbers. Source for installed inclusion: locally inspected publisher plan **`84f7b833`**, within the December 26 **3:40 PM ET** cutoff. No product or headset test was performed for this documentation.

### December 27: headset measurements and theme-font correction still in review

The living [Quest 2 performance table](../operations/quest2-performance.md) now includes the owner's December 26 theme/AR/gameplay runs and December 27 whole-song transition comparison. These are actual headset measurements, with dated builds and explicit unmeasured areas. They supersede the earlier statement that no follow-up theme/AR/gameplay run had occurred, but do not certify newer Latest builds or sustained 90 fps. The t4ia3 lane retains measurement ownership; this garden pass reviewed wording and structure only.

Latest included the reviewed Flow avatar step with renderer **`e629e4a6`** on December 26. Its 28 flat and 28 emulated VR comparisons matched outside the avatar; installed inclusion and synthetic scoring do not establish final human art or physical motion acceptance. The selected default logo D also shipped, with the review picker removed. That is not adoption of a new theme.

A separate December 27 Winter defect was reproduced: canvas labels requested Aqua Sans although only Selawik was registered, so they fell back to serif. The active-theme font binding and input-heading spacing correction remained **private, not installed**, at the **3:40 PM ET** cutoff. Cold Setup captures showed the intended font on all four themes, but signed Home navigation and theme-switch/geometry checks remained unfinished. Latest was **`a710bfd47`** / UI **`1c38e6c`**, bundle **`BjmESxMs`**; do not attribute the private font fix to it. Further saber and Radio patches remained queued.

Source: locally inspected publisher plan **`2e2abe28`**, including its December 27 **3:30 PM ET** quiet-window record. This documentation performed no product or headset test.

### December 28: theme font fix installed; measured performance remains build-bound

The December 27 private theme-font/spacing state above was superseded at **4:09 PM ET**. Game **`0b6851ec7`** / UI **`09bfea3`**, bundle **`CnxTRTNI`**, installed after fresh review and GO, with all four served files matched. Four cold themes showed the intended fonts; desktop and emulated VR Aqua → Winter switches drew Selawik, and Aqua canvas comparisons matched the parent. These were local build checks plus verified delivery, not a new installed browser run. The earlier paired suite retained the same 16 failures; this is not a full-suite pass.

Later chooser spacing work installed at **11:30 PM ET** on December 27 as **`03f8b8b75`** / UI **`b3d93ff`**, bundle **`BQ11N9MP`**. The revised expanded and collapsed states retained 24 design units below controls; fresh review covered six Aero screenshots, followed by three installed Guest viewport checks. This supersedes the earlier collapsed-only proposal, not all screen-layout acceptance.

The combined portrait/guard renderer **`4151e52d6`** installed December 28 on Game **`1d806670d`**, bundle **`CfBZcxfX`**, at **1:25 PM ET**. Comparison captures on Iris Xe matched **16/16 desktop, 16/16 phone-size and one stereo emulated VR view**; both eyes contained notes. Matching Chromium headless shell passed the strict console check without filtering; full Chrome separately requested a missing favicon. Installed guard checks passed 12/12, including six Great judgments in emulated VR, but desktop did not score the holds. Portrait checks passed 11/13, including all four Flow settings. The remaining two are not silently converted to passes, and the separate Boxing camera pose is not a playthrough.

Fever first-entry investigation is **parked at P3, not fixed**. Three newer Quest 2 runs on **`1cf60c744`** did not reproduce the paired entry stall, but the last still missed 90 fps and had later gaps up to **379 ms**. The text-measurement trial **`1eaa6a1`** showed no consistent benefit and must not be described as installed. Boxing beat-line delivery is likewise separate from its outstanding Quest 2 speed comparison. Use the [living Quest 2 performance table](../operations/quest2-performance.md) for owner measurements and explicit unmeasured areas; this garden pass changes no measurements and certifies no newer build.

Source: frozen publisher plan **`cf036084`** plus uncommitted owner observations through December 28 **3:32 PM ET**, within the **3:40 PM ET** cutoff. Latest subsequently reached Game **`a478cd636`** / UI **`a1b7375`**; predecessor captures do not automatically clear it. No product or headset test was performed for this documentation.

### December 29: renderer comparison accepted; private performance trials stay private

The renderer's note-material correction passed the unchanged console gate. On December 29 at **2:38 PM ET**, the owner recorded accepted desktop, phone-size and corrected isolated two-eye comparisons, with installed and staged targets aligned. The isolated comparison matched exactly; animated water differs between frames, so the whole scene was **not** pixel-identical. Earlier mono captures with a zero-width right viewport were discarded and are not stereo evidence. This closes that renderer comparison, not signed Boxing gameplay or physical-headset acceptance.

Private performance trials remain separate from Latest. **`7345bcbd`** must not install because crossed sabers render incorrectly. **`ea66bf55`** was rejected after Quest 2 comparisons showed worse GPU time and missed frames in Mixed, Flow and Boxing. The later owner-reported 14-run comparison of **`1aa71fce`** against **`6936882a`** gained only **0.51–0.55 fps**, with unchanged GPU time and draw counts; no standalone installation was requested. Those reported comparisons do not establish physical Boxing gameplay correctness, sustained 90 fps or a newer Latest pass.

Preview builds **`20a6eb177`** / **`BYBzVTWu`** and later **`ee319c032`** / **`D-36DKC_`** were handed to their owners, not published or installed by this lane. The latter passed 87 tests and all 355 transferred files; a handoff is not a headset verdict. Current Latest is separately **`0c3fc1986`** / UI **`75b8974`**, renderer **`edd2f88`**, bundle **`BL5NeCJS`**. It inherits no private performance credit.

Use the [living Quest 2 performance table](../operations/quest2-performance.md) for maintained measurements and explicit gaps. Its t4ia3 owner retains measurement updates; this pass reviewed wording and structure without changing numbers. Source: frozen publisher **`d668cbf9`**, within December 29 **3:40 PM ET**. No product or headset test was performed for this documentation.

### December 30: sky descent and turn approach installed; comparisons remain bounded

Early Spawn installed December 29 at **9:52 PM ET** on Game **`28f89863b`** / UI **`3e9149c`** / renderer **`cfaff9f`**. Staged stereo controls showed note, obstacle and bomb descent at Half/Full/Off. Installed signed emulated-VR Half showed Flow, punch, guard and obstacle descent, with no premature targets across 24 changes and verified logout. Bomb evidence remained staged. Mouse is a one-hand negative control: its chart removes bombs and obstacles before rendering, so a mouse run cannot prove their descent. Off was preserved by source comparison and an observed control, not a parent A/B.

The later **`fbb6a9afe`** turn correction installed December 30 at **2:49 PM ET** with UI **`91dbfc872`**, entry **`D6S0ch0P`**. Half/Full now admit the incoming destination segment during its XR turn warning rather than withholding it until the cut. Nine installed silent emulated-VR checks confirmed destination rotation, approaching entity positions and uninterrupted samples through 250 ms after each cut. Enabled-entity timing is not first-visible-pixel timing or physical-headset perception. Off remains a separate control; this is not complete Daily acceptance.

The speed candidate installed earlier as **`b3cc0a117`** after Derrick’s approval and fresh appearance/rejoin review. Synthetic VR picture and resume checks do not establish a physical speed result. Paired broad tests had matching existing failures and heap-exhausted next-song runs, not a green full suite. **`5979feba8`** / **`UsJce3YG`** is a separate retained hitch-comparison package and must never install; its supplier command passed 24/26 and stopped before later groups. Do not turn a verified package handoff into a performance verdict.

Calibration/menu **`DODbb2dG`** remains staged pending below-fold wrist-beaker evidence, independent no-extra-controls review and separate install GO. The earlier private rejection and comparison history above remains build-bound. Use the [living Quest 2 performance table](../operations/quest2-performance.md) for measurements; t4ia3 retains those updates. This pass reviewed its wording/structure without changing numbers.

Source: frozen publisher **`6a8ebf43`**, through December 30 **3:28 PM ET**, event cutoff **3:40 PM ET**. This documentation performed no product or headset test.

### December 31: New Year’s and revised Half/Full reveal installed

Latest Game **`0471f5427`** / UI **`fa5e2a0`** / renderer **`53aceab`**, entry **`BL7GgTNA`**, installed at **3:20 PM ET**. This combines the New Year’s update with a changed Half/Full requirement: incoming lane icons stay hidden until the actual glass trigger, rather than appearing during the warning as described in the December 30 checkpoint. Warning signs, chart times and hit rules remain unchanged. Signed staged emulated-VR checks covered hidden, landed-fading and airborne targets; an extended Full run captured all three states over **2,463 frames**. Frame analysis found no early visibility in **1,677 Half and 6,358 Full icon samples** and confirmed falling entity height. These are not physical-headset perception or complete Daily results. Installed Guest passed **36/36** silent fixture checks at **3:25 PM ET** across af9 Hard and aa3 Expert in flat and emulated VR, with the exact entry hash and zero page errors; that is a separate bounded result.

New Year’s staged IWER checks passed **6/6**, and Aqua **3/3**. The separate synthetic lane fixture hid incoming icons before its trigger and faded landed icons afterward, with normal spawn unchanged. Its fixed vertical position does not prove descent. The signed workout samples above supply the separate descent observation. Fresh staged review found no actionable issue before installation; package matching is not a replacement for installed athlete checks.

The earlier calibration/menu package **`DODbb2dG`** installed December 30 at **4:33 PM ET**, superseding its staged-only status above. Performance work also advanced through separate builds. The December 31 physical Quest 2 comparisons of **`01a4fe222`** and **`310dda016`** completed their assigned songs, but neither the average frame rate nor a clean exit proves 90 fps or resolved stutters. A rejected one-pass candidate **`d0629a333`** produced a blank blue view on Quest 2 and stopped after five of eight parts despite a clean process exit; it must not be counted as a pass. Emulator fallback pictures had not exercised that physical path.

Keep measurements with t4ia3 in the [living Quest 2 performance table](../operations/quest2-performance.md). This pass reviewed its wording and structure without changing measurements or filling its “Never measured” gaps. Source: publisher owner record through December 31 **3:25 PM ET**, event cutoff **3:40 PM ET**. This documentation performed no product or headset test.

### January 1: themed controls and hazard reveal installed; high-note fix still build-only

Themed fullscreen, recenter and sound controls installed December 31 at **9:40 PM ET** on Game **`424ab4a2`** / UI **`8a7e4be`**, entry **`CFs4rMSq`**. Staged desktop and emulated-VR theme checks passed **20/20**. Three phone assertions looked outside the menu and failed; reviewed open-menu captures showed matching white icons on New Year’s, Aqua and Winter Holidays. Installed Guest standard checks passed **36/36**; phone automation remained **2/3**, not an all-green phone suite. The overnight Daily subsequently completed on this exact Game/UI entry, separately from those synthetic checks.

January 1 Latest **`2da200ec8`** / **`ede5aYLL`** adds incoming bombs and walls to the same Half/Full visibility and fade map as notes. Controlled staged emulated-VR checks covered the reveal boundary and unchanged Normal behavior, with fresh review of nine hazard captures and traces. Installed Guest later passed **51/51** standard and recovery checks, but did not establish exact installed hazard timing. High notes cut off in VR were separately reproduced on Latest; **`7720723d0`** remained a build-only correction at the cutoff, awaiting New Year’s facing-water and Winter facing-away checks. Do not call that pending correction installed or use one facing direction as whole-theme clearance.

Measured Webcam glove recovery also installed separately on **`7a6ecba76`**. Staged real wrist-history replay and fresh review superseded the rejected timer-only predecessor, while installed Guest Flow checks do not prove physical Boxing feel or final equipment approval. Standalone knee guide **`c06bface`** / **`BP2xi9XN`** was published at **1:58 PM ET** without changing Latest; desktop contact was within **0.44 ms**, while the VR capture was **43 ms before contact** and does not prove VR scoring. Moto’s smaller-buffer comparison is synthetic Webcam evidence, not phone performance.

Quest 2 allocation candidates **`873588fe8`** and **`a26acef3b`** were installed in separate approved steps after their comparisons and installed Guest checks. Completed assigned songs and reduced allocation are not sustained 90 fps or a blanket stutter fix; broad suites still retained failures and skips. Keep dated measurements with t4ia3 in the [living Quest 2 performance table](../operations/quest2-performance.md); this pass changes no measurements or “Never measured” gaps. Source: frozen publisher record through January 1 **3:09 PM ET**, cutoff **3:40 PM ET**. No product or headset test was performed for this documentation.

### December 12 ghosts — equipped motion delivered for integration, not immersive acceptance

**Historical December 12 handoff:** Latest inclusion is superseded by the December 22 update above; its physical-device limits remain unchanged.

The private ghost candidate now combines fitted male/female bodies, separate shirt/shorts/shoes and mode-specific equipment on one shared 31-joint skeleton. Recorded head and wrist poses drive the body; torso, legs and floor remain inferred, and unreachable hands do not stretch the arms. The renderer supports textured clothing, covered-skin removal and knee straps that bend with the same skeleton. This is a renderer/art handoff for Integration 467, not a game default, wardrobe feature or public model approval.

Art `710ec1af` has actual flat and IWER Quest 2 renderer captures (`a72ab61`) with no reported browser errors. The separate equipped-motion packet (`23f8caac`) includes authored Boxing/Flow demonstrations and recorded-motion comparisons, but **all eight packet movies are Blender renders**, not game or headset footage. Its “recorded” comparisons sample emulated XR motion; animated knees are not tracked knees. Earlier rejected fit passes remain history, not the current fitted set.

**A real Quest 2 passed only the flat browser-panel check.** The owner exercised both bodies and modes with recorded motion and decoded textures, reporting no page/console errors. The panel's 30 fps cadence is not an immersive frame-time or 72 Hz pass. Enter VR did not start an immersive session: zero XR frames were produced, and the owner reports that a physical controller/hand press is still needed. System home-shell telemetry is not app performance. Actual immersive headset rendering/performance, in-game adoption and final human art acceptance remain separate.

Sources: [renderer delivery and integration boundary](https://github.com/AeroBeat-Workouts/aerobeat-web-renderer/blob/89b25ec/.plans/2026-12-10-layered-textured-retarget.md), [physical Quest 2 flat-only result](https://github.com/AeroBeat-Workouts/aerobeat-web-renderer/blob/0ca0e73/docs/evidence/ghost-equip-ox93x-quest2-001/README.md) and [equipped-motion packet and footage labels](https://github.com/AeroBeat-Workouts/aerobeat-web-assembly/blob/23f8caac/design/ghosts/evidence/meshy-review-fixes-001/inspection/equipped-motion-013/README.md). This documentation reports owner evidence; it does not add a new product acceptance run.

### December 11 Frutiger Aero — lighter rail served, private twelve-direction preview

**Accepted I8 remains the art baseline; the standalone VR viewer now has the approved lighter rail/pillar concrete (`bddfa46`, website `ff583e0`).** The owner verified the served viewer matches its qualified build, with local native stereo, Exit-to-Ready and complete-world budget checks passing. I8's pearl Petal and front-only geometry remain accepted; its older image pins are not new rail captures. Theme checkpoint `f7bbe3d` records a newer private preview, not actual game pickup, bound effects or default-theme promotion. Read the [theme owner's README](https://github.com/AeroBeat-Workouts/aerobeat-theme-frutiger-aero/blob/main/README.md) from its current-work section.

**Keep the vibrant blue water and saturated green ground.** Brown photographic alternatives remain rejected. Derrick's positive v3 grass review superseded the earlier style hold for a bounded follow-up, not production adoption. Private v4 (`602c995`) now shows twelve clock-hour tracks with independent flat/VR controls, All on/off and the original forward lane as default. It reuses the actual hosted renderer and canonical track geometry, not twelve running games. Grass and flowers move farther out to clear every track and their maximum wind bend; the near meadow is visibly sparser. Actual private-preview control, both-eye, reduced-motion and complete-preview budget checks pass, with a first-view guard preventing rendering before genuine XR views arrive.

**The common standing-platform cap is still unresolved.** The preview proves track/whole-plant clearance, not a wider shared platform or actual game integration. The local platform radius is unchanged; its common owner and near-athlete dimensions still need agreement. Physical Quest 2 measurements, final style/adoption and publication remain separate. Neither the private v4 budget pass nor emulator Exit checks establish full Root-menu/gameplay costs or trusted immersive-pointer operation. See the [current twelve-direction preview plan](https://github.com/AeroBeat-Workouts/aerobeat-theme-frutiger-aero/blob/main/.plans/2026-12-10-aero-360-clearance.md); the [grass-depth plan](https://github.com/AeroBeat-Workouts/aerobeat-theme-frutiger-aero/blob/main/.plans/2026-12-10-aero-depth-prototype.md) retains the earlier evidence.

The photographic sky remains separate from real land/water, connected mountain/slope, city, balloons, turbines and the closed moving three-car train. Mountain front, slope and deep side/crown surfaces use shared terrain maps; genuinely unseen static faces are removed against the standing/height/lean envelope, with full pre-prune normals. Moving assets are not statically pruned. The broader summit-fed split waterfall, planted banks and accepted city/balloon changes remain intact.

**Petal Pavilion is the selected destination.** Derrick chose it on December 8; Grove and the destination selector are removed from the current viewer, including legacy destination-query entries. Petal retains 27 curved shells in three ninefold layers, twelve podium terraces and nine schematic pools. Iteration 6 moved the existing cyan-glass/white-frame lake station beside Petal, rather than adding another hall; its old lake building is gone, while the original city/lake/Petal service anchors and return timetable remain. Iteration 7 shifts that station and finite track end screen-left to expose a clear station–Petal gap and removes both external stair runs. Terraces remain, with ground-floor/flat access rather than new exterior stairs. Scenic views and boarding geometry checks are not passenger-walking or physical-clearance proof.

**Derrick selected C: restrained pearl with faint cyan tips.** I8 restores visible front/three-quarter terrace, shell-foot, roof/glazing and arrival joins by retaining existing authored surfaces, without changing the silhouette or three opaque batches. Rear faces remain intentionally culled and the public viewer labels this limitation: **not a walk-around model**. Both fresh close-up critics found no unintended visible front gap. Derrick reviewed I8 in VR on December 9 and said “looks good”; that scoped visual approval is not whole-game or physical-device performance acceptance.

The owner records I8 source/native, current both-eye rendering, complete advancing-world normal-menu budgets and actual public desktop/mobile checks passing. Navigation, decoded current images/metadata, exact runtime hashes, default/legacy pearl entries and original-policy WebXR → original DOM Exit → Ready are covered. Actual long-pin mobile overflows were fixed with HTML wrapping; failed attempts remain recorded. I7 and the material-choice board retain their historical evidence rather than being relabelled I8.

**Effects are source work, not nine delivered behaviors.** `861cf54` adds consumers for balloon beat sway, train-light pulse, known-section water sparkle and turbine intensity, plus distant balloon pop; existing menu bubbles remain. Relevant checks, a built-viewer startup and explicitly synthetic active/OFF/paused/unknown-signal cases pass. The assembled host still needs the agreed music/audio, direct-select provenance and lifecycle bindings. A sampler helper or local fixture is not actual game integration. In particular, water sparkle uses known section energy, not an invented chorus classification.

`03b6d6b` adds a **bounded, unbound lake-ripple visual core** in the existing water draw: at most two rings, no new geometry, texture or visible instance. Source checks and a synthetic built-viewer trigger/reset comparison pass; expired pixels return to the inactive image. It is **not subscribed to successful notes**. The actual note-event adapter and cleanup still depend on the host owner. Direct-select-only train horn and master-owned spatial waterfall audio also await their real hooks; never substitute hover, webcam pass-over, music or streaks for horn input. None of these source checks proves actual note hits, native effects, installed behavior or complete-world effects budgets.

The recorder pilot proves an actual timestamped VP8/Opus recording and stream-copy remux capability. Its setup was effectively silent, and rejected native samples were black: audible app synchronization and native game recording remain unproven. The supported playable-music/onboarding and native-render flow is a host dependency, not a diagnosed game defect. The required nine flat/XR audio-bearing video pairs have not started; no dubbed audio, state injection or standalone-viewer video substitutes for the real flow.

Actual game intake is separate: the owner records Root still using an older Aero supplier, with accepted I8 ready for normal intake after its loading/P0 gate. Real flat picker → gameplay → VR must retain the same world before that integration passes. Canonical visible instances are not raw stereo draw calls; shared terrain maps count against the total texture cap, not the standalone-prop cap. Software Vulkan/IWER results do not establish physical Quest frame time, immersive-pointer, walking or whole-game/default-release acceptance. This docs pass reports owner evidence, not a new product test.

Sources: [completed I8 and scoped human review](https://github.com/AeroBeat-Workouts/aerobeat-theme-frutiger-aero/blob/main/.plans/archive/2026-12-09-aero-iteration-8.md), [effects, unbound ripple and recorder limits](https://github.com/AeroBeat-Workouts/aerobeat-theme-frutiger-aero/blob/main/.plans/2026-12-09-aero-music-interactivity.md), [implemented source paths](https://github.com/AeroBeat-Workouts/aerobeat-theme-frutiger-aero/blob/main/docs/music-interactivity.md), [actual game-intake dependency](https://github.com/AeroBeat-Workouts/aerobeat-theme-frutiger-aero/blob/main/.plans/2026-12-09-aero-gameplay-intake.md) and [viewer delivery boundaries](https://github.com/AeroBeat-Workouts/aerobeat-theme-frutiger-aero/blob/main/viewer/README.md).

The following component snapshot is dated December 2; do not use its historical branch/pin details as a current release tuple.

| Piece | Where it lives | State |
| :--- | :--- | :--- |
| Shared menu runtime (`createMenu`, theme registry, verbs `pop`/`draw`/`launch`) | `aerobeat-web-assembly/src/menu/`, branch `main` | Merged on `main`. Not wired into the live game. |
| Menu theme contract `aerobeat/menu_theme` v2 | `aerobeat-web-contracts/src/menu-theme-contracts.js`, `main` | Merged on `main`. |
| Theme kit contract `aerobeat/theme_kit` v1 (`theme.json`) | `aerobeat-web-contracts/src/theme-kit-contracts.js`, `main` (also branch `theme-kit-schema`) | Merged on `main` (contracts `9dc36c1` is the commit pinned for 0.1.0). |
| Theme pipeline tools (Quest 2 frame gate, budget meter, checklist runner) | `aerobeat-web-assembly`, branch `theme-kit-pipeline`, folder `design/theme-pipeline/` | Pushed on its branch. **Not merged to `main`.** |
| Menu inside the real game | `aerobeat-web-assembly`, branch `menu-integration` (worktree `aerobeat-web-assembly-menu-integration`), entry `integration.html` | Pushed on its branch. It is the content of the **0.1.0 release candidate** (branch `release/0.1.0`), which has not been released yet. Making it `main` is a later decision for Derrick. |
| Menu review pages (theme demos, picker, 360°/VR copies) | https://www.aerobeat-workouts.com/review/ (for example `/review/theme-demo/index.html`, `/review/theme-demo/aqua-360/index.html`, `/review/theme-demo/aero-360/index.html`) | **Live**, review only. |
| Integration review build (real game behind the 3D menu) | https://www.aerobeat-workouts.com/review/integration/ (build `d8ade8b` of `menu-integration`) | **Live**, review only. |
| Production game (version 0.0.158) | https://www.aerobeat-workouts.com/ | Live. Still uses its old DOM menu, with no 3D menu or themes. |
| Component gallery (reusable world-space parts Derrick approves one by one) | `aerobeat-web-assembly`, `design/components/` | **In progress.** On `main` and published at `/review/components/index.html`. |
| Theme template repo `aerobeat-theme-template` | n/a | **Planned.** Use the copy recipe below instead. |
| New Year's theme `aerobeat-theme-new-years` | `aerobeat-theme-new-years`, `main` | **Built** (0.1.0, commit `56b37d7`, 2026-12-01), the second theme-kit pilot. Not in any game build or 0.1.0. Target: live about 2026-12-28. |

"Live" for a theme in December 2026 means: inside the real game if the menu integration work lands in time, otherwise on the published review site attached to its playlist.

See [Status, November 2026](status-2026-11.md) for the rest of the product.

For the agreed menu screens and the rules every theme must leave room for (system strip, crowns, one scene), see [Menu Design](menu-design.md).

## Terms

- **Athlete:** the player.
- **Menu runtime:** the shared code that runs the menu: screens, buttons, input and VR. Lives in `aerobeat-web-assembly/src/menu/`.
- **Theme:** one repo, `aerobeat-theme-<id>`, with a JavaScript module that draws the menu. It holds no menu or input logic.
- **Target:** a selectable thing in the menu (a playlist card, a song, Play, Back).
- **Two-wrist hold:** the webcam selection gesture. Both wrists rest on one target; it fires after 520 ms.
- **Resting-wrist gate:** a safety rule. A target that appears under a resting wrist must be left once before it can fire.
- **Menu band:** the area of the screen holding the shown targets, plus one wrist radius (28 px).
- **Verb:** a small toy in the scenery, outside the menu, such as popping a bubble or drawing in snow.
- **Panorama:** a 360° equirectangular image (2:1) used as the sky and far world.
- **IWER:** the Immersive Web Emulation Runtime (Meta, MIT). Tests use it to emulate a Quest headset in Chromium.
- **Golden:** a stored reference screenshot. Tests compare new screenshots against it, with a 5% tolerance.

## How the 3D menu works

### Runtime owns behaviour, theme owns looks

The split is fixed and enforced by the contract.

The **runtime** owns:

- screen flow: home, playlist preview, library, more, back, play, and host-added screens such as results;
- hit areas and every input: mouse, touch, webcam wrists, VR controllers and hands;
- the two-wrist hold, input lockout while things move, and the resting-wrist gate;
- fitting any window shape, from 32:9 to tall portrait, without cropping;
- entering and leaving VR, and an in-VR "Exit VR" pill under the menu;
- content loading and all menu text.

The **theme** owns everything you see: sky, ground, scenery, the look of each target, the show/hide motion, the wrist marker, palette and typeface.

### The place

A theme is a 360° place. The athlete stands fixed at the origin and faces north (-Z). Up is +Y and east is +X. One world unit is one metre. The ground or water is the plane y = 0, and the design eye is 1.6 m high (a standing athlete).

The menu sits in a band in front of the athlete. Targets are real-size objects 1.5–2 m away (the hero is about 1.75 m away and 0.6 m across). The flat design frame is 1600×1000 pixels. A wider or taller window shows more of the same world.

In VR, the session uses the `local-floor` reference space, so the athlete's real head height is used. The viewer is never scaled. If `local-floor` is refused, the runtime falls back to `local` with the head at the design eye.

### Inputs

| Input | Hover | Select |
| :--- | :--- | :--- |
| Mouse | Pointer simulates both wrists | Rest and hold, or click |
| Touch | Never hovers | Tap |
| Webcam wrists | Either wrist | Both wrists on one target for 520 ms |
| VR controller or hand | Ray hovers | Hold trigger or pinch for 520 ms, once per press |

Webcam wrists use the game's own camera and pose pipeline (`src/menu/webcam.js`, MediaPipe Pose Landmarker Lite). See [VR and Webcam Input](vr-and-webcam-input.md) for detail.

### Using the runtime

```js
import * as pc from 'playcanvas';   // 2.21.x
import { createMenu, mountVrButton, createThemeRegistry, createThemeSwitcher }
  from '@aerobeat/web-assembly/menu';

const menu = await createMenu({ pc, canvas, theme, content, coverUrl, onPlay, onItem });
mountVrButton(menu);                 // "Enter VR", only where immersive VR is available (needs HTTPS)
await menu.setPlace('results', {...}); // add a host screen
menu.goTo({ id: 'results' });
await menu.setContent(newContent);   // swap playlists
menu.destroy();                      // removes listeners, frees the WebGL context
```

The runtime imports only PlayCanvas (passed in as `pc`) and the menu theme contract. Full API: `aerobeat-web-assembly/src/menu/README.md`.

### Choosing a theme

`src/menu/themes.js` provides the theme picker logic:

- `createThemeRegistry({ defaultId })` registers themes. It refuses any theme that fails the contract and lists every problem.
- The choice is stored in `localStorage` under the key `aerobeat.menuTheme`.
- A stored id that is unknown or no longer valid falls back to the default.
- `createThemeSwitcher` destroys the old menu and canvas, then starts the new theme on a fresh canvas.

**Planned:** each playlist carries a `themeId`, and paid athletes can override it in settings (theme kit plan slice 6). See [Playlists and Curation](playlists-and-curation.md) and [Account Identity and Entitlements](account-identity-and-entitlements.md).

## Achievement rewards: earning versus equipping (December 4)

The account-achievements contract separates **ownership** from **use**. Free and Pro accounts earn equally; equipping an earned reward theme requires current paid/admin eligibility. Downgrading retains earned ownership, but personal reward selection falls back to Aqua while ineligible. Aqua remains the default. See the [Account achievements API](generated-chart-service-api.md#account-achievements) for the authenticated readback and completion fields.

| Achievement | Earning rule | Reward |
| :--- | :--- | :--- |
| First Steps | Complete one workout | Badge, no theme |
| Aero | Complete five workouts | `frutiger-aero` |
| Winter Visitor | Complete a workout December 18–26 UTC | `winter-holidays` |
| Midnight Mover | Complete a workout December 28–January 2 UTC | `new-years` |

Seasonal windows repeat annually, start inclusive and end exclusive: December 18 00:00Z–December 27 00:00Z, and December 28 00:00Z–January 3 00:00Z. Missing a season means another opportunity next year, not bought access. Manifest occasion/featuring dates do not define earning windows.

Only actual scored workout completion should submit `playlist_play` with `completed:true`, `partial:false`, `context:"workout"` and a run-specific `completionId`. Create that ID at run start and reuse it on retries; the server counts it once, using its first completion timestamp. Genuine repeat exercise from Library gets a new ID. Preview, Test, recorded replay, starts, abandoned/partial runs, per-song events and legacy events missing the ID or workout context do not earn. There is no minimum score/duration or collection-screen grant action; the backend validates reported activity, not physical movement. Local/private playlists use the same completion contract.

Historical Aero ownership is **not inferred** from browser storage or prior selection. Readback currently reports `grandfathering.status: "no_reliable_server_evidence"`; backfill needs trustworthy server history and an approved migration.

**Evidence boundary:** this is the current backend contract and a queued client/integration candidate, not a newly shipped game feature. The service plan records 348 service checks, four actual local HTTP tests and a locally built/imported Lambda; those are not production proof. Separately, the December 3 deployment plan records 82 installed API assertions on service `4690541` / vendor `1a81875` (template 62), including retries and downgrade retention. That dated synthetic direct-HTTP proof does not establish the current production baseline, actual game completion wiring, browser/theme equip, physical exercise or live seasonal earning. This docs pass performed no fresh live verification or deployment. The product plan keeps game acceptance pending for the new Home/Pro release, not 0.1.3. No game rollout, curation restart or SafeHarbor shipment is implied; curation remains stopped and SafeHarbor remains unshipped.

Sources for this dated update: `aerobeat-bsgen-service/README.md` (Account achievements), `src/domain/achievements.js`, `src/domain/activity.js`, `src/api/handler.js`, and `.plans/2026-12-03-achievements-api.md`; `aerobeat-vendor-aws/.plans/2026-12-03-achievements-deployment.md`; the approved assembly `.plans/2026-12-03-achievements-unlocks.md` (isolated checkout `.achievements-unlocks-plan`).

## Contract 1: the menu theme module (`aerobeat/menu_theme` v2)

A theme's `src/index.js` default-exports one JavaScript object. The runtime calls it only through these slots. Source: `aerobeat-web-contracts/src/menu-theme-contracts.js`; validator `menuThemeProblems(theme)`.

| Slot | What the theme provides |
| :--- | :--- |
| `schema`, `version`, `id`, `name`, `themeVersion` | `"aerobeat/menu_theme"`, `2`, a kebab-case id, a display name, the theme's own version |
| `palette`, `typeface` | Named `#RRGGBB` colours; main font family |
| `view` | `eyeHeight` (metres), `horizonY` (row on the 1600×1000 frame), `clearColor`, `farClip` |
| `load(ctx)` | Load fonts and textures once; reset module state |
| `environment` | The 360° place: `sky` (`equirect`, `cubemap` or `shader`), optional `build(ctx)` for near geometry, optional `update(ctx, dt)` for motion |
| `targets` | One visual per role: `hero`, `recommendation`, `songItem`, `secondary`, `primaryAction` |
| `motion` | The single show/hide motion: steps, delays, staggers, the hero glide and content swap |
| `art` | `info`, `recommendation`, `song`, `label`, `action`: draw content onto canvases |
| `wrist` | The wrist marker; in VR it is also the ray cursor |
| `update(ctx, dt, ready)` | Per-frame global work |
| `warmUp(ctx, scene, on)` | Draw every material once, so no shader compiles mid-hold |

Version 1 used a camera-pinned `backdrop` slot. Version 2 replaced it with `environment`. A v1 theme is refused with a message naming `backdrop`.

**`PANORAMA`** is not a contract slot. It is a constant in each theme's `src/index.js` that holds the panorama file path. The theme feeds it into `environment.sky`. Swapping a theme's sky means changing `PANORAMA` and re-measuring the sun and any landmarks the theme lines up with it. Winter Holidays now uses its generated panorama (a 4096×2048 WebP, theme commit `1a52177`); its procedural sky is kept only as a fallback if the panorama fails to load.

**Planned:** menu contract version 3. It makes the theme report its `theme.json` id and generalises the verb hook. As of 2026-12-01 the contract is still v2.

### Theme rules

- Use `ctx.pc`, never your own PlayCanvas import.
- Create entities with `ctx.entity`, so `menu.destroy()` removes them.
- No input handling, no DOM and no window listeners in a theme.
- Place targets with `ctx.menuPlace(sx, sy)`, which turns design pixels into a real-size object 1.5–2 m away.
- Use the per-eye `view_position` in shaders, so VR stereo is correct.
- Targets must be at least 170–180 px on their short side, with 60 px gaps.

## Contract 2: the theme kit manifest (`theme.json`, `aerobeat/theme_kit` v1)

> This contract lives in `aerobeat-web-contracts`, file `src/theme-kit-contracts.js`. It was written on branch `theme-kit-schema` and is on `main` as of 2026-12-02.

Each theme ships one plain JSON file, `theme.json`, next to its module. The client must decide whether it can run a theme before downloading it. Code cannot be inspected without loading it; JSON can. The client, the playlist service and the settings screen can all read it.

Validator: `themeKitProblems(manifest)` lists every problem at once. `themeKitSupport(manifest, client)` decides whether a client runs the theme and which verbs are on. Rationale: `aerobeat-web-contracts/docs/decisions/theme-kit-contract.md` (on the branch).

### Fields

| Field | What it holds |
| :--- | :--- |
| `schema`, `version` | `"aerobeat/theme_kit"`, `1` |
| `id`, `name`, `themeVersion` | Stable id, display name, theme release. Checked against a name blocklist |
| `occasion` | `{kind, from, to}`; kind is `holiday`, `release`, `sport`, `season` or `evergreen` |
| `minClient` | Lowest client version that can run it |
| `viewpoint` | Panorama camera height and a scale note, compared with the 1.6 m athlete eye |
| `environment` | Panorama per tier (`quest`, `desktop`): URL, size, bytes; sun bearing and elevation |
| `elements` | One row per scene element: `id`, `placement` (`skybox`, `geometry`, `impostor`), `moves`, `anchor`, `reason`, optional `kind` |
| `palette` | Named colours, including the gameplay hand, guard, obstacle and receptor colours |
| `typography` | Font family, weights, file URL, licence (open licence, bundled) |
| `menuStyle` | `bubbles` or `panels` |
| `worldUi` | Menu distance 1.5–2 m, eye height 1.6 m, text backing, minimum contrast 4.5:1 normal and 3:1 large text |
| `hud` | **Required.** Styles for the gameplay HUD parts `panel`, `button`, `timeline`, `row`, `pips`. No generic fallback. See [Athlete Score](athlete-score.md) |
| `gameplay.tokens` | Hand colours and approach timing used by gameplay |
| `verbs` | List of `{name, version, fallback}` |
| `budget.measured` | Measured Quest 2 numbers (filled by the pipeline, not guessed) |
| `assets` | Every file: URL, bytes, SHA-256, tier `core` (needed to show the menu) or `lazy` (loaded later) |
| `provenance` | Models and licences used for the art, reviewer verdict, checklist result |

### Rules the validator enforces

- **If it moves, it is not in the skybox.** An element with `moves: true` and `placement: "skybox"` is refused. Water, falling snow, fireworks and trains must be geometry or impostors (flat sprites).
- **No humans or animals.** Element kinds `person`, `human`, `animal` and `creature` are refused. The allowed kinds are terrain, water, sky, structure, plant, prop, vehicle, effect and light.
- **Generic names only.** `id` and `name` must not contain a word from `themeKitNameBlocklist`. Name the occasion or genre, never a brand, franchise, team or real landmark. The list is a seed; a reviewer still checks by hand.
- **Verbs** must be in the registry, at or below its version, and have a fallback.
- **Budget:** any measured value over its limit is a problem. Asset bytes must add up to the measured `coreBytes` and `totalBytes`.

### Quest 2 budget (`themeKitQuest2Budget`)

Quest 2 is the floor. Every device gets the same theme for now.

| Budget | Limit |
| :--- | :--- |
| `core` download | ≤ 8 MiB |
| Total download | ≤ 25 MiB |
| Quest panorama | ≤ 4096×2048 |
| GPU texture memory | ≤ 96 MiB |
| Theme scenery triangles | ≤ 100,000 |
| Theme scenery draw calls | ≤ 80 |
| Any single hero prop | ≤ 20,000 triangles, ≤ 2048² texture, ≤ 8 MiB GPU |
| Frame time, emulated Quest 2 | ≤ 13.9 ms (72 Hz) |
| Theme update + render | ≤ 3 ms per frame |

### When a client runs a theme

1. The client publishes `clientVersion` and `clientVerbs` (verb name → highest version it supports).
2. It refuses a theme only if it does not know the kit version, or if it is older than `minClient`. It then shows its default theme and logs why.
3. Every verb the client supports is turned on. Every other verb uses its fallback.
4. A theme is never refused because of a verb.

## Verbs

A verb is a small toy in the scenery. The runtime owns the input on every device. The theme only registers a shape and a callback through `ctx.verbs`, and draws the result.

| Verb | What the athlete does | Theme hook | State (2026-12-01) |
| :--- | :--- | :--- | :--- |
| `pop` | Points at an ambient object and selects it | `ctx.verbs.pop(entity, { radius, onPop })` (same function as the older `ctx.addPoppable`) | On `main` runtime |
| `draw` | Holds select and drags across a declared surface | `ctx.verbs.draw(entity, { plane, extent, onStroke })`; `onStroke` gets `phase`, `point`, `uv` | On `main` runtime |
| `launch` | Selects an empty patch of sky | `ctx.verbs.launch({ minElevationDeg, rateLimitMs, onLaunch })` | On `main` runtime |
| `spin` | Grabs a floating object and flicks it; it keeps turning | not in the runtime yet | In the contract registry only. **Planned** in the runtime |

`ctx.verbs.supported` reports what the runtime offers: `{ pop: 1, draw: 1, launch: 1 }`. Themes should feature-detect a verb before using it.

| Verb | Mouse | Touch | Webcam wrists | VR controller or hand |
| :--- | :--- | :--- | :--- | :--- |
| `pop` | Click on it | Tap on it | One wrist passes over it | Trigger or pinch aimed at it |
| `draw` | Press and drag | Touch and drag | One wrist still 300 ms over the surface starts a stroke | Hold trigger or pinch and move the ray |
| `launch` | Click on open sky | Tap on open sky | One wrist raised into the sky, held 400 ms | Trigger or pinch aimed at open sky |

Rules for every input:

1. **Menu targets always win.** A press on a target never reaches a verb.
2. **The menu band never reaches a verb.** A stroke ends as soon as its pointer enters the band.
3. **Resting wrists never start a verb.** Both wrists on the same surface start nothing.
4. **Off during gameplay.** Every verb is off while the menu is hidden.
5. **Reduced motion keeps verbs on;** themes shorten their effects.

Tests: `test/menu-verbs.test.js` (in `npm run test:unit`) and `node scripts/probe-menu-verbs.mjs` in `aerobeat-web-assembly`.

## Existing themes

The table and individual theme histories below are the **December 2 package snapshot**, not the current release tuple. For current Aero geometry and review status, use the dated December 11 section above; its real train and sky-only world supersede the painted bridge/train description below.

| Theme (`id`) | Repo / package | Version (committed) | Menu style | Verbs | Kit manifest |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Frutiger Aqua (`frutiger-aqua`), formerly Helvetica Aqua | GitHub `AeroBeat-Workouts/aerobeat-theme-frutiger-aqua`; local folder `aerobeat-theme-frutiger-aqua` (the old `aerobeat-theme-helvetica-aqua` folder also remains); package `@aerobeat/theme-frutiger-aqua` | 0.1.0, commit `39234ac` (2026-12-01) | bubbles | `pop`, `spin` (declared) | Yes: `theme.json` |
| Frutiger Aero (`frutiger-aero`) | `aerobeat-theme-frutiger-aero`, package `@aerobeat/theme-frutiger-aero` | 0.3.0, commit `9b5f2a1` (2026-12-01) | panels | `pop` | Fixture only (`test/fixtures/theme-kit/frutiger-aero.json`) |
| Winter Holidays (`winter-holidays`) | `aerobeat-theme-winter-holidays`, package `@aerobeat/theme-winter-holidays` | 0.1.0, commit `1a52177` (2026-12-01) | panels | `pop`, `draw` | Yes: `theme.json`, checked by `npm run check:kit` |
| New Year's (`new-years`) | `aerobeat-theme-new-years`, package `@aerobeat/theme-new-years` | 0.1.0, commit `56b37d7` (2026-12-01) | bubbles | `pop`, `launch` | Yes: `theme.json` |

### Frutiger Aqua (formerly Helvetica Aqua)

A bright shallow sea under a cumulus sky, with clear glass targets. The hero is a glass ring standing in the water; playlists and songs are glass spheres; actions are glass domes. Around the athlete, 28 floating glass shapes ("Trapper Keeper" style) and 12 rising bubbles that pop. It is the simplest theme to copy (few assets).

- Renamed on 2026-12-01 because Helvetica is a paid font name. The font is "Aqua Sans": TeX Gyre Heros renamed, GUST Font License. No Helvetica font ships.
- Sky: Poly Haven "Kloofendal 48d Partly Cloudy (Pure Sky)", CC0.
- In VR each target is scaled so its water line meets the real sea (y = 0) at the same angular size (`applyMode` in `src/index.js`).
- The `menu-integration` branch and the 0.1.0 candidate pin commit `39234ac` under the new id `frutiger-aqua`.

### Frutiger Aero

A sunny 2000s "Vista wallpaper" shore: meadow, turquoise lagoon, glass tower, a cliff and waterfall to the west, and a monorail bridge to the east. The menu is frosted-glass panels, with a cobalt "gel" Play bar. Ambient soap bubbles pop.

- Version 0.2.0 (2026-11-30) replaced bubbles and pods with frosted panels and retired the terrarium orb and splat.
- Version 0.3.0 (2026-12-01) improved panel text contrast and the glass edge.
- **Panorama V4d**, approved by Derrick (`assets/sky/frutiger-aero-360-V4d.jpg`, commit `5f2ec32`). It is V4 with the wrap seam redone, a cumulus sky above 22° and a stray "ghost" tower removed. The lagoon fish are gone: themes have no humans or animals.
- **A moving monorail train** (`src/monorail.js`, `npm run test:train`, commits `1d0a2ec` and `5f2ec32`): a white three-car train crosses the painted bridge every half minute. It is a flat side-view picture (`assets/train/train.png`) that follows the measured deck, so it does not stretch or bend. With reduced motion it waits at the station.
- **Quest 2 fill cost** (commit `3d6e5b8`): the emulated Quest 2 gate measured 15.1–15.5 ms p95 against the 13.9 ms budget, all GPU fill. The sky and the floor now use separate shaders, so floor pixels are no longer shaded twice, and the floor, water and glass panels only compute what they show. A local software-rendering proxy measured 37–49% less time per view. That is a ratio, not a Quest number; the real-GPU Quest 2 gate has not been re-run.
- **Goldens** re-captured on V4d with the train and the cheaper floor (commit `9b5f2a1`): 22 states, flat and VR facing north, status **candidate** (not yet accepted by Derrick), software rendering. The assembly's three Frutiger Aero review goldens (`aero-flat-home`, `aero-vr-north`, `picker-frutiger-aero`) were re-recorded to match (`aerobeat-web-assembly` `ba52739`), also as candidates.
- The integration build now copies theme PNG files, because the train loads `assets/train/train.png` at run time. Without it the page failed to start in Frutiger Aero (`aerobeat-web-assembly` `d7c7be2`).
- The `menu-integration` branch and the 0.1.0 candidate pin commit `9b5f2a1` (version 0.3.0).

### Winter Holidays

The first theme-kit pilot. A snowy forest clearing at blue hour, with spruce trees, stars, a faint aurora in the north and light snowfall. Frutiger Aero's panel system recoloured deep blue, white and warm gold. Snowflake ornaments pop; the athlete can draw in the snow in front of them, and grooves fade over 60 s.

- Featured dates in `theme.json`: 2026-12-18 to 2027-01-01. Target "live" date about 2026-12-18.
- `PANORAMA` is the generated panorama `assets/sky/winter-holidays-360-4k.webp` (4096×2048 WebP, about 253 KB, commit `1a52177`). The procedural sky is only a fallback if it fails to load. Chimney smoke (24 puffs) and window twinkle (23 glows) are drawn over the panorama's chimneys and windows, each as one mesh and one draw call.
- `draw` is feature-detected (`ctx.verbs.draw`). Without it, drawing is off.
- `npm run check:kit` reads the contract from the sibling checkout `../aerobeat-web-contracts` (`main`).
- `budget.measured.frameMsQuest2` is a placeholder (13.9 ms) until a real-GPU Quest 2 run.
- Measured on software rendering (2026-12-01): all 88 text lines pass WCAG AA; 22 candidate goldens; 38 draw calls; 12,556 triangles.
- Not yet published on the review site, and not in any game build.

## How to create a new theme

The authoritative guide is "How to create an AeroBeat menu theme" in `aerobeat-web-assembly/src/menu/README.md`. The copy recipe is `design/theme-pipeline/TEMPLATE.md` on branch `theme-kit-pipeline`. This is the short version.

### 1. Set up

Clone side by side under `~/.dsh/projects/aerobeat/`:

- `aerobeat-web-assembly` (the runtime);
- `aerobeat-web-contracts` (the menu contract);
- `aerobeat-web-contracts-theme-kit` (branch `theme-kit-schema`; needed for `check:kit` until it merges);
- the new theme repo.

### 2. Copy a reference theme

Pick the reference that matches your `menuStyle`:

| `menuStyle` | Copy from |
| :--- | :--- |
| `panels` | `aerobeat-theme-frutiger-aero` (or `aerobeat-theme-winter-holidays`, which already has `theme.json` and `check:kit`) |
| `bubbles` | `aerobeat-theme-helvetica-aqua` (Frutiger Aqua) |

Copy `src/`, `demo/`, `tools/`, `fonts/`, `LICENSE.md`, `package.json` and `.gitignore`. Do not copy `node_modules/`, `shots/`, `tests/goldens/` or `.git/`. Strip the reference's art: scenery cards, cliff, fish, balloons, its panorama.

### 3. Rename

- `package.json`: `name` → `@aerobeat/theme-<id>`, `version` → `0.1.0`.
- `src/index.js`: `id`, `name`, `themeVersion`.
- `demo/index.html` import-map key and `demo/demo.js` import.
- `tools/review-copy.mjs` output folder names.
- `grep -rn "<old id>" src demo tools README.md package.json` must find nothing.

### 4. Make the place

- Put the 4096×2048 panorama in `assets/sky/<id>-360.webp` (north at the image centre). Set `PANORAMA` to it.
- Build near geometry (ground, water edge, props) in `environment.build`.
- Animate anything that moves in `environment.update`. Never paint moving things into the panorama.
- No people or animals anywhere.

### 5. Write `theme.json`

Start from `test/fixtures/theme-kit/frutiger-aero.json` (or `helvetica-aqua.json`) on the contracts branch, or from Winter Holidays' `theme.json`. Change every value. Then:

```sh
npm run check:kit          # validate theme.json against aerobeat/theme_kit v1
npm run check:kit -- --fix # refresh asset bytes and SHA-256 hashes
```

### 6. Run the checks

From the theme repo:

```sh
npm install
npm run serve       # demo URL
npm test            # contract check, kit check, alignment, flow script, WebXR probe
npm run contrast    # text contrast on the real background (WCAG AA)
npm run goldens     # compare every menu state with tests/goldens/ (5% tolerance)
node tools/env-shots.mjs   # 360° and VR N/E/S/W/up/down screenshots
```

What `npm test` proves:

| Script | Proof |
| :--- | :--- |
| `check` | `menuThemeProblems` is empty; every asset and licence file exists |
| `check:kit` | `themeKitProblems` is empty for `theme.json` |
| `test:align` | Wrist markers within 3 px at 1600×1000, 1715×1032, 844×390, 390×844, DPR 1 and 2 (existing themes measure 0.00 px) |
| `test:flow` | Hero hold, previews, back, library, more, Play fires once, resting-wrist gate, target sizes and gaps, verb pops and strokes |
| `test:xr` | Emulated Quest 3 (IWER): enter VR, look around, controller and hand select, Play fires once, true scale, exit VR |

Wrap browser runs in the shared lock on fleet machines: `flock ~/.dsh/projects/aerobeat/.browser.lock <command>`. Goldens live in `tests/goldens/` with a `manifest.json`; they are candidates until Derrick accepts them. See [Verification Standard](../operations/verification-standard.md) and [Testing Strategy](testing.md).

### 7. Run the pipeline gates (branch `theme-kit-pipeline`)

From `aerobeat-web-assembly-theme-kit-pipeline` (`P=design/theme-pipeline`, `T=` the theme repo):

```sh
node $P/budget.mjs $T/theme.json $T --assets $T --map element=entity+entity   # budget meter
node $P/quest2-frame.mjs $T                       # emulated Quest 2 frame gate (needs a real GPU)
node $P/checklist.mjs --theme $T --manifest $T/theme.json --brief brief.md   # 19-line checklist
```

- `quest2-frame.mjs` exits 0 under budget, 1 over, and 3 when there is no real GPU (no verdict). It throttles CPU ×2 and scales GPU time ×7.4. It is an emulation, not a headset.
- `checklist.mjs` writes `out/<id>/checklist.md` and `checklist.json` with evidence links.
- Then a fresh **adversarial reviewer** agent gets `reviewer-prompt.md`, the brief, crops and shots, and hunts for faults.

The common-issues checklist covers: blended panorama regions, text contrast, painted movers, smeared floors, floating effects, VR scale and height, trademarks, seam and poles, unwanted people, Quest 2 budget, verbs vs targets, moving things in the skybox, viewpoint height, frame time, humans or animals, wrap-seam smear, HUD parts, clone/patch seams, and cloud type from horizon to zenith. Derrick's catches become new lines; the list only grows.

### 8. Review and publish

1. `node tools/review-copy.mjs` writes a self-contained copy to `aerobeat-web-assembly/design/theme-demo/<id>/` (add `--camera` and a `<id>-360` folder for the webcam/VR copy). Never edit a review copy by hand.
2. To add the theme to the picker page, add its import-map entry to `design/theme-demo/index.html` and a `registry.register(...)` line in `design/theme-demo/theme-demo.js`, then run `node design/theme-demo/probe.mjs`.
3. The Lead sends the theme to Derrick only when every checklist line passes, the reviewer finds nothing likely, and goldens and E2E pass.
4. `design/publish-review.sh` publishes `/review/`. Publishing requires the AeroBeat AWS profile; see [Release Process](../operations/release-process.md).

### Licences

- Record every third-party file in `LICENSE.md`: file, source, author, licence.
- Prefer CC0 art and OFL or GUST fonts. Avoid AGPL and non-commercial terms.
- Theme code is MIT (Gambit Games LLC). AeroBeat-made theme art is CC BY-NC 4.0.

## How the menu reaches the real game (`menu-integration` branch)

Branch `menu-integration` puts the 3D menu in front of the real game, in a separate entry so `main` builds are unchanged.

- Entry `integration.html`, host `src/integration/app.js`, Vite config `vite.integration.config.js`, build `npm run build:integration`.
- Themes come in as `file:` package dependencies pinned to exact commits in `scripts/release-fingerprint.js`. They are built from a `git archive` snapshot of the pin, so uncommitted theme edits never leak in.
- More → Settings switches the theme (`createThemeRegistry`, `aerobeat.menuTheme`).
- Play runs the whole playlist; results show in the same world.
- E2E: `npm run test:e2e-integration` (`scripts/e2e-integration.mjs`). Published run at build `d8ade8b`: 80/80 pass; 8 candidate goldens at 0.05–0.33%.
- Review build: `scripts/build-integration-review.sh`, published only to `/review/integration/` by `design/publish-integration.sh`.

Derrick's rule for this branch: never change scenes. Menu, gameplay and results stay in one theme world. The only allowed transition is a fade to black when swapping themes in VR. Gameplay rendering inside the theme's world is still waiting on the VR gameplay work (`game.playInHosted`).

## Recovery notes

- **Menu works on review but not in the game:** expected. Only the `menu-integration` branch wires it in. Check which build you are on.
- **`check:kit` fails to import the contract:** the sibling `aerobeat-web-contracts-theme-kit` worktree (branch `theme-kit-schema`) is missing. Clone it next to the theme repo.
- **A stored theme vanished:** the registry fell back to the default because the stored id is unknown or the theme fails the contract. Clear `localStorage` key `aerobeat.menuTheme` or fix the theme.
- **Quest 2 gate prints `cannot-measure`:** no real GPU (for example a sandbox with no `/dev/dri`). Run from a session with GPU access. `--allow-software` numbers are never a result.
- **A theme rename broke a build:** check pins in `scripts/release-fingerprint.js` and `package.json` `file:` dependencies; folder names and package names may differ (see Frutiger Aqua above).

## Known gaps and contradictions (2026-12-02)

This is a historical assessment, not a fresh failure list. In particular, its mixed panorama, draw-count terminology and VR fallback notes must not override the December 11 Aero candidate/viewer evidence above. The standalone viewer requires `local-floor` and reports failure rather than silently using a head-origin fallback.

- **Rename not finished everywhere.** The integration branch and 0.1.0 now import `@aerobeat/theme-frutiger-aqua`. The old local folder `aerobeat-theme-helvetica-aqua`, the kit fixture `helvetica-aqua.json` and older docs still say Helvetica Aqua.
- **`spin` verb:** in the contract registry and planned for Frutiger Aqua, but not in the runtime.
- **Menu contract v3:** the theme kit plan says it moves to v3; the contract decision record says this slice leaves it at v2. It is v2 today.
- **Frutiger Aero panorama:** V4d is committed and approved in the theme repo; the menu themes plan may still list the A–F pick as open.
- **Frutiger Aero has no `theme.json`** kit manifest yet; the other three themes do.
- **Over budget:** Frutiger Aqua peaks at 82 draw calls against the 80 limit (budget meter, 2026-12-01).
- **No real-GPU Quest 2 numbers** for any theme yet (Frutiger Aero's fill-cost work was measured on software rendering only). VR panel-edge contrast falls to 2.2–2.7:1 on 8 of 12 panels in both panel themes (needs 3:1).
- **Winter Holidays** differs from its plan brief (village square, decorated tree). The 3D scene is a forest clearing; the village and tree are in the generated panorama, which landed in theme commit `1a52177`.
- **Not tried on a real Quest** for the latest changes; IWER always grants `local-floor`, so the `local` fallback is untested.

## Sources

- aerobeat-web-assembly/.plans/2026-11-29-menu-themes.md
- aerobeat-web-assembly/.plans/2026-12-01-theme-kit.md
- aerobeat-web-assembly/src/menu/README.md
- aerobeat-web-assembly/src/menu/index.js
- aerobeat-web-assembly/src/menu/themes.js
- aerobeat-web-assembly/design/REVIEW.md
- aerobeat-web-assembly/design/publish-review.sh
- aerobeat-web-assembly-menu-integration/.plans/2026-12-01-menu-integration.md (branch `menu-integration`)
- aerobeat-web-assembly-menu-integration/package.json
- aerobeat-web-assembly-menu-integration/scripts/release-fingerprint.js
- aerobeat-web-assembly-menu-integration/src/integration/app.js
- aerobeat-web-assembly-theme-kit-pipeline/design/theme-pipeline/README.md (branch `theme-kit-pipeline`)
- aerobeat-web-assembly-theme-kit-pipeline/design/theme-pipeline/TEMPLATE.md
- aerobeat-web-assembly-theme-kit-verbs and aerobeat-web-assembly-theme-kit-components (git log, branch state)
- aerobeat-web-contracts/src/menu-theme-contracts.js
- aerobeat-web-contracts-theme-kit/src/theme-kit-contracts.js (branch `theme-kit-schema`)
- aerobeat-web-contracts-theme-kit/docs/decisions/theme-kit-contract.md
- aerobeat-web-contracts-theme-kit/README.md
- aerobeat-theme-frutiger-aero/README.md, package.json, assets/sky/README.md, LICENSE.md
- aerobeat-theme-helvetica-aqua/README.md, package.json, src/index.js
- aerobeat-theme-winter-holidays/README.md, package.json, theme.json, tools/check-kit.mjs
- aerobeat-docs/docs/architecture/status-2026-11.md
