# LOTO Field Collector — Architecture Reference

**Date:** 2026-12-18 (rev 315 — **builds 194 + 195 RELEASED** (wilkins: "Release 194 + 195"): scaffold `f6a9f46..6c6da1b`, web b195 live `ce5da9b` (Azure + Pages identical 21:10:06Z), **TestFlight 1.4 (195)** uploaded 21:09:38Z with no warnings; loto-web's valve-link half live since 21:05Z. §2, §6 "Build 195" → "The release". Prior: rev 314 — **builds 194 and 195, built, not released**. 194: the plate reader finds Square D's "RISE: 115 °C" (read as one line, label first) and counts its unevenly rounded tap table (wilkins, Palo Alto PA-LOTO-446). 195: a link to another unit's row of several valves that is no In/Out pair asks which one (wilkins: MPS gate valves ×2, one normally closed, "doesnt ask me which valve to link to"); one valve is the row at Quantity 1 with that valve's tag, state and Lock Open, `linkedTo.valve` N, col 13 "… — valve N"; loto-web's half (`EnergySource.link_unit`, the numbered photo-match rule) built and tested, not deployed. Committed on `plate-squared-194` (`379d146`) and `valve-link-195`. §2, §6 "Build 194", "Build 195", §7, §10, §11. Prior: rev 313 — **uploaded to TestFlight as 1.4 (193)** (wilkins: "Uploaded to TestFlight, please verify"): archive "App 12-18-26, 8.34 AM", prepared 16:34:19Z, "Uploaded to Apple" 16:35:23Z, no errors and no warnings, `uploadedBuildNumber` 193 (iOS 27.3 SDK, `App.SceneDelegate` in); its page, Finger Lakes copy and `sw.js` byte-identical to the release, no test-harness lines. §2, §6 "Build 193" → "The release". Prior: rev 312 — **build 193 released** (wilkins: "Release 193"): scaffold pushed `09ac6ca..c0c8469` 16:25:52Z, web `main` `999b8a3..c0793bb` (b193, v7.187) byte-identical on Azure and Pages by 16:33:42Z, iOS 27.3 Simulator suite 575 / 575, bundle synced and checked identical, Xcode 27.3 opened for wilkins' archive. §2, §6 "Build 193" → "The release". Prior: rev 311 — **build 193: rooms per building** (wilkins: "If I gave you a list of rooms for each building in an excel file, could you populate the room list dropdown based on each building?", then "Pick or type"): Import from Excel… in Settings → Buildings at this facility reads a Room column too; rooms kept per facility in the app's database, write-once (Earlier lists); the Room box lists the form's building's rooms as it is typed, a room not listed still typed, a listed room written another way written as listed (never a saved unit's own room); the Device Room box suggests the same rooms. App-only, nothing exported changes. Independent review's 4 findings fixed; T562–T566; suite 575 / 575 web and native-mock; committed `b5f4df6` on `room-lists-193`, **not pushed, not released**; no room file from wilkins tried yet. §2, §6 "Build 193", §11. Prior: rev 310 — **TestFlight 1.4 (192) uploaded** (wilkins: "Uploaded to TestFlight, please verify"): archive "App 12-18-26, 6.41 AM", "Uploaded to Apple" 14:43:56Z, no errors and no warnings, `uploadedBuildNumber` 192; its page, Finger Lakes copy and `sw.js` byte-identical to `4ba957c`, no test-harness lines, the scene manifest in. §6 "Build 192" → "The release". Prior: rev 309 — build 192's iOS 27.3 Simulator suite: 547 / 570 on a Simulator booted since the Mac slept (22 SharePoint-backup tests saw `navigator.onLine` false — "waiting (offline)" — and T445), all 23 passing once the Simulator was restarted, then the full suite 569 / 570 (T445, the known flake). §6 "Build 192" → "The release". Prior: rev 308 — **build 192 RELEASED** (wilkins: "Release 192"): `ios-testflight-scaffold` pushed `bdf2293..4ba957c` 14:15:04Z, web `main` `0a9a760..999b8a3` (b192, v7.186) served byte-identical on Azure and Pages by 14:16:39Z, `npm run sync` + `npm run open` in `loto-room-links-192` for wilkins' archive; the iOS 27.3 Simulator suite started alongside (its result with the TestFlight record). §2, §6 "Build 192" → "The release". Prior: rev 307 — **build 192: the room box tidied, a room known in another building, links and photos** (from loto-web's Palo Alto pull warnings, agreed with that chat; wilkins: "Start build 192"): the Device Room box takes a typed building and "Room" out (and at Save & New), a hint names the building a room is known in, linking a row with its own photo or photographing a linked row asks Same device (photo → extra photos, never deleted) / Different device, and no Link on Kinetic / Thermal / Stored Electrical Energy / Refrigerant rows. App-only. An independent review's findings fixed (a Duplicate's photo keeps its dupOf, or the export would be blocked); T39 rewritten, T557–T561, T359/T368 retargeted; suite 570 / 570 web and native-mock; committed `b27b65c` on `room-links-192`, **not pushed, not released**. §2, §6 "Build 192", §11. Prior: rev 306 — **1.4 (191) installed on wilkins' iPad** (wilkins: "Installed 191 on my iPad"); What's left, the linked unit next and the office's list not yet tried there. §6 "Build 191" → "The release". Prior: rev 305 — **TestFlight 1.4 (191) uploaded**: archive "App 12-17-26, 7.24 AM", `uploadedBuildNumber` 191, "Upload succeeded" 16:12:54Z after a 36-minute wait (Apple's check slow, then the Mac asleep in wilkins' bag); 4 warnings, all the network — the Mac woke with no DNS, so Xcode skipped its own pre-check and its analyzer side file — the App.ipa itself uploaded whole and is processing; its files byte-identical to `fef1198`. §6 "Build 191" → "The release". Prior: rev 304 — **build 191 RELEASED** (wilkins: "Release 191", then "Just push, promote, sync and open xcode"): `ios-testflight-scaffold` pushed `396477e..fef1198` 15:21:41Z, web `main` `82238db..0a9a760` (b191, v7.185) served byte-identical on Azure and Pages by 15:23:02Z, `npm run sync` + `npm run open` in `loto-registers-191` for wilkins' archive; iOS 27.3 Simulator suite 564 / 565 (T445, the known flake, passing alone). §2, §6 "Build 191" → "The release". Prior: rev 303 — **build 191: what's left, the linked unit next, the office's list** (wilkins: "Start build 191"): Settings → Drawing registers → What's left… lists the facility's register building by building (Not yet / Surveyed with what is open) and a row starts its unit already picked; Save & New offers what the cross-ref wires to the unit just saved; the export ZIP carries `office/Drawing_Checks_<date>.xlsx` (Different / Can't see / Not checked lines, warnings not checked on site, ATS Look up later) for the office. App-only, no loto-web change. An independent review's 9 findings fixed; T553–T556; suite 565 / 565 web and native-mock; committed `1e7966c` on `registers-191`, **not pushed, not released**. §2, §6 "Build 191", §7, §11. Prior: rev 302 — **1.4 (190) installed on wilkins' iPad, both Palo Alto registers imported** (wilkins: "Installed on my iPad, imported both registers"). §2 and §6 "Build 190" → "The release". Prior: rev 301 — **build 190 on TestFlight as 1.4 (190)** (wilkins: "Uploaded to TestFlight"): archive `App 12-17-26, 6.18 AM.xcarchive` created 14:18:44Z, prepared 14:18:57Z, "Uploaded to Apple" 14:20:14Z, no errors and no warnings (`DTSDKName` iphoneos27.3, `DTXcodeBuild` 27C47), `uploadedBuildNumber` 190 (the number matches); its page, Finger Lakes copy and `sw.js` byte-identical to `610fafd`, no test-harness lines; its `Info.plist` names `App.SceneDelegate` and Main with no `UIMainStoryboardFile`. Not yet installed on an iPad. §2, §6 "Build 190" → "The release". Prior: rev 300 — **build 190 released; the TestFlight archive is wilkins' next step** (wilkins: "Release 190"): `ios-testflight-scaffold` pushed `cc0bf6c..610fafd` 14:13:50Z (code `43ba69b` + `7ba0c66`, docs rev 299 `610fafd`); **web = b190 live** (`82238db`, `main` `ac86920..82238db` 14:14:00Z; both deploy jobs green; Azure and GitHub Pages byte-identical by 14:16:21Z); before the push the suite ran inside the app on the iOS 27.3 Simulator twice, 560 / 561 each, a different timing check each time (T484, then T445), each passing in the other run; bundle synced and checked identical (b190, scene manifest in); Xcode 27.3 opened on `loto-registers-190`. §2, §6 "Build 190" → "The release". Prior: rev 299 — **build 190: drawing registers** (wilkins: "Start build 190"): Settings imports a facility's transformer and transfer switch shutoff registers (read from the one-line drawings, not field-verified); a new Transformer or ATS is picked from it, a check card (Matches / Different / Can't see) prefills build 184's primary feed / secondary main and build 153's ATS feeds, the drawing's warnings stay in a banner until Checked on site; `unitAnswers.drawingCheck` and an ATS's Transition / Bypass ride in entries.json only (the sheet unchanged, no loto-web change). T549–T552; suite 561 / 561 web and native-mock; committed `43ba69b` on `registers-190`, **not pushed, not released**. §2, §5, §6 storage + "Build 190", §7, §11. Prior: rev 298 — **1.4 (188) expired in App Store Connect** (wilkins: "188 has been expired"), so no iPad can install the build that closes at launch on iOS 27; TestFlight's current build is 1.4 (189). §2 and §6 "Build 189" → "The release". Prior: rev 297 — **1.4 (189) opens on wilkins' iPad** (wilkins: "It opens"), on iOS 27, where 1.4 (188) closed at launch: the UIScene fix confirmed on the device. §2 and §6 "Build 189". Prior: rev 296 — **build 189 on TestFlight as 1.4 (189)** (wilkins: "Uploaded to TestFlight"): archive `App 12-16-26, 1.28 PM.xcarchive` created 21:28:26Z, "Uploaded to Apple" 21:31:12Z, no errors and no warnings, `uploadedBuildNumber` 189 (the number matches); its page, Finger Lakes copy and `sw.js` byte-identical to `5f7381a`; its `Info.plist` carries the scene manifest (`App.SceneDelegate`, Main; no `UIMainStoryboardFile`); built with Xcode 27.3 / the iOS 27.3 SDK. Not yet confirmed on wilkins' iPad; expiring 1.4 (188) is wilkins'. §2, §6 "Build 189" → "The release", §8 "Versioning". Prior: rev 295 — **build 189 released; the TestFlight archive is wilkins' next step** (wilkins: "Release 189"): `ios-testflight-scaffold` pushed `00658bd..5f7381a` 21:27:27Z; **web = b189 live** (`ac86920`, `main` `66d83b3..ac86920` 21:28:04Z; Azure and GitHub Pages byte-identical by 21:29:56Z); bundle synced and checked identical (b189, scene manifest in); Xcode 27.3 opened on `loto-scene-189` after the 188 project was closed in it. §2, §6 "Build 189" → "The release", §8 "Versioning". Prior: rev 294 — **build 189: the app adopts the UIScene life cycle** (wilkins: "The app (188) now crashes when opening on my ipad"; "Build it as 189"): 1.4 (188), the first Xcode 27.3 archive, closed at launch on iOS 27 ("Application failed to launch: UIScene life cycle is required for apps built with this SDK"). `Info.plist` gets a scene manifest and `AppDelegate.swift` a `SceneDelegate` that passes opened URLs and activities to Capacitor; T548; suite 557 / 557 web, native-mock and inside the app on the iOS 27.3 and iOS 26.5 Simulators; committed `f7a2109` on `scene-189`, **not released**. §2, §6 "Build 189", §8, §11. Prior: rev 293 — **build 188 on TestFlight as 1.4 (188), the first upload from Xcode 27.3** (wilkins: "Uploaded to TestFlight"): archive `App 12-16-26, 12.09 PM.xcarchive` created 20:09:44Z, "Uploaded to Apple" 20:11:18Z, no errors and **no warnings** (iOS 27.3 SDK, Xcode 27.3 build 27C47 — warning 90725 is gone), `uploadedBuildNumber` 188; its page, Finger Lakes copy and `sw.js` byte-identical to `60a9510`. Before the archive, Xcode 27.3's license was accepted and an unsigned Release build for a generic iOS device succeeded. §2, §8 "Versioning" and §6 "Build 188" → "The release". Prior: rev 292 — **build 188 released on the web; TestFlight waits for Xcode 27** (wilkins: "Release 188"): `ios-testflight-scaffold` pushed `dc0acc7..60a9510` 18:43:24Z, bundle synced and checked identical; **web = b188 live** (`66d83b3`, `main` `3b36729..66d83b3` 18:44:37Z, both deploy jobs green, Azure and GitHub Pages byte-identical by 18:46:26Z). Xcode 26.6 does not launch on macOS 27.3 (LaunchServices -10664; `npm run open` handed the project to VS Code); wilkins is installing Xcode 27.3 from the App Store. §2 and §6 "Build 188" → "The release" (rev 292's note also named §8, which it did not edit). Prior: rev 291 — **build 188: the transformer's "Photograph each breaker" list asks for each breaker's mark** (wilkins: "it doesnt ask to mark the arrows in the photos after, i have to do that manually"): the marker opens over the list after each feed photo, and the list shows "Taken, marked" or a Mark button. Built in worktree `loto-xfmr-mark-188`, committed `b778ab3`; **not pushed, not released**. §2 build 188 line, §6 "Build 188" and "Build 184", §11. Prior: rev 290 — **doc edits written 2026-11-03 but never committed, added** (found in the main clone while bringing it level with GitHub; wilkins: "Add them"): §5.4c's build 81 rule (the Gauge / Drain / None line keys off the energy source, `isWaterFamilySource`, not the device) and its `v7.0 · b<build>` header marker; new §5.4d (light theme default, manual Dark theme toggle, build 82) and §5.4e (equipment-name auto-fill survives WebView restores, build 80), both checked against the build 187 code; build 108's "The release" in the history file; README's Styling line. Prior: rev 289 — **older history moved to [`ARCHITECTURE_history_2026.md`](ARCHITECTURE_history_2026.md)** (wilkins: "Move the older change log entries to somewhere else"): the revision log before rev 288, the channel table's builds before 186, and §6's sections for builds 92–175, verbatim; §6 keeps a one-line index of the moved builds. Nothing else rewritten, except §2's stale "wilkins' iPad is on **156**" (now 187). Prior: rev 288 — **build 187 on TestFlight as 1.4 (187)**: archived 02:54:09Z (2026-12-16), uploaded 03:01:54Z, `uploadedBuildNumber` 187, installed on wilkins' iPad. §2 and §6 "Build 187" → "The release". Earlier revisions: the history file.)

**Repo:** [github.com/whittw1/loto-info-sheet](https://github.com/whittw1/loto-info-sheet)
**Prior standalone doc:** `LOTO_Integration_Architecture.md` in `~/Desktop/Claude Apps/LOTO Information Sheet App/` (April 2026, pre-iOS work — kept for reference, superseded by this file).

---

## 1. What this app is

A **single-page HTML+JS Progressive Web App** used on iPads / mobile devices in the field to capture LOTO (Lockout/Tagout) equipment data — energy sources, verification methods, isolation devices, photos, and annotated overhead diagrams — one equipment entry at a time.

The app has **no backend, no database, and no user accounts** of its own. Everything runs client-side in the browser (or in a Capacitor WebView on iOS). Entry data lives in `IndexedDB` + `localStorage`; full-resolution photos live on the **native filesystem** on iOS (with IndexedDB/localStorage as fallbacks — see §6) until the user exports. The one exception is optional: since build 101 the **SharePoint live backup** (§6 "Build 101") sends copies, after a Microsoft sign-in, to four small functions on the same Azure site — nothing on the device ever depends on them.

The exported ZIP / JSON is the interop surface: downstream systems (see [`loto-web`](../loto-web) — the procedure generator) ingest via those files.

---

## 2. Live URLs and distribution channels

| Channel | URL / Location | Status | Notes |
|---|---|---|---|
| **Azure Static Web Apps (primary web)** | `https://delightful-bay-02569820f.7.azurestaticapps.net/` | Auto-deploys on push to `main` | Proper cache headers on `sw.js` / manifest / HTML — fixes SW-update propagation issue |
| **GitHub Pages (legacy web)** | `https://whittw1.github.io/loto-info-sheet/` | Kept alive for legacy PWA installs | Same content as Azure; different origin means different storage bucket |
| **iOS / TestFlight** | `com.hgsengineering.lotofieldcollector` | Distributed via TestFlight, wrapped by Capacitor 8 | Vision-framework OCR, native share-sheet exports |
| **FL alias URL** | `.../FingerLakes_Information_Sheet.html` | Byte-identical duplicate of `index.html` | Historical URL preserved for legacy bookmarks |

Both HTML files must be updated in lockstep — `FingerLakes_Information_Sheet.html` is `cp`'d from `index.html` on every commit.

**The SharePoint backup API (build 101)** — `/api/upload`, `/api/upload-session`,
`/api/device-token`, `/api/device-pass` — lives only on the Azure address (the
Static Web App's managed functions, `api/`), with `backup-link.html` (the iPad's
sign-in page). The iPad app calls it there (`BACKUP_HOST`); the web app calls its
own origin, so the backup works on the Azure address and not on the GitHub Pages
copy. It writes into one SharePoint site only; its settings live in Azure (§6
"Build 101", `api/README.md`).

### Which build each channel carries (updated 2026-12-18, build 195)

| Channel | Source branch | Build | Photo-safety status |
|---|---|---|---|
| iOS / TestFlight | `ios-testflight-scaffold` | **195** (with 194) — pushed 2026-12-18 21:07:54Z (`f6a9f46..6c6da1b`, cache v7.189; Square D plate reader + a link to one valve of a row of several — §6 "Build 194", "Build 195"), bundle synced and checked identical, Xcode 27.3 opened on `loto-valve-link-195`; **on TestFlight as 1.4 (195)**: "Uploaded to Apple" 21:09:38Z, no errors or warnings, `uploadedBuildNumber` 195. Builds 191–193 went the same way (§6). Before them: pushed 2026-12-17 14:13:50Z (`cc0bf6c..610fafd`, cache v7.184; drawing registers — §6 "Build 190"), bundle synced and checked identical, Xcode 27.3 opened on `loto-registers-190`; **on TestFlight as 1.4 (190)**: archive `App 12-17-26, 6.18 AM.xcarchive` created 14:18:44Z, prepared 14:18:57Z, "Uploaded to Apple" 14:20:14Z, no errors and no warnings (`DTSDKName` iphoneos27.3, `DTXcodeBuild` 27C47), `uploadedBuildNumber` 190 (the number matches); its page, Finger Lakes copy and `sw.js` byte-identical to `610fafd`, no test-harness lines; its `Info.plist` names `App.SceneDelegate` and Main with no `UIMainStoryboardFile`; **installed on wilkins' iPad** 2026-12-17, both Palo Alto registers imported (wilkins: "Installed on my iPad, imported both registers"). Before it, **189** — pushed 2026-12-16 21:27:27Z (`00658bd..5f7381a`, cache v7.183; the UIScene life cycle — §6 "Build 189"), bundle synced and checked identical, Xcode 27.3 opened on `loto-scene-189`; **on TestFlight as 1.4 (189)**: archive `App 12-16-26, 1.28 PM.xcarchive` created 21:28:26Z, "Uploaded to Apple" 21:31:12Z, no errors and no warnings, `uploadedBuildNumber` 189 (the number matches); its page, Finger Lakes copy and `sw.js` byte-identical to `5f7381a`; its `Info.plist` carries the scene manifest (`App.SceneDelegate`, Main; no `UIMainStoryboardFile`); **opens on wilkins' iPad** (wilkins: "It opens"). It replaces 1.4 (188), which closes at launch on iOS 27 and is expired in TestFlight since 2026-12-16 (wilkins: "188 has been expired"). Before it, **188** — pushed 2026-12-16 18:43:24Z (`dc0acc7..60a9510`, cache v7.182; the transformer's photo list asks for each breaker's mark — §6 "Build 188"), bundle synced and checked identical; **on TestFlight as 1.4 (188)**, the first archive from Xcode 27.3 (iOS 27.3 SDK; Xcode 26.6 does not run on macOS 27.3): archive `App 12-16-26, 12.09 PM.xcarchive` created 20:09:44Z, "Uploaded to Apple" 20:11:18Z, no errors and no warnings, `uploadedBuildNumber` 188 (the number matches); its page, Finger Lakes copy and `sw.js` byte-identical to `60a9510`; **it closes at launch on iOS 27** (wilkins' iPad, 2026-12-16: no scene life cycle; fixed in 189). Before it, **187** — pushed 2026-12-15 PST (2026-12-16 02:53Z; `84420b6..1373e60`, cache v7.181; a Breaker's Location starts on Panel — §6 "Build 187"), bundle synced 02:53:50Z and checked (b187; `node_modules` copied from the main clone), Xcode opened on `loto-breaker-panel-187`; **on TestFlight as 1.4 (187)**: archive `App 12-15-26, 6.54 PM.xcarchive` created 2026-12-16 02:54:09Z, "Uploaded with warnings" 03:01:54Z, no errors, only the iOS 26.5 SDK warning (90725), `uploadedBuildNumber` 187 (the number matches); its page, Finger Lakes copy and `sw.js` byte-identical to the build; installed on wilkins' iPad (wilkins: "Uploaded to TestFlight, installed on my iPad"). Before it, **186** — pushed 2026-12-15 (`0f1b7e9..e75a1e1`, cache v7.180; a drive's feeder questions follow the facility — §6 "Build 186"), bundle synced and checked (b186, v7.180; `node_modules` copied from the main clone), Xcode opened on `loto-vfd-feeder-186`; **on TestFlight as 1.4 (186)**: archive `App 12-15-26, 7.24 AM.xcarchive` created 15:24:42Z, uploaded 15:25:57Z (`uploadedBuildNumber` 186, the number matches); its page and `sw.js` byte-identical to the build; installed on wilkins' iPad (wilkins: "Uploaded to TestFlight, it has been installed on my ipad"). Older builds: [`ARCHITECTURE_history_2026.md`](ARCHITECTURE_history_2026.md) → "Channel history". | wilkins' iPad took **188** from TestFlight on 2026-12-16 and it closed at launch (iOS 27; wilkins: "The app (188) now crashes when opening on my ipad"). Since 2026-12-17 it is on **190** from TestFlight, with both Palo Alto drawing registers imported (wilkins: "Installed on my iPad, imported both registers"); before that **189** (2026-12-16), which opened (wilkins: "It opens"); **never delete the app** (that erases units and photos not yet exported). Before 188 it was on **187** (installed from TestFlight 2026-12-16). For an iPad still on an old build, the upgrade chain installs b88 → b90 → 102 over each other (all intact). Installing 100 over 90 is exactly the path the upgrade chain (`tests/fuzz/upgrade/`, b88 → b90 → 100 installed over each other on a Simulator) verified: every unit and every photo byte intact, the June numeric-id photos readable again ("✓ N photos safe"), the June units flagged "⚠ export again (photos)" until one export by this build ships them. **Export before deleting anything.** |
| Azure SWA + GitHub Pages (web) | `main` | **195** — promoted 2026-12-18 (`ce5da9b`, cache v7.189; `main` `c0793bb..ce5da9b` pushed 21:08:34Z; both deploy jobs green; Azure and GitHub Pages identical by 21:10:06Z). Builds 191–193 promoted the same way (§6). Before them, **190** — promoted 2026-12-17 (`82238db`, cache v7.184; `main` `ac86920..82238db` pushed 14:14:00Z; both deploy jobs green; Azure and GitHub Pages identical by 14:16:21Z). Before it, **189** — promoted 2026-12-16 (`ac86920`, cache v7.183; `main` `66d83b3..ac86920` pushed 21:28:04Z; both deploy jobs green; Azure and GitHub Pages identical by 21:29:56Z; the web page is unchanged but for the build number — the fix is native). Before it, **188** — promoted 2026-12-16 (`66d83b3`, cache v7.182; `main` `3b36729..66d83b3` pushed 18:44:37Z; both deploy jobs green; Azure and GitHub Pages identical by 18:46:26Z). Before it, **187** — promoted 2026-12-15 PST (`3b36729`, cache v7.181; `main` `431ed4f..3b36729`; Azure and GitHub Pages served the page, the Finger Lakes copy and `sw.js` byte-identical to the build by 2026-12-16 02:55Z). Before it, **186** — promoted 2026-12-15 (`431ed4f`, cache v7.180; `main` `a22a40c..431ed4f`; Azure and GitHub Pages identical by 15:25:37Z). Older builds: [`ARCHITECTURE_history_2026.md`](ARCHITECTURE_history_2026.md) → "Channel history". | Same code; web-only fixes that matter there: the tab claim (one tab writes; the other pauses — and, since 96, a build-94 tab still open during a deploy pauses too; since 99 its final autosave is read back, and since 100 a change made right after opening is kept); a launch waits on the Web Lock of a tab still writing photos, with **Open anyway** after 10 s (99) — §6 "Tabs (web only)"; and the offline export (verified with the server killed after the service worker precached). |

**Build 145** (an Exhaust Fan's Biohazard question with wilkins' approved cautions; the saved list by facility; the
AHU source list's jump to the bottom; its xhigh code review) — committed 2026-11-02 on branch `biohazard-145` (worktree
`loto-bio-145`, `6e7bacf` … `6be453e`); **released inside build 146** on 2026-11-02 (wilkins: "Wait, release with
146"). loto-web's side is live since 2026-11-03 02:22Z (§6 "Build 145").

**Build 146** (a state per valve on one source: Valve State "Mixed" and Lock Open per valve; loto-web reads it since
2026-11-03 03:00:12Z) — built on `per-valve-state-146` on top of build 145 and **released 2026-11-02 with it**:
pushed `793cd2e..87a85d6`, **uploaded to TestFlight as 1.4 (146)**, and the web promoted (`ccb39bf`, live 2026-11-03
03:16Z) (§6 "Build 146" → "The release").

**Build 147** (a bypass drive's verification: the Drive/Off/Bypass switch and the keypad) — committed 2026-11-02 on
branch `bypass-147` (worktree `loto-bypass-147`, `4a28427`); loto-web's half went live 2026-11-03 13:14:37Z, and
build 147 was **released with build 148** on 2026-11-03 (§6 "Build 148" → "The release").

**Build 148** (an AHU's drives together: one VFD line of Quantity 2; "×2" on a closed card) — committed 2026-11-03 on branch
`drives-together-148` (worktree `loto-drives-148`, `9b7d4aa`) on top of build 147, and **released with 147 the same
day**: pushed `e9e6472..15c638b`, **uploaded to TestFlight as 1.4 (148)**, and the web promoted (`f823f9b`, live
2026-11-03 13:48Z). No loto-web change (§6 "Build 148" → "The release").

**Build 149** (steam at the site's own pressure: "Change steam pressure" in a steam row's More menu, the number in
the name, "MPS 30 PSI") — committed 2026-11-03 on branch `steam-psi-149` (worktree `loto-steam-149`, `65b9712` +
review fixes `4915279`, then MPS 50 refused `82d893c`) on top of rev 156; **released 2026-11-03**: pushed
`430f85e..fdeb792`, archived and uploaded to TestFlight by wilkins, and the web promoted (`67b029f`, live 14:42Z). loto-web's side (a stated
pressure keeps its own site override) is live since 2026-11-03 14:27:59Z (§6 "Build 149" → "loto-web").

**Build 153** (an ATS's two feeds as Location Panel + Panel ID; Emergency / Normal side tags on its first two
Electrical rows) — committed 2026-11-04 on branch `ats-panel-153` (worktree `loto-ats-153`, `fbccc4b`) on top of rev
171 (`4afb0c2`); **released 2026-11-04**: pushed `4afb0c2..fbccc4b`, uploaded to TestFlight as 1.4 (153), web = b153 live (`fdd2201`); no
loto-web change (§6 "Build 153").

**Build 154** (quick picks: the card's four long lists as one-tap chips, "+ <source>" chips on Add Energy Source, one
card open at a time) — committed 2026-11-05 on branch `quick-picks-154` (worktree `loto-chips-154`, `31d642b` + review
fixes `8bf3d47`) on top of rev 174 (`a1c5475`); **released 2026-11-05**: pushed `a1c5475..c32a0d2`, bundle synced, Xcode
opened; **uploaded to TestFlight as 1.4 (154)** ("Uploaded to Apple" 2026-11-05 13:22:17Z); **web = b154 live** (`ec79a82`,
13:24:14Z); no loto-web change (§6 "Build 154").

**Build 155** (the template's own lines on the Add row; "+ Other…" is the whole Energy Source list) — committed
2026-11-05 on branch `quick-add-155` (worktree `loto-add-155`) on top of rev 177 (`e4b9b86`); **released 2026-11-05**:
pushed `e4b9b86..7f34a63`, bundle synced, Xcode opened; **uploaded to TestFlight as 1.4 (155)** ("Uploaded to Apple"
2026-11-05 13:53:21Z); **web = b155 live** (`58f0312`, 13:55:22Z); no loto-web change (§6 "Build 155").

**Build 156** (the Main Photo's arrow at this unit; the Dock Leveler type and template; a chip checked at once in every
list) — committed 2026-11-05 on branch `arrow-dock-156` (worktree `loto-arrow-156`, `3bc68a0` + `cc97d73` + `583b7b9`)
on top of rev 180 (`f2d68a9`); **pushed 2026-11-05** `f2d68a9..583b7b9`, bundle synced; **uploaded to TestFlight as 1.4
(156)** ("Uploaded to Apple" 18:42:47Z); **web = b156 live** (`53b2b60`, 18:59:47Z). loto-web's Dock Leveler procedure is live since 18:29:29Z and
its import of the arrow since 18:49:01Z (§6 "Build 156").

**Build 157** (the Condenser Water Pump type and template; a Cooling Tower's condenser water checked "Visual") —
committed 2026-11-05 on branch `condenser-pump-157` (worktree `loto-cwp-157`, `d98f7bd` + `64afbc0` + `d7a4907`) on top of rev 183
(`1c1f8f3`). Its template key is agreed with loto-web's chat, whose Condenser Water Pump
template is **live since 2026-11-06 03:00:40Z**; the tower rows need no loto-web change. **Pushed 2026-11-06**
(`1c1f8f3..f580fa9`), bundle synced; **uploaded to TestFlight as 1.4 (157)** ("Uploaded to Apple" 2026-11-06
03:10:51Z); **web = b157 live** (`d7810c2`, 03:10:29Z)
(§6 "Build 157" → "The release").

**Build 158** (the Export asks "Same name, same room" before two units under one Equipment ID/Name in one room go out;
SAME NAME on the saved list) — built 2026-11-05 on branch `dup-id-check-158` (worktree `loto-dupe-158`) on top of rev 187
(`e22a01a`, code `3db5e3d`); **pushed 2026-11-06** (`e22a01a..3db5e3d`), bundle synced; **uploaded to TestFlight as 1.4 (158)** ("Uploaded to Apple" 2026-11-06 03:56:47Z); **web = b158 live** (`ec4ebbe`, 03:50:23Z). No export-format change, so no loto-web change (§6 "Build 158" → "The release").

**Build 159** (the Feedwater Pump's own rows — Electrical / Disconnect, Feedwater In and a new Feedwater Out on Gate
Valves — and its Boiler Plant shop, for loto-web's new Feedwater Pump template) — committed 2026-11-06 on branch
`feedwater-pump-159` (worktree `loto-fwp-159`, `6ed501d` + review fixes `6bbe342`) on top of rev 192 (`21598c1`).
loto-web's Feedwater Pump template went live first (2026-11-06 17:47:21Z). **Pushed 2026-11-06** (`21598c1..6bbe342`),
bundle synced; **uploaded to TestFlight as 1.4 (159)** ("Uploaded to Apple" 2026-11-06 17:57:04Z); **web = b159 live**
(`45eb8dc`, 19:05:15Z) (§6 "Build 159" → "The release").

**Build 160** (Location's Custom… is always a chip, beside More…) — committed 2026-11-06 on branch
`location-custom-160` (worktree `loto-custom-160`), rebased onto rev 195 as `822d511`. **Pushed 2026-11-06**
(`0bf11b3..822d511`), bundle synced; **uploaded to TestFlight as 1.4 (160)** ("Uploaded to Apple" 2026-11-06 19:19:24Z);
**web = b160 live** (`a85deb0`, 19:25:04Z) (§6 "Build 160" → "The release").

**Build 161** (Chemical In / Chemical Out offer the verification "Visual") — committed 2026-11-06 on branch
`chemical-visual-161` (worktree `loto-chem-161`, `90d08f4`) on top of rev 197 (`2c4b8f3`). **Pushed 2026-11-06**
(`2c4b8f3..90d08f4`), bundle synced, Xcode opened for wilkins' archive; **uploaded to TestFlight as 1.4 (161)** ("Uploaded to Apple" 2026-11-06
21:48:18Z); **web = b161 live** (`e6f7ba4`, 23:26:19Z). No
loto-web change (§6 "Build 161" → "The release").

**Build 162** (a new Chemical In / Chemical Out row starts on "Visual") — committed 2026-11-06 on branch
`chemical-default-162` (worktree `loto-chem-161`, `f540bbf` + `6163c42`; also condenser water's Visual as a chip beside
the simplified checks) on top of rev 202 (`ef16889`). **Pushed 2026-11-06** (`ef16889..6163c42`), bundle synced,
Xcode opened for wilkins' archive; **uploaded to TestFlight as 1.4 (162)** ("Uploaded to Apple" 2026-11-07 04:59:50Z);
**web = b162 live** (`ced7a1c`, 2026-11-07 05:02:58Z). No loto-web change (§6 "Build 162" → "The release").

**Build 163** (a link carries the target's existing LOTO tag into the units the tech left unchecked) — committed
2026-11-10 on branch `linked-tag-163` (worktree `loto-linktag-163`) on top of `9e227c8`; also Discard and Delete keep the
building and room, and the xhigh review's 13 fixes. **Pushed 2026-11-10** (`9e227c8..51be7e5`), bundle synced, Xcode opened;
**uploaded to TestFlight as 1.4 (163)** ("Uploaded to Apple" 16:43:32Z); **web = b163 live** (`4fcca1e`, 16:43:14Z). No loto-web change (§6
"Build 163" → "The release").

**Build 166** (a pressure & temperature typed per source on HHW / CHW / DHW / DW rows, a pressure on Compressed Air;
sheet column 24 "Magnitude") — built 2026-11-11 in worktree `loto-magnitude-166` on branch `magnitude-166`, on top of
rev 222 (`7f30931`); **uncommitted and NOT released**. loto-web's column-24 importer is live since 2026-11-11 18:07Z and
the round trip passed. wilkins chose to hold build 166 and **release it with build 167** ("Wait for 167") (§6 "Build 166").

**Build 169** (the Large Steam Boiler) — built 2026-11-12 in worktree `loto-fuel-168` on top of build 168; loto-web's half
(spec rev 2 L1, L2, L5) live since 2026-11-12 00:22:50Z. **Released with 168 on 2026-11-12** (wilkins: "Release both"):
- pushed `4b90f4b..3e53fdf` (168 `baf0ad9`, 169 `3e53fdf`);
- bundle synced and checked identical, Xcode opened for the archive (TestFlight 1.4 (169));
- **web = b169 live** (`00c12b2`, 00:49:42Z) (§6 "Build 169" → "The release").

**Build 168** (the Fuel Oil Pump, UPS and Steam Sterilizer types and templates) — built 2026-11-11 in worktree `loto-fuel-168` on branch
`fuel-oil-pump-168`, on top of rev 228 (`4b90f4b`). loto-web's Fuel Oil Pump template is live since 2026-11-11 23:32:51Z.
**Released inside build 169** on 2026-11-12, as commit `baf0ad9` (§6 "Build 169" → "The release").

**Build 167** (a row's device in another room: More → "In another room…", sheet column 25 "Device Room") — built
2026-11-11 in the same worktree on top of build 166. **Released with 166 on 2026-11-11** (wilkins: "Release both"):
- pushed `7f30931..15677cd` (166 `d3a5e69`, 167 `15677cd`);
- bundle synced and checked identical, Xcode opened for wilkins' archive (TestFlight 1.4 (167));
- **web = b167 live** (`ee49b6d`, 19:10:57Z);
- loto-web's two importers live since 18:07Z and 18:46Z (§6 "Build 167" → "The release").

**Build 173** (the drain question on steam / water / air valves follows the facility: off by default at Marion and
Kansas City, loto-web's Simplified drain language sites) — committed 2026-11-23 on branch `drain-sites-173` (worktree
`loto-drain-173`) on top of rev 246 (`e8b3bc6`); **released inside build 174 on 2026-11-24** (wilkins: "Rebase 174 onto 173 and
release them together"); no loto-web change (§6 "Build 173").

**Build 174** (Tied To names several pieces of equipment: "+ Add another" boxes, one "a; b" `tiedToName`) — built
2026-11-23 in worktree `loto-tied-names-174` on branch `tied-names-174`, rebased onto build 173 to be released
with it. **Released 2026-11-24 with 173**: loto-web's half LIVE 00:48:44Z first; pushed `e8b3bc6..d0c8f9a`, Xcode opened
for the archive; **web = b174 live** (`b4eba54`, 00:51:13Z) (§6 "Build 174" → "The release").

**Build 175** ("AHU - Steam, CHW, HHW" retired; AHU - Steam covers every steam AHU) — built 2026-11-24 in worktree
`loto-ahu-175` on branch `ahu-steam-175` from `8dd2c99` (rev 250), with the AHU - Steam prompt hint. **Released
2026-11-24**: pushed `8dd2c99..5c2c61a`, on TestFlight as 1.4 (175) (10:09:08Z); **web = b175 live** (`5d7ae93`, 10:05:40Z);
loto-web's merge was its own push and reads both names (§6 "Build 175" → "The release").

**Build 177** ("About this chiller": one sheet after a chiller's voltage — its drive, a separate capacitor bank, water-
or air-cooled, its own pumps; the pumps next after Save & New and on the Saved list) — built 2026-11-26 in worktree
`loto-chiller-177` on branch `chiller-sheet-177` from `12d00ba` (rev 258), wilkins' Option B of the chiller prompts
mockup; no loto-web change needed. **Released 2026-11-26 inside build 178** (wilkins: "One release"; §6 "Build 177").

**Build 178** ("About this pump" on a Heating HW Pump, "About this heat exchanger" on a Heat Exchanger - Steam, and One
system → the "HHW System - Steam" template; build 177's sheet, Tied To and pumps-next code made one for all) — built
2026-11-26 in worktree `loto-hhw-178` on branch `hhw-sheet-178` from build 177's `1577e5b`. **Released 2026-11-26 with
177**, after loto-web's HHW System - Steam went live (19:28:48Z; its spec rev 2, D14): pushed `12d00ba..9beefe6`, on
TestFlight as 1.4 (178) (19:51:02Z); **web = b178 live** (`65e6ed6`, 19:39:37Z) (§6 "Build 178" → "The release").

**Build 179** (the mapping reference's gaps A1–A6, B2, C4; wilkins' pump / heater / tower / heat exchanger defaults;
chemical Gauge / Visual / Controls) — built 2026-11-26 in worktree `loto-gaps-179` on branch `gaps-defaults-179` from
build 178's `9beefe6`, moved onto rev 262's `d74d992` (the released 177 + 178) the same day; no loto-web change
needed. **Released 2026-11-26** (wilkins: "Commit and release"): pushed `d74d992..e1cba6c`, Xcode opened for TestFlight
1.4 (179); **web = b179 live** (`6cd342d`, 20:24:46Z) (§6 "Build 179" → "The release").

**Build 181** (gaps C3 and C14: a water heater's "- Hot" extras on its water rows only; a typed pressure &
temperature on Condenser Water, Glycol, Energy Recovery, Geothermal, Feedwater, Condensate, fuel, gas and chemical rows
on every unit) — built 2026-11-27 in worktree `loto-c14-181` on branch `c3-c14-181` from rev 265's `f7e5355`. No build
180: TestFlight used that number for build 179. **Released 2026-11-27** after loto-web's importer half went live (§6 "Build 181" → "The release").

**Build 182** (only the tech's answers fold: a Device, Location or Verification the app filled in stays open with its
chip lit) — built 2026-12-09 in worktree `loto-fold-182` on branch `fold-picked-182` from rev 268's `3f1b48c`; no
loto-web change. **Released 2026-12-10** (wilkins: "Yes, release 182"): pushed `3f1b48c..1259484`, **on TestFlight as
1.4 (182)** (00:42:57Z); **web = b182 live** (`48f1d63`, 00:41:53Z) (§6 "Build 182" → "The release").

**Build 183** (the Group 1 equipment sheets: eleven more "About this …" sheets, from the "Equipment prompts mockup"
canvas) — built 2026-12-13 in worktree `loto-group1-183` on branch `group1-sheets-183` from rev 274's `8bb8ed1`;
app-only, no loto-web change. **Released 2026-12-14** (wilkins: "Yes, release 183"): pushed `8bb8ed1..bedcffb`; **web =
b183 live** (`c5d1720`, 01:43:48Z); **on TestFlight as 1.4 (183)** (01:43:40Z) (§6 "Build 183" → "The release").

**Build 184** (a transformer's primary feed asked first and named "Primary Feed: …"; "Photograph each breaker"; Primary V /
Secondary V from the prompts; one "Read the data plate" with Apple Vision on the iPad, offline) — built 2026-12-14 in
worktree `loto-xfmr-184` on branch `xfmr-prompts-184` from rev 277's `561f501`, committed `3282ce0`; app-only. loto-web reads the new
Location as a role since 2026-12-15 04:02:04Z (its own change; §6 "Build 184"). **Released 2026-12-15** (wilkins: "Release 184"): pushed `561f501..368e356`; **web = b184 live** (`7199114`, 03:38:15Z); **on TestFlight as 1.4 (184)** (03:45:04Z) (§6 "Build 184" → "The release").

**Build 185** (Export's Facility Filter: "Whole facility — every date", so a facility exports whatever its dates) — built 2026-12-15 in worktree `loto-export-facility-185` on branch `export-facility-185` from rev 281's `f1ee801`, committed `cbef281`; app-only, no loto-web change. **Released 2026-12-15** (wilkins: "Release 185"): pushed `f1ee801..b24c629`; **web = b185 live** (`a22a40c`, 13:44:43Z); **on TestFlight as 1.4 (185)** (13:45:50Z) (§6 "Build 185" → "The release").

**Build 186** (a drive's feeder questions follow the facility: off at Marion and Palo Alto, where each VFD is surveyed as its own unit and written as its own procedure) — built 2026-12-15 in worktree `loto-vfd-feeder-186` on branch `vfd-feeder-186` from rev 284's `0f1b7e9`, committed `69dbeac` + `e75a1e1`; loto-web's half (Edit Hospital → "Separate VFD procedures") LIVE 15:37Z. **Released 2026-12-15** (wilkins: "Yes, release 186"): pushed `0f1b7e9..e75a1e1`; **web = b186 live** (`431ed4f`, 15:25:37Z); **on TestFlight as 1.4 (186)** (15:25:57Z) (§6 "Build 186" → "The release").

**Build 187** (Device = Breaker starts Location on Panel, the cursor in the Panel ID box) — built 2026-12-15 in worktree `loto-breaker-panel-187` on branch `breaker-panel-187` from rev 286's `84420b6`, committed `1373e60`; app-only, no loto-web change. **Released 2026-12-15** (wilkins: "Release it"): pushed `84420b6..1373e60`; **web = b187 live** (`3b36729`, 2026-12-16 02:55Z); **on TestFlight as 1.4 (187)** (03:01:54Z) (§6 "Build 187" → "The release").

**Build 188** (the transformer's "Photograph each breaker" list asks for each breaker's mark) — built 2026-12-16 in worktree `loto-xfmr-mark-188` on branch `xfmr-mark-188` from rev 290's `dc0acc7`, committed `b778ab3`; app-only, no loto-web change. **Released 2026-12-16** (wilkins: "Release 188"): pushed `dc0acc7..60a9510`; **web = b188 live** (`66d83b3`, 18:46:26Z); **on TestFlight as 1.4 (188)** (20:11:18Z, no warnings — the first upload from Xcode 27.3 and the iOS 27.3 SDK; Xcode 26.6 does not run on macOS 27.3) (§6 "Build 188" → "The release"). **It closes at launch on iOS 27** (no scene life cycle): build 189.

**Build 189** (the UIScene life cycle: iOS 27 stops at launch an app built with the iOS 27 SDK that lacks it, as 1.4 (188) did on wilkins' iPad) — built 2026-12-16 in worktree `loto-scene-189` on branch `scene-189` from rev 293's `00658bd`, committed `f7a2109`; native-only (`Info.plist`, `AppDelegate.swift`) besides the bump, no loto-web change. Suite 557 / 557 web, native-mock and inside the app on the iOS 27.3 and iOS 26.5 Simulators. **Released 2026-12-16** (wilkins: "Release 189"): pushed `00658bd..5f7381a` 21:27:27Z; **web = b189 live** (`ac86920`, `main` `66d83b3..ac86920` 21:28:04Z; Azure and GitHub Pages byte-identical by 21:29:56Z); **on TestFlight as 1.4 (189)** (21:31:12Z, no warnings), and it opens on wilkins' iPad (wilkins: "It opens") (§6 "Build 189" → "The release").

**Build 190** (drawing registers: a facility's transformer and transfer switch shutoff registers from the one-lines — pick, check card, prefilled feed questions, warnings banner) — built 2026-12-16 in worktree `loto-registers-190` on branch `registers-190` from rev 298's `cc0bf6c`, committed `43ba69b` + second-review fixes `7ba0c66`; app-only, no loto-web change. Suite 561 / 561 web and native-mock. **Released 2026-12-17** (wilkins: "Release 190"): pushed `cc0bf6c..610fafd`, web b190 live `82238db`; the TestFlight archive is wilkins' (§6 "Build 190" → "The release").

**Build 192** (the room box tidied, a room known in another building, links and photos — loto-web's Palo Alto pull warnings) — built 2026-12-17 in worktree `loto-room-links-192` on branch `room-links-192` from rev 306's `bdf2293`, committed `b27b65c`; app-only, no loto-web change. Suite 570 / 570 web and native-mock. **Released 2026-12-18** (wilkins: "Release 192"): pushed `bdf2293..4ba957c`, web b192 live `999b8a3`; the TestFlight archive is wilkins' (§6 "Build 192" → "The release").

**Build 193** (rooms per building: the Room box offers the building's rooms, pick or type) — built 2026-12-18 in worktree `loto-room-lists-193` on branch `room-lists-193` from rev 310's `09ac6ca`, committed `b5f4df6`; app-only, no loto-web change. Suite 575 / 575 web and native-mock. **Released 2026-12-18** (wilkins: "Release 193"): pushed `09ac6ca..c0c8469` 16:25:52Z; **web = b193 live** (`c0793bb`, `main` `999b8a3..c0793bb` 16:26:15Z; Azure and GitHub Pages byte-identical by 16:33:42Z); iOS 27.3 Simulator suite 575 / 575; `npm run sync` + `npm run open` (Xcode 27.3) in `loto-room-lists-193` for wilkins' archive; **uploaded to TestFlight as 1.4 (193)** 16:35:23Z, no warnings (§6 "Build 193" → "The release").

**Build 194** (the plate reader on a Square D plate: "RISE: 115 °C" after its label, an unevenly rounded tap table) — built 2026-12-18 in worktree `loto-plate-squared-194` on branch `plate-squared-194` from rev 313's `f6a9f46`, committed `379d146`; app-only. Suite 576 / 576 web and native-mock, iOS 27.3 Simulator 575 / 576 (T445, the timing flake). **Released with build 195** (below).

**Build 195** (a link to one valve of a row of several, not only of an In/Out pair) — built 2026-12-18 in worktree `loto-valve-link-195` on branch `valve-link-195` on top of build 194; **loto-web reads it** (`EnergySource.link_unit`, live since 2026-12-18 21:05Z). Suite 577 / 577 web, native-mock and inside the app on the iOS 27.3 Simulator. **Released 2026-12-18** (wilkins: "Release 194 + 195"): pushed `f6a9f46..6c6da1b` 21:07:54Z; **web = b195 live** (`ce5da9b`, `main` `c0793bb..ce5da9b` 21:08:34Z; Azure and GitHub Pages byte-identical by 21:10:06Z); bundle synced and checked identical, Xcode 27.3 opened on `loto-valve-link-195`; **uploaded to TestFlight as 1.4 (195)** 21:09:38Z, no errors or warnings, `uploadedBuildNumber` 195, its page, Finger Lakes copy and `sw.js` identical to `6c6da1b`. loto-web's half went live first (restart 21:03:08Z, boot 21:05:25Z, `link_unit` in the boot schema; pushed by the LOTO_Web_Hospital_Settings_Mockups chat as live + `valve-link-b195.patch`).

**Build 191** (what's left, the linked unit next, the office's list of drawing checks — build 190's three deferred pieces) — built 2026-12-17 in worktree `loto-registers-191` on branch `registers-191` from rev 302's `396477e`, committed `1e7966c`; app-only, no loto-web change. Suite 565 / 565 web and native-mock. **Released 2026-12-17** (wilkins: "Release 191"): pushed `396477e..fef1198`, web b191 live `0a9a760`; the TestFlight archive is wilkins' (§6 "Build 191" → "The release").

**Build 152** (Energy Recovery Water In/Out / In / Out replaces Glycol ER Water) — committed 2026-11-04 on branch
`energy-recovery-152` (worktree `loto-erw-152`, `8627525` + review fixes `1fab1cb`) on top of rev 166 (`c733b1f`);
**released 2026-11-04**: pushed `c733b1f..77124ab`, uploaded to TestFlight as 1.4 (152), loto-web's half live
14:20:48Z, web = b152 live (`6ccf529`) (§6 "Build 152").

**Build 151** (back where the tech was after a saved unit; the mark screen's checkbox at the top; a link to one valve
of an In/Out pair; the chiller's CHW In / CHW Out; the Battery Charger type) — committed 2026-11-03 on branch
`field-fixes-151` (worktree `loto-fixes-151`, `05b6df1` + review fixes `f8bd238`) on top of rev 162; **released
2026-11-04** with loto-web's half: pushed `5f01021..fc65033`, Xcode opened for wilkins' archive; loto-web's half LIVE
01:53Z; **on TestFlight as 1.4 (151)** (02:03:49Z); **web = b151 live** (`c8b6b52`, 02:05:56Z) (§6 "Build 151" → "The release").

**Build 150** (Cancel edit keeps the location; a Dental Vacuum's pumps on one Electrical line) — committed 2026-11-03
on branch `dental-location-150` (worktree `loto-dental-150`, `428c843`) on top of rev 158; **released 2026-11-03**:
pushed `56f9caa..89f21f9`, **uploaded to TestFlight as 1.4 (150)**, and the web promoted (`aeb5036`, live 18:58Z).
No loto-web change (§6 "Build 150" → "The release").

**Build 144** (medical vacuum: the system's pipeline valve and Hand/Off/Auto switches, "Other power to this pump?",
Union/Flange "Cover", "Template not chosen", a blank exhaust at Save & New) — committed 2026-11-02 as `ea6d505` on
branch `medical-vacuum-144` (worktree `loto-vacuum-144`); **released the same day**: pushed `b5907f7..66c2e02` and
**uploaded to TestFlight as 1.4 (144)**, and the web promoted (`2cb661c`) (§6 "Build 144" → "The release").

**Build 107** (no Kinetic on pumps; fan-named Kinetic; the scoped no-Electrical warning) — released
2026-10-07: `ios-testflight-scaffold` at `92fbd42` archived and uploaded to TestFlight by the user,
and the web promoted the same day (`42473fe`; the app files only).

**Build 106** (one Device ID per unit) — released 2026-10-06: the web promoted
(`01e772f`; the app files only) and `ios-testflight-scaffold` at `eb113af` synced
for archive, then archived and uploaded to TestFlight by the user the same day. **Build 105** was
archived and uploaded the same morning before the sync — it carries build 104's
page (§6 "Build 106"), so skip it.

**Build 104** (the Main Photo warning) — released 2026-10-01: archived and uploaded to
TestFlight by the user (`ios-testflight-scaffold` `0a3575a`), and the web promoted
(`e1fd2ce`; the app files only).

**Builds 95–100** (the reviews of builds 94–99; §6 "Build 95" … "Build 100") — each was promoted to the
web when it was built (2026-09-27 / 28, hashes in §9), but **only build 100 was archived and uploaded to
TestFlight** (by wilkins, 2026-09-28): builds 95–99 were never uploaded, so iPads went from build 94 straight
to build 100 — and, with builds 101 and 102 never archived, on to build 103.

**Build 103** (the backup's buttons only while it is on) — released 2026-09-30: archived
and uploaded to TestFlight by the user (`9d55c75`) — the first upload since build 100, as
neither 101 nor 102 was ever archived — and the web promoted (`e782d71`).

**Build 102** (Panel ID scan; the photo warning; the write-once backup) — released
2026-09-30: `ios-testflight-scaffold` fast-forwarded to `build-102` (`c9df526`) and synced
(the archive and TestFlight upload are the user's; build 101 was never archived, and in
the end neither was 102 — the next upload was build 103), and the web promoted (`7b3d02e`) with the new `api/` (write-once:
from then on no app — build 101 on the web included — can replace a file). The backup
itself works once the one-time admin setup is done (`api/README.md`).

**Build 101** (the SharePoint live backup) — web: promoted 2026-09-29 (`2a2ac46`),
the API functions live on the Azure address (answering "not set up yet" until
the settings exist); iOS: `ios-testflight-scaffold` at `784c8c6`, synced — never
archived (superseded by build 102). The backup works once the one-time
admin setup (`api/README.md`, Static Web App `loto-field-collector`, resource
group `rg-fs-tools`) is done; until then it stays off and the app is build 100's.

**The web build is used in the field** — Bath VAMC (April 2026) was collected entirely on it — so a crew may be on either channel. Treat the two as one release: never leave `main` behind a photo-safety fix. To check what a channel carries: `git show origin/main:index.html | grep -o 'b[0-9]*</span>'`, or read the header on the device.

---

## 3. Repository layout

```
loto-info-sheet/                              (the GitHub repo)
├── index.html                                (~19,300 lines at build 145 — the whole app)
├── FingerLakes_Information_Sheet.html        (byte-identical mirror of index.html)
├── sw.js                                     (service worker — network-first cache)
├── manifest.json                             (PWA manifest, main)
├── manifest_fl.json                          (PWA manifest, FL alias)
├── vendor/                                   (build 93: JSZip 3.10.1 + ExcelJS 4.4.0, bundled — exports work offline and in
│                                              the iOS app, which has no service worker; promoted to `main` with the app)
├── staticwebapp.config.json                  (Azure SWA cache headers + SPA fallback; build 101: /api/device-token for signed-in
│                                              visitors only, the API's Node 20 runtime, 401 stays 401)
├── backup-link.html                          (build 101: the iPad's Microsoft sign-in for the backup — hands a one-time code back to the app)
├── api/                                      (build 101: the SharePoint live-backup functions — Azure Functions, the SWA's managed API)
│   ├── README.md                             (what they do + the ONE-TIME ADMIN SETUP: SharePoint site, app registration, settings)
│   ├── upload/ · upload-session/             (write one file, verified / start a large upload)
│   ├── device-token/ · device-pass/          (the iPad's sign-in: one-time code → device pass, OAuth PKCE)
│   └── shared/graph.js · shared/qxh.js       (Graph, safe paths, who is asking, the pass / QuickXorHash)
├── package.json                              (Capacitor deps + build/sync/open scripts; build 109: `build` runs tools/gen-app-lists.js first)
├── app-lists.json                            (build 109: the app's lists — types, type → template map, templates, sources, devices, verification
│                                              codes, locations, hospitals — that loto-web checks its own against; generated, never hand-edited)
├── tools/gen-app-lists.js                    (build 109: writes app-lists.json from index.html; `--check` exits 1 when it is stale)
├── capacitor.config.json                     (App ID, name, webDir)
├── README.md                                 (user-facing features)
├── ARCHITECTURE.md                           (this document)
├── TODO.md                                   (deferred work)
├── IOS_RELEASE_SETUP.md                      (fastlane + GitHub Action prereqs)
├── tests/
│   ├── photo-regression.js                   (regression suite, 535 results (T1–T448, T450–T526) at build 182 — runs in a browser or inside the app on a Simulator — §6)
│   ├── contract/                             (build 122: the contract with loto-web — make_lotoweb_rules.py asks loto-web's own functions about
│   │                                          367 cases at build 172 (since build 146 with valve_state.parse_cell's col 11 / col 15 cases; since build 149 the typed steam names through _energy_source_mapping; since build 166 the Mapping Sheet magnitude of the 15 water / air names the app's box starts at; since build 170 drive_isolation.upstream_drive_kind and needs_feeder; since build 171 drive_isolation.is_drive_breaker; since build 172 each Exhaust Fan biohazard class's two Section 2 CAUTIONs from bio_control_library.FAN_PROCEDURE_TEXT) and writes lotoweb-rules.json; T290 asserts the app agrees. A fixture written before loto-web's half is live carries `_provisional`, which T290 shows but does not fail on; regenerate it plainly before a release. Re-run it when loto-web's rules
│   │                                          change: `LOTO_WEB=../loto-web python3 tests/contract/make_lotoweb_rules.py`.
│   │                                          check_sheet_blocks.py (more than 10 sources, F5): loto-web's own block reader on an export ZIP,
│   │                                          every block against entries.json; since build 166 also column 24 "Magnitude", and since build 167 column 25 "Device Room", through loto-web's labeled_source_value —
│   │                                          `LOTO_WEB=../loto-web python3 tests/contract/check_sheet_blocks.py <zip>`)
│   ├── sim-harness.js                        (loads the suite into a throwaway SIMULATOR build; inert without its trigger file)
│   ├── run-sim-suite.sh                      (one command: sync → throwaway ios/ copy + harness → fresh install on "LOTO Test iPad" → run → report)
│   ├── fuzz-harness.js                       (random-action fuzzer with data-safety oracles — build 94 review, §6; refuses real data)
│   ├── sim-fuzz-harness.js                   (runs the fuzzer inside a throwaway Simulator build; inert without its trigger file)
│   ├── sim-backup-harness.js                 (build 101: the backup's native path inside a throwaway Simulator build; inert without its trigger file)
│   ├── api/api.test.js                       (build 101: the api/ functions with Graph faked — `node tests/api/api.test.js`)
│   ├── fuzz/                                 (the execution-based review kit — README: headless driver (one seed per run; a crashed
│   │                                          page is reported, not hung), suite runner, loto-web differential, Simulator fuzz,
│   │                                          b88→b90→current upgrade chain, offline / two-tab / build-94-tab / phone checks;
│   │                                          build 101: the backup end to end against the real functions, web and Simulator)
│   ├── production_store_scan.py              (read-only quarantine classifier over export bundles)
│   └── production-scan/                      (GITIGNORED — facility-identifying output; never commit)
├── .github/workflows/
│   ├── azure-static-web-apps.yml             (Azure deploy on push to main)
│   └── ios-release.yml                       (tag-triggered fastlane pilot upload)
├── assets/                                   (placeholder icon + splash sources)
│   └── make_icon.py
├── www/                                      (build output — gitignored, source for Capacitor)
└── ios/                                      (Capacitor-generated Xcode project)
    ├── App/
    │   ├── App.xcodeproj/                    (MARKETING_VERSION, CURRENT_PROJECT_VERSION)
    │   ├── App/
    │   │   ├── AppDelegate.swift             (custom TextRecognition Vision plugin lives here)
    │   │   ├── Info.plist                    (camera + photo library usage strings)
    │   │   ├── Assets.xcassets/              (icon set + splash imageset)
    │   │   └── public/                       (synced copy of web assets — the WKWebView root)
    │   ├── Base.lproj/Main.storyboard        (points at LotoBridgeViewController)
    │   ├── Gemfile / fastlane/
    │   │   ├── Fastfile                      (beta lane — bump build + archive + upload)
    │   │   └── Appfile
    │   └── CapApp-SPM/Package.swift          (SwiftPM plugin registrations)
```

> **This repository is public.** Never commit facility-identifying data — scan
> reports, inventories, export bundles, photos. Facility scan output was pushed once
> (commit `1420166`, removed in `d799ede`) and remains in history; `tests/production-scan/`
> is now gitignored for that reason.

---

## 4. Tech stack

| Layer | Choice | Rationale |
|---|---|---|
| **Frontend framework** | None — vanilla HTML / CSS / JS in one file | Single-file simplicity, no build step, easy to reason about, no bundler drama |
| **Storage (photos, native)** | Capacitor Filesystem — `DATA/loto_photos/<dbKey>.jpg` | **Primary full-res photo store on iOS since build 75.** App-container files are NOT subject to WebKit storage eviction (which silently destroyed a day's photos in IndexedDB on 2026-08-04) |
| **Storage (photos, web / fallback)** | `IndexedDB` (`loto_photos_v3`) via a small custom wrapper | Primary on the plain web build; fallback on iOS. localStorage base64 is the last resort only when IDB is unavailable |
| **Storage (metadata)** | `IndexedDB` `metadata` store + `localStorage` (JSON-stringified) | Entry list (`saved_equipment`), form state, photo thumbnails |
| **Offline** | Service worker (`sw.js`) with network-first strategy + explicit `CACHE_NAME` version bump on every deploy | Bumped every change so users don't get stuck on stale HTML |
| **ZIP generation** | JSZip 3.10.1 — bundled, `vendor/jszip-3.10.1.min.js` (build 93; it came from a CDN before, and the iOS app has no service worker) | Client-side ZIP creation for exports |
| **XLSX generation** | ExcelJS 4.4.0 — bundled, `vendor/exceljs-4.4.0.min.js` (build 93) | Per-cell styling (SheetJS community can't do this) |
| **Sketch** | Inline SVG diagrams + HTML5 Canvas overlay with pointer events (Apple Pencil supported via `setPointerCapture`) | 20 pre-drawn equipment diagrams; user draws + drops labels on top |
| **iOS wrapper** | Capacitor 8.3 (WKWebView) | Wraps `index.html` as a native app for TestFlight distribution |
| **iOS OCR** | Custom Capacitor plugin using Apple Vision (`VNRecognizeTextRequest`) | Registered in `AppDelegate.swift`; better English-print accuracy than ML Kit, no external SDK |
| **iOS file share** | `@capacitor/filesystem` + `@capacitor/share` | Native share-sheet — required for iOS since `<a download>` is a no-op in WKWebView |
| **SharePoint backup (optional, build 101)** | Azure Functions (the Static Web App's managed API, Node 20, no npm dependencies) → Microsoft Graph (`Sites.Selected`, app-only); iPad: `CapacitorHttp`, `@capacitor/browser` (the sign-in sheet), `@capacitor/app` (`lotocollector://` return) | No Microsoft credentials on the devices; writes into one SharePoint site only; the iPad's native HTTP has no cross-origin rules |

---

## 5. Data model — the shape of a saved entry

The `savedEquipment[]` array is where everything lives. Each entry is a plain JS object. Below is the exact shape written by `saveAndNew()` — this is what shows up in the **JSON backup export** and is the format a downstream ingester (like `loto-web`) reads.

```typescript
// One equipment entry
interface SavedEntry {
  id: string;                    // crypto.randomUUID() (v4), minted at first save
                                 // via genUuid() — a manual v4 generator is used
                                 // as a fallback on runtimes without
                                 // crypto.randomUUID. STABLE: preserved across
                                 // edits (an edit updates the equipment, it isn't
                                 // a new one) so downstream re-uploads dedupe
                                 // against the same row. Duplicates get a fresh
                                 // id. Old backups may still carry a numeric
                                 // (Date.now()) id — those keep working and are
                                 // preserved on edit; only new entries get UUIDs.
  equipType: string;             // e.g. "Air Handler", "CHW Pump", "ATS"
  equipName: string;             // user-provided; auto-filled from equipType on selection
  lotoId?: string;               // Optional office-inventory LOTO ID
                                 // (e.g. "BATH-AHU-001") — maps to
                                 // loto-web Equipment.loto_id for dedup on
                                 // ingest. Blank string when the user
                                 // hasn't provided one; loto-web ingester
                                 // treats blank as "use UUID instead".
  hospitalCode?: string;         // loto-web Hospital.key (e.g. "Marion",
                                 // "Atlanta - Fort McPherson") the entry was
                                 // captured under. Set from the Settings
                                 // facility picker (localStorage
                                 // `loto_hospital_code`) at save time. Blank
                                 // string when no facility is selected;
                                 // exports fall back to the current setting.
                                 // Maps to loto-web Hospital.key so the
                                 // ingester files equipment under the right
                                 // facility (see §10).
  equipRoom: string;
  equipBuilding: string;         // e.g. "Building A" — see building presets below
  template: string;              // e.g. "AHU - Steam", "Water Heater - Electric"
  tiedTo: string;                // the Tied To choice: "Shut Down" | "Shut Down & LOTO" ("" = none)
  tiedToName: string;            // what to shut down, free text; since build 174 several names with "; "
                                 // between them ("AHU-1; AHU-2"), one per box on the form (§6 "Build 174")
  notes: string;                 // free text; a line starting "NOTE:" / "CAUTION:" prints as a Section 2 band (builds 118, 136)
  unitAnswers?: UnitAnswers;     // the answers for loto-web (build 118, §6 "Build 118")
  sources: EnergySource[];       // 1..N sources (see below)
  photoCount: number;            // convenience — count of photos with a timestamp
  timestamp: string;             // "10:35 AM" — display only
  savedAt: string;               // ISO datetime — used for date filtering / sorting
  photos: PhotosBySlot;          // see photos section
  miscPhotos: MiscPhoto[];       // additional non-slot photos — at most MAX_MISC_PHOTOS (30 since build 137; 10 before)
  sketch: SketchData | null;     // annotated overhead diagram (optional)
  exportedAt?: string;           // ISO datetime of the last completed export that
                                 // included this entry (build 77). Absent = no
                                 // export record on this device. Drives the
                                 // saved-panel export badge + delete guards.
                                 // Survives backup round-trips (normaliseEntry).
  exportId?: string;             // exportId of that export (same UUID as
                                 // manifest.json) — correlates entry ↔ bundle.
}

// One energy source within an equipment entry
interface EnergySource {
  sourceId?: string;             // crypto.randomUUID() (v4), assigned at save
                                 // time via ensureSourceId(). STABLE across
                                 // edits of the parent entry (round-trips through
                                 // the cloned sources); duplicated sources have
                                 // it stripped so they mint fresh ids. Absent on
                                 // sources from pre-UUID backups until re-saved.
                                 // Maps to loto-web EnergySource identity.
  energySource: string;          // e.g. "Electrical 208V", "LPS 10 PSI", "Condensate In"; a steam row's
                                 // typed pressure is in the name: "MPS 30 PSI" (whole 1–300, build 149)
  deviceType: string;            // e.g. "Disconnect", "Gate Valve", "Rotating"
  deviceId: string;              // free-text device identifier (e.g. "Pump 3", "V-201"); with quantity 2+ one tag
                                 // per unit joined by "; " ("3-SF-50; 3-RF-50", unit 1 first) — build 106
  quantity: number;              // 1..8
  location: string;              // e.g. "On Equipment", "Building A / MCC", or a custom string
  verification: string;          // e.g. "Controls", "GaugeOnly - Hot"
  duplicate: "Yes" | "No";       // Yes = photo captured on another source (dedup marker)
  detail: string;                // short free-text label displayed on the sketch (LR, TL, …)
  auto?: boolean;                // true if source was auto-populated by template
  noPhoto?: boolean;             // photo slot hidden for this source
  collapsed?: boolean;           // UI state (source card collapsed)
  linkedTo?: LinkedSourceRef;    // link to another equipment's source (shared valve/breaker)
  drainLocation?: {              // build 118: where the drain for this isolation point is
    where: "On this valve" | "Between this valve and the equipment" | "On the equipment" | "None found";
    text: string;                //   optional detail ("low point of coil return")
  };
  valveState: "normal" | "normally_closed" | "mixed";   // "mixed" (build 146): a state per valve, in unitValveStates
  unitValveStates?: ("normal" | "normally_closed")[];   // build 146: one per unit, unit 1 first; only with "mixed"
  lockOpen?: true;               // build 118: opened and locked open during lockout (rare)
  unitLockOpen?: boolean[];      // build 146: Lock Open per unit, unit 1 first; wins over lockOpen when present
  _customEnergy?: boolean;       // internal — user typed a custom energy source
  _customDevice?: boolean;
  _customLoc?: boolean;
}

// The answers for loto-web (build 118). Blank / absent = not asked. Each goes
// on the Information Sheet under its own label (§7 "Information Sheet XLSX").
interface UnitAnswers {
  shop?: string;                 // DATA.shops, or "Other" + shopOther (typed)
  shopOther?: string;
  changeLater?: string;          // the tech's own note for the office
  uvLights?: "Yes" | "No" | "Can't tell";              // Air Handler
  confinedSpace?: "Yes" | "No";                        // Air Handler: permit-required?
  atsMake?: "ASCO" | "Zenith" | "Other";               // ATS
  atsBackfeed?: string[];                              // ATS: DATA.atsBackfeed picks
  capacitors?: "Yes" | "No" | "Can't tell";            // Chiller
  vacuumExhaust?: "Own valve" | "Check valve only" | "Shared line, no valve" | "Can't see";  // Medical Vacuum Pump
  reliefJoint?: "Yes" | "Cover" | "No";                // Medical Vacuum Pump: union / flange at the inlet (build 144: Cover = the inlet filter's cover opens)
  biohazard?: "None" | "AII/TB" | "Aerosol-generating" | "Lab BSL-2" | "Hazardous drug" | "Can't tell";  // Exhaust Fan template (build 145): DATA.biohazard; a Duplicate starts without it
  otherPower?: "Yes" | "No";     // Medical Vacuum Pump (build 144): the form's only, never on the sheet — the row is the data
  // Builds 177–178, app-only (no sheet column, no loto-web change; §6 "Build 177" / "Build 178"): the "About this
  // chiller / pump / heat exchanger" sheets' answers, flat strings — chillerDrive, chillerCooling, chillerPumps,
  // chillerChwPump, chillerCwPump; hhwFeedsHx, hhwHx, hhwIsolation, hhwOnlyPump, hhwOtherPumps; hxPumps,
  // hxPumpNames, hxIsolation. Their effects land in the rows, Tied To and the change-later note, which are what the
  // sheet and loto-web read.
  // Build 183, app-only in the same way (§6 "Build 183"): the Group 1 sheets' answers — generator: genBatteries,
  // genBatteryV, genCharger, genHeater, genHeaterV, genFuel, genDayTank, genDayTankName; fire pump: fpDriver, fpFeeds,
  // fpJockey, fpJockeyName; jockey pump: jkFire, jkFirePump; mini split: msIndoor, msIndoorV; condensing unit:
  // cuServes, cuEvap, cuEvapV; CHW / condenser water pump: cpServes, cpChiller, cpIsolation, cpOtherPumps; cooling
  // tower: ctFans, ctDrive, ctBasin, ctBasinV, ctServes, ctChiller, ctCwPump; hot water boiler: blPump, blPumpName,
  // blBlower, blBlowerV; feedwater pump: fwServes, fwBoiler, fwOnly; DA tank: daPumps, daPumpNames, daMakeup. The plate
  // heat exchanger uses the steam one's hxPumps / hxPumpNames / hxIsolation; a boiler's own pump carries hhwBoiler.
  // Build 184 (§6 "Build 184"): xfmrPrimaryVAuto, xfmrSecondaryVAuto — the voltage the app put into Primary V /
  // Secondary V from the primary feed / secondary main prompts, kept while the box still holds it (typing over it, or
  // a data plate value filled over it, ends it). A source's role may now also be primaryFeed (Location "Primary Feed: …").
  // Build 190 (§6 "Build 190"): drawingCheck — what was checked against the facility's drawing register ({ kind, tag,
  // building, sheet, set, file, at, lines, warnings: [{ text, checked }], pre, … }); drawingSkipped (the pick skipped,
  // a date); ATS atsTransition ("Open" | "Closed" | "Delayed" | "Look up later") and atsBypass ("Yes" | "No" | "Look up
  // later"). entries.json only — never the sheet.
  refrigerant?: string;          // DATA.refrigerants, or "Other" + refrigerantOther
  refrigerantOther?: string;
  refrigerantPsi?: string;       // high-side design pressure from the data plate
}

interface LinkedSourceRef {     // written by applyLink
  equipName: string;
  equipType: string;
  equipBuilding: string;
  equipRoom: string;
  sourceIndex: number;           // the target's source number, 0-based
  sourceLabel: string;           // "<energy> — <device> — (<deviceId>)" of the target; "… — In valve" / "… — Out valve" for one valve (build 151)
  entryId: string;               // the target unit's id (build 89)
  sourceId: string;              // the target source's id (build 89) — loto-web's ZIP path follows this
  valve?: 'in' | 'out';          // build 151: one valve of an In/Out pair target; absent = the whole source
}

interface PhotosBySlot {
  equip_main?:      PhotoRef;
  equip_dataplate?: PhotoRef;
  equip_ee?:        PhotoRef;
  ["source_" + N]?: PhotoRef;
}
interface PhotoRef {
  dbKey: string;                 // storage key — resolve via loadPhotoBytes():
                                 // filesystem → IndexedDB → localStorage (§6)
  thumbnail: string;             // data-URL preview (embedded in backup JSON)
  timestamp: string;
  fileType?: string;
  shared?: boolean;              // "Shared"/duplicate marker. Build 74's Reuse-a-Photo
                                 // shared one dbKey; since build 83 Reuse and Duplicate
                                 // COPY the bytes to the target's own key and also set
                                 // dupOf. A bare shared:true is a pre-b83 legacy share
                                 // (isRecordedDup() still accepts it).
  dupOf?: { entryId: string|null; dbKey: string|null; label?: string };
                                 // build 83: where a copied photo came from (Reuse /
                                 // Duplicate)
  unsaved?: boolean;             // true when the capture-time save FAILED (build
                                 // 75) — slot shows a red "NOT SAVED" badge
}

interface MiscPhoto {
  dbKey: string;
  thumbnail: string;
  fileType: string;
  timestamp: string;
}

interface SketchData {
  diagramKey: string;            // e.g. "ahu", "pump", "general" — selects the SVG template
  strokes: Stroke[];             // canvas ink layer
  labels: Label[];               // draggable energy-source labels (E-1, S-3, …)
}
```

### Building presets

**Since build 142: a list per facility, imported on the device** (Settings → Buildings at this facility; §6 "Build
142"). The menu is rebuilt by `renderBuildingOptions` from the form's facility's list — do not edit the
`<select id="equipBuilding">` markup for a list. With no list it is as below. Since build 143 a list that an import
or Remove list takes away is kept (five a facility) and **Earlier lists…** puts one back (§6 "Build 143").

**None built in since build 63 (2026-07-21)** — the Building dropdown offers only `-- Select --` and **Enter Building…** (`** Custom Building **`), so every building is typed into `#equipBuildingCustom` (free text); `setBuilding()` puts a stored value there whenever it isn't a preset, which is now always. Before build 63 it offered `Building A` / `B` / `C` (June 2026), and earlier Bath / Canandaigua / Finger Lakes number lists. Change the preset list by editing the `<select id="equipBuilding">` block in `index.html` around line 447.

### Equipment types

45 predefined types (build 117: Overhead Door; build 151: Battery Charger, on Standard Electrical; build 156: Dock Leveler; build 157: Condenser Water Pump) listed in `DATA.equipmentTypes` (line ~1100). Each type may map to:

- **`EQUIPMENT_AUTO_SOURCES[type]`** — sources added on equipment-type selection (before the template applies)
- **`EQUIPMENT_TEMPLATE_MAP[type]`** — one or more template names; single-template types auto-apply, multi-template types trigger the template-picker modal
- **`EQUIPMENT_EXTRA_SOURCES[type]`** — additional sources appended after the template applies (used when multiple equipment types share one template but each needs a slightly different set — e.g. Domestic HW Pump adds DHW In on top of Standard Pump)
- **`EQUIPMENT_VOLTAGE_OVERRIDE[type]`** — overrides the template's electrical voltage per equipment type
- **`EQUIPMENT_HAS_OWN_VOLTAGE_PROMPT`** — Set of equipment types whose voltage prompt fires at *equipment-type selection* (via `VOLTAGE_PROMPT_CONFIG[type]`), not at template-apply. Currently `{'ATS', 'Generator', 'Chiller'}`. When one of these fires, the template-level voltage prompt is suppressed.
- **`EQUIPMENT_PROMPT_FOR_TEMPLATE`** — Set of multi-template equipment types that open the template-picker modal on selection (Air Handler, Domestic Water Heater, Condensate Return Unit, Elevator, Unit Heater, Heat Exchanger, Boiler, Dishwasher, Air Compressor and — since build 111 — Transformer). The Vacuum Pump type asks `askVacuumCover`'s question instead (build 112, §6). A single-template type always auto-picks; a multi-template type outside the set picks nothing until the user chooses in the dropdown.
- **`EQUIPMENT_DIAGRAM_OVERRIDE[type]`** — force a specific sketch diagram for an equipment type regardless of template choice.
- **`CONDENSATE_AUTO_EQUIP`** — equipment types where selecting a `Condensate *` source auto-fills Gate Valve + Temp Only - Hot on that source (a shortcut for AHU / Heat Exchanger / Water Heater / Unit Heater).
- **`CUSTOM_EQUIP_KEYWORD_TEMPLATE`** — keyword→template suggestion table for **custom** equipment types (`** New Equipment Type **`); first match wins, and a rule's optional `unless` word vetoes it (build 108: "fire pump" → Fire Pump, never with "jockey"; then "pump" → Standard Pump. Build 111 adds loto-web's own name words: "vfd" / "variable frequency drive" → Electrical with Stored Energy, first; "chemical feed pump" / "chem feed pump" / "chemical pump" → Chemical Pump; "compressed air tank" / "air receiver" / "air tank" → Compressed Air Tank, never with "medical"; "blower" → Blower; "switchgear" → Switchgear — all ahead of "pump"; build 117: "overhead door" → Overhead Door; build 156: "dock leveler" → Dock Leveler; build 157: "condenser water pump" / "condenser pump" / "cdw pump" / "cooling tower pump" → Condenser Water Pump; build 159: "feedwater pump" / "feed water pump" / "boiler feed pump" → Feedwater Pump ("chemical feed pump" still goes to Chemical Pump, first). These are loto-web's own words; "cw pump" is not one, because loto-web reads CW as chilled water. No word reaches Medical Vacuum Pump: as in loto-web, only a pick does. Since build 159 the typed name's runs of spaces, hyphens and underscores read as one space first ("Boiler-Feed Pump" = "boiler feed pump", "Chem-Feed Pump" = "chem feed pump"; the build 159 review). Since build 113 a keyword counts only at the START of a word, `nameHasWord` — "Repair Tank" holds "air tank" but picks nothing; "Pumps" and "VFD-3" still match; an `unless` word vetoes anywhere). Typing "AHU-4" suggests an AHU template; typing "Boiler Feed Pump 2" suggests Feedwater Pump (since build 159 — before it the name got Standard Pump through "pump"). Wired through `handleCustomEquipTypeChange()`.

### Templates

Templates define a set of auto-populated sources for a specific equipment context (e.g. `AHU - Steam` = Kinetic + Electrical 208V VFD source). They're the primary way pre-population happens.

- **`RETIRED_TEMPLATES`** (build 175) — names no longer offered that a saved unit may still carry (`AHU - Steam, CHW, HHW`); `isKnownTemplate` accepts them, so such a unit opens with its template, not as a custom one
- **`DATA.templates[]`** — the full list of template names (since build 175 without `AHU - Steam, CHW, HHW`; 54 at build 157 — Condenser Water Pump; build 156 — Dock Leveler; each one a name loto-web maps — §10; loto-web's Condenser Water Pump template is live since 2026-11-06 03:00:40Z, and its own Feedwater Pump template since 2026-11-06 17:47:21Z — before that a Feedwater Pump printed loto-web's Heating Hot Water Pump procedure, and a unit already typed Feedwater Pump moves to the new one the next time it is generated)
- **`TEMPLATE_AUTO_SOURCES[name]`** — the sources the template pushes
- **`TEMPLATE_DIAGRAM_MAP[name]`** — the SVG diagram key the sketch uses
- **`TEMPLATE_VOLTAGE_OVERRIDES[name]`** — restrict the voltage prompt (e.g. Cooling Tower → `[120V, 208V, 480V]` only). Since build 157 the Cooling Tower's rows are Kinetic at the fan, the Electrical disconnect, and Condenser Water In and Out (Gate Valve, `Visual`; Out Below Equipment since build 179).
- **`TEMPLATE_SKIPS_VOLTAGE_PROMPT`** — templates whose voltage is fixed by design (Air Dryer, Day Tank, Water Heater - Steam/Gas, Mini Split, both Elevators, Unit Heater - Natural Gas, since build 179 Refrigerator — suppresses the prompt)
- **A template with no rows of its own** (the plain Vacuum Pump, ATS - Generic) replaces the last template's untouched rows like any other since build 179, the type's standard rows taking their place (`typeRowsFor`). **`EQUIPMENT_TEMPLATE_SOURCE_EXCLUDE[type]`** drops a shared template's rows from one type (Condensate Pump: HHW In / Out; Condensate Surge Tank: the Electrical); **`EQUIPMENT_ELECTRICAL_DEVICE[type]`** sets one type's Electrical Device (VFD → VFD); **`TEMPLATE_TYPE_VOLTAGE_PROMPT`** runs the ATS / Chiller / Generator type's voltage question from its template under another type (§6 "Build 179")
- **`EQUIPMENT_TEMPLATE_LABELS[type]`** — friendlier label overrides for the template-picker modal (e.g. Dishwasher shows "Electric / Steam" instead of "Water Heater - Electric / Water Heater - Steam"; build 111: Transformer's "With a capacitor bank (Electrical with Stored Energy)"; build 175: Air Handler's "AHU - Steam (any steam coil, with or without HHW / CHW)"; Vacuum Pump's labels of build 111 gave way to the build 112 question). With labels, the modal's heading reads "<type> Type" / "What kind of <type>?"; the dropdown always shows the template names themselves

### Verifications

- **`DATA.verificationTypes[]`** — the master list of verification labels (~30 entries). Build 157 adds `Visual`, loto-web's Mapping Sheet "Visually confirm absence of flow through lines."; `Zero Flow` is loto-web's "Flow", "Verify zero flow through equipment."
- **`DEVICE_VERIFICATION_MAP[device]`** — per-device verification options; valve devices use placeholder tokens (`_temponly`, `_gauge`, `_gaugeonly`, `_drain`) that get resolved to concrete labels based on the source's temperature class (since build 179 `_drain` gives `Drain Only - CHW` on a CHW row, and `Cable` takes the four placeholders, Controls alone before)
- **A bypass drive with its own keypad (build 147):** `SW (Drive/Off/Bypass) + Button (H/O/A) - VFD` is one choice for a drive verified at both its Drive/Off/Bypass selector and its keypad's Hand / Auto buttons (a Danfoss VLT with a bypass panel; other makes' bypass drives are built alike). It is offered on `VFD` rows only. The app gives it no meaning of its own; it is stored and exported as picked, and loto-web words it (Section 3: Bypass, Hand, back to Off; Section 4: Off first, then Drive and Auto). See §6 "Build 147"
- **A drive's Hand/Off/Auto switch and Start button (build 170):** `SW (H/O/A) + Button (Start/Stop) - VFD`, wilkins 2026-11-12. loto-web words it the way it words build 147's code: switch to Hand, push Start and verify no start, return the switch to Off (Section 3); the switch to Auto at the end of Section 4. It is offered on the drive Devices only (`VFD`, `VFD - Upstream Breaker`, `VFD - Upstream Disconnect`: "VFDs only"; since build 171 also `VFD - Breaker w/Padlock`). The two upstream Devices take `VFD`'s list itself: they are aliased after the literal map, because `tools/gen-app-lists.js` reads only the literal.
- **`HOT_ENERGY_SOURCES`** — energy source prefixes that get the `- Hot` suffix on valve verifications (LPS, MPS, HPS, Steam, HHW, DHW, Feedwater, Condensate)
- **`CHW_ENERGY_SOURCES`** — energy source prefixes that get the `- CHW` suffix (`CHW` only)
- **`HOT_VERIFICATION_EQUIP`** — equipment types whose water rows always offer Hot variants (Domestic Water Heater); since build 181 (gap C3) only on a water-family row (`isWaterFamilySource`), never its gas, fuel or chemical rows
- **`SOURCE_EXTRA_VERIFICATIONS[prefix]`** — additional verifications unioned in for specific source prefixes. Fuel Oil, Natural Gas and Propane add `Controls`; since build 179 Chemical adds `Controls` beside `Visual`, and a chemical row's card (simplified verification on) shows Gauge (`GaugeOnly`) / Visual / Controls / More… as chips (`chemicalVerifChips`), its blank never filled with Controls. Build 157: Condenser Water adds `Visual`. Build 161: Chemical (Chemical In, Chemical Out, any device) adds `Visual` too; these are the only two places `Visual` is offered. `Visual` is no drain / gauge code: a chemical row shows it in the classic list (as chips, folded once picked); a condenser water row with simplified verification on shows it as a chip on the Gauge / Drain / or None line (`simpleVerifExtras`, §5.4c — since build 176; under the boxes in builds 162–164, beside "More options…" in 165–175).

### Other registries (misc but load-bearing)

- **`SOURCE_DEFAULTS[energySource]`** — per-source-kind auto-fill for **device / location / verification** when the user picks an energy source, applied inside `handleEnergySourceChange()`. Looked up through `sourceDefaultsOf` since build 149, so a typed steam pressure ("MPS 30 PSI") takes its class's entry ("MPS 20 PSI"; `listEnergyName`). Also carries the `noPhoto` default for sources like `Gravity/Potential` and `Hydraulic` where a photo doesn't help. Build 162: Chemical In and Chemical Out default their verification to `Visual` and name nothing else; since then the auto-fill sets only the fields an entry names (a field it doesn't name stays `''`, where it used to be set to `undefined`). **Mirrored in loto-web (2026-10-21):** its web source form copies the Gravity/Potential and Kinetic entries (`SOURCE_FILL_DEFAULTS` in loto-web's `frontend_dist/index.html`; not Hydraulic, wilkins' choice) — change those two here and tell the loto-web chat so its copy changes too.
- **`ENERGY_DEVICE_MAP[prefix]`** — energy-source-prefix → allowed device list; drives the device-dropdown filter. `Electrical` → `ELECTRICAL_DEVICES`; the various water / steam / condensate prefixes → `VALVE_DEVICES_WITH_CKT`; pneumatic / fuel prefixes → `VALVE_DEVICES_NO_CKT`; kinetic / gravity / hydraulic → their single dedicated device each. Fallback for unrecognised prefixes: keyword sniff against `ENERGY_KEYWORD_DEVICE_MAP`.
- **`ENERGY_KEYWORD_TEMP`** — keyword → temperature class fallback for custom energy-source strings that don't match `HOT_ENERGY_SOURCES` / `CHW_ENERGY_SOURCES` by prefix.
- **`ENERGY_LABEL_PREFIX`** + **`ENERGY_LABEL_COLORS`** — the sketch labels (`E-1`, `S-3`, `W-2`, …) get their letter from `ENERGY_LABEL_PREFIX[sourcePrefix]` and their swatch colour from `ENERGY_LABEL_COLORS[letter]`. Used both on the sketch canvas and in the source-card number badge.
- **`PHOTO_DEFAULTS`** — capture defaults (JPEG quality, max resolution, compression). Overridable via Settings; persisted to `localStorage.photo_settings`. Live values are on `PHOTO_STATE`.
- **`SKETCH_DIAGRAMS`** — the SVG library of 20 pre-drawn equipment diagrams (`ahu`, `pump`, `generator`, `chiller`, `boiler`, `heat_exchanger`, `condensate_return`, `traction_elevator`, `hydraulic_elevator`, `medical_vacuum`, `medical_air_compressor`, `ups`, `steam_water_heater`, `electric_water_heater`, `ats`, `cooling_tower`, `ac_unit`, `air_compressor`, `exhaust_fan`, `general`). Each entry is a self-contained SVG string; the picker/sketch overlay draws a canvas on top of it. Selected by `TEMPLATE_DIAGRAM_MAP[template]` or overridden by `EQUIPMENT_DIAGRAM_OVERRIDE[type]`.
- **`SAVED_FILTERS`** — allowlist of `savedFilter` values (`'all' | 'today' | 'yesterday'`); guards `setSavedFilter()` against unknown inputs.
- **`HOSPITALS`** — the roster of facility codes shown in the Settings picker. Each row: `{key, label}`. The `key` is what lands on every entry's `hospitalCode` field and every export's manifest — must match a corresponding loto-web `Hospital.key` for the ingester to route correctly.

### 5.4b  Overhead Sketch visibility (build 78)

The sketch section is **hidden by default at every facility**. A Settings
checkbox ("Show Overhead Sketch section for this facility") opts a facility in
— stored per `hospitalCode` in localStorage `loto_sketch_prefs`
(`{code: 'show'|'hide'}`, absent = hide). `applySketchVisibility()` is the
single gate, called from `updateSketchSectionDefault`, `loadSketchDiagram`
(template selection still loads the diagram + sources but no longer reveals
the section), and Settings save. Safety valve: an entry that already carries
sketch strokes/labels always shows the section, and sketch data still exports
unchanged.

### 5.4c  Simplified verification (build 79)

Replaces the verification pickers with lower-friction inputs while emitting
the **same canonical strings** — exports/CSV/entries.json and loto-web are
completely unchanged, so the Settings toggle ("Simplified verification",
localStorage `loto_simple_verification`, default ON) can revert to the
classic pickers at any time with no data migration. Backed by a prod-DB
usage analysis (2026-07-30: 94% of ~930 water verifications are exactly the
drain × gauge combos; `Controls` is 48% of ~850 electrical, blanks were 11%).

- **Water-family sources**: since **build 81** (2026-08-06) the gate keys
  off the **energy source, not the device** — `isWaterFamilySource()` = a
  hot/chw classification (`getTempSuffixFor`) or one of the
  `WATER_VERIF_COLD_PREFIXES` (DW / Domestic Water / CW / Condenser Water /
  Glycol / Energy Recovery / Fire Water) — because techs reach Verification
  before picking a device (field report: DHW/CHW/Condensate sources on a fire
  pump showed the classic picker while Device was still "-- Select --"). A
  device, once chosen, must still be valve-family (`isValveVerifDevice`), and
  the same build closed the inverse leak: a valve device on a NON-water
  source (a Natural Gas ball valve) gets the classic select, blank-defaulted
  to `Controls`. Boiler-role rows (`boilerRoleOf`) keep their own pickers.
  Since build 176 one line of chips — **Gauge** · **Drain**
  · or **None** · More… (`#sv_N.sv-row` in `#verGroup_N`; builds 79–175 had
  two checkboxes, "Drain present" / "Gauge present"). Gauge and Drain switch
  on and off; None is neither, and a tap on Gauge or Drain clears it
  (`tapSimpleVerif`). They synthesize `Temp Only|GaugeOnly|Drain Only|
  Gauge/Drain` + the `- Hot`/`- CHW` suffix from `getTempSuffixFor()` (shared
  with the classic filter, so both modes always agree): None = `Temp Only`,
  the code a blank row gets (Defaults, below), so a new water row shows None
  lit. "Saves as …" under the line shows the stored string. loto-web reads
  `Temp Only` as "no drain recorded" (its Ruling C): None keeps the "If no
  drain is present, do not proceed" stop where the site has one, and the
  drain question's "None found" is the answer that says there is no drain.
  The checks a row's source adds in `SOURCE_EXTRA_VERIFICATIONS` that are no
  drain/gauge answer (`simpleVerifExtras`; only condenser water's `Visual`
  today) are chips on the same line (`.sv-extra`; since build 162, under the
  boxes until 164, beside "More options…" in 165–175), never picked for the
  tech; a tap (`pickSimpleVerifExtra`) is the list's own pick and lights it.
  More… is the whole list (`#src_svmore_N`, `pickVerifFromList`). A value
  outside the four codes (`Zero Flow`, custom text, an import's value) stays
  on this line with More… lit under its name — never clobbered — and a tap on
  Gauge or Drain from it starts from neither. (Builds 79–175 sent such a
  value, and a tap on "More options…" — the per-source `_classicVerif` flag,
  no longer read — to the classic select.) Legacy `G/Tmp/Drain` spellings
  parse as drain+gauge but are left as-is unless a chip is tapped.
- **Defaults** (`applySimpleVerifDefaults()`, run at the top of every
  `renderSources()`, idempotent, simplified-mode only): blank water
  verifications get the synthesized default — Drain set (lit) for
  CHW/HHW sources when `getEquipType()` is AHU-family (coil drains are
  near-universal there); blank electrical verifications get `Controls`
  when the device-filtered list offers it. Recognized water strings get
  their temperature suffix re-derived on render so changing the energy
  source can't leave a stale suffix. Template-scoped verification
  overrides and non-blank values are never touched.
- **Template-scoped overrides** (`TEMPLATE_SOURCE_VERIFICATION_OVERRIDES`,
  e.g. the Boiler HHW curated list): when the override list is PURE
  drain/gauge/temp variants (`overrideAllowsSimple`) the Gauge / Drain / None
  chips apply there too, with the suffix taken from the override list itself
  (`simpleVerifSuffix`); mixed/electrical overrides keep the classic
  select and blank-default to `Controls` only if the list offers it.
  The header shows `v7.0 · b<build>` (marker added build 79, bumped every
  build since) so a stale archive is identifiable at a glance.
- Functions: `simpleVerifEnabled/setSimpleVerif`, `isValveVerifDevice`,
  `isWaterFamilySource` (+ `WATER_VERIF_COLD_PREFIXES`),
  `synthesizeWaterVerification`, `parseWaterVerification`,
  `updateSimpleVerif`, `applySimpleVerifDefaults`, `simpleVerifExtras` /
  `pickSimpleVerifExtra` (build 162), `tapSimpleVerif` / `pickVerifFromList`
  (build 176; `showClassicVerif` stays, nothing calls it); CSS `.sv-row`,
  `.sv-chip[data-sv]`, `.sv-or`, `.sv-saves` (build 176). The
  `.simple-verif-check` rule (builds 79–175's boxes) shares its painting with
  `.painted-check`, still used by the card's other boxes.

### 5.4d  Light theme default + manual Dark theme toggle (build 82)

Light is the default palette for everyone (per wilkins 2026-08-06); dark is a
**manual** Settings checkbox ("Dark theme") only — the app never switches
theme on its own (no time-of-day or system following, explicitly ruled out).
`:root` carries the light palette (accents darkened from the old dark-theme
hues so white button text keeps contrast: accent `#2e6cb5`, danger `#c74436`,
success `#2e9152`, warning `#b07d1e`; bg `#eef1f6`, cards white);
`body.theme-dark` restores the original dark palette verbatim. The choice
persists in localStorage `loto_theme` (`'dark'` / `'light'`) and is applied by
a one-line inline script immediately after `<body>` so there is no
wrong-theme flash. Both themes share every component — the UI draws from the
same 16 CSS variables, each set in both blocks — and `manifest.json`'s
`theme_color`/`background_color` match the light bg. The handful of
hardcoded `#fff` texts sit on fixed-color chips/buttons and work in both
themes; iOS status-bar text (dark) is correct for light via the plist
default.

### 5.4e  Equipment name auto-fill survives WebView restores (build 80)

Selecting an equipment type auto-fills Equipment ID/Name with the type
string, and changing the type updates a still-auto-filled name while leaving
a custom name alone. "Still auto-filled" originally meant "equals the
in-memory `lastAutoFilledEquipName`" — which every iOS WebView restore nulls
(backgrounding reloads the app), freezing the name after any restore (field
report 2026-08-06: type changed to Condensing Unit, name stuck on "Domestic
HW Pump"). Since build 80 a name that exactly equals **any** `equipType`
option value also counts as auto-filled (auto-fill only ever writes type
strings, so such a name carries no custom info); genuinely custom names are
never replaced.

### 5.5  Saved-panel UX + Copy Source + autosave indicator + the Save & New check + messages + export badges

#### Export-status badge + delete guards (build 77)

Every saved-panel row shows a per-entry export badge: green **"✓ exported"**
(tooltip = timestamp) when `entry.exportedAt` is set, amber **"⚠ not
exported"** otherwise. Stamping happens in `runCombinedExport`'s full-success
path only (same branch as the export log write): every entry included in the
completed export gets `exportedAt` + `exportId`, then `saveAll()`. The export
filter functions return **live references** into `savedEquipment`, so stamping
is by reference (the unsaved current-form entry's temp object gets stamped
harmlessly — it's discarded).

Deletion is guarded by the stamps:

- **Single delete** (`deleteSaved`) — the confirm shows "Exported Aug 5,
  2:14 PM." or "⚠️ NO export record — this entry may never have left the
  device!".
- **Bulk delete** (`updateBulkDeleteSummary`) — counts exactly how many
  targets lack `exportedAt` ("N of these entries have NO export record —
  deleting would lose them permanently") and offers an **"📦 Export these
  first"** button (`exportBeforeBulkDelete`) that closes the dialog and opens
  the Export dialog **preset to the same date + facility filters**. This
  replaced the old last-export-time heuristic (`savedAt > lastExportAt`),
  which couldn't tell whether a *specific* entry had ever been exported.

Entries saved before build 77 show amber until they ride along in one more
export — an **All-dates export stamps everything** currently on the device.

Four transient UX features live on top of the persisted data model. None of
them are exported or serialised — they exist to make the on-device workflow
faster and to say plainly what the device's storage is doing.

#### Saved-equipment filter + search

State (module-level `let` variables near the top of the script):

- `savedFilter` — `'all' | 'today' | 'yesterday'`. Default `'all'`. Reset on
  every page load (in-memory only; no persistence).
- `savedSearchTerm` — free-text substring, lowercased. Empty = no filter.
- `savedFacility` (build 145, wilkins 2026-11-02: "sort it by facility as well … I don't
  want to see all previous equipment") — `'all'` or a facility code (`''` = no facility),
  picked in the **Facility** menu (`#savedFacilityFilter`) beside Today / Yesterday.
  Remembered on the device in localStorage `loto_saved_facility`. A unit's facility is
  `entryHospitalCode` (its own stamp, else the Settings facility). While no saved unit has
  the remembered facility, the list shows all (`activeSavedFacility`), and the choice is
  kept for later. The list follows a unit just saved under another facility, and a new
  facility in Settings (`followSavedFacility`; the code review: a remembered filter had
  hidden them). **Bulk Delete opens on the list's facility** (`populateBulkDeleteFilters(activeSavedFacility())`,
  the review: it had opened on All facilities, so a filtered list could lead to deleting every
  facility's units for a date).

Predicates:

- `isSurveyedToday()` / `isSurveyedYesterday()` (build 110) — the unit's **survey date**
  (`getEntryDate`, local Y/M/D) is today / yesterday: the day its Information Sheet goes out
  on and Bulk Delete counts it under. Until build 110 the filters and their counts went by
  the day the unit was SAVED (`isSavedOnLocalDay`), so a back-dated unit showed under Today
  and exported on yesterday's sheet. `isSavedToday()` still scopes the Photo Audit's
  "today" (units saved today).
- `matchesSavedSearch(entry)` — case-insensitive substring match against
  `equipName + equipRoom + template + equipType + equipBuilding`.

`renderSavedPanel()` combines the filters (facility, day, search) multiplicatively and builds
`(entry, originalIndex)` pairs so Duplicate / Edit / Delete buttons still
address the right `savedEquipment[i]` regardless of what's visible. It works out each unit's
facility once per render (the Settings facility read once). The Facility menu lists
"All facilities (N)" and each facility with units, by name, and is rebuilt only when those
choices change (`populateSavedFacilityFilter`; a rebuild would close a picker the tech has
open). The three facility menus — the saved list's, the Export's and Bulk Delete's — count
with `countByFacility` and name with `facilityLabel` (build 145). The
`Show:` bar (`#savedFilterBar`) is only rendered when the saved panel is
open AND there's at least one entry — no point offering filters on an empty
list. The `#savedFilterSummary` line shows `N today · N yesterday ·
N total` (with a facility picked, the day counts are that facility's and the last part is
`N here of M`), plus `N match` when a search is active.

**SAME NAME badge (build 158).** A saved unit whose Equipment ID/Name another saved unit in
the same facility, building and room also has shows **⚠ SAME NAME** (`.same-name-badge`) —
most likely a Duplicate whose name was never changed. `renderSavedPanel` works the clashes out
once per render (`sameNamePlaceClashes(unitsOnDevice(null))`; the rule is §7 "Same name, same
room"). The Export's "Fix the name first" opens this list searched for the name (§7).

#### Copy Source (per-source-card action)

Two-step modal launched by the **Copy** button next to Link / Dup on an
expanded source card:

1. `showCopySourceDialog(targetSourceIndex)` — lists every saved entry
   (newest first). Overlay ID: `#copySourceOverlay`. The current source
   card index is stashed on `overlay.dataset.targetIndex` so back / cancel
   can round-trip.
2. `pickCopySourceEntry(entryIndex)` — re-renders the same overlay with
   that entry's sources shown as buttons.
3. `applyCopySource(entryIndex, sourceIndex)` — carries over these fields:

   ```
   energySource, deviceType, quantity, location, verification,
   duplicate, detail, _customEnergy, _customDevice, _customLoc
   ```

   Explicitly **not** carried over: `deviceId` (usually unique per device),
   `photos`, `linkedTo`, `noPhoto` (user's toggle choice on this source),
   `auto`, `collapsed` (UI state). The pasted source is flagged
   `auto=false` and `collapsed=false` so it's non-hidden and shows as
   user-configured.

#### Autosave indicator (header)

`<span id="autosaveStatus">` sits next to the `v7.0` version tag in the
header. `setAutosaveStatus(kind)` transitions between three states:

| Kind | Text | Colour |
|---|---|---|
| `'saving'` | `💾 Saving…` | `--text-dim` |
| `'saved'`  | `✓ Saved at H:MM AM/PM` (local time) | `var(--success, #4ab86a)` |
| `'error'`  | `⚠ Storage issue` | `var(--danger, #d34141)` |

`autoSaveCurrent()` sets `'saving'` on entry and `'saved'` once the form is in
its slot — `current_wip`, or `current_wip_alt` while `_wipUnread` (see §6 "The
unit in progress"), written through the claim-checked `wipSlotTx` (build 97) —
or in that slot's localStorage copy when IndexedDB fails; `'error'` when both
fail, with `showToast('Storage issue - export soon', true)` for a louder signal.
A form unchanged since the launch is not written for 3 s after a build-94 tab was
told to pause (build 99; it reads `'saved'`). After a late launch the form can
wait in memory for a kept unit's save: the indicator stays at `'saving'`
meanwhile (build 100).

The indicator initially reads `💾 Autosave ready` — it changes to a real
timestamp on the first successful save after page load.

#### Save & New — what it checks first (as of build 104)

`saveAndNew()` stops outright only while a photo is still saving
(`refuseIfPhotoWritesBusy`), when the Equipment ID / Name is empty ("Enter equipment
name first") or when there is no energy source ("Add at least one energy source").
Everything else **warns, never blocks**: `collectIncompleteFields()` lists what is
still missing in the "⚠ Incomplete entry" dialog — **Go back and finish** closes it with
the form untouched, **Save anyway** saves (`performSaveAndNew`). Before it checks, it fills
the simplified-verification defaults the cards already show (`applySimpleVerifDefaults` —
build 110: a custom energy source's "Saves as" value wasn't stored yet). It lists:

- **Main info** — Equipment Type, Building, Room, Template; the Equipment Name to Shut
  Down once a Tied To option is chosen (since build 174: when every name box is empty); the **Main Photo** (build 104 — an empty slot,
  or one whose photo didn't save, `photoSlotTaken('equip_main')`).
- **Each source** ("Source #2 (Electrical 480V) — Device Type, Photo") — Energy Source,
  Device Type, Location, Verification, and its **photo** where the source card shows a
  photo slot and it is empty (build 102 — `sourceExpectsPhoto` / `sourcePhotoTaken`: not
  a duplicate, not linked, not a kind that needs none; since build 110 an automatic
  Duplicate = Yes without its borrowed photo is No — `effectiveDuplicate` — so such a
  source is flagged too). A Stored Electrical Energy source
  is acknowledgement only — no Device Type or Verification is expected. A **linked**
  source needs only its Energy Source (build 93): the rest comes from the unit it points
  at.
- **Medical vacuum pump** (build 144) — "Medical vacuum pump — Exhaust (where this pump's
  exhaust goes)" while its Exhaust answer is blank. A Vacuum Pump left with no template is
  listed under Main info as before, and its sheet carries the change-later note "Template
  not chosen" (§6 "Build 144").
- **Exhaust fan** (build 145) — "Exhaust fan — Biohazard (what the rooms it exhausts are
  used for)" while an Exhaust Fan template unit has no Biohazard answer (`Can't tell`
  counts as one). Soft, like the rest (§6 "Build 145").

**Check before saving (build 112).** `collectSaveNotices()` adds things that are not missing
fields: a Medical Vacuum Pump or Medical Vacuum record whose room already has the OTHER kind
(same facility and building; building and room compared ignoring case, spaces and dashes —
`placeKey`, since build 113 also the sketch's label-numbering rule) — "This room already has Medical Vacuum: the receiver and all its pumps. Keep both
only if the site wants both procedures." (and the mirror). The same dialog shows them under
**Check before saving** (its heading when nothing is missing, with **Go back** / **Save
anyway**; "Also check:" under the missing list otherwise). The unit itself never counts; a
site-wide check (other surveys, other rooms) needs loto-web's unit list (gap 3.9). Test: T231.

Never listed, by design: LOTO ID (often not assigned in the field), Notes, Tied To
itself, Device ID, Detail, the **Data Plate and EE Number photos** (not every unit has a
plate or an EE tag — the owner's call, 2026-10-01), misc photos, the sketch, and
Quantity / Duplicate / Valve State (which always carry a value). Tests: T96 (a blank
Energy Source), T181 (source photos), T193 (the Main Photo).

#### Messages — the toast and the banners

One toast element, used as a small queue (`showToast`, build 99): a warning
stays for its own time (2 s; 4 s when it runs to several lines) and messages that
come meanwhile show under it; anything else gives way to the next message; at most
three lines are on screen — the oldest non-warning goes first, and the newest
always shows. (Builds 97–98 kept a warning only 0.6 s ahead of the next message.)
A note that belongs with another message is composed into it rather than shown
after it: "Valve marks cleared" (build 95). The 10-source heads-up was composed
the same way (`sourceLimitNote` / `showSourceToast`, build 99) until the
more-than-10-sources change removed it (§6).
Conditions that last are **sticky banners** (`showStickyBanner`, build 95):
storage writes failing, the entry store unreadable or empty, units the last save
couldn't write restored from another copy, fewer units than the last save wrote,
a unit in progress that couldn't be read, an unsaved edit a late launch left in
its slot. On phones, storage and photo warnings repeat in the bottom bar (build
95).

---

## 6. Storage — how data lives on the device

> **Why this section changed (build 75, 2026-08-04):** iOS silently evicted
> WebKit storage under pressure and 74 full-res photos vanished between two
> same-day exports — with no warning, because the export silently skipped
> photos it couldn't read. Build 75 made photo storage durable and made every
> failure loud. The three pillars: **native filesystem primary storage**,
> **capture-time save verification**, and an **export integrity guard**.

### Photo keys — UUID ownership (build 83, 2026-08-12) — **do not weaken**

> **Why:** photo keys used to derive from the equipment **name** (`${name}__${slot}`,
> later + a random token). The crew's real workflow (type auto-fills name → shoot →
> rename) made same-named/same-typed units silently overwrite and cross-link each
> other's photos across rooms, buildings, and facilities — ~910 corrupted photo
> slots on the iPad and ~204 on the phone across five VA facilities. The rules
> below make that structurally impossible. **No part of a photo key may ever come
> from equipName, equipType, template, building, room, hospitalCode, or a timestamp.**

- **Key format:** `photo::<entry-id>::<slot-token>::<capture-rev>` minted by
  `photoStoreKey(entryId, slotToken[, rev])`; parsed by `parsePhotoKey`. Slot tokens:
  `main` / `dataplate` / `ee` / `<sourceId uuid>` / `misc-<8hex>`. The in-progress
  form owns a stable `currentEntryId` (minted at first capture, saved into the
  autosave state, becomes `entry.id` on save). **Owner ids (build 89):** a v4 UUID,
  or the numeric `Date.now()` id of a pre-UUID entry (`isValidEntryId`) — Bath's
  April entries carry those, and before build 89 every key minted for them was
  unparseable, so their photos were excluded from every export as "legacy". A
  missing or malformed id is replaced by a UUID; the old value is kept as `legacyId`.
- **Immutability — no code path deletes photo bytes except an explicit entry
  delete (corrected in build 87; build 83 got this wrong and lost data):** a
  retake writes a **new** record (fresh capture-rev) and repoints the single
  owning reference. It does **not** delete the record it supersedes, and neither
  does removing a misc photo. Build 83 deleted the superseded record there, which
  destroyed live data: `editSaved` hands the form the *same* photo objects the
  saved entry holds, so discarding an edit — or an app reload, or a Save & New
  racing an in-flight capture — left the saved entry pointing at bytes that had
  just been deleted (Air Handler 16 on 2026-08-21 lost 4 of 11 photos; 6 more
  across the 8/19 units). Superseded records simply become orphans, which the
  re-attach / quarantine tooling below owns. Only `deleteEntryPhotos` removes
  bytes, and only for keys whose UUID prefix is the deleted entry's own id,
  reference-counted against surviving entries.
- **Reuse / duplicate = copy + provenance:** "Reuse Photo" and entry duplication
  COPY bytes to a key owned by the target entry and record
  `{dupOf: {entryId, dbKey}}` on the reference. No shared mutable pointers.
  Export writes provenance-linked identical bytes as one file (SHARE contract).
- **A duplicated SOURCE is a different physical device (build 88):**
  `duplicateSource()` deep-copied a source *including its `sourceId`* and handed
  the copy the original's photo reference. Two sources then shared one id and one
  photo record — which is what made the build-83 retake-delete lethal: re-shooting
  the copy destroyed the record the original still pointed at. It now drops
  `sourceId`/`linkedTo` (a fresh UUID is minted at capture or save) and carries the
  photo over as a recorded `{dupOf}` duplicate. `performSaveAndNew` additionally
  de-duplicates `sourceId`s within an entry, so legacy entries carrying repeated
  ids self-heal on the next save. **Downstream note:** entries saved before build
  88 can contain two sources with the same `sourceId` — `loto-web` must not assume
  per-entry uniqueness.
- **Hashes:** every saved photo gets `sha256` stamped on its reference; a
  persistent hash index warns at capture time if the same bytes already belong
  to a different entry (red banner) — `recordPhotoHash`. Build 89: index updates
  are serialized (concurrent captures used to drop each other's records), and a
  pure-JS SHA-256 (`sha256HexJS`, verified against Node's crypto) takes over when
  `crypto.subtle` is unavailable — the web build over plain http to a LAN IP —
  where hashing used to return null and silently switch off the duplicate gate.
  Build 99: the index is read, added to and written in ONE claim-checked
  transaction (`claimedMetadataTx`) — a tab that lost the claim in between used to
  write its stale index over the live tab's.
- **Export enforcement:** `resolveExportPhoto` ships bytes only through keys the
  entry's id owns — legacy/foreign keys, and (build 89) source photos whose key
  names a different source, are excluded + confirmed with the user (`unsafeRefs`,
  each with a `reason`). Bytes are verified against the capture hash
  (`loadPhotoBytes(key, type, sha256)` passes over a copy that doesn't match — a
  truncated file — for one that does; if none match, the photo ships flagged
  `hashMismatch` after a confirm). Before the ZIP is finalized, a **duplicate gate**
  hard-aborts if byte-identical files are claimed by different entries with no
  recorded dup — `isRecordedDup()`: a `dupOf`, or a pre-b83 Reuse share
  (`shared: true`, which the migration carried over without `dupOf` and which used
  to hard-block every export containing two of them). `manifest.json` carries
  `photos: [{filename, sha256, entries:[{entryId, slot, sourceId?, dupOf?,
  hashMismatch?}]}]` plus `counts.unsafeRefs` / `counts.hashMismatches`.
- **Migration & quarantine:** `runPhotoKeyMigration()` (one-time,
  `loto_key_migration_v8` flag) re-keys single-referent legacy photos to their
  owner, copies+flags `legacySuspect` when one blob was claimed by several
  entries (red "PHOTO SUSPECT" badge; surfaced, never silently reassigned),
  quarantines orphans (kept, listed, exportable). Settings → **Photo Audit**
  (on-demand hash audit) and **Photo Store Report** (migration report +
  quarantine export).
  - **Build 84 — the done-flag is conditional.** The migration only marks itself
    complete when the stores were actually readable (`idbAvailable`, or nothing
    left unresolved). A transient IndexedDB failure used to set the flag anyway,
    permanently stranding any legacy photo that lived only in IDB; it now retries
    on the next launch.
  - **Build 85 — quarantine export is scoped and chunked.** It excludes
    migration-source keys (`collectMigrationSourceKeys()` — the retained
    byte-identical originals of migrated photos, which are backups, not lost
    data), splits output into 150-photo ZIP parts, states the count before
    building, and alerts on every failure. Before this it tried to pack ~1,180
    retained originals into one ~350 MB archive and died of memory inside the iOS
    WebView with no message at all.
  - **Build 87 — `reattachOrphanedPhotos()`; build 89 — reviewed, missing-only.**
    Because a key names its owning entry *and* slot/sourceId, a stored photo that
    no entry references can be put back where its key says it belongs. Build 87
    ran it at every launch and also filled EMPTY slots — but since 87 every
    discarded shot and superseded retake leaves exactly such a photo, so it could
    attach a photo from an abandoned edit to a unit. Build 89: never at launch;
    Photo Store Report button only; candidates are slots whose current bytes are
    **missing** (never empty, never healthy); a source token matching more than
    one source is skipped as ambiguous; linked / no-photo sources are skipped; a
    person reviews every candidate (missing thumbnail beside the unattached photo)
    before anything is attached; re-attached entries lose `exportedAt`.
- **Every async photo writer is bound to its form session (build 89; replaces
  build 87's capture counter).** Capture (`handlePhoto`), misc capture, Reuse and
  Duplicate-with-photos register with `startPhotoWrite()` / `endPhotoWrite()`;
  while any is in flight, Save & New, Edit, Duplicate, Clear, Export and Backup are
  refused with a "⏳ A photo is still saving" toast (`photoWritesBusy()` treats a
  write older than 60 s as dead, so nothing can block forever). Each writer also
  captures `formSession` when it starts; `beginNewFormSession()` runs on clear /
  Save & New / Edit / Duplicate. A writer that finishes after its session ended
  **never writes into the new form or into a saved entry** — its bytes stay on the
  device, unattached (Photo Store Report), and the user is told. Build 87's "form
  moved on" branch — which wrote a *discarded* retake into the saved entry, by
  index, before its bytes were verified — is gone. A source capture is bound to
  the source OBJECT when the camera returns and re-resolves its index when the
  bytes land. A retake whose store fails puts the previous photo back. A native
  save that silently fell back to evictable IndexedDB still warns loudly.
- **Source photos follow their SOURCE, never an index (build 89).** Source photos
  still live in `photos['source_<index>']`, but every change to the order or
  membership of `sources` goes through `rebindSourcePhotos(prevSources)`, which
  moves each photo with its source object (move / remove / split / duplicate /
  template / type / electrical-count). A template or equipment-type change KEEPS
  any source that already has a photo (now a user source, photo attached, ahead of
  the template's sources); the electrical-count prompt never removes a photographed
  source; refs past the last source are dropped (`dropStaleSourceRefs`). Before
  this, a template change after shooting silently turned the LPS valve photo into
  the "DW In" photo. For HISTORICAL damage, `sourcePhotoBindingProblem()` checks a
  source photo's key token against the source's `sourceId` (plus `priorSourceIds`,
  recorded when duplicate ids are split, and any `sourceConfirmed`): the export
  excludes and reports a mismatch, and the Photo Audit lists it with a **Keep on
  this source** button (`confirmSourcePhoto`) for when a person confirms it's right.
- **FS filenames are reversible encodings** of keys (`p.<id>.<slot>.<rev>.jpg`,
  `photoKeyFromFsName`) so `fsPresentKeySet()` can reconstruct exact keys.
- **Entry retention:** `saveAll` maintains `loto_entry_count` + a
  thumbnail-stripped `loto_saved_snapshot` in localStorage; `loadAll` restores
  the snapshot if the primary store comes up empty and shows a red banner if
  fewer entries load than expected. Backup-import merges dedupe by entry **id**
  (never by name), and the Backup dialog states in red that photo bytes are not
  included. **Build 89:** every entry-list write is stamped
  (`saved_equipment_at` in IndexedDB — written in the same transaction —
  `loto_saved_at` beside the localStorage fallback copy), and `loadAll` loads the
  NEWEST copy (`firstCopyIsNewer`; copies from before build 89 are compared by the
  newest time recorded inside them). The form autosave carries its own `at`. The
  snapshot is written back only when IndexedDB READ successfully but empty (real
  eviction); after a failed READ it is shown, never written over the store —
  `_entryStoreUnread` makes the next `saveAll` re-read the store and merge back
  anything memory lacks (entries, sketches, thumbnails) before writing.
  `repairPhotoRefs()` rebuilds thumbnails a snapshot restore stripped, and photo
  slots show as taken by their stored key, not their thumbnail. (Since build 91
  the launch MERGES every stored copy instead of picking the newest — see "The
  launch" below.)
- **One form identity (build 89).** "Editing" means a saved entry has the form's
  `currentEntryId`; `performSaveAndNew` replaces-or-appends **by id**, and `loadAll`
  re-derives `editingEntry` from the id — the object reference didn't survive an
  iOS WebView reload, which is how a reload mid-edit saved a second entry with the
  same id. An edit keeps the entry's `savedAt`, `hospitalCode` and `legacyId`.
  Since build 139 a restored edit that holds exactly its saved unit is closed
  instead (the launch starts a new unit), and since build 140 "exactly" means the
  form as it was opened: the unit in progress carries that form's fingerprint,
  `openedHash` (§6 "Build 140"). Since build 151 it also carries `returnPlace`, the building and room the tech was
  in before opening the unit: every way out of the edit, the launch's close included, starts the next unit there
  (§6 "Build 151").
  Entries already saved twice show a **SAVED TWICE** badge, export once (the newest,
  after a confirm; since build 143 no copy when the newest is not in the export, and
  an outdated copy is never "Not yet exported"), and deleting either copy never deletes photo bytes
  (`deleteEntryPhotos` does nothing while another row — or the open form — has the
  same id).
- **Photo Audit is scoped to today by default (build 86).** The Settings button
  runs `runPhotoAudit('today')` — entries saved today plus the open form — with an
  in-overlay toggle to the full-device audit. Unscoped, a field pre-flight drowned
  in the ~340 historical legacy-suspect entries and told the crew nothing about
  the day in front of them. Each scope labels what it covers, so a historical
  collision is never mistaken for today's work.
- **Tests:** `tests/photo-regression.js` — **229 tests** (237 results, build 110), run by loading the app
  and calling `runPhotoRegressionSuite()`. T1–T7 cover the
  original directive (same-name isolation, re-export byte stability, duplicate
  provenance, the cross-link/legacy export gates, key format, and a 500-entry /
  50-same-named scale test); T8–T11 the data-loss regressions of builds 83–88
  (edit→retake→discard, edit→remove-misc→discard, orphan re-attach, the Air
  Handler 16 duplicate-source scenario); **T12–T57 one per defect of the
  2026-09-24 review**, each written before its fix and proven to FAIL on build 88
  (see the table below); T58 (build 90) checks the integrity badge follows
  deletes; T59–T157 are one per finding of the later reviews and fault campaigns
  (builds 91–100), each written first and proven to FAIL on the build before — see
  each build's table below; T158–T179 cover the SharePoint live backup (build 101); T180–T185 build 102's Panel ID scan, photo warning, its medium review and the valve-mark shape check; T186–T190 its high review (write-once: nothing on SharePoint replaced; a scan asks before replacing a typed value); T191 its medium review (new collector initials never empty the old initials' files); T192 build 103 (with the backup off, Settings shows only its switch); T193 build 104 (the Main Photo in the Save & New prompt); T194–T199 builds 106–108; T200–T215 build 109 (the gap review and its code review); T216–T227 build 110 (the 2026-10-15 review of build 109); T228 build 111 (loto-web's six templates); T229–T231 build 112 (loto-web's prompts); T232–T235 build 113 (the medium review of 110–112); T236 build 114 (Dental Vacuum, the one pump's valve); T237 build 115 (Dental Air Compressor); T238 build 116 (DA Tank); T239 build 117 (Overhead Door); T240–T247 build 118 (loto-web's sync spec); T248–T251 build 119 (the existing LOTO tag); T252–T255 build 120 (damper actuators); T256–T259 build 121 (the label discharge wait); T260–T268 build 122 (drives, the arc flash label, transformers, the release question for every medium).
  **If you change any photo path, run it in all three environments and expect every
  result to pass in each (278/278 at build 122 — web and native-mock; 237/237 in all three at build 110):**
  1. `runPhotoRegressionSuite()` in a desktop browser (web: IndexedDB) — headless with
     `node tests/fuzz/run_suite.mjs` (fresh Chrome profile, no timer throttling); in the
     app's Browser pane, while the pane is hidden its timers are throttled, the run crawls
     and T71 / T91 (they lay out the canvas and the Settings sheet) fail;
  2. `runPhotoRegressionSuite({nativeMock: true})` there too (`NATIVE_MOCK=1 node tests/fuzz/run_suite.mjs`) — an in-memory
     Capacitor Filesystem for the whole run;
  3. **`tests/run-sim-suite.sh`** — the suite INSIDE the real iOS app on an iOS
     Simulator (real WKWebView, real Filesystem plugin): it syncs, builds a
     throwaway copy of `ios/` with `tests/sim-harness.js` + the suite in its
     bundle (the project's own `ios/App/App/public`, which Xcode archives, is
     never touched — the script aborts if the harness ever appears there),
     reinstalls fresh on a dedicated "LOTO Test iPad" simulator, drops the
     trigger file `Documents/RUN_PHOTO_SUITE` into the app container, launches,
     and reads `Documents/loto_test_results.json` back (exit 0 = all pass).
     `SUITE_OPTS='{"skipScale":true}'` passes options through.
  The fault-injection tests wrap whichever Filesystem plugin is live, so inside
  the app they inject REAL partial writes, 0-byte files and listing failures.
  `{skipScale:true}` skips the slow 500-entry test; `{only:['t12_', …]}` runs a
  subset.
  > **⚠ Run it ONLY in a desktop browser against a local server with no real data**
  > (e.g. `python3 -m http.server` in the repo root, a fresh browser profile). It
  > ERASES every entry and photo in that browser profile. The runner enforces
  > this: in a browser it refuses off `localhost` and wherever saved entries exist
  > unless called with `{iUnderstandThisErasesAllData: true}`; inside the app it
  > runs ONLY with `{iosSimulator: true}`, ONLY when the Filesystem plugin's
  > container path is under `~/Library/Developer/CoreSimulator/Devices/` (a real
  > iPad's is `/var/mobile/…`), and ONLY on an install with no entries and no
  > photo files; its reset refuses to run outside an armed suite run.
  > Two traps of the browser pane (2026-10-27): a hidden pane is 0 × 0, so the
  > layout tests — T71 and T91, and (seen on build 136, 2026-10-29) T79b, T411 and T414 —
  > fail on any build; show the pane and give the tab a real viewport (e.g.
  > 1180 × 820) first. A facility set on the test origin (`setHospitalCode`, e.g. for a sample
  > export) outlives the run and fails T95, T106 and T119; clear it first.

  `tests/fuzz/run_suite.mjs` runs the suite headless (`ONLY=t100,t101`,
  `VERBOSE=1`, `NATIVE_MOCK=1`). Beyond the suite, `tests/fuzz/` RUNS the app
  (build 94, extended through build 99): a seeded random-action fuzzer with
  data-safety oracles — with and without storage faults, and inside the app on
  the Simulator — every export fed to loto-web's real importer, a b88 → b90 →
  current upgrade chain on a Simulator, and two-tab / build-94-tab / offline /
  phone-width checks; its README has the commands.

  Also `tests/production_store_scan.py` (read-only quarantine classifier against the
  8/5 all-dates export bundles).

### Photo-integrity fixes — build 89 (all 28 findings of the 2026-09-24 review)

A max-effort review of build 88 (nine independent angles, every candidate verified,
plus a gap sweep) found 28 photo-integrity defects. **Build 89 fixes all of them.**
Each fix has a regression test written first and proven to FAIL on build 88; the
suite then passes 61/61 in web mode and 61/61 against the mock native filesystem.
Grouped by the review's root causes.

**Root cause 1 — source photos were keyed by array index**

| Finding | Fix | Test |
|---|---|---|
| CRITICAL: a template change after shooting left each photo on whatever new source took its index (LPS photo → "DW In") | `applyTemplate` keeps photographed sources (as user sources, photos attached) ahead of the template's; all reorders go through `rebindSourcePhotos` | T12 |
| An equipment-type change silently dropped photographed auto sources | `equipTypeChanged` keeps photographed sources | T13 |
| A capture's slot was fixed by index when the camera returned | `handlePhoto` binds to the source object and re-resolves its index when the bytes land | T14 |
| (same cause) electrical-count change, template clear, stale refs past the last source | count change never removes a photographed source and rebinds; template clear keeps photographed sources; `dropStaleSourceRefs`, `addSource` never inherits | T15 |
| Historical damage already in saved entries | `sourcePhotoBindingProblem`: excluded + reported at export; Photo Audit lists it with **Keep on this source** (`confirmSourcePhoto`); duplicate-id splits record `priorSourceIds` so a copy's own photo still binds | T53, T53b, T54 |

**Root cause 2 — only one of four async photo writers was guarded**

| Finding | Fix | Test |
|---|---|---|
| `executeDuplicate` poured copies into another unit's form when Edit was tapped mid-copy | form session + tracked write; the other actions wait; copies placed by source object; aborts if the session ends | T16 |
| `reusePhotoInto` minted its key after the first await — a quick Save & New put the photo on the next unit | target fixed before the first await; tracked write | T17 |
| `handleMiscPhoto` landed on the next unit and was dropped at export | session-bound, tracked | T18 |
| The b87 "form moved on" branch wrote a *discarded* retake into the saved entry | branch deleted; late bytes stay unattached and the user is told | T19 |

**Root cause 3 — form identity was split**

| Finding | Fix | Test |
|---|---|---|
| A reload mid-edit made Save & New append a second entry with the same id | replace-or-append by id; `editingEntry` re-derived at load | T20 |
| Export while editing shipped the entry twice | the open form's snapshot (`snapshotFormEntry`) replaces its saved copy | T21 |
| Entries already saved twice | **SAVED TWICE** badge; export ships the newest after a confirm; `saveAll` warns; deleting one copy deletes no bytes | T50, T55 |

**Root cause 4 — orphan re-attach at every launch**

| Finding | Fix | Test |
|---|---|---|
| Launch-time re-attach filled EMPTY slots with discarded/wrong photos | not at launch; missing-slots-only; ambiguity-safe; person-reviewed with thumbnails | T22 (T10 still passes) |

**Root cause 5 — storage writes and reads weren't verified**

| Finding | Fix | Test |
|---|---|---|
| Non-atomic filesystem write left 0-byte/truncated files counted as saved | temp file → size check → rename (`fsWritePhoto`); listings ignore temp and <100-byte files; temp files cleaned at launch | T23, T24 |
| A truncated file was served ahead of the good copy | reads verified against the capture hash | T25 |
| IndexedDB handle never reconnected; stale IndexedDB preferred at load | `withPhotoDB` reconnect-and-retry; `idbAvailable` no longer a gate; stamped copies, newest wins | T26, T27, T27b |
| "Export anyway" stamped incomplete entries exported | they get `exportIncompleteAt` ("exported incomplete"), never `exportedAt` | T57 |
| Snapshot restore overwrote an intact store after a failed read | write-back only after a successful empty read; `_entryStoreUnread` merge-before-write | T28 |
| Slots gated on the thumbnail looked empty; a tap opened the camera | slots render and guard by stored key; `repairPhotoRefs` rebuilds thumbnails | T29 |
| A blank canvas (`data:,`) was saved as a 0-byte photo | `renderCapture` refuses it and clamps the canvas to 16 MP; `storePhotoBytes` refuses <100 bytes | T30 |

**Export and data management**

| Finding | Fix | Test |
|---|---|---|
| Misc/diagram filenames of same-named units in one room overwrote each other | names carry the entry id (`…_{id8}_Misc1.jpg`, `…_{id8}_diagram.png`); a used-name guard | T31 |
| Key migration wasn't resumable (a kill left duplicate copies, lost updates) | deterministic revs, verified reuse of existing copies, checkpoints every 20 | T32 |
| Pre-b83 Reuse shares hard-blocked exports | `shared:true` counts as a recorded dup | T33 |
| Backup import: Cancel meant REPLACE; Replace rolled photo refs back | three-way Merge / Replace / Cancel dialog; Replace keeps the device's version of shared entries | T34, T35 |
| Edit/Duplicate discarded a photo-only form without asking | `formHasData()` | T36 |
| Whole-ZIP-in-memory export defaulting to All dates | defaults to the newest day; ZIP `STORE`; native save written in 3 MB chunks | T51, T52 |

**Found by the gap sweep**

| Finding | Fix | Test |
|---|---|---|
| A typed collector tag made filenames collide across devices | the device code is always added (`JW-a1b2`) | T37 |
| Photo numbers weren't reserved before the ZIP left the device | reserved before the share sheet; per-date used numbers; re-typed numbers prompt | T38, T38b |
| The regression suite's reset erased real data | runner refuses in-app / off-localhost / with entries | manual check |
| Linking deleted the source's photo (and loto-web ignores `linkedTo`) | photo kept and exported; `linkedTo` gains `entryId` + `sourceId` | T39 |
| Save & New autosaved the previous unit's sketch into the blank form | sketch cleared before anything autosaves | T40 |
| The XLSX dropped sources 11+ | the XLSX keeps 10 per unit **on purpose** — loto-web's office importer reads fixed 27-row blocks and a taller block would misparse every later unit; an 11th source toasts and the export confirms; CSV + `entries.json` carry all. Superseded by the more-than-10-sources change (§6): the block grows past 10 once loto-web reads it | T41 |

**Cleanups:** dead `supersededKey` removed and the key-core comment corrected; the
double autosave in `handlePhoto` is gone; misc export goes through
`resolveExportPhoto`; slot tokens unified in `slotTokenFor`; `crypto.subtle`
fallback (T44); the export no longer gives the last saved entry the open form's
sketch (T42); numeric pre-UUID ids own their photos (T43); the IndexedDB
self-test record is never a photo (T45); a failed folder listing is "unknown",
never "empty" — the key migration no longer finalizes without FS-only photos
(T46); hash-index updates serialized (T47); capture exceptions are reported
(T48); Photo Audit uses the form's slot names (T49). Also fixed while in there: a
retake that fails to save keeps the previous photo (T56), and an edit keeps its
entry's facility stamp instead of re-stamping it with the current setting. Left as
is: `hashWarning` (written, not read — kept as evidence) and an unpruned
`photo_hash_index` (~100 bytes per photo).

**Build 90 (found while re-testing b89):** the header integrity badge refreshed
only on capture and at launch, so after a delete, bulk delete, backup import,
clear, source removal or duplicate it kept counting — or flagging as MISSING —
photos no longer referenced. Each of those now calls `updateIntegrityBadge()`
(T58: fails on b89, passes on b90).

### Build 91 — the 2026-09-25 review (15 findings + Cooling Tower)

A second max-effort review (16 finder angles over the whole app, every candidate
independently verified — ~70 real defects, none refuted — plus a gap sweep)
reported its 15 most severe. **Build 91 fixes all 15 and the Cooling Tower
template.** Same discipline as build 89: each fix has a test written first and
proven to FAIL on build 90 (T59–T77), plus T78 guarding the new load-time merge. Suite:
**82 tests** (87 results with sub-checks) — **87/87** in web, `{nativeMock:true}` and
inside the app on the Simulator (`tests/run-sim-suite.sh`).

| Finding | Fix | Test |
|---|---|---|
| Web (`main`) was still build 86 — the retake-delete | build 90 promoted 2026-09-25 (`52574d9`); 91 follows | — |
| **Pre-UUID entries have NUMBER ids** (`Date.now()`); a key's owner parses as a string, so every strict compare failed: all their photos (the June Atlanta Main Campus units — 55 entries, 307 photo refs) were excluded from every export, reshoots included; never freed on delete; "Keep on this source" did nothing | ids normalised to strings everywhere they come in (load, import, edit, restore); every owner compare goes through `sameEntryId()` | T59 (T43 had used a string id) |
| **Build 89 moved the filename of numeric-owner keys**: builds 83–88 couldn't parse them and wrote `loto_photos/photo__<id>__<slot>__<rev>.jpg`; 89+ looked only for `p.<id>.<slot>.<rev>.jpg` — those photos became unreadable after the upgrade. (This is almost certainly the iPad's b83 "307 of 1487 MISSING": exactly those entries' photo refs.) | `photoFsCandidatePaths()` — read / exists / delete / mtime try both names; `photoKeyFromFsName` maps the old name back to its key. No file is moved | T60 |
| A photographed source marked "no photo" (energy-source mis-pick — the flag stuck; or "Hide photo slot") was silently left out of the export, yet stamped exported → bulk delete erased the only copy. The launch migration also re-showed hidden slots every launch | the export ships every attached photo; a photographed slot is always shown and can't be hidden; visibility follows the current energy kind (`applyNoPhotoDefault`); the per-launch migration is removed | T61, T61b, T61c |
| Web: `saveOrShare` reported success right after `a.click()` → every export stamped "exported" even if the download was dismissed | `saveOrShareWeb`: share sheet where files can be shared (reports cancel), else download + "Did the file save?"; only a confirmed save stamps; the URL is revoked after 2 min | T62 |
| The failed-read guard (T28) was bypassable three ways: loadAll's migration write-back; an unread session's localStorage fallback winning the next launch; a failed `current_wip` read autosaved over by the blank form | load **merges** all copies (below); migrations write only via `saveAll` after a successful read; while `current_wip` is unreadable autosaves go to `current_wip_alt`, resolved next launch (newer restored, an older unit with content kept as a `recoveredDraft` entry) | T63, T64, T65 |
| Entries saved during an IndexedDB write outage were lost: the full-list fallback can't fit in localStorage, the snapshot was read only when the store was EMPTY, and the next save (e.g. the export the red banner asks for) overwrote it | the merge includes the snapshot whenever it is at least as new as the store; a sticky red banner + error chip while the list can't be written anywhere | T66 |
| The XLSX (the office import path) had no valve state | `Valve State` column (col 11); loto-web reads it | T67 |
| Duplicate-with-photos: a photo taken during the copy was overwritten by the original's; deleting the original mid-copy destroyed both | captures refused while a duplicate copy runs; the copy never overwrites a slot that got a photo; delete / bulk delete / import wait for photo writes | T68, T68b |
| Typed data on template sources (Device IDs, NC states) was discarded by a template / type change with no confirm (`auto` never cleared; `_customLocation` typo) | `userEdited` marks any source the user changed; such sources are kept like photographed ones (confirm text updated) | T69, T69b |
| Cancel on the ATS/Generator/Chiller voltage prompt left stale cards bound to old indexes (photos / typed IDs landed on other sources) | the cards are redrawn when the prompt opens and on Cancel | T70 |
| Exported diagrams: pixel strokes drawn unscaled in the 612×500 viewBox (misplaced / clipped for every saved unit); eraser cut holes through the drawing | strokes stored as fractions (`u:'f'`, `cw`); pixel strokes scaled by the on-screen width at export; ink on its own layer | T71, T71b |
| The open form's diagram came from the live canvas (a collapsed section → 0-byte PNG) | every diagram renders from its snapshotted data; render failures are reported | T72 |
| Sketch edits in a discarded edit changed the saved entry (shared arrays); Duplicate kept the previous unit's drawing | `restoreSketch` deep-copies; Duplicate clears the drawing first | T73, T74 |
| Equipment name / room / custom template were never autosaved (a WebView reload restored the previous unit's room) | `oninput` autosave + flush on `visibilitychange` / `pagehide` / before the camera opens | T75 |
| Web: the service-worker purge ran on every cold start → the web app couldn't open offline | once per device, never offline; `sw.js` caches only good responses, precaches ExcelJS | T76 |
| Cooling Tower's template replaced Kinetic + Electrical with Kinetic only | the template carries the disconnect (the 120/208/480 prompt follows) | T77 |

**The entry list at load (build 91).** `loadAll` no longer picks ONE copy. It
merges IndexedDB (primary), the localStorage fallback and the emergency snapshot
(`mergeEntryCopies`): per entry id the newest save wins (`entryRecency`); a
stripped winner (snapshot: no `sketch`, no thumbnails) is filled back from another
copy; ids only in another copy are added — unless **tombstoned**, and only from a
copy provably newer than the store's last write (store stamps, or the fallback
list a failed store write left). A copy older than the primary (e.g. a snapshot
the quota froze) is skipped, so it can't bring back entries deleted since (T78). **Tombstones** (`localStorage.loto_deleted_ids`,
mirrored as `deleted_ids` in IndexedDB): delete, bulk delete and a backup Replace
record the ids that leave the list (never an id another row still has — a unit
saved twice keeps its other copy); saving or importing an id clears it. Rows the
primary holds twice under one id stay as they are.

**Field note (build 90 on the iPad, 2026-09-25).** Build 90 was installed before
the review. It could not delete the June entries' photo files (its only delete
path skips numeric-owner keys, and it computes the new filename anyway), so they
are intact; build 91 reads them. Until 91 is installed: don't delete those
entries, and don't rely on exporting their photos.


**In the field with build 89:** install it on every device, and promote it to the
web — at the time of build 89 `main` was still 86 (promoted to build 90 on 2026-09-25 (`52574d9`) and to 91 the same day (`b5003dc`); §2 has the current web build). After a template or type change on a unit you've
already photographed, the photographed sources stay (photos attached) next to the
new template's — delete the ones that don't apply. A "⏳ A photo is still saving"
toast means wait a second and tap again. Run Photo Audit (today) before leaving
site; on older data, "photos on the wrong source" lists historical damage to
check.

### What a stored photo is — and is not

- **Capture strips all metadata.** Every photo is redrawn through a `<canvas>` to resize
  it, and WebKit's canvas encoder writes a fixed 76-byte EXIF stub holding only image
  dimensions. No GPS, no capture timestamp, no device information survives — verified
  across every photo in the Bath, iPad and phone export bundles (2026-08). Provenance
  therefore has to come from context (which export bundle first contained the bytes,
  the entry's `savedAt`), never from the image itself.
- **Browse (build 53) and the photo viewer (build 66).** Each photo slot and the misc
  photos also have a **Browse** button: `openLibraryPicker()` builds an `<input type="file">`
  without `capture` so iOS offers the photo library (`browsePhoto`, `browseMiscPhoto`); the
  slot inputs keep `capture="environment"` so Take stays one tap. Tapping a slot that
  already holds a photo opens a viewer with the full-resolution bytes (`loadPhotoBytes`);
  replacing is a deliberate Retake / Choose, and misc photos have the same viewer
  (`showMiscPhotoViewer`). Thumbnails are `THUMB_WIDTH` 240 px at `THUMB_QUALITY` 0.72;
  photos saved before build 66 keep their smaller thumbnails (not regenerated).
- **Originals never leave the app.** Slot taps capture through an HTML
  `<input type="file" capture="environment">`, so iOS hands the page the image and
  discards it: nothing lands in the Photos library. (`@capacitor/camera` is installed but
  used only by the OCR scan buttons, with `saveToGallery: false`.)
- **Considered and deferred (2026-08-21): an off-app copy of every capture.** Routing slot
  taps through `Camera.getPhoto({ saveToGallery: true })` — `NSPhotoLibraryAddUsageDescription`
  is already declared — plus writing a human-named copy (`<Equipment> — <Slot>.jpg`) into the
  app's Documents folder with `UIFileSharingEnabled`, was estimated at ~4–5 hours and deferred
  at the user's request. It would have made both 2026 photo losses recoverable. (Not built; the off-device copy that later shipped is the SharePoint live backup, builds 101–102 — §2.) *Replacing*
  the app's store with the camera roll was rejected: exports need deterministic,
  hash-checkable read-back, and Photos assets can be deleted, edited, or offloaded to iCloud
  ("Optimize iPad Storage") so an on-site export would need network.

### Native filesystem — `DATA/loto_photos/` (primary on iOS, build 75+)

On the native app, every resized full-res JPEG is written to a real file in
the app's data container via Capacitor Filesystem:

- **Path:** `loto_photos/<dbKey>.jpg`, `directory: 'DATA'` — part of the app
  sandbox; **not subject to WebKit storage eviction**. iOS only removes it if
  the app itself is deleted.
- **Write path:** `storePhotoBytes(dbKey, dataUrl)` — refuses an empty payload
  (<100 bytes: a blank canvas), then tries the filesystem first, falls back to
  IndexedDB, then to localStorage **only if IndexedDB failed even after
  reconnecting** (never alongside a working IDB — the ~5 MB quota is precious).
  **Build 89 — atomic:** the plugin's `writeFile` is `Data.write` without
  `.atomic`, so an interrupted write used to leave a 0-byte or truncated file
  under the real name. `fsWritePhoto` now writes `loto_photos/.tmp_<name>`,
  checks the exact byte size, then `rename`s it into place (atomic; the plugin
  replaces an existing destination). `cleanupFsTempFiles()` removes stray temp
  files at launch.
- **Read path:** `loadPhotoBytes(dbKey, type[, expectSha256])` — filesystem →
  IndexedDB → localStorage, skipping empty copies. With the capture hash it
  skips a copy whose bytes don't match for one that does (export, reuse and
  duplicate pass it). Every consumer (export, full-res viewer) goes through it.
- **Delete path:** `deletePhotoFromDB(key)` removes all three copies.
- **Migration:** `migratePhotosToFS()` runs on every launch — copies any
  IDB-only photos into the filesystem (additive; IDB copies left in place), then
  toasts "Secured N photos to durable storage".
- **Capture verification:** `handlePhoto` / `handleMiscPhoto` `await` the store
  and read it back. Success → green "✓ Saved" badge; failure → red
  **"⚠ NOT SAVED"** badge + toast and `photo.unsaved = true`. Nothing fails
  silently anymore.
- **Integrity badge:** header chip (`#integrityBadge`) shows
  **"✓ N photos safe"** or red **"⚠ X of N MISSING"**; tap = `runIntegrityCheck(true)`
  which rescans (`presentPhotoKeySet()` = one FS readdir + IDB key list +
  localStorage scan vs `allReferencedPhotoKeys()`) and names affected equipment.
  **Build 89:** the FS listing ignores temp files and files under 100 bytes, and
  a listing that FAILS returns `null` → the set is marked `.incomplete`: the
  integrity check then probes each unlisted key directly instead of reporting it
  missing, the key migration doesn't mark itself done, and re-attach refuses to
  run. (Before, a failed listing looked like an empty folder.)

On the plain web build `fsPlugin()` returns null and IndexedDB remains primary
— same code, no branching at call sites.

### IndexedDB — `loto_photos_v3` (web primary / native fallback)

Two object stores:

| Store | Key | Value | Used for |
|---|---|---|---|
| `photos` | `dbKey` (string) | `{ data: ArrayBuffer, type: string, size: number }` | Full-res photo bytes |
| `metadata` | key string | any JSON | `saved_equipment` (the main list) + `saved_equipment_at` (build 89 stamp) + `deleted_ids` / `restored_ids` (the delete / re-save records, build 96) — all four written in one transaction, see "The list write" below; `current_wip` / `current_wip_alt` (the two unit-in-progress slots, each copy with its own `at` — see "The unit in progress"); `photo_hash_index`; `photo_migration_report`; since build 101 `backup_sent` / `backup_days` (the SharePoint backup's records — §6 "Build 101"); since build 190 `drawing_registers` / `drawing_registers_earlier` (each facility's drawing registers and the sets they replaced, written in one claimed transaction — §6 "Build 190") |

**Connection handling (build 89).** WKWebView can drop an IndexedDB connection
(backgrounding, memory pressure). The handle used to be cached forever: every
later save threw, fell back to localStorage while the UI said "Saved", and the
next launch loaded the stale IndexedDB copy. Now every operation runs through
`withPhotoDB()`, which drops a dead handle, reopens and retries once;
`db.onclose` / `onversionchange` forget the handle; and `idbAvailable` is only
informational — it no longer switches IndexedDB off for the session after one
failure. The startup self-test record `__idb_test__` is excluded from every
"stored photos" listing.

**The list write (builds 95–100).** `saveAll()` first writes the emergency copy
and the entry count (`writeEntrySnapshot`), then `writeEntryListMerged` — ONE
read-write transaction. It reads the stored stamp; when another writer has stored
since, or the launch couldn't read the store, it merges that list into memory
first (its delete / re-save records read on their own — build 99); then it writes
the list, its stamp and both records together, with the tab claim checked when the
write runs (a moved claim aborts it as "paused" — build 95). It is safe to retry
after a failed commit (build 96). When it fails, the localStorage fallback takes
the list — a plain list, with the deletes the store hasn't recorded beside it
(build 99) — and a fallback write that fails part-way keeps what the fallback
already holds (T154). `saveAll()` resolves true once the list is stored durably
anywhere (build 96); a save that lands releases a form waiting on it (build 100).

Photo `dbKey` format (**build 83+**): `photo::<entry-uuid>::<slot-token>::<capture-rev>`
— see "Photo keys — UUID ownership" above, which is authoritative. Two earlier
schemes remain *readable* so nothing is stranded: build 75's
`${safeName}__${slotId}__<10-hex token>` (was minted by `uniquePhotoKey()`,
removed in build 83) and the original `${safeName}__${slotId}`. Both are
name-derived and were the cause of the cross-linking; the one-time migration
re-keys or quarantines them. The stored `dbKey` on the photo object is the single
source of truth. Reuse-a-Photo (§7) no longer shares a dbKey — it copies the bytes
to the target entry's own key and records `{dupOf}` provenance.

### localStorage

Kept small because iOS Safari can be miserly with it. Holds:

| Key | Content |
|---|---|
| `loto_saved` + `loto_saved_at` (+ `loto_saved_deleted`) | Fallback copy of the entry list, written only when the IndexedDB write fails (build 89 stamps it). `loadAll` MERGES it with the other copies (build 91); a successful IndexedDB save clears it. A plain list (builds ≤ 95 and ≥ 99 — older builds must be able to read it); the deletes and re-saves the store hasn't recorded yet go in `loto_saved_deleted` `{deleted, restored}`, written FIRST (build 99). Builds 96–98 wrote `{list, deleted, restored}` into `loto_saved`; that is still read. |
| `loto_saved_snapshot` + `loto_saved_snapshot_at` / `loto_entry_count` | The emergency copy of the list — sketches and photo previews stripped — written at the start of every list save, and how many units the last save wrote (see "Entry retention" above and "The launch" below). |
| `loto_deleted_ids` / `loto_restored_ids` | Deletes and re-saves of deleted ids, `{id: when}` (builds 91 / 96). The later event wins; they are merged with the IndexedDB mirror (`deleted_ids` / `restored_ids`, written by every list save) and the fallback's copy (build 96 — see §6 "Build 96"). `loto_deleted_ids` holds only ids that ARE deleted. Since build 99 a new event is stamped after every event already known for its id, and each map is parsed once per stored value — see "Deletes and re-saves" below. |
| `loto_tab_claim` / `loto_tab_busy` | Web only (build 95): the tab that may write; a tab still writing photos — refreshed every 5 s while it writes, removed when its page goes away, stale after 20 s (build 97). Since build 99 that tab also holds the Web Lock `loto-photo-writes` (`lock: true` in the flag), which a launch waits on instead — offering **Open anyway** after 10 s; see "Tabs (web only)" below. |
| `loto_current_alt` / `loto_wip_superseded` | The alternate unit-in-progress slot's fallback copy; the marker for main-slot copies an earlier launch already restored (build 95). |
| `loto_current` | Fallback copy of the form autosave (same rule, by its `at`). |
| `loto_seq_used` | Build 89 — `{ "MMDD": lastPhotoNumber }` handed off per date by this device; a re-typed start number at or below it prompts (§7). |
| `loto_current_state` | Legacy — same migration path. |
| `photoSeqNext` | Next photo-sequence starting number for filename generation |
| `photo_full_<dbKey>` | Base64 fallback copy of a photo, in case IndexedDB write failed |
| `loto_device_id` | Per-device UUID (v4), minted once on first launch by `ensureDeviceId()` in `init()`. Identifies the device across exports so the same day's data from two iPads doesn't collide; feeds the planned export-filename convention (§5 improvement plan). Never changes once set. |
| `loto_export_log` | Last 50 export/backup events (`logDataEvent()`): kind, facility, entry/photo counts, `missingPhotos` (build 75+), seq range, date filter, exportId, filename. Rendered by the header **Log** button. |
| `loto_hospital_code` | Selected facility code (a loto-web `Hospital.key` or a custom string). Set via the Settings facility picker (`getHospitalCode()` / `setHospitalCode()`); stamped onto every entry at save and onto every export. Absent/`''` means no facility selected. Roster of known codes is the `HOSPITALS` const in `index.html`; a header chip (`updateFacilityBadge()`) shows the active facility (or a ⚠️ warning when unset). |
| `loto_backup_cfg` | Build 101 — the SharePoint backup: on/off, the account, and on the iPad its device pass and when it expires (§6 "Build 101"). |
| `loto_building_lists` | Build 142 — each facility's building list, `{ code: { items: [{ v, label? }], file, at } }`: this device only, not in the JSON backup (§6 "Build 142"). |
| `loto_building_lists_earlier` | Build 143 — the lists an import, Remove list or a put-back took away, `{ code: [{ items, file, at, until }] }`, newest first, five a facility (§6 "Build 143"). |

### The photo fallback chain (rewritten build 75)

`storePhotoBytes` writes to exactly one tier, in order of durability:
filesystem (native, atomic + size-verified) → IndexedDB (reconnecting) →
localStorage `photo_full_<dbKey>` (last resort only, when the IDB write failed
even after reconnecting). Reads via
`loadPhotoBytes` walk the same chain, so a photo is found wherever it lives.
A failed save at every tier surfaces the red **NOT SAVED** badge — the old
behavior of silently continuing is gone.

### The launch — in order, with the migrations (as of build 104)

1. **Web only — the tab claim** (`tabLockInit`). A launch first waits while
   another tab is writing photos — it holds the Web Lock `loto-photo-writes`
   (build 99), or, from a tab without it (builds up to 98, or a browser without
   Web Locks), its `loto_tab_busy` flag is fresh — behind a "One moment" overlay
   that offers **Open anyway** after 10 s (build 99; opening pauses the other tab)
   and gives up waiting after 10 min. Then it claims (`loto_tab_claim`) and tells
   any build-94 tab to pause — see "Tabs (web only)". The 20 s slow-storage timer
   starts only now.
2. **`loadAll()` — the saved list.** It reads `saved_equipment` and its stamp in
   one read, then the delete / re-save records (`deleted_ids`, `restored_ids`)
   each on its own (build 99 — one unreadable record used to make the whole list
   "unreadable"; an unreadable re-save record is rebuilt from the list, T155). It
   MERGES every stored copy — IndexedDB, the localStorage fallback (a plain list +
   `loto_saved_deleted`, or builds 96–98's object) and the emergency snapshot
   (build 91) — dropping every id whose latest event is a delete; normalises entry
   ids to strings, records the shape older marks were placed for
   (`backfillMarksShape`, build 97) and applies **`ENERGY_SOURCE_RENAMES`**
   (`CA In` → `Compressed Air In`, etc.). The loud cases stay loud: an evicted
   (empty) store, a store that couldn't be read (the copies are shown and nothing
   is written over it — `_entryStoreUnread` makes the next save re-read and merge
   it first), units restored from another copy, fewer units than the last save
   wrote.
3. **`loadAll()` — the unit in progress** (see below). A saved unit that exists
   only as the stripped emergency copy gets its sketch and photo previews back
   from the stored copy of the form it was saved from (build 97); the slots are
   resolved and recovered drafts join the list.
4. **One save** (build 99). Whatever the launch changed — list repairs,
   migrations, restored sketches, recovered drafts — goes out in ONE `saveAll()`,
   written back **only through `saveAll()`, and only when IndexedDB was actually
   read** (build 91 — the migrations used to write `saved_equipment` directly,
   which put the stripped emergency snapshot over an intact store after a failed
   read). Slots are emptied only once that save is durable. Builds 91–98 saved up
   to three times here, and the first stored a snapshot-only unit's sketch as
   "none" before step 3 could give it back.
5. The form is restored and recorded as the launch left it (`_bootWipJson` — the
   build-94 handover compares against it); autosaves may write from here on
   (`_bootWipSettled` — nothing autosaves during the launch, build 93).
6. **The SharePoint backup starts** (`startBackup()`, build 101), once `loadAll()`
   settles: it loads the backup settings and paints its badge; while the backup is on
   it schedules a pass in 2 s, again when the device comes back online or the app
   returns to the foreground, and every 30 s — off, it does nothing. Only the tab that
   may save sends (T164). The day's unit files may mirror the list only after a launch
   that read it (`_backupListTrusted`); after a failed launch it sends photos only.
7. **`init()`'s photo chain, once `loadAll()` settles** — and only while this tab may
   write (build 95). First (build 134) **`reportUnfinishedExport()`**: an export record
   (`loto_export_running`, iPad app only) still there means the app restarted mid-export
   — it says so once and removes the half-written ZIP (§6 "Build 134"). Then
   **`migratePhotosToFS()`** (native only — the one-time-per-photo IDB
   → filesystem copy described above), `cleanupFsTempFiles()`,
   **`runPhotoKeyMigration()`** (build 89: deterministic keys + checkpoints, so a
   kill mid-run resumes without duplicate copies; done-flag only when every store
   was readable), **`repairPhotoRefs()`** (rebuilds stripped thumbnails; settles
   refs a kill left "saving"), then the integrity badge. Orphan re-attach no
   longer runs at launch, and the old per-launch `migrateToggleablePhotoFlags` is
   **gone** (it cleared `noPhoto` on every launch, undoing the user's own "hide"
   and the templates' defaults).

**Slow storage (20 s).** When `loadAll()` hasn't decided by then, the form
becomes the tech's — "Storage is slow — keep working; nothing will be
overwritten" — and it autosaves to the alternate slot. The late `loadAll()`
restores nothing over it and merges the units saved meanwhile in full (build 96);
what it does with the stored units in progress is below.

### The unit in progress — two slots (as of build 104 — unchanged since build 101)

The form autosaves (`autoSaveCurrent`) into one of two IndexedDB slots, each with
a localStorage copy for when IndexedDB fails: `current_wip` / `loto_current` (main)
and `current_wip_alt` / `loto_current_alt` (alternate). It uses the alternate slot
while `_wipUnread` is set: the main slot couldn't be read at launch, or the unit
restored came from the alternate slot (builds 91–95), or the launch ran past 20 s.
Every slot write checks the tab claim inside its own transaction
(`claimedMetadataTx`, builds 97 / 99). A copy carries its unit's entry id from the
form's first content (build 97) and its own `at`.

A **normal launch** restores the newest copy. An OLDER copy of another unit with
content becomes a saved **recovered draft** ("⚠ Recovered … — check it"), and its
slot is emptied only once that draft is safely saved (build 96). A copy older than
its unit's last save or delete is stale and dropped (`staleCopy`, build 96; T134),
as are main-slot copies an earlier launch already restored (`loto_wip_superseded`,
builds 95 / 97). An unreadable slot is never written over without a warning.

A **late launch** (past the 20 s timer) keeps the form in use. Units found in the
slots become recovered drafts — of one unit in both slots, its newer copy (build
99) — and an unsaved edit of a saved unit stays in its slot, with a banner telling
the tech to reopen the app for it. The form then autosaves to the alternate slot,
or to the main slot when the alternate one couldn't be read or holds such an edit
(build 99, with a warning). While the slot it is to use still holds a unit just
kept as a draft — that slot is the unit's only full copy until the saved list
lands — the form **waits in memory** (`_wipHold`, build 100): a waiting autosave
retries the list save at most every 10 s, and the first save made meanwhile that
lands settles the slots and writes the form. Known limit: when both slots must be
kept (an edit left in the main slot, the alternate slot unreadable) the form still
goes to the alternate slot. A redesign — planned for build 101, then 102 and 103, and
not yet scheduled — stores units in progress as versioned per-unit records, which
retires the slots, the superseded marker and these special cases.

### Tabs (web only)

One tab writes. The claim (`loto_tab_claim`) is taken at launch and checked at
every write (`tabMayWrite()`, build 95) — inside the transaction itself for the
unit-in-progress slots and the photo-hash index (`claimedMetadataTx`, builds 97 /
99), and inside the list's compare-and-set write. A tab that loses the claim
pauses behind "Open in another tab" with **Use this tab instead** (a reload that
claims it back). A tab writing photos refreshes `loto_tab_busy` every 5 s (stale
after 20 s, removed when its page goes away — build 97) and holds the Web Lock
`loto-photo-writes`, which the browser releases the moment that tab closes or
crashes (build 99); a launching tab waits on it (see "The launch").

**Build-94 tabs** (still open from before build 95 reached the web) talk on the
BroadcastChannel `loto-collector-tabs`. A new tab posts `takeover` as it claims,
and answers a build-94 tab's launch `hello` with `live`, which pauses that tab
(build 96). A build-94 tab that pauses autosaves its form and says `released`: if
this tab's form is unchanged since its launch, it reloads to show that final
autosave (build 99 — it used to write its own older copy over it); a form the tech
has changed, written yet or not, goes back over it (build 100,
`formChangedSinceBoot`). For 3 s after the takeover an unchanged form is not
autosaved at all.

### Deletes and re-saves — timestamped events (as of build 99; unchanged through build 104)

Every delete, and every re-save or re-import of a deleted id, is an event with its
time; the later one wins (build 96). Events are gathered from every place they may
be recorded: `loto_deleted_ids` / `loto_restored_ids` in localStorage, the
IndexedDB mirror (`deleted_ids` / `restored_ids`, written in the same transaction
as every list save), the fallback's side record (`loto_saved_deleted`; builds
96–98 kept them inside `loto_saved`) and this session's memory (build 95 — a delete
whose localStorage write failed was recorded nowhere else). A new event is stamped
after every event already known for its id (`eventTimeAfter`, build 99 — a re-save
stamped while the device clock ran ahead used to outrank every later delete). The
localStorage maps are parsed once per stored value (`readLsMap`, build 99). The
IndexedDB records are read on their own, and an unreadable re-save record is
rebuilt from the stored list: every unit in a list was alive for its writer, so a
unit in it whose delete is no later than the list's stamp had been re-saved by then
(`restoresFromList`, T155). A delete after the stamp still wins.

---

### Build 195 — a link to one valve of a row of several (2026-12-18)

wilkins 2026-12-18: "when I am linking to another source's valves where there are multiple valves (in this case MPS
gate valves x2, with 1 normally open and 1 normally closed), the new piece of equipment doesnt ask me which valve to
link to, so I am not sure its successfully linking." Build 151 asked only for an In/Out pair. A link to any other
row of 2 or more was to the whole row: a blank row took "MPS ×2, V-1; V-2", an MPS ×1 row took "V-1; V-2" on one
valve, and loto-web paired a Quantity 1 link with the row's **first** valve by order — its ID, mark and state — so a
link meant for the normally closed bypass printed valve 1. wilkins: "Do the loto-web half of the valve link as well,
and fix it in this app."

**The question** (`applyLink`, id `link-unit`): a target row of 2 or more that is no In/Out pair (`linkUnitCount`)
asks "Both valves" ("All N", "devices" on a row that is no valve: `linkUnitWord`), "Valve 1 (V-1, Normal)", "Valve 2
(V-2, Normally Closed, locked open)", Cancel (the list stays open). An In/Out pair keeps build 151's In / Out
question; a pair with no side names (Glycol HW In/Out) still links whole.

**One valve** makes the row that valve: Quantity 1; its own tag of a per-valve Device ID list (`unitDeviceIdOf`; a
tag the tech typed stays, one an earlier link copied follows); its valve state and Lock Open (a different state the
tech set stays and the toast names it; one an earlier one-valve link copied is replaced); that valve's existing LOTO
tag (`takeLinkedExistingTag` with the number). `linkedTo.valve` is the number (1 = the first; 'in' / 'out' stay the
pair's); the label, and so the sheet's col 13, ends "… — valve 2" ("… — device 2"). **Both / All** is the whole row:
Quantity N, the whole tag list, a one-valve state the row copied dropped. A count of 2 or more typed on a one-valve
row (`settleLinkedValve`) makes the link whole again the same way.

**loto-web** (live since 2026-12-18 21:05Z): `energy_sources.link_unit` (1-based) from col 13's suffix or
`linkedTo.valve`; that valve's mark only; at generation a one-unit row with link_unit n pairs only with unit n of a
row of several, a row of several gives a numbered candidate's ID to its unit n, two one-unit rows pair only with the
same number (none = 1, the old pairing) — whichever unit is generated first. Pre-QC's existing-tag pairing and the
Shared IDs dialog follow it. Smoke `scripts/smoke_linked_numbered_valve_20261218.py`; a real build 195 export imported
both ways and generated gave valve 2's row the row's unit-2 ID in either order.

**Not changed:** links made before this build to a row of several at Quantity 1 still mean valve 1 (re-link on the
iPad if another valve was meant).

**Tests:** T568 (the question, one valve, Both, Cancel, re-link, typed tag, own state, count back to 2, a row of
breakers, a pair, a row of 1, entries.json and col 13); T490 now answers valve 1. T268 → build 195 / v7.189.
Suite 577 / 577 web, native-mock and inside the app on the iOS 27.3 Simulator. Decision record `docs/decisions/valve-link-numbered-b195.md`.

**The release.** **Released 2026-12-18** (wilkins: "Release 194 + 195"): pushed `f6a9f46..6c6da1b` 21:07:54Z; **web = b195 live** (`ce5da9b`, `main` `c0793bb..ce5da9b` 21:08:34Z; Azure and GitHub Pages byte-identical by 21:10:06Z); bundle synced and checked identical, Xcode 27.3 opened on `loto-valve-link-195`; **uploaded to TestFlight as 1.4 (195)** 21:09:38Z, no errors or warnings, `uploadedBuildNumber` 195, its page, Finger Lakes copy and `sw.js` identical to `6c6da1b`. loto-web's half went live first (restart 21:03:08Z, boot 21:05:25Z, `link_unit` in the boot schema; pushed by the LOTO_Web_Hospital_Settings_Mockups chat as live + `valve-link-b195.patch`).

---

### Build 194 — the plate reader on a Square D plate (2026-12-18)

wilkins 2026-12-18, with a photo of Palo Alto PA-LOTO-446's Square D 45 kVA plate: "The data plate scanning on
transformers is not detecting the temperature rise, although it is clearly on the equipment. It does populate a
decent amount of other data, though". Apple Vision reads Square D's "RISE : 115 °C" as one line, "RISE: 115 ° C";
build 184's rules took "NNN °C RISE" or a value block on the RISE row (never the label's own block). Its tap table,
505 491 480 469 455 445 431, is rounded unevenly, so the even-step count failed.

**Rise:** a RISE label followed on the same line by a standard rise (55/65/80/115/130/150) °C. **Taps:** a table
whose taps sit within a quarter step of a whole 2.5 / 5 / 2 / 3 / 1.25 % step, none missing, is counted
("2 x 2.5% FCAN, 4 x 2.5% FCBN"), unticked ("worked out"). The 35-read kit check is unchanged (236 ticked right, 0
ticked wrong). Fixture `tests/contract/plate-ocr-2026-12-18.json` (Vision reads of wilkins' screenshot, as taken and
turned level); T567. Suite 576 / 576 web and native-mock, iOS 27.3 Simulator 575 / 576 (T445). Committed `379d146`.

---

### Build 193 — rooms per building: the Room box offers the building's rooms (2026-12-18)

wilkins 2026-12-18: "If I gave you a list of rooms for each building in an excel file, could you populate the room
list dropdown based on each building?" — and, asked whether a room not on the list may still be typed, **"Pick or
type"**. Built before any room file was sent, on the usual layouts; check the reader against the real file before
release. Built in worktree `loto-room-lists-193` on branch `room-lists-193` from rev 310's `09ac6ca`, committed
`b5f4df6`; app-only — the room is still the box's text, so nothing loto-web reads changes. **Released 2026-12-18** ("The release" below).

**The import** (Settings → Buildings at this facility → Import from Excel…, `importBuildingListFile` →
`readListFileSheets` → `roomListFromSheets` → `importRoomList`). A file with a Room heading (`ROOM_HEAD`, the whole
cell: Room, Rm, Room #, Room No., Room Number, Space ID, Space Number — never "Rooms", "Room Name" or "Space" alone) is
a room list: one row per room with its Building (a blank Building is the one above it; a header repeated on each
printed page is skipped first), every visible sheet with both columns; or one tab per building, named for it (two or
more tabs, no Building column); or a .csv. Room names from Room Name / Description, else a Name / Description / Use
column. A room written another way in the same building (build 192's fold) is kept once, the first spelling. A file
with no Room heading is the building list, exactly as builds 142/143; a room file that can't be read falls back to the
building list when its first sheet has a Building heading (review: a notes tab or an "Rm" count never blocks one), and
the preview offers **Buildings only — no rooms**. The preview names the file, columns, rooms per building and
the Building menu: with none, the file's buildings become it (names from Building Name); with one, buildings not on it
are named and **Use them, and these N buildings as the Building menu** offered (a listed building keeps its spelling
and name). Rooms find their building as loto-web folds buildings (`buildingKeyOf`: "Bldg 100" is 100).

**Storage, write-once.** Per facility in the app's IndexedDB metadata (`room_lists`, `room_lists_earlier`), the
build 190 register pattern (`loadRoomLists` at launch, `roomListsTx` → `claimedMetadataTx`, `storeRoomList`) — not
beside the building lists in localStorage, which also holds the saved units: a campus can list tens of thousands of
rooms (cap 50,000). A replaced list and Remove list keep it under Earlier lists (five a facility, one copy of the same
list); Remove list takes the buildings and the rooms; Earlier lists… puts back either (`putBackEarlierRoomList`). The
Settings summary counts both ("Rooms: 2,310 rooms in 38 buildings (from …)").

**The Room box** (`roomListInput`, `roomMatches`, `pickRoomMatch`, `hideRoomList`; the Equipment ID box's build 190
list). Focused, it lists the form's building's rooms ("Rooms in 100 (312)", six, "+ N more — type more of the room");
typing narrows — the room, rooms starting with it, holding it, then a room name holding it; a tap fills the box. A room
not listed: "Not on the list for 100 (312 rooms) — saved as typed". `roomAsListed` writes a typed room that is ONE
listed room written another way ("room 1b 165" → 1B-165) as listed when the box is left (toast) and at Save & New
(`performSaveAndNew`, quiet) — never when the box still holds a saved unit's own room (builds 139/140: a unit only
looked at closes unchanged; saved units keep their rooms). The Device Room box (build 167) gets a datalist of the
rooms of the building in its Building box (`paintDeviceRoomRooms`, keyed by the list too, so a list loaded or imported
since is offered).

**Tests.** T562 (import, preview, database, menu made, read back, by building), T563 (the Room box: list, narrowing,
pick, not listed, as listed when left and at Save & New, a saved unit's room left alone, other buildings and
facilities, blur — the headless page gets no blur event, so its handler is called), T564 (tabs, .csv, Space ID,
refusals, building lists that stay so, Buildings only, a repeated header), T565 (beside a menu, as the menu, earlier
room lists, Remove list, put back), T566 (Device Room suggestions). T268 → build 193 / v7.187; `app-lists.json`
regenerated. An independent review found no data loss or export change; its 4 findings (a building-list file misread
as rooms, Device Room suggestions stale, a stray earlier copy after a failed import, a repeated header breaking the
carry-down) are fixed. Suite **575 / 575 web and 575 / 575 native-mock** (2026-12-18). Checked in the browser preview
(iPad size) with test rooms. No room file from wilkins tried yet.

**The release** (wilkins 2026-12-18: "Release 193"). "Release 193"): pushed `09ac6ca..c0c8469` 16:25:52Z; **web = b193 live** (`c0793bb`, `main` `999b8a3..c0793bb` 16:26:15Z; Azure and GitHub Pages byte-identical by 16:33:42Z); iOS 27.3 Simulator suite 575 / 575; `npm run sync` + `npm run open` (Xcode 27.3) in `loto-room-lists-193` for wilkins' archive. The bundle's page, Finger Lakes copy and `sw.js` checked identical to the release, no test-harness lines. The TestFlight archive and upload are wilkins'. Then **uploaded to TestFlight as 1.4 (193)** (wilkins: "Uploaded to TestFlight, please verify"): archive "App 12-18-26, 8.34 AM", prepared 16:34:19Z, "Uploaded to Apple" 16:35:23Z, no errors and no warnings, `uploadedBuildNumber` 193 (iOS 27.3 SDK, `App.SceneDelegate` in); its page, Finger Lakes copy and `sw.js` byte-identical to the release, no test-harness lines. Not yet confirmed installed on an iPad.

---

### Build 192 — the room box tidied, a room known in another building, links and photos (2026-12-17)

From loto-web's chat "LOTO_Web_PA-LOTO-500 Device Room warning" (2026-12-17): four Palo Alto pull warnings on
`Information_Sheet_121426` / `121526`, two of them splitting a room's numbering. Proposed to and agreed with that
chat, then wilkins: "Start build 192". Built in worktree `loto-room-links-192` on branch `room-links-192` from rev
306's `bdf2293`, committed `b27b65c`; app-only — nothing loto-web reads changes. **Released 2026-12-18** ("The release" below).

**The cases.** A — Air Handler 2 (PA-LOTO-404), its Panel 1LNL2 breaker: Device Room "Building 105 | Building 105
Room 1B-165" (the building typed into the room box) numbered in a room of its own beside ATS 1 and Transformer 1T1
(PA-LOTO-371/372, 105 | 1B-165). B — Exhaust Fan 5 (PA-LOTO-400), Panel 1LEH1: "Building 106 | Room 1B-165", the
Building box left at the unit's own building (its prefill); wilkins confirmed Building 105. C — Cooling Tower 2's DW In
valve, photographed, linked to Cooling Tower 1's (the photos show two valves); loto-web passes over a link on a row
with a photo of its own and warns on every pull. D — Chiller 3 VFD's capacitor row (PA-LOTO-386) linked to Chiller 3's:
neither has a photo, so loto-web shares nothing — and as a linked row it was never asked the label discharge question
(build 121), so it has no label wait from either side. Another chat corrected A and B on the 12/15 sheet on SharePoint
(saved 18:53); the iPad keeps the old values until they are edited there, so a re-export of 12/15 brings them back.
The build rewrites no saved unit: A, B, C and D are edited on the iPad.

**1. The room box tidied** (`deviceRoomTidy`, from `commitDeviceRoom` when either box is left, and from
`performSaveAndNew` — `settleDeviceRoomTexts` — for a Save & New made without leaving the box, as the iPad does). A
building typed before the room — the Building box's own text, a name on the facility's building list (3 letters or more,
followed by a space or , ; : |, never a hyphen: "B-116" is a room), or "Building 105" / "Bldg 4A" (a number, never a word;
put in the list's spelling when it is on the list) — goes to the Building box, but only where a room code (a digit) is
left behind; and a leading "Room" / "Rm" goes ("Room-5" → 5). A toast says what came out ("Room 1B-165, in Building 105 —
“Building 105 Room” taken out of the room box"). Left as typed: a building alone, "RM101", "Rooms 4", "Main Electrical
Room" in Building Main, "Building Automation Room", "Building 105 Room". `roomKeyOf` drops a leading Room / Rm as loto-web's
`numbering_room.loose_room` has since 2026-12-17 04:31Z (`ROOM_WORD_RE`, `buildingKeyOf`).

**2. A room known in another building** (`knownRoomPlaces`, `deviceRoomElsewhere`, `deviceRoomHintHtml`). Under the
Device Room boxes, when the row's room is known on this iPad at the facility only in OTHER buildings — saved units'
own building + room, and their rows' Device Rooms (a blank building = the unit's); the open unit left out: "1B-165 is
in **Building 105** (ATS 1, Transformer 1T1) on this iPad, not Building 106." with **Use Building 105**
(`useDeviceRoomBuilding`, the button carrying its building; up to three). Only for a room with a code of its own (a
letter and a digit — never Roof, Basement, 101, which repeat from building to building), only while the row's building
is still its unit's (the box's prefill, case B), and a unit's own building + room outranks a row's Device Room (one
mistyped row is no evidence). Known in the row's building too, another facility's, or a room nobody has: nothing. One
scan of the saved units per moment (one render's rows share it). Not a list of building+room pairs (hundreds at a site; the uncluttered-card rule). The
Building box's prefill (the unit's building) stays — most devices are in it.

**3. Links and photos** (loto-web gives a linked row its target's photo, `_linked_photo`). Linking a row that has a
photo of its own asks (`link-own-photo`): **Same device — move this photo to the extra photos** (primary) /
**Different device — don't link** / Cancel. A linked row photographed (a retake of a photo it holds — a linked row
with none shows no slot) asks (`linked-row-photo`, in place of the valve-mark question): Same device (extra photos) /
**Different device — unlink it** (the photo stays, then the valve-mark question) / Decide later. A linked row that
still holds a photo says so on its card, with **Same device — move the photo to the extra photos** beside Unlink
(`linkedRowNote`, `linkedRowPhotoToMisc`). The move (`moveSourcePhotoToMisc`) never deletes or copies: the same stored
photo (its `dbKey`) becomes one of the unit's extra photos, its valve marks (drawn for that row) left behind; a photo
also on another slot of the unit, or another unit's (a reuse), only leaves the row (`sourcePhotoMoveKind` 'drop').
A photo copied by Duplicate or Reuse Photo keeps its `dupOf` among the extra photos (without it the export's duplicate
gate would stop the export: "EXPORT BLOCKED"). Refused, the photo staying on the row and the link waiting, while a photo
is saving, with the extra photos full (30), or for a photo under a key this unit doesn't own (from before build 75's
keys). Before 192 the photo was kept silently (build 89, when loto-web didn't read the link).

**4. No Link on Kinetic, Thermal, Stored Electrical Energy or Refrigerant rows** (`linkOffered`; `showLinkDialog`
refuses them; nor are they offered as the row linked TO — the link list leaves them out and `applyLink` refuses
them, as a blank row linked to one would take its kind). loto-web numbers them with their own unit and gives them no photo, so a link shares nothing and warns
on every pull; a linked capacitor row also loses its label question. A row already linked keeps "🔗 Linked — change or
unlink" and Unlink; its card says "A Stored Electrical Energy row is numbered with its own unit: this link shares
nothing, and the label question isn't asked while it is linked. Unlink it." loto-web's chat recommends not sharing
label waits without a photo (wilkins' call).

**Review.** An independent review of the diff found one critical issue, all fixed before the commit: Same device
stripped a Duplicate / Reuse photo's `dupOf`, and the export of both units was then blocked — very likely Cooling
Tower 2's own case. Also fixed: a Save & New straight from the room box skipped the tidy; the hint fired for rooms that
repeat (Roof, Basement, 101) and trusted a mistyped row; the tidy cut real room names ("Main Electrical Room",
"Building Automation Room", "Room-5" → "-5"); a row could still be linked TO a K / T / ES / RG row; a photo under a key
the unit doesn't own would have left the row unlisted; the messages said "moved" when the photo was only taken off,
and the link went ahead when the move was then refused; Use Building N could apply another building after a change;
the tests leaked their facility and building list, and missed the valve-mark question. Left: a Reuse Photo onto a
linked row asks nothing (its card then says it has a photo of its own).

**Tests.** T39 rewritten (Different device: not linked, photo kept; Same device: linked, the photo one of the extra
photos and exported there, the link's entry + source ids), T557 (the room box: the cases above, the boxes, the toast,
roomKeyOf, the names left as typed, a Save & New from the box, column 25), T558 (the hint: saved units and a row's
Device Room, Use Building N, none when known here, at another facility, for Roof / Basement / 101, or in another
building; a unit outranks a mistyped row), T559 (a linked row photographed: same / different / later and no valve-mark
question, the card's button, full, saving, a shared photo, the export), T560 (no Link on the four kinds, the refusal, a
linked one keeps Unlink and says why), T561 (a Duplicate's photo moved stays a recorded share and the export goes out; an
older key stays; no K / T / ES / RG target). T359 and T368 (builds 123/125: a link that fills a blank row settles its
device, code and drain answer, and says so) now link to a Hydraulic row instead of a Kinetic one. T268 → build
192 / v7.186; `app-lists.json` regenerated. Suite **570 / 570 web and 570 / 570 native-mock** (2026-12-17, after the review's fixes). Checked in the browser preview (iPad size) with test units:
"Room 1B-165" in Exhaust Fan 5's row tidied to 1B-165 with the hint naming ATS 1 and Transformer 1T1 in Building 105;
Use Building 105 moved it there. Not yet tried on the iPad.

**The release** (wilkins 2026-12-18: "Release 192").
- `ios-testflight-scaffold` pushed `bdf2293..4ba957c` at 14:15:04Z (a fast-forward; code `b27b65c` + docs rev 307 `4ba957c`).
- Web: `loto-main-web` commit `999b8a3` "Promote build 192 to web (cache v7.186)"; `main` `0a9a760..999b8a3` pushed
  14:15:06Z; Azure and GitHub Pages served the page, the Finger Lakes copy and `sw.js` byte-identical to `4ba957c` by
  14:16:39Z (b192, v7.186).
- `npm run sync` in `loto-room-links-192` (Xcode 27.3): the bundled page and Finger Lakes copy identical to `index.html`,
  `sw.js` identical, no test-harness lines; `CURRENT_PROJECT_VERSION` 192 in both entries; `Info.plist` keeps the scene
  manifest. `npm run open` opened `loto-room-links-192/ios/App/App.xcodeproj` for wilkins' archive.
- The suite inside the app on the iOS 27.3 Simulator ("LOTO iOS27 iPad"), started alongside the push: 547 / 570. 22 failures
  were the SharePoint backup's tests (T158–T191), each with the badge at "waiting (offline)": the Simulator, booted since
  the Mac slept on 12-17, gave its web view `navigator.onLine` false (the Mac itself was online); build 192 changes no
  backup code. With the Simulator shut down and booted again the 23 (and T445) passed, and the full suite gave 569 / 570 —
  T445, the known timing flake. The Simulator runs left the bundle Xcode archives unchanged.
- **On TestFlight as 1.4 (192)** (wilkins: "Uploaded to TestFlight, please verify"): archive `App 12-18-26, 6.41 AM.xcarchive`
  created 14:41:42Z, prepared 14:42:43Z, "Uploaded to Apple" 14:43:56Z, no errors and no warnings (`DTSDKName` iphoneos27.3,
  `DTXcodeBuild` 27C47); `uploadedBuildNumber` 192 (the number matches); its page, Finger Lakes copy and `sw.js`
  byte-identical to `4ba957c`, no test-harness lines; its `Info.plist` names `App.SceneDelegate` with no
  `UIMainStoryboardFile`.

---

### Build 191 — what's left, the linked unit next, the office's list (2026-12-17)

wilkins 2026-12-17: "Start build 191" — the three pieces build 190 left, as its canvas drew them (boards "What's
left, building by building" and "The two registers point at each other"; notes noteRegLeft, noteAtsNext, noteRegWeb).
Built in worktree `loto-registers-191` on branch `registers-191` from rev 302's `396477e`, committed `1e7966c`;
app-only, no loto-web change. **Released 2026-12-17** ("The release" below). Counts only the units saved on THIS device (two techs at
one site each see their own).

**What's left** (Settings → Drawing registers → **What's left…**, shown when the facility Settings shows has a
register; `openDrawingLeft`). Two switches, Transformers / Transfer switches, each with what is left of it ("221
left"); building chips in the drawings' number order, each with its count left (✓ when none) — the form's building
first, else the first with something left; the heading "Bldg 4 · 1 of 5 surveyed"; a row per register row: the tag
without its prefix, ⚠ N warnings, "manual" on an MTS, location · kVA (or rating) · sheet, and on the right **Not yet**
or **Surveyed 12/17** with what is open — "· 1 different" (Different and Can't see lines), "· 2 not checked" (lines
left unanswered on the card), "· 1 to check" (warnings not checked on site), "· all matched"; green with a ✓ only when
every line matched and nothing is open; "· 2 units" when two saved units have that tag. Surveyed = a saved unit at the
facility, still of that kind, whose `drawingCheck` names that building + tag (`drawingSurveyed` — the key and filters of
build 190's `drawingTagsMatched`, less the open form). A **Not yet** row starts its unit; a **surveyed** row opens the
first unit (`editSaved`). Both close Settings, so a tap is refused while Settings shows a facility the iPad isn't set to
("Save Settings first", review: closing would drop the unsaved pick).

**Starting a unit already picked** (`startDrawingUnit`, from What's left or the linked unit next). Refused while a
photo is still saving, over a unit in progress ("Save or discard the unit on the form first"), and at another facility;
a saved unit only opened (nothing changed, build 140) is closed as Save & New closes it (`settleSavedUnit`). The new unit:
the type (Transformer / ATS), the name = the tag without its prefix, the building = the form's when it is that building
(its room kept), else the facility's building list entry for it ("Bldg 4" = "Building 4", `drawingBldgKeys`, room
blank — the room comes from the tech, never the drawing); no list entry: building blank, the toast names the drawing's.
Its questions then run as on any new unit; the drawings card comes where the pick would (after a transformer's template,
after an ATS's voltage) with that row already picked — `_drawingStart` (this form session, kind, facility), taken once by
`maybePickFromDrawings` (`takeDrawingStart`). Renamed before then (the name no longer one of the row's names) it is
another unit: the normal pick list. **Not this one** on a started card clears the tag's name and opens the pick list;
Ask me later leaves it unmatched, as on any unit.

**The linked unit next** (Save & New → `offerOwnPumps(entry).then(v => v == null ? offerDrawingNext(entry) : v)`). A
unit matched to the drawings is offered what the cross-ref tab wires to it — a transformer its transfer switches, a
switch its transformers (`drawingLinkedUnits`): "Next, wired to T-3EM?", each not yet surveyed with its location and
side / relation ("normal side: Secondary feeds the N terminal"), already surveyed ones with a tick and their status;
**Start <tag>** per one left (it starts as above: building and room carried when it is the same building),
**Something else**. Nothing is asked when none is left, or the unit has no link or no match. Links are found by tag
(`drawingXrefOf`); by building too only where a tag is drawn in two buildings (Palo Alto's cross-ref gives "Bldg ME"
on two links whose transformers are in Bldg 5 and 6 — a strict building match would drop them; build 190's
`drawingLinksOf` uses the same rule). On the real registers 86 transformers (up to 5 links) and 37 switches (up to 8)
offer something.

**The office's list** (`office/Drawing_Checks_<MMDDYY>[_<facility>].xlsx` in the export ZIP, only when there is
something on it; `drawingOfficeRows`, `drawingOfficeWorkbook`; manifest `files.drawingChecks`, `''` without one). For
the VA's subject matter expert and a corrected, dated copy of the register (canvas noteRegWeb; the register itself is
never overwritten): one sheet "Drawing checks", a filter on its header row — Facility, Building, Room, Equipment ID,
LOTO ID, Kind, Drawing tag, Sheet, Drawing set, Checked on, Item, The drawings say, In the field, What the label says,
Register file. A row per line marked **Different** (with what the label says) / **Can't see** / left unanswered (**Not
checked**), per drawing warning **Not checked on site**, and per ATS Transition / Bypass-isolation left to **Look up
later** (Transition never on a manual switch); never a matched line or a checked warning. The units of the export (the
open form standing in for its saved copy; a check older than the unit's type is skipped). The facility in the name
when every row is from one. In `office/`, not beside `info_sheets/`: loto-web takes only `info_sheets/*.xlsx`,
`entries.json` and `photos/` from a ZIP (its SharePoint unpack and its manual import) and reads only
`counts.missingPhotos` from the manifest; a copy unzipped into a site's info-sheet folder lands in a subfolder its
nightly pull doesn't list (review). A failure making it leaves it out with a toast — the export goes on.

**Review.** An independent review of the diff found no critical bug and 9 issues (2 medium), all fixed before the
commit: a row's tap closed Settings and dropped a facility picked there and not saved; a started unit kept its row when
renamed, and "Not this one" on it never offered the pick list; no refusal while a photo was saving; a unit opened from
the list blocked the next start; lines left unanswered showed "✓ Surveyed" and were missing from the office's list; a
malformed check (a hand-edited backup) could stop the export; the file's facility came from the wrong units; links
matched by tag only (now by building where a tag repeats); the office file beside `info_sheets/` (now `office/`).

**Tests.** T553 (What's left: the switches, chips, heading, rows and statuses, a start in another building from the
building list and without one, its card with no pick list and its prefill, a surveyed row opens, nothing over a unit in
progress, the button only with a register), T554 (the linked unit next: the question, Something else, Start → the
switch with its card and prefilled feeds, nothing asked back, the link's status, no link no question), T555 (the office's
list: file, folder, manifest, header, filter, every kind of row, a full row, nothing → no file, malformed checks, a line
left unanswered on What's left), T556 (the review's start paths: Settings' facility, a photo saving, a unit only opened,
renamed, Not this one, the cross-ref by building). T268 → build 191 / v7.185; `app-lists.json` regenerated (build 191).
Suite **565 / 565 web and 565 / 565 native-mock** (`APP_BASE=http://localhost:8810 node tests/fuzz/run_suite.mjs`, 2026-12-17, after the review's fixes). Checked in the browser preview (iPad size) with both real Palo Alto registers imported: What's left on
Bldg 4 (8 transformers, 5 switches); 1C2 started from it → its template → its card with no pick list → the primary feed
prefilled; ATS-3 saved with Save & New → "Next, wired to ATS-3?" offering T-3EM and ET-2A; Start ATS-3 from T-3EM →
its voltage → its card. Not yet tried on the iPad.

**The release** (wilkins 2026-12-17: "Release 191", then — while the Simulator suite ran — "Just push, promote, sync
and open xcode").
- `ios-testflight-scaffold` pushed `396477e..fef1198` at 15:21:41Z (a fast-forward; code `1e7966c` + docs rev 303 `fef1198`).
- Web: `loto-main-web` commit `0a9a760` "Promote build 191 to web (cache v7.185)"; `main` `82238db..0a9a760` pushed
  15:21:47Z; Azure and GitHub Pages served the page, the Finger Lakes copy and `sw.js` byte-identical to `fef1198` by
  15:23:02Z (b191, v7.185).
- `npm run sync` in `loto-registers-191` (Xcode 27.3): the bundled page and Finger Lakes copy identical to `index.html`,
  `sw.js` identical, no test-harness lines; `CURRENT_PROJECT_VERSION` 191 in both entries; `Info.plist` keeps the scene
  manifest. `npm run open` opened `loto-registers-191/ios/App/App.xcodeproj` for wilkins' archive.
- The suite inside the app on the iOS 27.3 Simulator ("LOTO iOS27 iPad"), finished after the push at wilkins' word:
  564 / 565 in 203 s, T445 failing (build 190's known timing flake — a UV-lights redraw and scroll, an area 191 does not
  touch) and passing when rerun alone (1 / 1). The Simulator runs left the bundle Xcode archives unchanged.
- **Uploaded to TestFlight as 1.4 (191)**: archive `App 12-17-26, 7.24 AM.xcarchive` created 15:24:04Z, prepared 15:24:08Z;
  the build reached Apple by 15:24:37Z, then Xcode waited on "App Store Connect analysis response" (Apple's check — build
  190's took about 1.5 minutes, this one was still waiting at 15:32Z); wilkins had to leave with the Mac, which slept
  15:32–16:08Z. On wake the first requests failed with "A server with the specified hostname could not be found" (-1003,
  no network yet); Xcode asked for new upload instructions, sent the App.ipa again whole (2,569,148 bytes, 16:08:43Z) and
  logged "Uploaded package is processing" / "Upload succeeded" at 16:12:54Z. Recorded as "Uploaded with warnings": two
  "A non-validation error occurred during validation — Skipping validation" (-1003, -19220), the hostname warning, and
  `DTAppAnalyzerExtractorOutput-….zip` "failed to upload" — Xcode's own pre-check and its side file, lost to the network,
  not a finding about the app; Apple still checks the build while processing it and emails if it fails. No errors;
  `uploadedBuildNumber` 191 (the number matches); its page, Finger Lakes copy and `sw.js` byte-identical to `fef1198`, no
  test-harness lines; `DTSDKName` iphoneos27.3; its `Info.plist` names `App.SceneDelegate` with no `UIMainStoryboardFile`.
- **Installed on wilkins' iPad** 2026-12-17 (wilkins: "Installed 191 on my iPad"). The drawing registers imported under
  build 190 stay on the device. What's left, the linked unit next and the export's office list not yet tried there.

---

### Build 190 — drawing registers: transformers and transfer switches from the one-lines (2026-12-16)

**Asked.** wilkins 2026-12-16 shared `Palo_Alto_Transformer_Shutoff_Register_121626.xlsx` ("I had claude go through the
electrical drawings for Palo Alto to verify transformer shutoffs and any specific information (backfeeds, etc)"), then a
matching `Palo_Alto_ATS_Shutoff_Register_121626.xlsx`; both were mocked up on the canvas (pages `xreg` and `xats`) and
reviewed. Decisions that day: drop the building prefix ("DP3", not "4_DP3"); the not-yet-surveyed list in the Equipment ID
box ("I am fine with your revised approach"); one register per facility ("If I get 1 lines, I want this for other sites
as well, namely the other 2 palo alto sites"); an ATS's transition type and bypass "should stay in the app's record, let
me record it either in the field or later after researching the model"; the five MTS "Leave them as ATSs"; both
registers in one build ("Might as well do both, no?"); then "Start build 190". Memory: `loto-transformer-register.md`.
Built in worktree `loto-registers-190` on branch `registers-190` from rev 298's `cc0bf6c`, committed `43ba69b`;
second-review fixes `7ba0c66`; app-only, no loto-web change. **Released 2026-12-17** ("The release" below).

**The registers.** Read from the 2021 one-line set (Bldg 710 from the 2015 design set, not as-built); **not
field-verified**. Transformer register (Rev 1): 221 transformers, one row each on "All transformers" (Building, tag as
drawn, sheet, drawing set, location, kVA, primary / secondary V, Primary shutoff, Fed from, Secondary shutoff, Secondary
lands on, Special considerations, Drawing conflicts, Field-verify items, asset match). ATS register: 75 switches (70 ATS,
5 MTS) on "All transfer switches" (tag, Other names for this switch, type, rating, transition, bypass, normal /
emergency source panel and breaker, load side, other sources or stored energy, special considerations, maker from the
asset list) and 92 links on "Transformer cross-ref" (title row, headers on row 2). Cells use one style: a kind, the tag
as drawn, then details ("PNL 4_4EMDP, Rm C140, 208V", "CB 4_4ATS-3, Square D (LA), 300 A").

**Settings → Drawing registers** (under the facility's buildings): **Import register…** reads an .xlsx for the facility
Settings shows (`readWorkbookSheets`, ExcelJS). `drawingTableOf` finds each table by its header names in a sheet's first
10 rows — the cross-ref (both tags + "Side of the switch"), the switches (Building + tag + a source panel column), the
transformers (Building + tag + Primary shutoff); a Read me tab and the per-building tabs (no Building column) are passed
over, column order doesn't matter. The kind found on the most rows wins (`drawingRegisterFromSheets`). One file may hold
one kind or all three: a kind it lacks stays as it was. The preview lists the counts and the drawing sets. Stored in the
photo database's `metadata` store (`drawing_registers`: `{ code: { transformer, ats, xref: { rows, file, sheet, at } } }`),
not localStorage: the two are about 260 KB. Each iPad imports it. **Write-once:** an import, **Remove** and a put-back
(**Earlier…**) keep the set they replace in `drawing_registers_earlier` (`{ code: [set + until] }`, newest first, five a
facility, one copy of the same register — `drawingSetSig`), and every write reads, merges and writes both keys in one
transaction under the tab's claim (`drawingRegsTx` → `claimedMetadataTx`), never from this tab's memory: a memory copy
that never loaded, a slow launch's late read (`_drawingRegsWrites`) or a second tab can't drop another facility's set
(review fix). Read at launch once the photo database opens (`loadDrawingRegisters`), and again from Settings if that read
failed. Clear all data clears them with the rest of the store.

**Matching** (`drawingMatches`): letters and digits only, any case, against the tag as drawn, the tag without its
building prefix (`drawingShortTag` — stripped only when it is that row's building's: "Bldg 4" → `4_`, "Fisher House (FH)"
→ `FH_`; "ATS-A", "50DS-50" keep theirs), the "Other names" (quoted names: "ATS 9-PH-1", a field label) and the asset
list's name; the unit's building first. Palo Alto's units say "Building 100", the registers "Bldg 100": both key to "100"
(`drawingBldgKeys`). An empty query lists the building's rows no saved unit (or the open one) was matched to — **"Not yet
surveyed"** (`drawingTagsMatched`, by building + tag, counting only units still of that kind).

**On a unit.** A new **Transformer** at a facility with a register is asked **"Which transformer is this?"**
(`pickFromDrawings`, `drawingPickOverlay`) before build 184's primary feed (`askPrimaryFeedForTemplate` →
`maybePickFromDrawings`); an **ATS** (type, or the ATS - Generic template) before build 153's feed questions
(`askAtsFeeds`). Skip / Not on the drawings records `drawingSkipped` and is not asked again on that unit; a facility
without a register is never asked. The **Equipment ID box** lists matches (or Not yet surveyed) while it is typed in and
no dialog is up (`drawingIdInput`); a pick there runs the same card. Both lists mark a row another unit was already
matched to ("✓ already surveyed: T-3EM") and say how many more there are past what they show (the picker 30, the box 6:
"+ 10 more — type the tag to find them"). The **check card** (`drawingCardDialog`): the tag
(no prefix), building, location, size, sheet and drawing set, "not field-verified"; per line **Matches / Different / Can't
see** — a transformer's Primary shutoff (fed from …) and Secondary shutoff (feeds …), a switch's Emergency source
(generator side), Normal source (utility side) and Load side. **Different** asks the label's panel and breaker in their
own boxes (a switch's feeds: the panel; review fix — one box had gone into the panel question). An automatic switch adds
**Transition** (Open / Closed / Delayed / Look up later) and **Bypass-isolation** (Yes / No / Look up later); an MTS
(`drawingIsManual`) only the bypass. The drawing's warnings (Special considerations, and on a switch its load side's other
sources — `drawingWarningsOf`) and its notes; **Linked on the drawings** — the cross-ref tab's links (`drawingLinksOf`:
"Transfer switch 4ATS-2: this transformer feeds the emergency source board", "Transformer ET-2A: fed directly from the
load terminals"; 86 of Palo Alto's transformers and 37 switches have one); **To verify on site** — the row's Field-verify
items (`drawingVerifyOf`). **Use the checked lines** stores the check; Not this one / Ask me later store nothing. A tap
beside the card closes it only while nothing is answered, and an answer keeps the card's scroll (`drawingCardScroll`).
The card's text drops the row's own building prefix — its short name, or a prefix most of that building's tags carry
(`drawingBldgPrefixes`: Therapy Pool's POOL_) — and keeps another building's (`drawingShowText`; "ME_Bldg 5" stays).

**What fills.** Only checked lines, through the questions (never rows directly; `drawingPrefillFor`):
- Transformer: Matches → the primary feed's panel = the Fed-from panel and breaker = the CB's tag; a DISC or fused (FU)
  primary is the switch itself (the panel box, "The drawings show a disconnect switch"); the secondary main = the panel it
  lands on and the CB; the drawn voltage is the lit chip ("The drawings say 480V"). Different → what was typed ("As you
  typed it on the drawings card"); only a breaker typed (the panel as drawn, its breaker labelled otherwise) keeps the
  drawing's panel with that breaker ("The panel from the drawings (checked); the breaker as you typed it"). Can't see →
  nothing. Panel kinds read: PNL, PANEL, SWBD, SWGR, MCC, DISC, BD, DISTR,
  BUS, TAP, SW, EP, MTS, ATS, IPC; prose ("None drawn", "200 A, 3-pole breaker, position 3 of …"), XF, GEN, MTR and
  "MAIN … SWITCHGEAR" fill nothing. On the real registers: primary and secondary on 218 of 221 transformers; a switch's
  emergency panel on 62 of 75, normal on 65.
- ATS: the emergency and normal panels into the two feed questions (Location "Panel …").
- The name box takes the tag without its prefix where it still holds the type, a template, nothing, or part of the
  row's name typed to find it ("3em" → T-3EM, on a first match only); a name of the row's own as typed (a label's
  "ATS 9-PH-1") stays.
- A unit matched later (the Equipment ID box, the banner) rewrites no row: a transformer's "+ Add the primary feed" /
  secondary main questions start from it; an ATS's feed rows take the panel only where their Location is still blank
  (`fillFromDrawingsWhereMissing`).
- An ATS's **ATS make** shows "the asset list says ASCO — check the data plate" and the Backfeed list "— on the drawings"
  beside UPS / portable generator / tie breaker / PV (`drawingMakerChoice`, `drawingBackfeedHints`): suggestions, never
  ticked. **Transition** and **Bypass-isolation** are ATS unit questions (`atsTransition`, `atsBypass`), changeable
  there, never on the sheet, never asked at Save & New. The card opens with the unit's own answers and writes back what
  it shows (cleared there, cleared on the unit); a manual switch (`drawingCheck.manual`) asks no Transition in its
  questions either, unless one was given.

**The banner** (`drawingBanner`, above the form; `paintDrawingBanner` from `renderUnitQuestions`): "From the drawings:
T-3EM · sheet E-007 · not field-verified · 1 to check", each open warning with **Checked on site** (records the date), a
checked one in green; **Drawings** reopens the card (or, with the register gone from the device, what was checked).
**Save & New** lists open warnings as a notice (`collectSaveNotices`). The transformer's **Photograph each breaker** list
carries them at its top with the same button (`xfmrPhotoListWarnings`).

**What is kept.** `unitAnswers.drawingCheck` — `{ v: 1, kind, tag, name, building, sheet, set, file, at, lines: { key:
{ label, drawn, sub, a: matches|different|cantSee, panel?, bkr?, text? } }, warnings: [{ text, checked }], notes?, pre,
links?, verify?, makerHint?, backfeedHints?, manual? }` — plus `atsTransition` / `atsBypass`, `drawingSkipped`. They ride in entries.json's
`unitAnswers` only (§7); **the Information Sheet's cells are unchanged** and loto-web needs nothing. A check whose kind no
longer matches the unit's type (changed after the match) is hidden, not counted, and dropped at save and from the open
unit's export (`drawingCheckOfForm`, `dropStaleDrawingCheck`); a copy of a unit (`executeDuplicate`) starts without the
check, the skip and the nameplate answers. `answersAsSaved` now deep-copies objects (an export's snapshot never shares the
form's).

**Review.** An independent review of the diff found five issues, all fixed before the commit: the register writes
(merged from memory — could drop another facility's set or the Earlier sets), Different's one box, a check surviving a
type change, rows looked up by tag alone (now building + tag), and small ones ("12,470" read as 470 V; "Bldg 4 (Main
Hospital)" as the prefix "Main Hospital"; the shared answers object; the ATS questions' session check).
A second, in-depth review (xhigh, wilkins: "Run another in depth /code-review") found 13, all fixed: the cross-ref tab
and the Field-verify column were read but never shown (78 of the 92 links are in no transformer's Special
considerations); Different with only a breaker typed filled nothing; a pick from the Equipment ID box kept the typed
fragment as the name; the card jumped to its top on every answer and a tap beside it lost every answer; a search offered
an already-matched tag unmarked; the picker said nothing past 30; an MTS still asked Transition in its questions; the
card couldn't clear Transition / Bypass; Therapy Pool's POOL_ prefix stayed; a launch read overtaken by a failed write
left the registers unread; and the block's comment said three earlier sets (five are kept).

**Tests.** T549 (import by headers, a real .xlsx, matching, the cell style, write-once with five Earlier, merge on write,
the late read), T550 (transformer: pick, card, prefills, banner, Save & New, photo list, Different / Can't see, type
change, Skip, no register), T551 (ATS: feeds, Transition / Bypass, suggestions, MTS, the late match from the Equipment ID
box), T552 (entries.json only, sheet cells unchanged, not-yet-surveyed, copies); the second review's fixes are checked in
the same four (another building prefix, the picker past 30, a read again; the links and Field-verify items on the card
and kept, a breaker-only Different, a typed fragment, the card's scroll and a tap beside it; a cleared Transition, the
MTS's questions; already-surveyed marks). T268 → build 190 / v7.184;
`app-lists.json` regenerated (build 190). Suite **561 / 561 web and 561 / 561 native-mock** (`APP_BASE=http://localhost:8809
node tests/fuzz/run_suite.mjs`, 2026-12-16; again after the second review's fixes, commit 7ba0c66). Checked in the browser preview with both real registers imported for Palo
Alto: the transformer flow on T-3EM (primary feed "DP3 bkr T3-EM" 480V, secondary main "XF T-3EM Sec Disc" 208V, the
banner and photo-list warning) and the ATS flow on ATS-3 ("Panel 4EMDP"; a Different panel; Transition / Bypass in the
questions). Inside the app on the iOS 27.3 Simulator (2026-12-17, the release step, §8 "Versioning"): **560 / 561 in each of
two runs**, a different timing check failing each time and passing in the other run: T484 (build 160's Custom… chip: a
second tap's focus) in the first, T445 (build 145's unit questions: a scroll landed a few pixels off 250 ms after the
jump) in the second; build 190 changes neither area. Not tried on the iPad.

**Left for build 191.** Settings' full building-by-building what's-left list; an office list of Different / Can't see
lines; offering the linked next unit (a transformer's ATS) on Save & New. The two other Palo Alto divisions get their own
registers when their one-lines are read (same workbook layout).

#### The release (2026-12-17)

wilkins: "Release 190".
- Docs rev 299 committed `610fafd`; `ios-testflight-scaffold` pushed `cc0bf6c..610fafd` at 14:13:50Z (a fast-forward;
  code `43ba69b` + `7ba0c66`).
- Before the push, the release step (§8 "Versioning"): the suite inside the app on the iOS 27.3 Simulator ("LOTO iOS27
  iPad"), 560 / 561 in each of two runs (T484, then T445 — timing checks in areas 190 does not touch, each passing in the
  other run).
- Web: `loto-main-web` commit `82238db` "Promote build 190 to web (cache v7.184)"; `main` `ac86920..82238db` pushed
  14:14:00Z; Azure Static Web Apps CI/CD (14:15:03Z) and pages-build-deployment (14:16:35Z) both succeeded; Azure and
  GitHub Pages served the page, the Finger Lakes copy and `sw.js` byte-identical to `610fafd` by 14:16:21Z (b190, v7.184).
- `npm run sync` in `loto-registers-190` (Xcode 27.3): the bundled page identical to `index.html`, no test-harness lines;
  `CURRENT_PROJECT_VERSION` 190 in both entries; `Info.plist` keeps the scene manifest. `npm run open` opened
  `loto-registers-190/ios/App/App.xcodeproj` for wilkins' archive.
- **On TestFlight as 1.4 (190)** (wilkins: "Uploaded to TestFlight"): archive `App 12-17-26, 6.18 AM.xcarchive` created
  14:18:44Z, prepared 14:18:57Z, "Uploaded to Apple" 14:20:14Z, no errors and no warnings (`DTSDKName` iphoneos27.3,
  `DTXcodeBuild` 27C47); `uploadedBuildNumber` 190 (the number matches); its page, Finger Lakes copy and `sw.js`
  byte-identical to `610fafd`, no test-harness lines; its `Info.plist` names `App.SceneDelegate` and Main with no
  `UIMainStoryboardFile`. Installed on wilkins' iPad 2026-12-17, and both Palo Alto registers imported there (Settings → Drawing
  registers, facility Palo Alto; wilkins: "Installed on my iPad, imported both registers"). Any other iPad imports them the same way.

---

### Build 189 — the UIScene life cycle: 1.4 (188) closed at launch on iOS 27 (2026-12-16)

**Asked.** wilkins 2026-12-16, after installing TestFlight 1.4 (188): "The app (188) now crashes when opening on my ipad"; then "Build it as 189".
Decision record: `LOTO Information Sheet App/docs/decisions/ios-27-scene-life-cycle-b189.md`. Built in worktree
`loto-scene-189` on branch `scene-189` from rev 293's `00658bd`, committed `f7a2109`. **Released 2026-12-16** (see "The release" below).

**Why 188 closed.** 188 was the first archive from Xcode 27.3 (iOS 27.3 SDK). iOS 27 stops at launch any app built with
the iOS 27 SDK that does not use the UIScene life cycle, and the app still used the app-delegate one (`UIMainStoryboardFile`,
no `UIApplicationSceneManifest`). Reproduced on an iOS 27.3 Simulator, whose log said "Application failed to launch:
UIScene life cycle is required for apps built with this SDK"; the same build opened on iOS 26.4. 188's own change (the
photo list's marks, web-only) was not the cause, and nothing on the iPad was touched: the app stopped before its page
loaded. The pre-upload check had been an unsigned device build only (it compiles; nothing runs), and §8 had said to run
the suite in the Simulator before the first Xcode 27 upload.

**The change.**
- `Info.plist`: `UIApplicationSceneManifest` — one window scene (`UIApplicationSupportsMultipleScenes` false),
  `UISceneDelegateClassName` `$(PRODUCT_MODULE_NAME).SceneDelegate`, `UISceneStoryboardFile` Main. The app-level
  `UIMainStoryboardFile` moves into it, so UIKit builds the scene's window from Main.storyboard (its
  `LotoBridgeViewController`, which registers TextRecognition) and no second window.
- `AppDelegate.swift`: `SceneDelegate` (a `UIWindowSceneDelegate`, in the same file as TextRecognition so
  `project.pbxproj` needs no new file). Under scenes UIKit no longer calls `AppDelegate`'s open-URL and user-activity
  methods, so `scene(_:openURLContexts:)` and `scene(_:continue:)` pass them to Capacitor's `ApplicationDelegateProxy`
  as `AppDelegate` did (the App plugin's `appUrlOpen`; the backup sign-in's `lotocollector://backup-link?code=…`,
  build 101). A URL or activity that launched the app (`connectionOptions`) is kept and handed over in
  `sceneDidBecomeActive`, once the bridge and its plugins are loaded. `AppDelegate` keeps its methods (unused under scenes).
- Capacitor 8.3.4 has no scene code of its own and needs none; no plugin looks up the app delegate's window. The page
  saves on `visibilitychange`, which WKWebView fires the same way under scenes.
- Bump to build 189 / cache v7.183 / Xcode 189; no other web change.

**Tests.** T548 (reads `Info.plist` as XML: one application scene naming `SceneDelegate` and Main, no app-level storyboard;
and `AppDelegate.swift`: the class, its URL and activity hand-overs to `ApplicationDelegateProxy`, a launch URL kept and
handed over when active; inside the Simulator the files are not served, and the app running the suite is the check).
T268 bumped to 189 / v7.183. Suite **557 / 557 web, 557 / 557 native-mock, 557 / 557 inside the app on the iOS 27.3
Simulator and 557 / 557 on iOS 26.5** (`SIMNAME="LOTO iOS27 iPad"` / `"LOTO Test iPad"` `tests/run-sim-suite.sh`, real
native filesystem). On iOS 27.3 (Release build): the app opens; `lotocollector://backup-link?code=…` reached the page with
the app running and when the link launched it (the page's "That sign-in was not started here" toast: no sign-in was
started, so nothing was sent); background → foreground resumed and autosaved. On iOS 26.4: an app holding a draft as 188
kept it when 189 was installed over it. On wilkins' iPad (iOS 27), 1.4 (189) from TestFlight opens (wilkins: "It opens").

#### The release (2026-12-16)

wilkins: "Release 189".
- `ios-testflight-scaffold` pushed `00658bd..5f7381a` at 21:27:27Z (a fast-forward; code `f7a2109`, docs rev 294).
- `npm run sync` in `loto-scene-189` (Xcode 27.3): the bundled page, Finger Lakes copy and `sw.js` identical to the commit,
  no test-harness lines; `CURRENT_PROJECT_VERSION` 189 in both entries; `Info.plist` carries `UISceneDelegateClassName`.
  Xcode still had the 188 project open from that release; it was closed there, and `npm run open` opened
  `loto-scene-189/ios/App/App.xcodeproj` as the only project, for wilkins' archive. The new release step (§8 "Versioning")
  was met before the push: this commit's suite ran inside the app on the iOS 27.3 and 26.5 Simulators.
- Web: `loto-main-web` commit `ac86920` "Promote build 189 to web (cache v7.183)"; `main` `66d83b3..ac86920` pushed
  21:28:04Z; Azure Static Web Apps CI/CD (21:29:35Z) and pages-build-deployment (21:28:45Z) both succeeded; Azure and
  GitHub Pages served the page, the Finger Lakes copy and `sw.js` byte-identical to `5f7381a` by 21:29:56Z.
- **on TestFlight as 1.4 (189)** (wilkins: "Uploaded to TestFlight"): archive `App 12-16-26, 1.28 PM.xcarchive` created 21:28:26Z, prepared
  21:28:39Z, "Uploaded to Apple" 21:31:12Z, no errors and no warnings (`DTSDKName` iphoneos27.3, `DTXcodeBuild` 27C47);
  `uploadedBuildNumber` 189 (the number matches); its page, Finger Lakes copy and `sw.js` byte-identical to `5f7381a`;
  its `Info.plist` names `App.SceneDelegate` and Main with no `UIMainStoryboardFile`. **Opens on wilkins' iPad**
  (wilkins: "It opens"). **1.4 (188) expired** in App Store Connect → TestFlight (wilkins: "188 has been expired").
- Next free build: 190.

---

### Build 188 — the transformer's photo list asks for each breaker's mark (2026-12-16)

**Asked.** wilkins 2026-12-16: "For the transformer main prompt to take the photos after the information is noted, it
doesnt ask to mark the arrows in the photos after, i have to do that manually. Can the prompt include marking the
Primary/secondary photos as well. Does that make sense?" Then "Build it as 188". Decision record:
`LOTO Information Sheet App/docs/decisions/transformer-prompts-b184.md`. Built in worktree `loto-xfmr-mark-188` on branch
`xfmr-mark-188` from rev 290's `dc0acc7`, committed `b778ab3`; app-only. **Released 2026-12-16** on the web and on TestFlight as 1.4 (188) (see "The release" below).

**Why it didn't ask.** The mark prompt already existed: Settings → "Ask me to mark the valve after each source photo"
(on by default; `valveMarkPromptEnabled`) opens the marker ("Where is the Breaker?") after a source photo lands
(`promptValveMarkAfterPhoto`, build 92). It opens only when no other dialog is up (`anyDialogOpen`), and build 184's
**Photograph each breaker** list is a dialog (`xfmrPhotoOverlay`), so no photo taken from it was ever asked. A photo from
the card was.

**The change.**
- `anyDialogOpen(exceptId)` leaves one overlay out, and `promptValveMarkAfterPhoto` leaves out the photo list: after a
  primary feed, secondary main or alternate source photo taken from the list, the marker opens on top of it (the later
  `.dialog-overlay` in the page; same z-index). **Save** or **Skip** goes back to the list; saving repaints it
  (`saveValveMarks` → `paintPhotoSlot`). A retake from View asks again (a new photo reference has no marks).
- The Data Plate and the Arc Flash Label get no marker, as before (only `source_N` slots are marked).
- The Settings switch still decides: off, nothing opens after the photo.
- The list's source rows (`xfmrPhotoItems`: `markable`, `marked`) say **"✓ Taken, marked"** once every device on the row
  has its mark on that photo (`fittingMarks` ≥ `valveMarkSlots`, what the export ships). A taken, unmarked row shows
  **📍 Mark** (`xfmrPhotoMark`: the same marker, over the list), and the count adds **"· N not marked"**. "Done" still means
  taken: the list's opening after the questions and Save & New's check are unchanged. The intro line adds "Mark each
  breaker (📍): tap where it is in its photo — loto-web starts its ID box and arrow there."
- No loto-web change: the marks ship as before (entries.json, the sheet's col 12, the CSV).

**Tests.** T547 (with the setting on: the marker over the list after the primary feed photo, Save back to "Taken,
marked"; Skip on the secondary main leaves Mark and "1 not marked", and its Mark button opens the marker; the data plate
gets none; with the setting off nothing opens but the row offers Mark). T268 bumped to build 188 / v7.182. The suite turns
the prompt off for every other test, so T540 is unchanged. Suite **556 / 556 web and 556 / 556 native-mock**
(`APP_BASE=http://localhost:8807 node tests/fuzz/run_suite.mjs`, 2026-12-16). Checked in the browser preview: a drawn panel
photo on the primary feed opened "Where is the Breaker?" over the list; a tap and Save showed "✓ Taken, marked"; a skipped
secondary main showed 📍 Mark and "2 of 4 done · 1 not marked". Not run inside the Simulator; not tried on the iPad.

#### The release (2026-12-16)

wilkins: "Release 188".
- `ios-testflight-scaffold` pushed `dc0acc7..60a9510` at 18:43:24Z (a fast-forward).
- `npm run sync` in `loto-xfmr-mark-188`: the bundled page, Finger Lakes copy and `sw.js` identical to the commit;
  `CURRENT_PROJECT_VERSION` 188 in both entries.
- **Xcode did not open.** The Mac is on macOS 27.3 and Xcode 26.6 does not run there: `open -a Xcode` failed with
  LaunchServices error -10664 (the app is not compatible with this macOS), and `npm run open` handed `App.xcodeproj` to
  Visual Studio Code instead. The App Store's Xcode 27.3 (2026-12-14, 3.2 GB, macOS 26.6 or later) carries the iOS 27 SDK
  that the upload warning 90725 asks for from April 2027. wilkins installed it (Xcode 27.3, build 27C47) and accepted its
  license; until then `git` and `xcodebuild` refused with "You have not agreed to the Xcode license agreements" (an alert
  that kept coming back while tools ran `git`). With the iOS 27.3 SDK, an unsigned Release build for a generic iOS device
  (`xcodebuild … CODE_SIGNING_ALLOWED=NO build`, derived data in a scratch folder) succeeded; its only warnings were in
  Capacitor's plugins (`@capacitor/app`, `camera`, `filesystem`), none in `AppDelegate.swift`. `npm run open` then
  opened `loto-xfmr-mark-188/ios/App/App.xcodeproj` in Xcode 27.3.
- Web: `loto-main-web` commit `66d83b3` "Promote build 188 to web (cache v7.182)"; `main` `3b36729..66d83b3` pushed
  18:44:37Z; Azure Static Web Apps CI/CD and pages-build-deployment both succeeded; Azure and GitHub Pages served the page,
  the Finger Lakes copy and `sw.js` byte-identical to `60a9510` by 18:46:26Z.
- **on TestFlight as 1.4 (188)** (wilkins: "Uploaded to TestFlight"): archive `App 12-16-26, 12.09 PM.xcarchive` created 20:09:44Z,
  prepared 20:09:49Z, "Uploaded to Apple" 20:11:18Z, no errors and **no warnings**: the first upload built with the iOS
  27.3 SDK (`DTSDKName` iphoneos27.3, `DTXcodeBuild` 27C47), so warning 90725 is gone. `uploadedBuildNumber` 188 (the
  number matches); its page, Finger Lakes copy and `sw.js` byte-identical to `60a9510`. The suite has not yet run in an
  iOS 27 Simulator (its runtime was still downloading); not yet confirmed on wilkins' iPad.
- Next free build: 189.
- **1.4 (188) closes at launch on iOS 27** (wilkins: "The app (188) now crashes when opening on my ipad"): built with the iOS 27.3 SDK on the
  app-delegate life cycle. Fixed by build 189 (above).

---

### Build 187 — a Breaker's Location starts on Panel (2026-12-15)

**Asked.** wilkins 2026-12-15: "When i select a breaker as a device, the default click for location should be Panel,
then let me enter the panel name. I would like all other normal locations be available, just that Panel is
pre-selected first." Then, while it was being built: "Breaker with padlock does not need to default to panel, just
breaker on its own".

**What it does.** Picking Device = **Breaker** (`handleDeviceTypeChange`) on a row whose Location is still blank sets
Location to **Panel** and puts the cursor in the Panel ID box (`src_locid_<n>`, build 88's `LOCATION_ID_PREFIXES`), so
the panel name is typed next; it saves as "Panel LP-1", as before, and a name never typed leaves a bare "Panel". On the
card the Panel chip is lit; On Equipment, On Wall, MCC, the rest of the list, Custom… and More… all stay a tap away, and
a pick of one replaces Panel. `breakerStartsOnPanel(src)` leaves the Location alone when:
- the row already has one (picked, MCC with its ID, or custom);
- the Device is anything else — Breaker w/Padlock, Disconnect, Switch, VFD - Upstream Breaker;
- the row is a feeder, primary feed, secondary main or alternate (its Location carries the role);
- the row is a damper's (its own Location list has no Panel).
Electrical sources have no default Location (`SOURCE_DEFAULTS`), so a new breaker row meets the blank case.

**What loto-web gets.** Nothing new: "Panel" / "Panel <name>" is the Location text it already reads.

**Built** in worktree `loto-breaker-panel-187` on branch `breaker-panel-187` from rev 286's `84420b6`: `1373e60` (code,
T546, T268 → build 187 / v7.181, header b187, `app-lists.json` build 187). **Tests:** T546 (Breaker → Panel lit, ID box
focused, "Panel LP-1" saved; every other Location on the list and On Wall replacing Panel; an existing Location kept;
Breaker w/Padlock, Disconnect, Switch and VFD - Upstream Breaker leave it blank; a feeder row left alone). Full suite
**552 / 555 web** in the app's browser pane: T268 failed only on its stale 186 pin (re-run after the bump: pass), and
T445 / T446 (a focused box scrolled off the screen) fail the same way on build 186 in that same pane (1024×768), so the
pane, not this build. Seen in the preview: Breaker picked → Panel chip lit, Panel ID box open. Not run in the native mock
or the Simulator; not seen on the iPad.

#### The release (2026-12-15)

wilkins: "Release it".
- `ios-testflight-scaffold` pushed `84420b6..1373e60` (a fast-forward).
- `npm run sync` in `loto-breaker-panel-187` at 2026-12-16 02:53:50Z: the bundled page has `APP_BUILD = 187`.
  `npm run open` opened the project in Xcode.
- **on TestFlight as 1.4 (187)**: archive `App 12-15-26, 6.54 PM.xcarchive` created 2026-12-16 02:54:09Z, "Uploaded with warnings" 03:01:54Z, no errors, only the iOS 26.5 SDK warning (90725), `uploadedBuildNumber` 187 (the number matches); its page, Finger Lakes copy and `sw.js` byte-identical to the build; installed on wilkins' iPad (wilkins: "Uploaded to TestFlight, installed on my iPad").
- Web: `loto-main-web` commit `3b36729` "Promote build 187 to web (cache v7.181)"; `main` `431ed4f..3b36729`; Azure
  and GitHub Pages served the page, the Finger Lakes copy and `sw.js` byte-identical to the build by 02:55Z.
- Next free build: 188.

---

### Build 186 — a drive's feeder questions follow the facility (2026-12-15)

**Asked.** wilkins 2026-12-15: "For certain hospitals, I think I am just going enter VFDs separately as their own
procedure instead of including the upstream shutoffs in the whole procedure. As such, I am going to capture the VFD
information separate from the main piece of equipment and make the feeder prompts irrelevant." Then, answering the three
questions put to wilkins: (1) "Marion and Palo Alto (and the other 2 Palo Alto hospitals that arent started yet)";
(2) the drive's own disconnect answer — "Keep it for now"; (3) a VFD unit's row on the upstream device — "Fine with me".
loto-web's half (Edit Hospital → "Separate VFD procedures"): "Regarding the optional LOTO-web change, do it."

**What it does.** A per-facility setting like the drain question (build 173). At a facility where it is off, nothing
asks for the breaker that feeds a drive:
- not picking Device = VFD (`promptDriveFeeder`);
- not a template's own drives ("N drives have no feeder recorded — Record it now / Later", `offerTemplateDrives`);
- not Save & New (`drivesToAskAtSave` returns none, so its "has no feeder recorded" / disconnect popups are skipped);
- not the missing-fields list ("Feeder for …").
The card shows no "Fed by" group or "+ Add the breaker that feeds this drive" button, and the list no "No feeder yet"
chip, unless the unit already holds a feeder row — then the group shows as before, its button reading "+ Another
feeder" (the review fix below). The drive's own-disconnect answer ("Does its own disconnect isolate all incoming
power?") stays, on the card's Yes / No / Can't tell buttons only, and still appears in the missing-fields list.
A unit of type VFD starts its Electrical row on Device **"VFD - Upstream Breaker"** there (`vfdUnitDevice`; build 170's
model, the one Palo Alto's PA-LOTO-338..358 used on 12/13), which takes no feeder; the tech picks "VFD - Upstream
Disconnect" for an MCC bucket. Elsewhere it stays Device "VFD" and asks as before.

**Which facilities.** `FEEDER_DEFAULT_OFF = ['Marion', 'Palo Alto']`, plus any code starting "Palo Alto" (the two
Palo Alto divisions not yet started; their loto-web keys don't exist yet, so a name like "Palo Alto - Menlo Park"
is covered and any other name needs Settings). Settings → "Ask for the breaker that feeds each drive (VFD) at this
facility" changes it per facility; only a change is stored (`loto_feeder_prefs`, the shared `getFacilityPrefs` /
`setFacilityPref`). The form follows the UNIT's facility (`feederAskedOnForm` → `formFacilityCode`).

**What loto-web gets.** Nothing new on the sheet or in `entries.json`. A drive with no feeder row is loto-web's Tier 2
(its own disconnect locked; the enclosure's line side stays live). Where the hospital's new "Separate VFD procedures"
switch is on (LIVE 2026-12-15 15:37Z; off until ticked per hospital), the Tier 2 texts point to the drive's own
procedure instead of "a qualified person must identify the upstream breaker or disconnect": the Section 3 drive
CAUTION, the Section 1 DC bus row and the drive's Section 1 sentence. loto-web's architecture doc, Recent Changes
2026-12-15, has the wording.

**Built** in worktree `loto-vfd-feeder-186` on branch `vfd-feeder-186` from rev 284's `0f1b7e9`: `69dbeac` (code,
T545, T268 → build 186 / v7.180) and `e75a1e1` (`app-lists.json` build 186). **Tests:** T545 (defaults incl.
"Palo Alto - Menlo Park"; Device = VFD at Marion asks nothing, at Atlanta asks the feeder; the card, chip, Save & New
and missing list; a recorded feeder still shows; the VFD unit's device at Marion and Atlanta; Settings per facility)
plus T260–T268, T500–T502, T520 pass. Full suite **554 / 554 web** after the `app-lists.json` regeneration (the run
before it: 553 / 554, T213 stale lists; an earlier run's T268 failure came from bumping mid-run). Not run in the
native mock or the Simulator; not seen on the iPad.

**Review.** wilkins: "Before you deploy/push to xcode, run a /code-review low and fix any issues". One finding (nit),
fixed: at a feeder-off facility a unit with one old feeder row still showed "+ Add the breaker that feeds this drive"
when another drive was unfed; the button now reads "+ Another feeder" there.

#### The release (2026-12-15)

wilkins: "Yes, release 186".
- `ios-testflight-scaffold` pushed `0f1b7e9..e75a1e1` (a fast-forward).
- `npm run sync` in `loto-vfd-feeder-186` at 15:24:02Z: the bundled page shows b186 and `sw.js` cache v7.180;
  `CURRENT_PROJECT_VERSION` 186 in both entries. `npm run open` opened the project in Xcode.
- **on TestFlight as 1.4 (186)**: archive `App 12-15-26, 7.24 AM.xcarchive` created 15:24:42Z, uploaded 15:25:57Z (`uploadedBuildNumber` 186, the number matches); its page and `sw.js` byte-identical to the build; installed on wilkins' iPad (wilkins: "Uploaded to TestFlight, it has been installed on my ipad").
- Web: `loto-main-web` commit `431ed4f` "Promote build 186 to web (cache v7.180)"; `main` `a22a40c..431ed4f`; Azure
  and GitHub Pages served the page, the Finger Lakes copy and `sw.js` byte-identical to the build by 15:25:37Z.
- Next free build: 187.

---

### Build 185 — Export: a whole facility, every date (2026-12-15)

**Asked.** wilkins 2026-12-15, sent mid-turn in the build 184 chat: "Also, can we add an export filter to export certain
entire facilities, regardless of the day? Right now, it is only by day. Does that make sense?" It already existed
(Date Filter "All dates" + Facility Filter), so no code changed then; the Facility Filter listing every facility whatever
the date was offered. Then: "Work on the export facility filter." Decision record:
`LOTO Information Sheet App/docs/decisions/export-date-filter.md`. Built in worktree `loto-export-facility-185` on branch
`export-facility-185` from rev 281's `f1ee801`, committed `cbef281`; app-only. **Released 2026-12-15** (see "The release" below).

**Why it looked day-only.** The Date Filter opens on today (else the newest day with units), and the Facility Filter
(build 65) counts within the Date Filter's choice, so it listed only the facilities with units that day. A facility
surveyed on other days appeared only after the tech picked "All dates".

**The change.** With one day, **Not yet exported** or **Undated** picked, the Facility Filter
(`populateExportFacilityFilter`) lists, under "All facilities — N entries":
- a group named for that choice ("Tue, Dec 15, 2026", "Not yet exported", "Undated (older entries)";
  `exportDateChoiceLabel`) with the facilities that have units in it and those counts, as before;
- a group **"Whole facility — every date"** with each facility that has units on other dates too (its all-dates count
  is more than the choice holds), as "Palo Alto VAMC — all 38 entries" (option value `every:<code>`, `EXPORT_EVERY_DATE`).

A pick from the second group (`onExportFacilityChange`) sets the Date Filter to **All dates** and the Facility Filter to
that facility: the state a tech could already reach by hand, so the export itself is unchanged. With All dates picked,
or when no facility has units on other dates, the list is one list without groups, as before. `buildAndSendExport`
turns an `every:` value left on the list (no change event) into the same pick before it reads the filters. The bulk
delete dialog's own Date + Facility filters are unchanged (no whole-facility shortcut on a delete).

**The summary** under the filters adds, for All dates + one facility: "All of Palo Alto VAMC, every date: 2 dates, one
Information Sheet for each." The ZIP keeps one Information Sheet per date and facility (build 118), since loto-web reads
the day from the sheet's name. Units already exported go again (the filter is All dates); loto-web keeps what it already
pulled, as with any re-export (gap 3.6).

**Also.** A Date Filter change, and the bulk delete's "Export these first", now refresh the photo-name preview under
Starting Sequence Number. It kept the day the dialog opened with; the export itself always named photos by the picked day.

**Tests.** T544: the two groups and their counts; the pick (All dates + the facility, the list without groups); the
summary; the ZIP holding only that facility's units, one sheet per date; a pick left on the list without its change
event; Not yet exported's group name; no second group with one date on the device; the photo-name preview. `runExport`
takes `facility` / `facilityNoEvent`. T268 bumped to build 185 / v7.179. Suite **553 / 553 web and 553 / 553 native-mock**
(`APP_BASE=http://localhost:8804 node tests/fuzz/run_suite.mjs`, 2026-12-15). Checked in the browser preview: picking
"Palo Alto VAMC — all 3 entries" set All dates + Palo Alto and the summary line. Not run inside the Simulator; not seen on
the iPad's own picker (WKWebView shows `<optgroup>` labels as headers).

#### The release (2026-12-15)

wilkins: "Release 185".
- `ios-testflight-scaffold` pushed `f1ee801..b24c629` at 13:42:46Z (a fast-forward; origin was still at `f1ee801`).
- `npm run sync` in `loto-export-facility-185`: the bundled `index.html`, Finger Lakes copy and `sw.js` are identical to
  the commit; `CURRENT_PROJECT_VERSION` 185 in both entries. `npm run open` opened the project in Xcode (beside the
  hgs-expense-tool project, which was already open).
- **On TestFlight as 1.4 (185)** (wilkins: "Uploaded to TestFlight"): archive `App 12-15-26, 5.43 AM.xcarchive` (a narrow
  no-break space before "AM"), created 13:43:39Z; bundle id `com.hgsengineering.lotofieldcollector`, `CFBundleVersion` 185;
  prepared 13:43:42Z, "Uploaded with warnings" 13:45:50Z, no errors, only 90725 (built with the iOS 26.5 SDK; the iOS 27
  SDK is required from April 2027); `uploadedBuildNumber` 185. Its `public/` page, Finger Lakes copy and `sw.js` are
  byte-identical to `b24c629` (cache v7.179, `APP_BUILD` 185).
- Web: `loto-main-web` commit `a22a40c` "Promote build 185 to web (cache v7.179)"; `main` `7199114..a22a40c` pushed
  13:43:22Z; Azure Static Web Apps CI/CD and pages-build-deployment both succeeded; Azure and GitHub Pages served the
  page, the Finger Lakes copy and `sw.js` byte-identical to `b24c629` by 13:44:43Z.

---

### Build 184 — a transformer's primary feed first, one list of its photos, the data plate read into the nameplate (2026-12-14)

**Asked.** wilkins 2026-12-14, about build 122's transformer prompts: "#1 - why is the secondary first instead of the
primary feed, and #2 - Why doesnt the prompt ask about the primary at all, and #3 - Why cant this prompt ask for a
photo of each when I am through entering information?" Then "Yes, mock it up", adding that the nameplate data "could
be populated by the information entered in the first prompts and by scanning the data plate - can the app be made to
scan the data plate for the information when it is offline"; then "Can teh "scanning" do anything other than just
transpose the text in the photo? if so, thats not really helpful", "Yes, test it" and "Build it as 184". Mocked up on
the "Equipment prompts mockup" canvas, page "Transformer" (https://claude.ai/artifact/Q3axVscGK6y8Wrq34PxVsL#page-xfmr).
Decision record: `LOTO Information Sheet App/docs/decisions/transformer-prompts-b184.md`. Built in worktree
`loto-xfmr-184` on branch `xfmr-prompts-184` from rev 277's `561f501`; app-only. **Not pushed, not released.**

**Why the primary wasn't asked.** The template's one Electrical row is the primary feed, and its only question was the
generic "Electrical Voltage — Pick the voltage for Standard Electrical", which names no primary. Build 122 fixed
ATL-LOTO-109 (sent back because the secondary side was not identified), so it asked only about the secondary.

**The primary feed.** On the Transformer type, `applyTemplate` asks "Primary feed" where it asked the voltage
(`askPrimaryFeedForTemplate`): "The panel or switch that feeds this transformer, as labelled", its breaker (Next / No
number / **Disconnect switch** / Skip), its voltage (208V / 240V / 480V / **4160V** / Other… / Skip) — `askXfmrFeed`
with `disconnect` and `voltages`. The answers fill the template's own automatic Electrical row (`templatePrimaryRow`):
Electrical {V}, Device Breaker (or Disconnect, with no "bkr"), Location `Primary Feed: <panel> bkr <n>`, role
`primaryFeed`, no longer automatic. No row is added. Skip, or closing it, asks today's voltage and leaves the row as it
was. The secondary main and other sources follow as before.
- The role works as the secondary main's does: `PRIMARY_FEED_RE`, `isPrimaryFeedRow`, `liveRoleOf` (Electrical rows),
  `sourceRoleOf` / `clearSourceRole` / `roleClearable` / `sourceLocationForExport`, and `SOURCE_ROLES.primaryFeed`
  (the card: "This row is the transformer's primary feed" with **Not the primary feed**).
- A template change keeps the primary feed and drops the new template's own automatic Electrical row (that one only),
  so nothing is asked again.
- The section's **+ Add the primary feed** (`addPrimaryFeed`; a unit saved before build 184, or one that Skipped) names
  the template's row. Where the tech has worked on that row (a Location, Device ID, photo or any edit) it asks "Primary
  feed: which row?" (Yes, it is / No, add a row / Cancel; only Yes renames).
- Save & New lists "Transformer — primary feed" softly, before the secondary main.
- Duplicate keeps the row as the plain template row (`plainPrimaryFeedRow`: a new object, so the original's breaker
  photo is not copied) and says "record its own primary feed / secondary main breakers" (disconnects named as such).
- **loto-web reads it as a role since 2026-12-15** (LIVE 04:02:04Z; wilkins: "Make the loto-web Primary Feed change",
  then "Deploy it"). Until then Section 1 printed "Primary Feed: MDP-1 bkr 3" as written and `transformer_survey` found
  the primary only by the nameplate's Primary V. Now `role_of_location` returns `primary_feed`, so a blank Device ID
  takes the breaker after "bkr" in Section 1's Method ("Turn breaker #3 to …", as for "Secondary Main:" since
  2026-10-29), and the row takes `3ph` conductors from a three-phase nameplate by its role. Section 2 / 4, the matrix
  and loto-web's pre-QC survey check are unchanged (no note for a missing primary feed: older surveys have none).
  loto-web's `smoke_build122_20261024.py` 54/54. "Primary Feed:" never reads as a drive feeder in either app (it
  doesn't start with "Feeder" and holds neither "feeder" nor "upstream").

**Photograph each breaker.** One list (`openXfmrPhotoList`, test id `xfmr-photos`): after the source questions, when
they were asked and a photo is missing, and from the section's **Photograph each breaker**. It lists the primary feed,
the secondary main, each alternate source, the Data Plate and the Arc Flash Label (with **No label**). Each **Take
photo** opens the camera from that tap (`openCameraInto`: an input of its own with `capture="environment"`, since iOS
opens the camera only inside a user gesture) and the photo goes into that row's own slot through `handlePhoto`. The
card's photo button stays and shows the same photo (wilkins asked; the canvas note says so). A taken one shows ✓ and
View; the list repaints from `paintPhotoSlot`. Later, Done or a tap outside closes it; Save & New still asks for what's
missing. Since build 188 each feed photo taken from it opens the breaker marker on top of it, and its rows show "Taken, marked" or
a Mark button (§6 "Build 188"); before, the list itself kept the mark prompt from opening.

**The nameplate from the prompts.** The primary feed's and the secondary main's voltages go into Primary V / Secondary
V while blank ("480V" → "480"), labelled "from the primary feed" / "from the secondary main" (`prefillXfmrVoltage`).
`unitAnswers.xfmrPrimaryVAuto` / `xfmrSecondaryVAuto` keep the app's value (`xfmrPrefilled`); typing over it, or a
plate value filled over it, ends the marker.

**Read the data plate** (iPad app only; `readDataPlate`). The six per-box cameras (each pasted the whole plate into its
own box through `scanTextToField`) are gone. One button reads the Data Plate photo; with none yet it opens the camera
and reads that camera's photo once it is saved (`_plateReadPending` holds that input, so a photo taken later from the
card never starts a read). Apple Vision runs on the iPad, so it works with no signal.
- **Two reads.** The photo as taken, then — when the plate's slant (`plateSlant`: the median of its wider lines' top
  edges, from the plugin's `w` and top corners) is over 0.01 rad — a copy turned level (`rotatedJpeg`, kept under
  `MAX_CANVAS_PIXELS`; a level read that fails leaves the first).
- **Sorted into fields by position** (`readPlateText`). Vision reads a table column by column, so the lines are turned
  level and a value is paired with the label on its printed row. kVA follows its label (never "45KVA" on a neighbouring
  tag); Primary V is the standard voltage nearest an HV / PRI label (never a tap-table number or "10 KV"); Secondary V
  is "208Y/120" or "208/120" nearest SEC / LV; Impedance from IMP / %Z / IZ, "n.nn % IMP" or a lone "n.nn%"; Temperature
  rise is the °C before RISE (never the insulation class), one of 55/65/80/115/130/150; the K-Factor; Taps from "+2x2.5%
  -4x2.5%" ("2 x 2.5% FCAN, 4 x 2.5% FCBN") or counted from a tap-voltage table; the Connection worked out (DELTA / WYE,
  a Y secondary, or a three-phase line-to-line / line-to-neutral secondary with no H0 → Delta-Wye). A % read as a digit
  is undone ("4.896" → 4.8, "2.59" → 2.5).
- **What comes up ticked** (`combinePlateReads`). A value the two reads disagree on is unticked, "the two reads
  disagree: … — check the plate" (Vision gave a "4.72%" read as "4.12%" confidence 1.0, so confidence isn't used). A
  tap count from a table is unticked ("check the count"): one missed row changes it.
- **"Found on the data plate"** (`askPlateReview`, test id `plate-review`): each value with where it came from; ticked
  unless flagged, or it would replace a value the tech typed (the prompts' own value is replaced); Primary V checked
  against the primary feed ("matches the primary feed (480V)" in green, or "the primary feed row says 208V — check the
  feed"; the row itself is never changed). **Fill the N ticked** (`applyPlateValues`); a Connection or Temperature rise
  off the list goes in as Other (130 C).
- **The test, 2026-12-14** (kit in `LOTO Information Sheet App/docs/plate-reader-test-2026-12-14/`): five real plates
  (Palo Alto QL13B and NL03B, Eaton 75 kVA; Atlanta NX-AG-6, EX-AB-1, NX-AB-1, Powersmiths) and 30 worse copies (turned
  ±5–12°, half size, blurred). All 35: 236 values ticked and right, **0 ticked wrong**, 8 unticked (2 of them wrong,
  both caught), 22 blank. The 5 real plates: 36 ticked and right, 1 unticked (right), 1 blank (QL13B's garbled tap
  table). It found EX-AB-1's K-7, which the tech hadn't typed. The rules were written on these two makers only: another
  maker's wording will mostly come back blank until it is added.
- In the web app the button is hidden (`.native-only`); `plateRecognizer` says "Reading the data plate works in the iPad
  app."

**Native.** `TextRecognition.recognizeText` blocks also carry `w` and the top corners `tlx, tly, trx, try`
(`AppDelegate.swift`; backward compatible). A Debug simulator build (`xcodebuild … -sdk iphonesimulator`) succeeded
2026-12-14.

**Code review** (xhigh, 10 findings, all fixed before the commit): the template's question fills only the template's
own row (a row the tech kept through a template change came first and was overwritten); a failed level read keeps the
first; a pending read follows only its own camera (iOS before 16.4 sends no "cancel" for a closed camera); a plate value
filled over the prompts' value ends its marker; the named row is no longer automatic; a template change drops one row,
not every Electrical row; any edit counts as worked on; a second tap says "Still reading the data plate…"; the suite's
teardown closes the two new overlays; the web list's Data plate line doesn't promise the reader, and disconnects are
named in the Duplicate message.

**Tests.** T538 (the primary feed first: the questions, the rows, a disconnect at 4160V, Skip and closing, the VFD type),
T539 (afterwards: a template change, a kept row of the tech's, + Add, which row, Not the primary feed, Save & New,
Duplicate), T540 (the photo list: the camera from the tap into the row's own slot, the card, No label, not again),
T541 (the prefill and the one Read button), T542 (the reader on the recorded reads, `tests/contract/plate-ocr-2026-12-14.json`:
49 ticked right, 0 wrong, 2 checks right, 1 wrong caught, 1 blank; and three made-up plates), T543 (Read end to end:
twice, the review, the fill, the sheet's count, a different primary feed, the camera then the read, a failed level read,
a closed camera then a card photo, a changed form, the web app). T264 / T265 updated (the primary feed first; one Read
button). T542 / T543 skip inside the Simulator (the fixture isn't bundled). **552/552 web and 552/552 native-mock**
(headless, with the scale test; preview `loto-xfmr-184`, port 8803). Checked by hand in the preview: the prompts, the
photo list, the section and the review sheet; the level copy turns the right way (a line drawn rising 10° comes out
level). Not run in the Simulator suite; not tried on the iPad.

**Build numbers.** `APP_BUILD` 184, header `b184`, `CURRENT_PROJECT_VERSION` 184 (both entries), `MARKETING_VERSION`
1.4, `sw.js` `loto-collector-v7.178`; `app-lists.json` regenerated (the build number only). Committed `3282ce0` on
`xfmr-prompts-184`; `node_modules` copied from the main clone (Capacitor 8.3.4).

**The release** (wilkins 2026-12-15: "Release 184").
- Docs rev 278 committed as `368e356` on top of `3282ce0`. Origin had not moved (`561f501`), so
  `ios-testflight-scaffold` `561f501..368e356` was a fast-forward, pushed 2026-12-15 03:36:18Z.
- `npm run sync` in `loto-xfmr-184`: the bundled `index.html`, Finger Lakes copy and `sw.js` are byte-identical to
  `368e356`; the tree stayed clean (`Package.swift` on capacitor-swift-pm 8.3.4); `CURRENT_PROJECT_VERSION` 184 in both
  entries, `MARKETING_VERSION` 1.4. Xcode opened on `loto-xfmr-184` (the only project open) for wilkins' Archive →
  Distribute → App Store Connect upload.
- **On TestFlight as 1.4 (184):** wilkins archived it 7:38 PM PST 2026-12-14 and it was "Uploaded with warnings" at
  2026-12-15 03:45:04Z: no errors, only the iOS 26.5 SDK warning (90725). `uploadedBuildNumber` 184, so the number
  matches. The archive's `index.html`, Finger Lakes copy and `sw.js` are byte-identical to `368e356`.
- **Web = b184 live:** the three files from `368e356` into `loto-main-web` (main's b183 files were byte-identical to
  the scaffold's `561f501`), `main` `c5d1720..7199114` pushed 03:36:50Z; both deploy jobs green; Azure
  (https://delightful-bay-02569820f.7.azurestaticapps.net/) and Pages (https://whittw1.github.io/loto-info-sheet/)
  served all three byte-identical by 03:38:15Z. The web app has no Read the data plate (iPad only).
- Not run in the Simulator suite before the release (T542/T543 skip there anyway); 552/552 web and native-mock on
  `3282ce0`, and the docs commit changes no code.
- loto-web's "Primary Feed:" role: LIVE 2026-12-15 04:02:04Z (above).
- Still open: Read the data plate on the iPad and on plates other than Eaton and Powersmiths. Next free build 185.

### Build 183 — the Group 1 equipment sheets (2026-12-13)

**Asked.** wilkins 2026-12-13, after the build 177/178 sheets: "what other similar prompts are there that i could
enact?", with the loto-web project and the hgs-loto-qc-review skill as sources. The ranked list's **Group 1** (prompts
that change only the app, through rows, Devices and Tied To that loto-web already reads) was mocked up on the
"Equipment prompts mockup" canvas (https://claude.ai/artifact/Q3axVscGK6y8Wrq34PxVsL, pages "Group 1 · generator, fire
pump, splits" and the plant page). wilkins' answers there, 2026-12-13: "When the fire pump is locked out, the jockey
should at least be shut down. When the jockey is locked out, the jockey's procedure should deal with that", and for the
plate heat exchanger "Leave it at 2" (its two CHW rows). Then "Build Group 1 as the next build" and "Build all 11".
Built in worktree `loto-group1-183` on branch `group1-sheets-183` from rev 274's `8bb8ed1`. Group 2 (prompts that need
loto-web first) and the UPS sheet are not in it.

**The eleven sheets.** Each is one pop-up on build 177/178's engine (`openUnitSheet`), with Skip for now, every answer
changeable in the unit's box under Notes (`group1QuestionParts`). The generator's opens after its type's voltage, as
the chiller's does (`afterTypeVoltage`); the rest open once the template's rows are in (`maybeAskUnitSheet` →
`group1SheetFor`), unless already answered.

| Sheet (`id`) | Asked on | Questions | What the answers write |
|---|---|---|---|
| About this generator (`generator-sheet`) | type Generator, or template Emergency Generator | starting batteries (1 set / 2 sets / None / Can't tell) and the set's voltage (12V / 24V); fed from a building panel (Battery charger and Block heater, several at once; Neither or Can't tell stand alone) and the heater's voltage; fuel (Diesel / Natural gas / Propane / Can't tell); a separate day tank and its tag | Battery {V} DC · Bag · Qty = sets, On Equipment, Controls; Electrical 120V · Breaker, Detail Battery charger; Electrical {V} · Breaker, Detail Block heater; Fuel Oil In, Natural Gas or Propane · Ball Valve, At Engine Fuel Supply, Controls; the day tank offered next, with no tie |
| About this fire pump (`fire-pump-sheet`) | template Fire Pump | motor or diesel engine; two power feeds; a jockey pump and its tag | two feeds: a second Electrical row after the first (its energy source and Device), Location "Emergency feed (transfer switch)", and the first row's blank Location becomes "Normal feed"; diesel: only a change-later note (loto-web's Fire Pump procedure is the motor one); the jockey: Tied To "Shut Down" (Shut Down & LOTO stays the tech's pick on the unit), offered next as a Fire Jockey Pump |
| About this jockey pump (`jockey-sheet`) | type Fire Jockey Pump (template Standard Pump) | which fire pump it holds pressure for, and its tag | Tied To "Shut Down" the fire pump; not asked on a jockey started from its fire pump, which comes in answered |
| About this mini split (`mini-split-sheet`) | template Mini Split | indoor unit powered through the outdoor unit / its own breaker (its voltage) | Electrical {V} · Breaker, Detail Indoor unit |
| About this condensing unit (`cond-unit-sheet`) | template Condensing Unit | serves an air handler's coil / a walk-in; for a walk-in, the evaporator on its own breaker (its voltage) | Electrical {V} · Breaker, Detail Walk-in evaporator, after its Electrical row and before the capacitor |
| About this pump (`chw-pump-sheet`) | types CHW Pump and Condenser Water Pump | serves one chiller only (its tag) / a shared header; locked out on its own; on shared valves, the other pumps | one chiller: Tied To "Shut Down" the chiller (wilkins' 2026-11-26 rule, both ways); shared valves: "Shut Down & LOTO" the chiller and the other pumps; asked only while the chiller answer is missing, so a pump started from its chiller or tower is not asked |
| About this cooling tower (`tower-sheet`) | template Cooling Tower | fans (1 / 2 / 3 / 4 or more); a drive on the fans; a basin heater on its own breaker (its voltage); one chiller only, with the chiller's and its condenser water pumps' tags | the Kinetic row's Quantity; the Electrical row a VFD (`applyDriveAnswer`), and with 2 fans or more Drives Together? as on an air handler (`maybeAskTowerDrivesTogether`); Electrical {V} · Breaker, Detail Basin heater; Tied To "Shut Down" the chiller and every pump named (one way only); the pumps offered next as Condenser Water Pumps, answered One chiller only |
| About this boiler (`boiler-sheet`) | template Boiler - Natural Gas - HHW (not the steam boilers) | its own boiler pump (its tag); a burner blower on its own feed (its voltage) | Tied To "Shut Down" the pump; the pump offered next as a Heating HW Pump with "Feeds a heat exchanger?" No and `hhwBoiler` = the boiler, so Tied To "Shut Down" the boiler (both ways) while its own sheet still asks whether it can be locked out alone; Electrical {V} · Disconnect, Detail Burner blower |
| About this feedwater pump (`feedwater-sheet`) | template Feedwater Pump | feeds one boiler only (its tag); the only feed pump on it | one boiler and the only pump: Tied To "Shut Down" the boiler; a standby or a common header: no tie |
| About this DA tank (`da-tank-sheet`) | template DA Tank | feed pumps that draw from it (a box each); a make-up water line | Tied To "Shut Down" the pumps (loto-web's DA Tank procedure already shuts them first and starts them last); the pumps offered next as Feedwater Pumps, with no tie; DW In · Gate Valve |
| About this heat exchanger (`plate-hx-sheet`) | template Heat Exchanger - CHW/Glycol | the steam heat exchanger's pump questions and keys (`hxPumps`, `hxPumpNames`, `hxIsolation`), with no One system… | its own valves: Tied To "Shut Down" (loto-web prints this template on its Heat Exchanger procedure, so `_place_hx_tied_bookends` starts the pumps after the inlet valves); shared valves: "Shut Down & LOTO"; the rows stay CHW In and Out; the pumps are not offered next |

**How the rows follow the answers.** A row an answer stands for carries `_sheetRow`, its tag. `syncAnswerRows` runs on a
sheet's Done, on a box pick and after a template is put on again. It adds the row, changes it (energy source, Device,
Quantity, Location, verification, Detail) and takes it back while nobody has touched it: no edit, Device ID or photo
(`syncSheetRow`, `sheetRowUntouched`). A touched row is the tech's and stays. A row the tech made that already is it (a
Battery row typed by hand, an Electrical row whose Detail says charger) keeps the app from adding one. A feed's voltage
answer is recorded when its row is made, so the box shows the voltage the row has. These rows are not the template's:
`isAutoElectricalRow` skips them, so the count prompt and the template voltage leave a block heater's voltage alone.
The tower's drive answer is applied only from the sheet, its own box pick and the re-sync, and the fans' Quantity only
on an untouched Kinetic row (both review fixes, below).

**Ties and units next.** `group1TieWant` (from `unitTieWant`) asks "Shut Down" everywhere except shared valves;
`syncAppTiedTo` works as in builds 177/178 (a name the tech typed stays; the app's action follows the answers until the
tech changes it). `ownPumpsOf` now also lists a fire pump's jockey, a generator's day tank, a tower's condenser water
pumps, a boiler's own pump and a DA tank's feed pumps. Save & New's question and the Saved list's "Still to capture"
name them by type and count (`ownUnitNoun`: "Capture GEN-1’s day tank next?", "GEN-1’s day tank"). `startOwnPump`
answers the new unit's own sheet from its owner's instead of writing Tied To itself: a chiller's or a tower's pump One
chiller only and the chiller, a fire pump's jockey This fire pump, a boiler's pump `hhwBoiler`. A day tank and a DA
tank's pumps open with no tie, and their own sheet asks theirs.

**Change-later notes** (`group1ChangeLaterNotes`). Can't tell on a question that adds a row or a Device writes one:
batteries, charger, block heater, fuel; the fire pump's driver and feeds; the jockey's fire pump; the indoor unit; the
walk-in evaporator; the tower's drive and basin heater; the burner blower; the make-up water. A diesel fire pump writes
"<name> has a diesel engine: the Fire Pump procedure is written for an electric motor". A CHW / condenser water pump's
Can't tell isolation writes `hhwIsolationNote`'s line. Can't tell on a tie question writes none, as in builds 177/178.

**The chiller starts on its pumps** (the pump board's proposal). `prefillChillerPumps`, the chiller sheet's `start`:
saved CHW / condenser water pumps at the facility answered One chiller only with this chiller's name fill in "Its own
pumps?" and the names while that answer is blank.

**What reaches loto-web.** Nothing new: no sheet column, no U-slot label, no top-level entries.json key (T535); the
answers ride in entries.json's `unitAnswers` copy. Rows, Devices, Locations and Tied To are names loto-web already
reads: the Battery Bag row prints "Remove cable … from generator", and its fire pump NOTE names every E row. **The
Detail labels** (Battery charger, Block heater, Indoor unit, Walk-in evaporator, Basin heater, Burner blower) go in
column 7, which loto-web stores as `photo_detail`: the photo position marker (at most 20 characters; L / R / T / B pick
the ID box's side, other text falls back to the right) and part of the shared-ID key. It does not print them, so a
procedure names such a breaker by its Location only. Not yet run through loto-web's pre-QC (the mockup's "one sample
GEN-1 through pre-QC" check). A fire protection impairment NOTE on units tied to a fire pump stays a loto-web proposal.

**Review.** `/code-review` (xhigh) of the uncommitted change: 7 findings, all fixed. A template put on again lost the
answers' rows, and the answered sheet was not asked again (now re-synced in `maybeAskUnitSheet`). The tower's box picks
re-applied Drive = Yes over a Disconnect the tech had set. The fans' answer changed the Quantity of a touched Kinetic
row. Only the first condenser water pump went into the tower's Tied To. "Still to capture" called a day tank a pump. A
Yes in the box left its feed's voltage unanswered. The next-units question said "pumps" for one and "it" for several.

**Tests.** T527–T537 (new): the generator (rows, the box, a hand Battery row, Skip, Can't tell notes, the day tank next
and untied); the fire pump and jockey (two feeds and back, the diesel note, the jockey next and not asked, a jockey on
its own); the mini split and condensing unit; the CHW / condenser water pump (one chiller, shared valves, a shared
header, from its chiller, the chiller prefilled from saved pumps); the cooling tower (Quantity, VFD, Drives Together?,
the basin heater, the tie, the pump next); the hot water boiler and its pump (both ways, `hhwBoiler` in the box); the
feedwater pump and DA tank; the plate heat exchanger; the export shape; the real sheets (the several-at-once chips, tap
outside, every sheet paints); and the review fixes. T514's "never asked" check now looks for the steam sheet's own id
(`[CHOICE hx-sheet]`): the plate heat exchanger and the DA tank ask their own sheets. `hhwUnit` takes `noReset` and
`after`. T268 → build 183, cache `loto-collector-v7.177`. **546/546 web and 546/546 native-mock** (headless,
`tests/fuzz/run_suite.mjs`, preview `loto-group1-183`, port 8802). The first full run was 544/545 in both: T213,
`app-lists.json` still saying build 182; `node tools/gen-app-lists.js` rewrote it (the build number only). Checked by
hand in the preview: the generator sheet and its box, and the cooling tower sheet. Not run in the Simulator; not on the
iPad.

**Build numbers.** `APP_BUILD` 183, header `b183`, `CURRENT_PROJECT_VERSION` 183 (both entries), `MARKETING_VERSION`
1.4, `sw.js` `loto-collector-v7.177`.

**The release** (wilkins 2026-12-13: "Open Xcode when you are done so I can archive it", then "Yes, release 183").
- Committed as `bedcffb` on `group1-sheets-183`. `npm run sync` in `loto-group1-183`: the bundled `index.html`, Finger
  Lakes copy and `sw.js` are byte-identical to `bedcffb`; Xcode opened on `loto-group1-183` (build 183, version 1.4)
  for wilkins' Archive → Distribute → App Store Connect upload.
- **On TestFlight as 1.4 (183):** wilkins archived it 8:38 PM EST 2026-12-13 and it was "Uploaded with warnings" at
  2026-12-14 01:43:40Z: no errors, only the iOS 26.5 SDK warning (90725). `uploadedBuildNumber` 183, so the number
  matches. The archive's `index.html`, Finger Lakes copy and `sw.js` are byte-identical to `bedcffb`.
- **Gotcha: copy `node_modules`, never install fresh.** The repo has no lock file, so `npm install` in the new worktree
  pulled Capacitor 8.7.1 and `npx cap sync` rewrote `ios/App/CapApp-SPM/Package.swift` (capacitor-swift-pm 8.3.4 →
  8.7.1). Every build since 101 shipped Capacitor 8.3.4 with its plugins as installed in the main clone
  (`loto-info-sheet-testflight`: app 8.1.1, browser 8.0.4, camera 8.2.0, filesystem 8.1.2, share 8.0.1). The fresh
  install was replaced by a copy of the main clone's (`cp -cR`), `Package.swift` was restored, and the sync rerun: the
  tree is clean and the native side is unchanged. The old worktrees past builds copied from were removed on
  2026-12-11, so the main clone is now the only source.
- `ios-testflight-scaffold` `8bb8ed1..bedcffb` (fast-forward; origin had not moved), pushed 2026-12-14 01:41:29Z.
- **Web = b183 live:** the three files from `bedcffb` into `loto-main-web` (main's b182 page was byte-identical to the
  scaffold's), `main` `48f1d63..c5d1720` pushed 01:42:04Z; both deploy jobs green; Azure
  (https://delightful-bay-02569820f.7.azurestaticapps.net/) and Pages (https://whittw1.github.io/loto-info-sheet/) served
  all three byte-identical by 01:43:48Z.
- Next free build 184.

---

### Build 182 — only the tech's answers fold (2026-12-09)

**Asked.** wilkins 2026-12-09, after a day in the field on build 181: "The new app UI didn't seem to be more
efficient than usual today … things like the device, if they weren't pre-selected, seemed to take more clicks to get
to than before." Shown a mockup canvas of the card today next to the proposal (https://claude.ai/artifact/MN2K55poKswJCjAnCGGb2t),
he answered "Yes, build 182". Built in worktree `loto-fold-182` on branch `fold-picked-182` from rev 268's `3f1b48c`
(the released build 181).

**The cause.** Build 176's fold (`paintQuickPickRow`) folded every list that had a value. That included an answer the
app filled in itself: a template's row, or a source's defaults when its Energy Source is picked (Gate Valve on a water
line, the default location and check). A folded list shows "✓ pick" and Change, with More… hidden
(`.qp-row.qp-folded > .qp-more`). So a wrong filled-in device took Change and then a chip (2 taps), or Change, More…
and a pick (3). Builds 154–175 showed the chips with the default lit: 1 tap, or 2 through More….

**The change.** A list folds only once it is answered:
- the Energy Source (it names the row; it folds as in 176);
- a list the tech tapped this run: a chip or a More… pick (the list's change listener in `attachQuickPicks`), or the
  lit chip tapped to accept the app's answer (`closeQuickPickRow`), kept in `_qpPicked` (per row, `qpPickedFields`);
- every list of a row from a saved unit opened to edit (`editSaved`), a duplicated unit (`executeDuplicate`) or the
  unit restored at launch (`loadAll`), kept in `_qpSettled` (`qpSettleAll`).
A row copy keeps its original's answers (`qpInherit`: Duplicate this source, Split 1 out). Copy from a saved unit
answers the Device, Location and Verification it copies. `qpAnswered(src, field)` is the test `paintQuickPickRow` adds.
An answer the app filled in stays open with its chip lit, so another device is one tap again. Change, the lit chip and a
pick work on an answered list as in 176. The simplified Gauge / Drain / or None line never folded and is unchanged.

Both marks are WeakMap / WeakSet entries for this run of the app only. Nothing saved, exported or sent to loto-web
changes (T526 checks the saved row has no new key), so loto-web has nothing to do.

**Tests.** T526 (new): an AHU - HHW row's HHW In with the app's Gate Valve / Above / GaugeOnly - Hot. The Energy Source
folds and the rest stay open and lit; one tap on Butterfly Valve sets and folds the device; Duplicate keeps those
folds; the lit Location chip accepts and folds; a More… pick folds the check; Change and the lit chip still work; the
unit saved and opened again folds everything; Copy from a saved unit onto a new filled-in row folds what it copies.
T505 (build 176's fold test) sets its answers in code, so it now runs with `window.__qpFoldAll` (fold as 176 did).
T268 → build 182, cache `loto-collector-v7.176`.
**535/535 web and 535/535 native-mock** (headless, `tests/fuzz/run_suite.mjs`, preview `loto-fold-182`, port 8801).
The first full run was 534/535 in both: T213, `app-lists.json` still saying build 181; `node tools/gen-app-lists.js`
rewrote it (the build number only).
Checked by hand in the preview (`loto-fold-182`, port 8801): an HHW In row with the app's Gate Valve showed the device
and location chips open with the pick lit; one tap on Butterfly Valve set it and folded the device; no console errors.
Not run in the Simulator; not yet on the iPad.

**Build numbers.** `APP_BUILD` 182, header `b182`, `CURRENT_PROJECT_VERSION` 182 (both entries), `MARKETING_VERSION`
1.4, `sw.js` `loto-collector-v7.176`.

**The release** (wilkins 2026-12-09: "Yes, release 182").
- `ios-testflight-scaffold` `3f1b48c..1259484` (fast-forward from `fold-picked-182`), pushed 2026-12-10 00:40:22Z.
- `npm run sync` in `loto-fold-182`: the bundled `index.html`, Finger Lakes copy and `sw.js` are byte-identical to
  `1259484`. Xcode opened on `loto-fold-182` for wilkins' Archive → Distribute → App Store Connect upload
  (TestFlight 1.4 (182)).
- **On TestFlight as 1.4 (182):** wilkins archived it 7:41 PM EST 2026-12-09 and it was "Uploaded with warnings" at
  2026-12-10 00:42:57Z: no errors, only the iOS 26.5 SDK warning (90725). `uploadedBuildNumber` 182, so the number matches.
  The archive's `index.html`, Finger Lakes copy and `sw.js` are byte-identical to `1259484`.
- **Web = b182 live:** the three files from `1259484` into `loto-main-web`, `main` `6da8cdc..48f1d63` pushed 00:40:40Z;
  Azure (https://delightful-bay-02569820f.7.azurestaticapps.net/) and Pages (https://whittw1.github.io/loto-info-sheet/)
  served all three byte-identical by 00:41:53Z; both deploy jobs green.
- Next free build 183.

---

### Build 181 — the mapping reference's gaps C3 and C14 (2026-11-27)

**Asked.** wilkins 2026-11-27: "Fix C3 and C14" — two rows of §1 "Possible gaps" in the build 179 mapping reference
(`LOTO_Mapping_and_AutoFill_Reference_b179_2026-11-26.docx`, generator `doc-tools/mapping-reference-b179/`). Built in
worktree `loto-c14-181` on branch `c3-c14-181` from rev 265's `f7e5355` (the released build 179). There is no build 180,
because TestFlight already used that number for build 179 (§6 "Build 179" → "The release"). No other chat was
editing the app: every worktree's `index.html` was unchanged since build 179, and the equipment-prompts chat had been
idle since build 178.

**C3 — a water heater's "- Hot" extras on its water rows only.** `HOT_VERIFICATION_EQUIP` (Domestic Water Heater)
made `getFilteredVerifications` add Temp Only - Hot and the Gauge/Drain, GaugeOnly and Drain Only "- Hot" codes on
**every** row of the unit. A Water Heater - Gas's Natural Gas row, a Propane, Fuel Oil or Chemical row, and a Cable on a
fuel line were all offered hot-water checks. This is the same defect that took Boiler off the list. Now `alwaysHot`
also needs `isWaterFamilySource(energySource)`. Water rows keep the extras, including a cold DW In. A gas, fuel or
chemical row on a water heater gets exactly the list it gets on any other unit, so the template's Natural Gas row
keeps its Controls. Simplified mode was never affected: its chips and fill-in follow the source alone (gap C2,
unchanged).

**C14 — the typed pressure & temperature on every water and process line.** Build 166's box (the More menu's "Change
pressure & temperature" / "Change pressure", sheet column 24 `Magnitude`) was offered only on HHW / CHW / DHW / DW /
Compressed Air rows, plus a Large Steam Boiler's own lines since build 169. Since build 181 it is offered on every unit
for the names below, in all three spellings (In/Out, In, Out). That includes the halves a split Glycol HW / CHW In/Out
pair makes (gap C10).

| Medium (`MAGNITUDE_MEDIA`) | Names | Boxes | Default (loto-web's Mapping Sheet) |
|---|---|---|---|
| `CW` (new) | Condenser Water | PSI @ F | 40 PSI @ 70 F |
| `GHW` / `GCHW` (new) | Glycol HW / Glycol CHW | PSI @ F | 60 PSI @ 140 F / 65 PSI @ 50 F |
| `ERW` (new) | Energy Recovery Water | PSI @ F | 30 PSI @ 90 F |
| `GEO` (new) | Geothermal Water | PSI @ F | 50 PSI @ 95 F |
| `FW` / `COND` (boiler-only until now) | Feedwater / Condensate | PSI @ F | 200 PSI @ 240 F / 5 PSI @ 200 F |
| `NG` / `LP` / `FO` / `CHEM` (boiler-only until now) | Natural Gas, Propane, Fuel Oil, Chemical | PSI only | 10 / 5 / 50 / 40 PSI |

- `MAGNITUDE_NAMES` (a table of name pattern → medium) replaces `MAGNITUDE_NAME_RE` and the boiler-only branches in
  `magnitudeMediumOf`. Only a Large Steam Boiler's ten steam roles (`STEAM`) and its atomizing air (`AIR`) still need
  that template.
- **The temperature off the boiler is required.** On a Large Steam Boiler a feedwater or condensate temperature may be
  left blank (`"5 PSI"` alone), as since build 169. On every other unit it may not. loto-web's Thermal row reads the
  temperature, and a bare pressure would replace the Mapping Sheet's "5 PSI @ 200 F" and drop a condensate unit's
  200 F. `fOpt: 'boiler'` on `FW` / `COND`, read through `magnitudeTempOptional(medium, template)`, which
  `typedMagnitudeOf`, the box's label (no "optional") and `magnitudeTempEmptied` use. An emptied box is kept at its
  number with the usual "kept 200 F" note. Steam and atomizing air are unchanged.
- No other app code changed. The More menu item, the boxes, the 212 F question (asked on the new water media too),
  Clear, Copy Source / Duplicate, the link rule and column 24 / the CSV / `entries.json` all run through the same
  functions. Not included: Vacuum Air, Hydraulic, Refrigerant (its own field answer since build 118), steam lines
  (their pressure is in the name since build 149), and the legacy "Glycol ER Water" names.

**loto-web's half — LIVE 2026-11-27 14:07:40Z.** loto-web's `_sheet_magnitude` (`app/routers/import_data.py`) refused column 24 on all
of these names off the boiler ("which takes none (HHW / CHW / DHW / DW / Compressed Air only)"). Its Section 1
(`_resolve_magnitude`), Thermal row (`_thermal_magnitude`) and matrix already read `magnitude_override` on any row. The
change was asked of the loto-web chat "loto-web: HHW System – Steam template" on 2026-11-27. The ask:
- add the five water names to its name rule;
- take its boiler feedwater / condensate and pressure-only rules on every unit;
- keep `_sheet_magnitude`'s signature;
- stage only this change;
- deploy only on wilkins' own OK typed in that chat.

**Build 181 was released only after loto-web's half was live** (see "The release"). Against the old importer a value
typed on a new row imported nothing and left a pull warning.

**The contract (T290).** `tests/contract/make_lotoweb_rules.py` gains two things:
- `MAGNITUDE_NAMES`: 39 names, the default checked for each.
- `magnitudeTaken`: loto-web's own `_sheet_magnitude`, called directly (`labeled_source_value` and `_row_link`
  stubbed) for every name on `app-lists.json`'s list and every In/Out row's halves. Each name is called on an
  ordinary unit and on a Large Steam Boiler, with "45 PSI @ 180 F" and with "45 PSI".

T290 then asserts three things:
- the app offers the box exactly where loto-web takes a value;
- the form the app sends is taken: "NN PSI @ NNN F", plus a bare "NN PSI" where the temperature may be blank;
- a pressure-only medium's "NN PSI" is taken.

loto-web may take more than the app sends (a temperature on compressed air). Run against today's loto-web, T290 lists
every new name as dropped, which is the gap. A simulated run with the proposed importer change patched in memory was
attempted, but loto-web's chat had already made the change; the contract was regenerated from its local tree instead
(results below).

**Tests.**
- New:
  - **T524**: a water heater's DW In keeps the hot extras; its gas, propane, fuel, chemical and Cable rows get the list
    an Air Handler gets; the template's gas row keeps Controls.
  - **T525**: the media of 19 names on an ordinary unit, the optional-temperature rule on and off the boiler, the menus
    on a pump, a glycol value, a gas pressure, a required condensate temperature, and column 24 + `entries.json`.
- Updated:
  - **T290**: `magnitudes` 15 → 39 with any mapped code; new `magnitudeTaken`.
  - **T494**: Glycol HW / Condenser Water now media; 39 list names take one.
  - **T499**: the roles stay boiler-only, its other lines everywhere.
- **T268**: the build number is 181 (v7.175).
- Build 181 is in `APP_BUILD`, the header, `sw.js` (v7.175), `app-lists.json` and the pbxproj.

**Results.**
- The first full run, with the contract still from build 179 and T268 not yet bumped, gave 532 pass / 2 fail. The two
  failures were the expected ones: T268 (the build number) and T290 (every new name dropped by today's loto-web).
- The contract was then regenerated from loto-web's local tree after its chat made the change (2026-11-27 05:03,
  `_MAGNITUDE_NAME_RE` + `_MAGNITUDE_FEED_RE` / `_MAGNITUDE_PSI_ONLY_RE` on every unit). The app offers the box on
  exactly the 43 names loto-web takes on an ordinary unit, and every other contract section is byte-identical.
- With that contract, **534/534 web and 534/534 native-mock** (headless, `tests/fuzz/run_suite.mjs`, preview
  `loto-c14-181`, port 8800).
- loto-web's chat reports its new `scripts/smoke_magnitude_more_names_20261127.py` passes 37/37 (pull, generation,
  Thermal, geothermal hot/cold drain notes, matrix caption), and the col 24 and boiler smokes pass.
- Its push set is staged at `_loto-web-backups/push-magnitude-more-names-20261127/` (rollback
  `live-before-magnitude-more-names-20261127/`); deployed 2026-11-27 (see "The release").

#### The release (2026-11-27)

wilkins answered "Yes, after deploy" to "Release build 181 once loto-web's half is live?".

**loto-web first.**
- wilkins typed "Deploy it" in the loto-web chat. That chat pushed `app/routers/import_data.py` (Kudu 204 at
  14:01:31Z) and `scripts/smoke_magnitude_more_names_20261127.py`, both read back byte-identical, and restarted the app:
  three workers logged "Discovered 52 templates" and "Application startup complete" at 14:07:40Z, no traceback.
- Checked from here: the live importer, read back read-only through Kudu, hashes `40f35c47…`, the same as loto-web's
  local tree and the staged push copy. `/api/health` returned 200 with database, mapping and template services ok.

**Tests on `fc6ea22`.**
- The contract regenerated from that tree: 469 cases, byte-identical to the committed `lotoweb-rules.json`.
- Full suite headless: **534/534 web** (179 s) and **534/534 native-mock** (158 s).

**iOS.**
- `ios-testflight-scaffold` `f7e5355..fc6ea22` pushed 14:12:50Z.
- `npm run sync` in `loto-c14-181`. The bundle's `index.html`, Finger Lakes copy and `sw.js` are byte-identical to the
  commit, `APP_BUILD` 181, cache v7.175, no test harness; the pbxproj says 181 twice.
- `npm run open`: Xcode shows only `loto-c14-181`'s project, so the archive can't come from an older window (the build
  179 gotcha).
- **On TestFlight as 1.4 (181).** wilkins archived at 9:14 AM EST (CFBundleVersion 181). Xcode's record: prepared
  14:15:01Z, "Uploaded with warnings" 14:16:15Z, no errors, one warning (90725, the iOS 26.5 SDK notice: uploads need
  the iOS 27 SDK from April 2027), `uploadedBuildNumber` **181**. TestFlight's number matches the app's again. The
  archive's `index.html`, Finger Lakes copy and `sw.js` are byte-identical to `fc6ea22`.

**Web.** `main` `6cd342d..6da8cdc` pushed 14:13:25Z ("Promote build 181 to web (cache v7.175)"). Both jobs green
(Azure Static Web Apps 1 m 5 s, Pages 37 s). Azure and GitHub Pages served `index.html`, the Finger Lakes copy and
`sw.js` byte-identical to `fc6ea22` by 14:14:30Z.

**Next free build: 182.**

### Build 179 — the mapping reference's gaps A1–A6, B2 and C4; wilkins' template defaults; a chemical line's Gauge / Visual / Controls (2026-11-26)

**Asked.** wilkins 2026-11-26, after the build 176 mapping reference (`LOTO_Mapping_and_AutoFill_Reference_b176_2026-11-26.docx`,
§1 "Possible gaps"): "Do these — A1-6, B2, C4", seven template defaults of his own, and "Add Controls to the Extra
verification list for Chemical In and Chemical Out Sources"; then "For Chemical In/Out, also let me pick if a gauge is
present as well" (his pick: a Gauge chip, one code per row, no loto-web change); then a `/code-review high` and fix
everything. Built in worktree `loto-gaps-179` on branch `gaps-defaults-179` **on build 178's `9beefe6`** (177 + 178
touch the same templates; they were released the same afternoon, and the branch was moved onto rev 262's `d74d992`),
**uncommitted, not released**.

**wilkins' defaults** (`TEMPLATE_AUTO_SOURCES`):
- **Chilled Water Pump:** Electrical 208V (voltage asked; no device, location or check filled in), **CHW In** and **CHW
  Out** each a row: Butterfly Valve, Above Equipment, GaugeOnly - CHW (was one CHW In Ball Valve).
- **Heating Hot Water Pump:** the same with **HHW In / HHW Out**, GaugeOnly - Hot. A Condensate Pump shares the template
  and takes neither (`EQUIPMENT_TEMPLATE_SOURCE_EXCLUDE` adds HHW Out).
- **Condenser Water Pump:** its two valves Gate Valve (Ball Valve since build 157); rows and checks unchanged.
- **Water Heater - Gas:** adds **DW In** Ball Valve Drain Only and **DHW Out** Ball Valve Drain Only - Hot (they were on
  its Add row, `TEMPLATE_QUICK_ADD`, which no longer lists them).
- **Cooling Tower:** Condenser Water Out's location **Below Equipment** (type and template tables).
- **Heat Exchanger - Steam:** adds **HHW In** and **HHW Out**, Ball Valve, Drain Only - Hot (app default drains:
  `noteDefaultDrain`). DA Tank keeps the two steam rows only. A system made from it (build 178's One system…) replaces
  them with its own boundary rows unless the tech photographed or filled them.
- **Chemical In / Out:** `SOURCE_EXTRA_VERIFICATIONS.Chemical` = Visual **and Controls**. With simplified verification
  on, a chemical row's card shows **Gauge** (saves `GaugeOnly`) / **Visual** / **Controls** / More… (the whole list)
  — `CHEMICAL_VERIF_CHIPS`, `chemicalVerifChips`, `pickChemicalVerif`; one pick per row, Visual still the new row's
  default (`SOURCE_DEFAULTS`). A blank chemical row is never filled with Controls by simplified mode (Fuel Oil / gas
  rows still are). No Drain chip: a chemical line's drain is the release question's Drains To.

**The gaps:**
- **A1 Refrigerator** starts on Electrical 120V Plug, Controls, with no voltage prompt (`TEMPLATE_SKIPS_VOLTAGE_PROMPT`,
  as the Air Dryer); no Kinetic, no Refrigerant row (loto-web adds its own). It had no rows and every one drew Save &
  New's "no Electrical source".
- **A2 Heat Exchanger - CHW/Glycol** has CHW In / CHW Out, Ball Valve, Drain Only - CHW; its glycol side is on the Add
  row (Glycol CHW In/Out, Glycol HW In/Out). It had an empty list (the toast said "Set 0 sources").
- **A3** A template the app knows with no rows of its own (the plain Vacuum Pump, ATS - Generic) now replaces the last
  template's untouched rows like any template, and puts the type's standard rows (`EQUIPMENT_AUTO_SOURCES`) back in
  their place unless a kept row of that kind covers them (`typeRowsFor`); no voltage prompt for those rows. Before,
  Medical Vacuum → plain Vacuum Pump kept the Medical Vacuum rows.
- **A4 Condensate Surge Tank** keeps the electric Condensate Return Unit template (loto-web prints it on that) without
  its Electrical row, so no voltage prompt; it was already outside the no-Electrical check.
- **A5** A **VFD** unit's Electrical row starts on Device **VFD** (`EQUIPMENT_ELECTRICAL_DEVICE`; a Transformer on the
  same template stays blank). loto-web reads a VFD-typed unit's capacitor row as its DC bus either way, so no second ES
  row. A template's own drive rows (an AHU's, a VFD unit's) are offered their feeder as the template goes on — one
  question "This drive has no feeder recorded" / "N drives…", **Record it now** (the feeder question, then the drive's
  own disconnect, as Device = VFD does) or **Later** (Save & New still asks) — after the voltage, or after the count
  where one is asked, and never over another open question (`offerTemplateDrives`, `dialogShowing`).
- **A6** ATS - Generic, Chiller and Emergency Generator picked under another type (a typed one, or with no type) ask
  their type's voltage question and its follow-ups (`TEMPLATE_TYPE_VOLTAGE_PROMPT`; `showVoltageDialog(type,
  { fromTemplate })` skips putting the template on again): the ATS's two feed breakers and Emergency / Normal question,
  the chiller's Electrical ahead of its CHW rows and "About this chiller", the generator's disconnect. The type voltage
  box gains **Keep Default (208V)**; its **Cancel** now takes the pick back (`cancelVoltageDialog`: the type, or the
  template picked under another type), where it used to leave the type with no template and no Electrical row.
- **B2** The arc flash label is asked on **Switchgear and UPS** units too, by type and by their templates, and on an
  Emergency Generator template under any type (`ARC_FLASH_TYPES`, `ARC_FLASH_TEMPLATES`). Transformer stays by type
  (its templates are shared with Battery Charger and VFD). loto-web reads column 13 by its header on any block — no
  loto-web change.
- **C4 Cable** takes the valve checks (`_temponly` / `_gauge` / `_gaugeonly` / `_drain`, as Chain): a water row on Cable
  gets the Gauge / Drain / None chips and its water code, not Controls. A saved Cable row with Controls keeps it
  (shown on More…). A fuel / gas line's Cable still offers Controls (its source extra); a refrigerant line's Cable no
  longer gets Controls filled in.

**The code review** (`/code-review high`, 2026-11-26) — 4 findings, all fixed:
1. (important) Rows a template's voltage question added under a typed type were kept as the type's (`_voltagePick`) on
   the next template change, which then skipped its own question. Now only a type that asks its own voltage (ATS,
   Generator, Chiller) keeps them; otherwise they go with the template.
2. The box had lost its Cancel — restored as "take the pick back" (above).
3. The classic list's `_drain` offers **Drain Only - CHW** on a CHW row (plain Drain Only before), the code the Drain
   chip and the new heat exchanger rows save (part of gap C1).
4. The drive question says "disconnect or breaker" when its drives isolate differently.

**Tests.** T518–T523 (defaults + A1/A2/A4; A3; A5; A6 + the review's Cancel and template swap; B2; C4 + chemical chips
+ the CHW drain code). Updated for the intended changes: T228 (VFD row Device VFD), T238 (the HX's HHW rows after the
DA Tank's), T262 (Switchgear asked), T268 (build 179), T472 (no Water Heater - Gas pins), T479 (Gate Valves), T480 (Below
Equipment), T485 / T486 (the chemical chips), T513 / T514 (the pump's / heat exchanger's HHW rows). Before the review
fixes: native-mock 532/532; after them **532/532 web and 532/532 native-mock** (headless, `tests/fuzz/run_suite.mjs`). Checked by hand in the preview (`loto-gaps-179`, port 8799): every
default above, the chemical chips (Gauge saves GaugeOnly), a Cable HHW row's chips, the VFD drive question → the feeder
question.

**Not done.** Not run in the Simulator; loto-web needs nothing for this build.

#### The release (2026-11-26)

wilkins: "Commit and release". The code commit `e1cba6c` (rebased onto rev 262's `d74d992`, docs only between, so the
tested code is unchanged); `ios-testflight-scaffold` `d74d992..e1cba6c` pushed 20:23:15Z; `node_modules` copied from
`loto-hhw-178` (same `package.json`), `npm run sync`, the bundle's `index.html`, Finger Lakes copy and `sw.js` checked
byte-identical to the commit (no test harness), Xcode opened on `loto-gaps-179` for wilkins' Archive → Upload (build
179 in both entries). Web: `main` `65e6ed6..6cd342d` (the three files, cache v7.174) pushed 20:23:47Z; Azure and
GitHub Pages served all three byte-identical by 20:24:46Z.

**TestFlight** — **on TestFlight as 1.4 (180)**: archived by wilkins 2026-11-26 4:15 PM EST, "Uploaded with warnings" 21:16:39Z, no errors, the iOS 26.5 SDK warning, `uploadedBuildNumber` **180** (the archive says 179), the archive's page, Finger Lakes copy and `sw.js` byte-identical to `e1cba6c`. TestFlight's **1.4 (179) is build 178's code**: a second archive from the build 178 project, left open beside 179's (4:12 PM, CFBundleVersion 178), was uploaded 21:13:54Z and renumbered 179 by Xcode's build-number management — TestFlight numbers run one ahead again; install 1.4 (180), and 1.4 (179) can be expired in App Store Connect. The next app build should be **181** so its number matches TestFlight's again.

---

### Build 178 — "About this pump", "About this heat exchanger" and One system (HHW System - Steam) (2026-11-26)

**Asked.** wilkins 2026-11-26, the second example of his equipment prompts: "For a steam heat exchanger and heating hot
water pumps … A. prompt to determine if the pumps feed a heat exchanger, B. See if each pump can be isolated
individually, or if the heat exchanger and the pumps have to be combined together in the procedure as a 'system'", and
"I would eventually write them as a system, so creating a 'HHW System – Steam' template in loto web would be great".
The canvas's second page ("HHW pumps + heat exchanger", the chiller page's look): "Looks right". loto-web's template
is its spec rev 2 (`loto-web/docs/HHW_System_Steam_Template_Proposal_2026-11-26.md`, D1–D14, §4 sheet contract, §6
F1–F5), agreed with wilkins the same day and being built in its own chat. wilkins chose "One release": builds 177 and
178 ship together, after loto-web's template is live (D14).

**One sheet engine.** Build 177's chiller sheet became the shared `openUnitSheet(spec)`: chip rows with what to look
for, name boxes (one box with ";" or a box per name with "+ Add another"), an inline button, Skip / Done (or a sheet's
own buttons), the suite's `__askChoiceAuto` hook by the sheet's id (an object of answers, `_act` naming a button).
`CHILLER_SHEET`, `HHW_PUMP_SHEET`, `HX_SHEET` and `SYSTEM_SHEET` are specs on it. The overlays: `chillerSheetOverlay`,
`pumpSheetOverlay`, `hxSheetOverlay`, `systemSheetOverlay` (element prefixes `cs`, `ps`, `xs`, `ss`). Tied To from the
answers is one rule for every kind (`unitTieWant` → `syncAppTiedTo`; the app's names `tiedAppNames`, the action it set
`tiedAppAction`, which follows the answers while nobody changed it — 177's `chillerTiedNames` / `chillerTiedSet`, never
released, are gone). Pumps next is one rule for a chiller and a heat exchanger (`ownPumpsOf`, `offerOwnPumps` — askChoice
id `pumps-next`, 177's `chiller-pumps-next` — `startOwnPump`, `dismissOwnPump`, `pumpsStillToCapture`).

**About this pump** (`HHW_PUMP_SHEET`, after the template's voltage, `afterTemplateVoltage` → `maybeAskUnitSheet`) — on
the Heating HW Pump TYPE only (`unitKinds().hhwPump`); a Condensate Pump shares the Heating Hot Water Pump template and
is never asked:
- **Does it feed a heat exchanger?** Yes / No / Can't tell; Yes shows the Heat exchanger box (the saved units suggested,
  as Tied To's).
- **Can it be locked out on its own?** Its own valves / Shared valves / Can't tell.
- **Is it the only pump on <HX>?** — only after Yes + Its own valves: Yes, the only pump / No, there's a standby /
  Can't tell. The only pump: Tied To **Shut Down — <HX>** (its procedure takes the steam off before the pump stops).
- Shared valves: an "Other pumps on these valves" box; with Yes, "These pumps and <HX> are locked out together" and
  **One system…**. Kept as a pump: Tied To **Shut Down & LOTO — <HX>** + the other pumps.
- Can't tell on the second: the change-later note "Can't tell whether <name> can be locked out on its own"
  (`formEntryLike` now carries the name).
- No rows change on a pump. A pump whose answers are all in (`hhwPumpAnswered`) is not asked again.

**About this heat exchanger** (`HX_SHEET`, after the template; `applyTemplate` calls `afterTemplateVoltage` when there
is no voltage) — on template Heat Exchanger - Steam only (not CHW/Glycol, not a DA Tank):
- **Pumps that move water through it?** Yes / No pumps / Can't tell; Yes shows a box per pump (two to start, "+ Add
  another").
- **Can each pump be locked out on its own?** Its own valves: Tied To **Shut Down — the pumps** (loto-web places tied
  pumps around the steam, `_place_hx_tied_bookends`). Shared valves: **One system…**; kept as a heat exchanger, Tied To
  **Shut Down & LOTO — the pumps**.
- Save & New asks "Capture <HX>'s pumps next?". A pump started there is a Heating HW Pump on the Heating Hot Water
  Pump template, in the heat exchanger's building and room, its sheet answered from the heat exchanger's: feeds it;
  its own valves = the heat exchanger's answer; one pump listed = the only pump (Tied To Shut Down the heat
  exchanger), two or more = a standby (no tie); on shared valves the other pumps named (Shut Down & LOTO). Then its
  voltage question; the sheet is not asked again. "Still to capture" lists them ("<HX>'s pump").

**One system** (`SYSTEM_SHEET`, `openSystemSheet('pump' | 'hx')`; also the unit box's One system… button): the heat
exchanger's tag, 2 to 4 pump tags (a box each), the pumps' voltage (120 / 208 / 240 / 480 V), the name it will save,
then **Make it the system** (off until the tag, two pump tags and a voltage are in) or Keep as a pump / heat exchanger.
From a pump it starts with the heat exchanger it named, this pump and the other pumps, and this unit's voltage.
`convertToHhwSystem` makes the open unit the system:
- type **Heat Exchanger**, template **HHW System - Steam**, name **"HHW System <HX> (<pump tags>)"** (D10, editable);
- one Electrical row per pump, **Device ID = the pump's tag**, Quantity 1 (never one Qty-n line). The Electrical row on
  the form is pump 1's and keeps its photo (`rebindSourcePhotos`); a Device ID it had is replaced by the tag (the toast
  says so);
- the default rows — LPS 10 PSI · Gate Valve, Condensate Out · Gate Valve (Below Equipment, Temp Only - Hot), HHW In ·
  Butterfly Valve, HHW Out · Butterfly Valve, DW In · Ball Valve. A row of that kind the tech photographed or filled in
  stands for it (any steam pressure for the steam row); an untouched app row (a pump's HHW In ball valve) gives way;
- **no Kinetic rows** (D4); any other row the tech photographed or filled in stays after them, the app's untouched
  ones go;
- the pump's / heat exchanger's answers and the tie they made come off; `sysHx` / `sysAutoName` are kept.

**HHW System - Steam as a template** (F1–F4): the Heat Exchanger type's third template, labelled "Steam + its pumps
(one system)" (`EQUIPMENT_TEMPLATE_LABELS`); HVAC Shop; voltages 120 / 208 / 240 / 480 V; `TEMPLATE_AUTO_SOURCES` =
`HHW_SYSTEM_ROWS` (an Electrical row + the five above); the count prompt asks **2 to 4** pumps
(`TEMPLATE_ELECTRICAL_COUNT_PROMPT` "Pumps in this system", `min: 2`; a tap outside = 2). A system pump row's Device ID
box reads **"Pump tag — required"** (`isSystemPumpRow`), the incomplete list names a missing one ("Pump tag (its Device
ID)", loto-web V1); a drive's feeder row (Location "Feeder: …", `isFeederRow`) is never a pump (loto-web's A1 note), and each row says what it is on the card (`systemRowTag`: Pump 1…, steam supply, condensate return,
return / pump suction boundary, supply boundary, make-up water). The name the tech typed (the heat exchanger's tag,
`noteSystemHx`) becomes "HHW System <HX> (<tags>)" as the tags are typed (`refreshSystemName` from `updateSource`),
never over a name the tech changed. A system's pumps are never offered next nor on Still to capture.

**What reaches loto-web** (rev 2 §4). No new sheet column and no unit answer: the Template cell "HHW System - Steam",
Equipment Type "Heat Exchanger", one E row per pump with its tag, the boundary rows; the pump count is the number of E
rows. Ties as Tied To (today's column). The answers ride inside entries.json's `unitAnswers` copy. `app-lists.json`
(build 178) lists the template under Heat Exchanger and in `templates`. The F5 sample export (from T517) is
`loto-web/docs/samples/FieldExport_b178_hhw_system_steam_sample_2026-11-26.zip`.

**Tests.** New: T513 (About this pump: the ties, the box, Can't tell, Condensate Pump never asked, the real sheet),
T514 (About this heat exchanger: the ties, pumps next with the answers filled in, Still to capture, not on CHW/Glycol
or DA Tank, the real sheet's boxes), T515 (One system from a pump and a heat exchanger: rows, tags, the photo on pump 1,
no Kinetic, Keep, not ready, no pumps next), T516 (the template picked: 2–4, rows, Pump tag, the row tags, the name,
app-lists), T517 (F5: the sheet's Template cell, per-pump Device IDs, no Kinetic, the default rows, entries.json).
Changed: T508–T512 for the shared code (`tiedAppNames` / `tiedAppAction`, `setUnitNames`, `startOwnPump`, `pumps-next`),
T268 (178 / v7.173), T238 (the Heat Exchanger type's first two templates unchanged; the system is third),
`closeAllPrompts` (every sheet). **526 / 526 native-mock; web 525 / 526** with the Browser pane shown at 1180 × 820 — the
one miss is T445, the build 145 timing check, which passed in the first full web run of the same code (that run's one
miss was T238, before its fix; T238 and T514 then re-ran 2 / 2). Seen in the preview: the pump sheet on shared valves →
One system → the system's seven rows with their tags; the heat exchanger sheet → Save & New → HWP-2 started with its
answers and no sheet; the template picked → 2–4 → Pump tag boxes and the name following the tags.

**loto-web's A1 (2026-11-26, run on its local code before its deploy; live since 19:28:48Z).** The T517 sample pulled typed "HHW System - Steam", with
HWP-1 / HWP-2 and ES-1 / ES-2 injected; Sections 1–4 in its spec's §3 order; a 9-task matrix with "HWP-1 VFD or Controls"
and "HWP-2 VFD or Controls"; pre-QC clean but the sample's empty Locations. `check_field_app_lists.py` on build 178's
app-lists: 0 ERROR, the same 9 WARN as before. Its notes for the field: a pump row with an H/O/A switch code ("SW
(Hand/Off/Auto) - VFD") gets the Hand step and, after the steam, the Auto step (no code: "Start … using their
controls"); avoid pump tags shaped like a source ID ("P-1", "B-2"), which trip its matrix prose check; a feeder row is
not a pump — since the same day, the app agrees (`isSystemPumpRow`, T516). The tag shape is now warned too, with
loto-web's own pattern (its pre-QC `_KNOWN_PREFIXES` ∪ `_MATRIX_ID_PREFIXES`, case-sensitive, a whole token: "P-1",
"Pump E-3", "ES-4" trip; "HWP-1", "P-1A", "P1" don't — `LOTO_SOURCE_ID_RE`, `tagReadsAsSourceId`, written without a
lookbehind): Save & New notes "Source #n (pump tag P-1): Pump tags like P-1 read as a LOTO ID in the procedure; use the
pump's own tag, e.g. HWP-1." (`collectSaveNotices`), and the One system sheet says the same under its name (T516).

**The release** (wilkins: "Release 177 and 178 once it's live", relayed by the parent chat, then "Yes, push both" in
this one — the first push was refused by the session's auto-mode classifier because the OK had only been relayed).
loto-web's HHW System - Steam half went live 2026-11-26 19:28:48Z (52 procedure templates, 36 matrix templates; its
chiller capacitor-bank fix in the same push). The full suite on `9beefe6`, headless (`tests/fuzz/run_suite.mjs`, fresh
Chrome profile): **526 / 526 web and 526 / 526 native-mock**. `ios-testflight-scaffold` pushed `12d00ba..9beefe6`
(fast-forward, four commits: 177's `1577e5b` and 178's `8a65fd5`, `9950982`, `9beefe6`) at 19:38:28Z; `npm run sync`
in the worktree (`node_modules` copied from `loto-card-176`) — the bundled page, Finger Lakes copy, `sw.js` and both
manifests byte-identical to the commit, no test harness, `APP_BUILD` 178, `CURRENT_PROJECT_VERSION` 178 in both
entries; Xcode opened on `loto-hhw-178` for wilkins' archive (**on TestFlight as 1.4 (178)**: archived 2:49 PM EST,
"Uploaded with warnings" 19:51:02Z — no errors, the iOS 26.5 SDK warning — `uploadedBuildNumber` 178, archive
byte-identical to `9beefe6`). **Web = b178 live:** the
three files from `9beefe6` into `loto-main-web`, `main` `3e6eafb..65e6ed6` pushed 19:38:40Z; Azure and Pages
byte-identical (page, Finger Lakes copy, `sw.js` v7.173) by 19:39:37Z.

### Build 177 — "About this chiller": its drive, its condenser side and its own pumps (2026-11-26)

**Asked.** wilkins 2026-11-26: "I would like to create more equipment based 'prompts' or reminders in the app for
fieldgoing personnel who may not be as familiar with all of these equipment types. For example: 1. For Chillers - A. Is
VFD present on the chiller? B. Is the chiller fed from a singular set of condenser/chilled water pumps, and if so,
reminder to capture them next". Asked whether locking out a dedicated pump also shuts the chiller down first: "Yes" (the
ties go both ways). Mockups on a design canvas ("Equipment prompts mockup", Chiller page: today, A — one pop-up per
question, B — one sheet, the unit after the answers, Save & New → the pumps next); wilkins: "Build B". (The canvas's
second page, HHW pumps + a steam heat exchanger, is not built; loto-web's "HHW System - Steam" template is a proposal.)

**The sheet** (`askChillerSheet`, which replaces build 118's `askChillerCapacitors` in `afterTypeVoltage`). After a
chiller's voltage, one pop-up, `#chillerSheetOverlay`, "About this chiller", four rows of chips, each with what to
look for: **Drive on this chiller?** (Yes, a drive / No, a starter / Can't tell — "Marked VSD, AFD or VFD on the starter's
label, or a drive cabinet on or beside the chiller"), **Separate capacitor bank?** (build 118's question, now "power factor
or harmonic filter … Not the drive's own"), **Water-cooled or air-cooled?** and **Its own pumps?** (Its own / Shared header
/ Can't tell). After Its own, a Chilled water pump box and — unless Air-cooled — a Condenser water pump box (";" between
two names in one box; the mockup's "+ Add another" was left out). A chip tapped again comes off. **Done** applies the
answers; **Skip for now** or a tap outside applies none (the capacitor row is still added, as build 118's closed box
did). It opens on the unit's answers. The suite answers it through `__askChoiceAuto` (id `chiller-sheet`: an object of
answers, or 'cancel').

**What each answer writes** (`applyChillerSheet`):
- Capacitor bank: as build 118 — the answer (U3 "Capacitors"), and anything but No adds the Stored Electrical Energy row.
- Drive Yes (`applyChillerDrive`): the chiller's Electrical row (the voltage's `_voltagePick` row, else the template's
  auto row) becomes Device **VFD** (`_chillerDrive`), unless it is a drive already. Any other answer puts an app-made VFD
  nobody has touched (`userEdited`) back to what it was (Disconnect). The card then shows the drive's own questions
  (its disconnect, its feeder — "No feeder yet" until one is added, and Save & New asks them as for any VFD); the
  chiller still takes no label wait (`LABEL_WAIT_SKIP`).
- Water-cooled (`applyChillerCooling`): Condenser Water In and Out — Butterfly Valve, Gauge/Drain (`_chillerCw`) — after
  the last CHW row, unless the unit has a condenser water row already; another answer takes the app's two away while
  untouched (`removeUntouchedAutoRow`: no Device ID, no photo).
- Its own pumps (`syncChillerTiedTo`): the names go into **Tied To**, any case and once each (`samePumpName`). A blank
  action becomes "Shut Down" (`chillerTiedSet`). The names the app put there (`chillerTiedNames`) follow later answers —
  a rename, Air-cooled (the condenser pumps go), Shared header / Can't tell (all go; the action it set goes blank when no
  name is left). A name or action the tech set is never taken out.
- Drive Can't tell: the change-later note "Can't tell whether this chiller has a drive" (`changeLaterAutoNotes`).

**The unit's box** (`buildUnitQuestionsHtml`): Capacitor bank? (with its hint), Drive on this chiller?, Water-cooled or
air-cooled?, Its own pumps? and, after Its own, the pump name boxes (`setChillerPumpName` on change). A pick moves what it
stands for, as the sheet does (`setUnitAnswer`). Save & New notes a drive answer its rows contradict (Yes with no drive
row, No with a VFD the tech tagged) and Water-cooled with no Condenser Water row (`collectSaveNotices`).

**The pumps next.** Save & New on a chiller with pumps of its own (`performSaveAndNew` → `offerChillerPumps`) asks
"Capture <CH>'s pumps next?" (id `chiller-pumps-next`): one button per pump not saved yet ("CHWP-1 · CHW Pump", "CWP-1 ·
Condenser Water Pump") and Later. A pump (`startChillerPump`) starts the next unit: its name, type and template (CHW Pump
→ Chilled Water Pump; Condenser Water Pump), the chiller's building and room, Tied To "Shut Down" the chiller — then the
type's voltage question as usual. It never starts over a unit in progress, at another facility, or with a type the list
lacks. **Still to capture** (`stillToCaptureHtml`, top of the Saved list, the facility in view): each saved chiller's own
pumps no unit of that name (any case or spacing) is saved for at its facility (`pumpsStillToCapture`), with Dismiss and
Start. A dismissal is kept on this device (`loto_pumps_dismissed`, "chiller id|name"), never on the chiller: saving it
again would drop its exported stamps.

**What reaches loto-web.** No new sheet column and no new top-level entries.json key. What the answers write travels as
it always has: the VFD Device, the Condenser Water rows, Tied To ("Shut Down" + names), Capacitors, the change-later
note. The answers themselves ride inside the unit's `unitAnswers` in entries.json (the backup copy every answer has);
the sources carry the app's `_chillerDrive` / `_chillerDriveWas` / `_chillerCw` marks, as they carry `_voltagePick`.
loto-web checked (read-only): with a VFD on its Electrical row, a chiller gets its DC-bus ES row and the Chiller template
keeps its capacitor steps; a site with "VFD stored energy" off leaves a drive's capacitors out by design.
**Found here, fixed in loto-web (live 2026-11-26 19:28:48Z, wilkins: "Deploy, with chiller fix"):** loto-web's
`UNIT_CAPACITOR_BANK_TEMPLATES` (`procedure_generator.py`) held only AHU__Geothermal, so on a chiller a "Stored
Electrical Energy / At Capacitor Bank" row counted as covering the drive: a chiller with a drive AND a separate bank
printed one ES row. loto-web's fix is narrower than adding "Chiller_TEMPLATE.xlsx" to that set (which would have added a
default bank row and dropped the drive's DC-bus check): a drive chiller with its own bank row now prints an ES row for
each, and drive chillers with no bank row, or Capacitors "No", print as before. Nothing changed in the field app.

**Tests.** New: T508 (the sheet → rows, Device, Tied To; Skip; the real sheet's chips and boxes), T509 (the unit's box;
untouched vs typed rows; renames; the tech's own tie; the notices and the note), T510 (the sheet and entries.json shape),
T511 (pumps next: the question, the new unit, Later, the refusals), T512 (Still to capture: cleared by a save at the
facility, Dismiss, Start). Changed: T242 and T466 answer the sheet (`chiller-sheet`) instead of `chiller-capacitors`;
T268 (177 / v7.172); `closeAllPrompts` closes the sheet; `resetAppState` clears `loto_pumps_dismissed`.
**521 / 521 web; native-mock 520 / 521** — T445 (an AHU's UV lights pick: the focus check that needs a laid-out
page) fails the same way on build 176 in the same hidden Browser pane (checked 2026-11-26; the pane was hidden for both
runs). After the box's last hint change, T242, T268, T466 and T508–T512 re-ran 8 / 8 in both modes.
Seen in the preview at 1180 × 820: the sheet, Its own → the pump boxes, Done → VFD + condenser rows + Tied To,
Save & New → "Capture CH-1's pumps next?" → CHWP-1 started with Tied To "Shut Down CH-1" and its voltage question, and
Still to capture down to CWP-1 once CHWP-1 was saved.

**Released 2026-11-26 inside build 178** (wilkins: "One release"): branch `chiller-sheet-177` (worktree
`loto-chiller-177`, `1577e5b`) went out in the push `12d00ba..9beefe6` (§6 "Build 178" → "The release").
Since build 178 the sheet, Tied To and pumps-next code is shared with the pump and heat exchanger sheets
(`openUnitSheet` / `CHILLER_SHEET`, `syncAppTiedTo` with `tiedAppNames` / `tiedAppAction`, `offerOwnPumps` with
askChoice id `pumps-next`, `startOwnPump`, `dismissOwnPump`, `setUnitNames`); the names above are 177's.

### Build 176 — the source card in two columns; answered lists fold; Gauge / Drain / or None (2026-11-24)

**Asked.** wilkins 2026-11-24, on build 174 at Bath (DHW In card): "I still think this screen could be more
clear/concise (for example, gauge only - hot … isn't the 'hot' redundant on any hot water or steam source? … Maybe even
put the photo section to the right of the Quantity/Device ID part so its all in one place?" Mockups on a design canvas
("LOTO source card cleanup": today, Option A — same order, shorter words — and Option B — two columns, answered rows
fold up, each with a drive + its feeder). wilkins on B: Device ID "is meant to be the disconnect tag/breaker #" — redrawn
right under Device Type; "will this affect any of the 'Feeder' data input for VFDs?" — no (same fields, same saved
values); "for anything that has a gauge or drain … a 'None' option prior to 'More'" — added; then "Yes, build 176".

**The change (the look only: every field, saved value, export column and loto-web read is as build 175's).**
- **Two columns** (`.src-cols`): the left (`.src-col-main`) holds what it is (Energy Source, Device Type, then Device ID
  with Qty beside it — `.src-id-grid` — and the existing-tag box), where (Location, Verification, the role line) and the
  Valve band (Valve State, Locked open, the drain question; no tint, one column); the right (`.src-col-photo`, 236 px)
  holds the photo slot, Browse / Reuse / Mark, "Same photo as another source" and Detail. A typed source, device or
  location box takes the left column's width ("Feeder: MCC-2A bkr 14 (VFD-1)" fits). A drive's or damper's band runs
  full width under both. A card 640 px wide or less (container query `srccard`; `@media (max-width: 600px)` for a browser
  without one) is one column with the photo under the rest. The "What it is" / "Where it's isolated and verified" titles
  are gone; Valve / Release point, Drive / Stored energy, Damper and Photo keep theirs.
- **An answered list folds** (`paintQuickPickRow`, quick picks on): Energy Source, Device Type, Location and a classic
  Verification list with a value show one lit chip (`.qp-fold`, "✓ DHW In") and **Change** (`.qp-change`); Change or
  the chip opens the chips again (`openQuickPickRow`, per row in `_qpOpen`, this run only); a pick in that list folds it
  (the list's change listener), and so does a tap on the lit chip (`closeQuickPickRow`). The list stays in the card,
  hidden, in its More… chip. A blank list is open. Quick picks off: the plain lists, never folded.
- **Shorter chip words** (`qpShortLabel` / `qpChipLabels`): a water check loses "- Hot" / "- CHW" ("Gauge only", "Drain
  only", "Gauge + drain", "Temp only", "Gauge + temp + drain"), a Location "of Equipment" / "Equipment" ("Front",
  "Above", "Front Left Corner"; "On Equipment" stays whole — `QP_BARE_WORDS`). Two chips that would read the same (a water
  heater's cold inlet offers GaugeOnly and GaugeOnly - Hot) keep their full names. The chip's `aria-label` is the full
  name; the list under More…, the saved row, the sheet and loto-web keep it too. The Location label adds "— of the
  equipment" (not on a damper row).
- **Gauge / Drain / or None** (simplified verification on, the default; `tapSimpleVerif`): the build 79 boxes are chips
  on one line — Gauge and Drain switch on and off, **None** is neither — then a source's extra checks (Visual) and
  More… (the whole list, `#src_svmore_N`, `pickVerifFromList`), with "Saves as …" under it. The codes are the boxes' own
  (`synthesizeWaterVerification`): None = Temp Only (- Hot / - CHW by the source), the code a blank row already gets
  (`applySimpleVerifDefaults`), so a new water row shows None lit. loto-web still reads Temp Only as "no drain
  recorded" (Ruling C) — the stop line "If no drain is present, do not proceed" stays where it was; "None found" on the
  drain question is the answer that says no drain. A check outside the four (Zero Flow, Visual, an import's value) now
  stays on this line (More… lit with its name, or its own chip) instead of bringing back the classic list; "More
  options…" is gone (`showClassicVerif` kept, nothing calls it; a stored `_classicVerif` is no longer read). Simplified
  off: the classic list as chips, folded when answered. The Settings line reads "Simplified verification (Gauge / Drain
  / None + smart defaults)".
- **Quantity** is − / + (`stepQuantity`, `#src_qty_N`): 1 to the list's top (8); a count above it (an import) shows and
  only comes down. **Valve State** is tap buttons (`#src_valvestate_N`, `data-value`): Normal / Normally Closed, and
  Mixed with two valves or more. **Duplicate** is one box under the photo, "Same photo as another source"
  (`#src_dup_N`, ticked = Yes; a Yes on a row with no photo still offers today's photos). Locked open's box reads
  "Locked open during lockout (rare)".
- `refreshSourceDependents` swaps the Gauge / Drain line by `.sv-row` and puts a feeder's banner before `.src-cols`.

**Feeders.** Unchanged: "+ Add the breaker that feeds this drive" asks the same panel → Breaker / Bucket / Other →
number questions; the feeder row keeps its Device, its Location ("Feeder: MCC-2A bkr 14 (VFD-1)") and its role; the
Drive band keeps the discharge wait, Fed by with Go to and the drive's own disconnect.

**Tests.** New: T505 (folding, the chip words), T506 (Gauge / Drain / or None), T507 (Qty − / +, Valve State buttons, the
Same photo box, the columns at 710 / 500 px). Changed for the new controls: T202 (the stepper's count), T218 (the "Saves
as" line), T268 (176 / v7.171), T411 (Device ID + Qty is the box and the stepper's width), T417 (sections and columns),
T420 (the box), T450 (the buttons), T480 / T487 / T493 (Visual on the Gauge / Drain line), T499 (a boiler role row
keeps the classic list, read by `.sv-row`). T470, T478, T484, T485 and T486 run with every list open (`withRowsOpen`, `window.__qpKeepOpen`): they tap
chips on answered rows, as builds 154–175 did. **516 / 516 native-mock; web 514 / 516** — T445 and T446 are the
hidden-pane timing pair: T446 passes run alone, and T445 fails the same way on build 175 in the same pane (checked).
Seen in the preview at the iPad's card width (710 px: a DHW In card ≈ 800 px tall, ≈ 1,280 on build 175; a VFD and its
feeder) and at a phone's (one column, nothing past the screen).

**The release** (wilkins 2026-11-24: "Yes, release 176"). `ios-testflight-scaffold` pushed `bf2c9da..d57305c` (fast-forward);
`npm run sync` — the bundled `index.html`, Finger Lakes copy and `sw.js` byte-identical to the commit, no test harness,
`APP_BUILD` 176, `CURRENT_PROJECT_VERSION` 176 in both entries; Xcode opened on `loto-card-176` for wilkins' archive
(**on TestFlight as 1.4 (176)**: archived 5:53 AM EST, "Uploaded with warnings" 11:00:27Z — no errors, the iOS 26.5 SDK
warning — `uploadedBuildNumber` 176, archive byte-identical to `d57305c`). **Web = b176 live:** the three files from `d57305c` into `loto-main-web`,
`main` `5d7ae93..3e6eafb` pushed 10:52:49Z; Azure and Pages byte-identical (page, Finger Lakes copy, `sw.js` v7.171) by
10:53:48Z. On the iPad, Settings → "Simplified verification" must be on for Gauge / Drain / or None (wilkins' was off).

### Builds 92–175 — moved to the history file (2026-12-16)

Their full sections — what each build does, why, its tests and its release — are in [`ARCHITECTURE_history_2026.md`](ARCHITECTURE_history_2026.md) → "§6 build sections, builds 92–175", word for word. Many still explain how a feature works today (Build 122: drives, arc flash, transformers; Build 101/102: the SharePoint backup and the Panel ID scan; Build 154: quick picks), so a reference here to §6 "Build N" for N ≤ 175 means that file. Search it for the heading "### Build N —".

- Build 175 — "AHU - Steam, CHW, HHW" retired; AHU - Steam covers every steam AHU (2026-11-24)
- Build 174 — Tied To names several pieces of equipment (2026-11-23)
- Build 173 — the drain question follows the facility's Simplified drain language (2026-11-23)
- Build 172 — the Exhaust Fan AII/TB contamination CAUTION reworded (2026-11-13)
- Build 171 — a drive whose own isolation is a padlocked breaker on it (2026-11-13)
- Build 170 — a drive locked out upstream; a drive's H/O/A switch + Start button (2026-11-12)
- Build 169 — the Large Steam Boiler: roles, per-row magnitudes, Purge Seconds (2026-11-12)
- Build 168 — the Fuel Oil Pump, UPS and Steam Sterilizer types and templates (2026-11-11)
- Build 167 — a row's device in another room; sheet column 25 "Device Room" (2026-11-11)
- Build 166 — a pressure & temperature typed on a water or air row; sheet column 24 "Magnitude" (2026-11-11)
- Build 165 — build 164's code review: the dialog names the vent, the example, one None found rule; Visual on the "More options…" line (2026-11-11)
- Build 164 — a Medical Vacuum Pump's inlet vent: no "No vent found" note, the union/flange note only without a vent, the cover's bleed valve as the example (2026-11-10)
- Build 163 — a link carries the existing LOTO tag; Discard and Delete keep the location; its code review (2026-11-10)
- Build 162 — a new Chemical In / Chemical Out row starts on "Visual" (2026-11-06)
- Build 161 — Chemical In / Chemical Out offer "Visual" (2026-11-06)
- Build 160 — Location's Custom… is always a chip (2026-11-06)
- Build 159 — the Feedwater Pump's own rows and Boiler Plant shop (2026-11-06)
- Build 158 — the Export asks "Same name, same room" (2026-11-05)
- Build 157 — the Condenser Water Pump type and template; a Cooling Tower's condenser water checked "Visual" (2026-11-05)
- Build 156 — the Main Photo's arrow at this unit; Dock Leveler; a chip checked at once (2026-11-05)
- Build 155 — the template's own lines on the Add row; "+ Other…" is the whole list (2026-11-05)
- Build 154 — quick picks on the source card; "+ <source>" on Add Energy Source; one card open at a time (2026-11-05)
- Build 153 — an ATS's feeds as Panel + Panel ID; the side each feed row is (2026-11-04)
- Build 152 — Energy Recovery Water replaces Glycol ER Water (2026-11-04)
- Build 151 — back where the tech was; a link to one valve; the chiller's CHW In / Out; Battery Charger (2026-11-03)
- Build 150 — Cancel edit keeps the location; a dental vacuum's pumps on one line (2026-11-03)
- Build 149 — steam at the site's own pressure (2026-11-03)
- Build 148 — an AHU's drives together on one line (2026-11-03)
- Build 147 — a bypass drive's verification: the Drive/Off/Bypass switch and the keypad (2026-11-02)
- Build 146 — a state per valve on one source; Lock Open per valve (2026-11-02)
- Build 145 — an Exhaust Fan's biohazard; the saved list by facility; the AHU source list's jump to the bottom (2026-11-02)
- Build 144 — medical vacuum: the system's valve and switches, other power, "Cover", no template (2026-11-02)
- Build 143 — the xhigh review of builds 141 and 142: ten findings, all fixed (2026-11-02)
- Build 142 — a facility's building list, imported in the app; Palo Alto; a card opens where it is (2026-10-30)
- Build 141 — "Not yet exported" sends only those units (2026-10-30)
- Build 140 — "unchanged" is the form as opened (2026-10-30)
- Build 139 — a saved unit only looked at is closed, never saved again (2026-10-29)
- Build 138 — the source card in sections; a feeder beside its drive (2026-10-29)
- Build 137 — 30 misc photos a unit (2026-10-29)
- Build 136 — a Notes menu of common notes, AHUs first (2026-10-29)
- Build 135 — valve-mark boxes the tech places; the source card's columns (2026-10-29)
- Build 134 — the iPad app's Export ZIP is written as it goes (2026-10-28)
- Build 133 — an "Other" feeder word sets its Device (2026-10-28)
- Build 132 — a drive feeder's Breaker / Bucket / Other (2026-10-28)
- Build 131 — the review of builds 127–130 (2026-10-28): three fixes in build 130's "Powered by"
- Build 130 — what powers each damper actuator ("Powered by")
- Build 128 — a drive with no ID ("No ID on the drive")
- Build 127 — more than 10 sources per unit (2026-10-27; built on branch `more-than-10-sources`)
- Build 126 — the ninth review (five findings): one valve-state rule, loto-web's
- Build 125 — the sixth review (five findings)
- Build 124 — the fifth review of build 123 (five findings)
- Build 123 — the high review of all of build 122 (six findings)
- Build 122 — drives, the arc flash label, transformers, the release question for every medium
- Build 121 — the label discharge wait
- Build 120 — damper actuators: spring return (Atlanta)
- Build 119 — the existing LOTO tag (Atlanta)
- Build 118 — loto-web's sync spec (2026-10-22)
- Build 117 — Overhead Door type and template
- Build 116 — DA Tank template
- Build 115 — Dental Air Compressor
- Build 114 — Dental Vacuum; a valve for the one pump
- Build 113 — the 2026-10-18 medium review of builds 110–112 (six findings)
- Build 112 — the prompts loto-web can use today
- Build 111 — loto-web's six templates the app could not pick
- Build 110 — the 2026-10-15 review of build 109 (all 12 findings)
- Build 109 — the field-app side of the 2026-10-08 gap review (3.2, 3.3, 3.4, 4.3, 4.4)
- Build 108 — Fire Pump and Lab Vacuum templates; a saved template survives Edit
- Build 107 — no Kinetic on pumps; Kinetic rows name their fan; a scoped "no Electrical source" warning
- Build 106 — one Device ID per unit when Quantity is 2+
- Build 104 — the Main Photo in the Save & New warning
- Build 102 — Scan the Panel ID; a warning for a source without its photo; a write-once backup
- Build 101 — SharePoint live backup
- Build 100 — a low review of build 99 (two findings)
- Build 99 — the 2026-09-28 medium and high reviews of builds 96–98
- Build 98 — a quick review of build 97 (one finding)
- Build 97 — the 2026-09-28 review of build 95 (the six low findings)
- Build 96 — the 2026-09-28 review of build 95 (the eight medium findings)
- Build 95 — the 2026-09-27 review of build 94 (15 findings)
- Build 94 — the 2026-09-27 execution-based review (10 findings + 2 known)
- Build 93 — the 2026-09-26 review (15 findings)
- Build 92 — valve marks (tap the valve in the source photo)


---

## 7. Exports — the integration surface

### ZIP export (`Export` button → `runCombinedExport`)

Output filename (rev 6; build 118 added `{exportShort}`): **`FieldExport_{code}_{MMDDYY}_{deviceShort}_{exportShort}.zip`**
- `{exportShort}` (build 118) — the first 8 characters of the export's own `exportId`, so two same-day exports from ONE iPad don't share a name (saving the second could replace the first). The SharePoint backup already named its copy this way; it no longer appends the id a second time.
- `{code}` — the facility `hospitalCode`, sanitised to filename-safe chars (`Atlanta - Fort McPherson` → `Atlanta_Fort_McPherson`); `NoFacility` when unset.
- `{MMDDYY}` — **the data's day, not the export moment** (build 74): when a
  specific date is filtered, `exportDateFrom(dateFilter)` stamps the ZIP name,
  photo prefix, and sheet names with the *filtered* day — exporting Aug 3's
  data on Aug 4 yields `0803_*` photos in a `..._080326_...` zip. Unfiltered
  exports use today.
- `{deviceShort}` — first 8 hex of `loto_device_id`, so same-day exports from two iPads don't collide. The full `deviceId`, the per-export `exportId`, and the date filter live in `manifest.json`.

**Photo filenames (build 89): `{MMDD}_{TAG}-{dev4}_{NNNNN}`** — e.g.
`0924_JW-a1b2_00001` (blank tag: `0924_a1b2_00001`). `{dev4}` is the first 4
characters of the device id and is **always** included: a typed tag alone
(`0924_JW_00001`) collided whenever two devices — or a reinstalled iPad — used the
same initials, since each device keeps its own counter. Numbers are **reserved
before the ZIP leaves the device** (`reservePhotoSeq`: `photoSeqNext` +
`loto_seq_used`), so a WebView killed at the share sheet can't let the next export
reuse them; a start number at or below one already handed off for that date asks
**Start at N+1 (recommended) / Keep (re-sending the same export) / Cancel**. The
dialog's date filter defaults to today, else the newest day with entries — never
"All dates". Its Facility Filter lists the facilities with units in the date picked, then (build 185) **"Whole
facility — every date"**: each facility with units on other dates too; a pick sets All dates + that facility. **Since build 134 the iPad app's Export ZIP is written into the Cache as it
is built** (`makeCacheZipWriter`, 3 MB pieces): the WebView holds one photo at a time, a
file of the export's name already there stops it, and a Cancel or an error removes the
half-written file (§6 "Build 134"). The web app and **Export to SharePoint** still build
the ZIP in memory with JSZip; there an export whose photos pass 250 MB (`EXPORT_BIG_BYTES`,
build 110) asks before it is packed (Export anyway / Cancel), and the ZIP's inputs are
released once it is generated. Photos are zipped with `STORE` (JPEGs don't compress) on
both paths. One export runs at a time (build 134).

**Same name, same room (build 158).** Before anything is written, an export with two units
under one Equipment ID/Name in one place asks **"Same name, same room"** (`askChoice` id
`export-same-name`): **Fix the name first** (primary — stops the export: no ZIP, nothing
marked exported, no photo numbers used) or **Export anyway — they are different units**. Most
often it is a Duplicate whose name was never changed; exported as is, loto-web got the
equipment twice (wilkins, 2026-11-05).
- One place = the same facility (`entryHospitalCode`), building and room. The same name in
  another room is normal and never asks.
- Names, buildings and rooms compare ignoring case, with any run of spaces, hyphens,
  underscores and periods read as one space (`sameNameKeyPart`): "CHWP-1" = "chwp 1" =
  "CHWP_1", "Rm. 20" = "rm 20"; "CHWP1" and "CHWP-10" are other names.
- Every unit on the device counts (`unitsOnDevice`: the open form in place of its saved
  copy, and the newest copy of a unit saved twice — one entry id is one unit), so a twin
  exported yesterday still counts. Only a name with a unit **in this export** asks.
- **Fix the name first:** when the open form is a NEW unit in any clash, its Equipment
  ID/Name is scrolled into view and ringed in red (`.same-name-flag`, cleared by typing in it
  or by any new form session) — never focused by code (build 145: the iPad brings the page
  back to a box focused by code, and the app lets go of such a box once it scrolls off).
  Otherwise the saved list opens on the clash's facility, searched for the first name,
  where SAME NAME marks the units (§5.5).
- It asks right after the "library loaded" check — before the survey-date, unattached-photo,
  blank-Energy-Source and photo-number questions — on Export ZIP and Export to SharePoint
  alike (both run `buildAndSendExport`). Its `defaultValue` is `export`, so the suite's
  automatic answer (`runExport`) goes on as before. The fuzzer (`tests/fuzz-harness.js`)
  answers it like any other question: the default 70% of the time, else a random choice. So
  some fuzzed exports stop at Fix the name first, as they already stop at a Cancel elsewhere
  (`export-blank-energy` is the one id it always answers `export`).

**Date semantics are LOCAL (build 74).** All date grouping — the export
filter, the saved-panel Today/Yesterday, photo prefixes — uses the device's
local calendar day via `localDateStr()` / `getEntryDate()`. Previously the
filter grouped by UTC (`savedAt.slice(0,10)`) while filenames used local time,
so entries saved after ~8 PM ET were filed under the wrong day and a "today"
export could carry yesterday's data.

**Shared photos are written once (build 74 — the reuse/share model).** A
source photo slot's **↻ Reuse** button attaches an already-taken photo (today's
photos, newest first — since build 110 every photo TAKEN today, on any unit, plus the
form's own; it offered the photos of units SAVED today) to another source. **Build 83 changed the mechanism while
keeping the contract:** the slot no longer points at the original's `dbKey` —
the bytes are COPIED to a key owned by this entry and the reference records
`shared: true` plus `{dupOf: {entryId, dbKey}}` provenance, so no two entries
ever share a mutable record. At export, `resolveExportPhoto()` dedupes by **sha256**: the bytes are
written to the ZIP **once**, and every referencing slot's `photoFile` carries
the **same filename** — loto-web binds identical stems as one physical photo.
Reference-aware deletion (`deleteEntryPhotos(entry, keepReferencedBy)`) keeps
a shared photo alive while any surviving entry (or the current form) still
uses it.

**Integrity guard (build 75).** The export loads every referenced photo via
`loadPhotoBytes`; a photo that can't be found anywhere is **recorded, not
silently skipped** (the pre-75 behavior that let a 306-photo day quietly ship
as 232). If any are missing, the export **blocks** with a confirm that counts
the misses and names the affected equipment — Cancel aborts; OK exports
incomplete and records `missingPhotos` in `manifest.json.counts`, the success
toast, and the export log.

**Export stamps (build 77; build 89).** On a successful hand-off every included
entry whose photos ALL made it into the ZIP is stamped `exportedAt` + `exportId`
(see §5.5) — the saved list's export badges and the delete guards read these. An
entry with a missing or excluded photo gets `exportIncompleteAt` instead
("⚠ exported incomplete"), so "export anyway" can no longer make an entry look
safe to delete. The open form is never stamped.

**Which entries (build 89).** The date + facility filters pick the saved entries.
The open form is snapshotted (`snapshotFormEntry`) so edits during a long export
can't leak in: a NEW unit joins if it passes the filters; a unit open for EDIT
replaces its saved copy (it used to ship twice). A unit saved twice under one id
ships once — its newest copy — after a confirm. Since build 143 every saved copy
counts, not only those the filters picked: when the newest copy is not in the
export, no copy goes (an older one never goes in its place). A unit with more than 10
sources gets no confirm since the more-than-10-sources change: the sheet holds
them all (see below). Then the export's gates run:
missing bytes, hash mismatches, unsafe references (legacy / foreign / wrong
source — excluded, with reasons), and the hard duplicate gate.

Structure (rev 6):

```
FieldExport_{code}_{MMDDYY}_{deviceShort}_{exportShort}.zip
├── manifest.json                          # bundle index — read this first
├── entries.json                           # structured entry array — preferred ingest surface
├── info_sheets/
│   ├── LOTO_FieldData_{MMDDYY}.csv         # every entry × source pair (columns below)
│   └── Information_Sheet_{MMDDYY}_{facility}.xlsx  # one per survey date AND facility (build 118); the human form loto-web imports
├── office/
│   └── Drawing_Checks_{MMDDYY}_{facility}.xlsx    # build 191: the office's list of drawing checks — only when there is something on it; not read by loto-web
├── photos/
│   ├── {MMDD}_{TAG}-{dev4}_{NNNNN}.jpg     # equip (main/dataplate/EE/arc flash label) + per-source, numbered in slot order (.png if source is PNG)
│   └── {safeName}_{id8}_Misc{N}.jpg        # additional non-slot ("misc") photos
└── diagrams/
    └── {safeName}_{id8}_diagram.png        # annotated overhead sketch (only if the entry has sketch data)
```

`{safeName}` = `{building}_{room}_{equipName}` with non-alphanumeric characters (except `_` and `-`) replaced by `_`; `{id8}` = the first 8 characters of the entry id (build 89 — two same-named units in one room used to overwrite each other's misc and diagram files). The H-number → slot mapping is recorded in `entries.json` (`photoFiles` / per-source `photoFile`), the CSV (photo-filename columns), and the XLSX — so a consumer never has to guess which file is which.

### `manifest.json` — bundle index (rev 6)

A lightweight index an ingester reads first to discover the bundle's shape before touching the data:

```json
{
  "schema": "loto-field-export", "version": 1,
  "appBuild": 118,                     // the build that wrote the export (build 118+)
  "exportId": "…",                     // fresh per-export UUID — import idempotency key
  "exported": "2026-07-13T18:02:11.400Z",
  "deviceId": "b3f1c2a4-…",            // full per-device UUID (loto_device_id)
  "hospitalCode": "Marion", "hospitalName": "Marion VA Medical Center",
  "dateFilter": "all",                 // the export dialog's date filter
  "counts": { "entries": 12, "photos": 47, "diagrams": 3, "missingPhotos": 0 },  // missingPhotos: build 75+ — photos referenced but unreadable at export time (user acknowledged)
  "files": {
    "entries": "entries.json",
    "csv":  "info_sheets/LOTO_FieldData_071326.csv",
    "xlsx": "info_sheets/Information_Sheet_071326.xlsx",
    "photosDir": "photos/", "diagramsDir": "diagrams/",
    "drawingChecks": ""                // build 191: "office/Drawing_Checks_….xlsx" when the export has one
  }
}
```

**`photos[]` (the per-file audit trail) — capture time (build 109):** a record whose photo has a known
capture time carries `capturedAt` (ISO 8601 with the device's offset, e.g. `2026-09-15T10:20:30-05:00`)
and `capturedFrom` (`exif` — the original's own EXIF time; `camera` — the moment the camera handed it
over: only where the device opens a camera for the slot — the iOS app, an iPad / iPhone / Android
browser; since build 110 a desktop browser's file chooser gives a picked file no time unless it
carries its own, `inputIsCamera`). The same time is inside the JPEG (EXIF `DateTimeOriginal` + `OffsetTimeOriginal`, `Orientation`
1, no GPS) — the copy loto-web actually reads, as production imports the photo files, not this file.
Photos taken before build 109 have neither (their bytes are never rewritten).

### `entries.json` — structured ingest surface (rev 6)

The cleanest way to ingest a field export: read `entries.json` instead of parsing the CSV. Same envelope as the JSON backup (`version: 2`, `exported`, top-level `hospitalCode`) plus a top-level `deviceId` (the exporting device's `loto_device_id`, for provenance) and `exportId` (the same per-export UUID as `manifest.json`, for correlation). Each entry is a full `SavedEntry` **with photo binary/thumbnail data stripped**, enriched with the ZIP-relative paths of the files actually written:

```json
{
  "version": 2,
  "exported": "2026-07-13T18:02:11.400Z",
  "hospitalCode": "Marion",
  "deviceId": "b3f1c2a4-…",
  "entries": [
    {
      "id": "…", "lotoId": "BATH-AHU-001", "hospitalCode": "Atlanta",
      "equipName": "AHU-1", "sources": [
        { "sourceId": "…", "energySource": "Electrical 208V", "deviceId": "D3",   // qty 2+: "D3; D4" (build 106)
          "valveState": "normally_closed", "photoFile": "photos/0713_00003.jpg",
          "photoMarks": [ { "x": 0.412, "y": 0.633,   // + the placed box (build 135):
                            "layout": { "box_x": 0, "box_y": 0.568, "arrow_x": 0.32, "arrow_y": 0.578,
                                        "arrow_dir": "right", "arrow_len": 0.092 } } ] }
      ],
      "photoFiles": {
        "main": "photos/0713_00001.jpg", "dataplate": "", "ee": "photos/0713_00002.jpg", "arcflash": "",   // arcflash: build 122
        "diagram": "diagrams/A_101_AHU-1_diagram.png", "misc": ["photos/A_101_AHU-1_Misc1.jpg"]
      }
    }
  ]
}
```

Per-entry `hospitalCode` is resolved (falls back to the current setting when the entry itself has no stamp). The entry set matches the export's date filter and includes the unsaved current-form entry, exactly like the CSV/XLSX/photos in the same ZIP.

**Build 109 keys.** `surveyDate` (`"YYYY-MM-DD"` — the day whose Information Sheet holds the unit; every
save sets it, a pre-109 unit has none and uses its first-save day); `firstExportedAt` (the first export
that carried the unit — kept through edits, unlike `exportedAt`); per source `photoCapturedAt` /
`photoCapturedFrom` (blank when unknown); per entry `photoCaptured: { main, dataplate, ee: { capturedAt,
capturedFrom } | null, misc: [ … ] }`. A source's `duplicate` (`"Yes"` / `"No"`) is now set to Yes by
Reuse a Photo (`dupAuto: true` until the tech sets it) — loto-web reads Yes as its "Y" on both routes.

**Build 110.** `photoCaptured.misc` has one entry per file in `photoFiles.misc`, in the same order (it
had one per misc reference, so a misc photo missing from the export shifted the times). A source's
`duplicate` goes out as its effective answer (`effectiveDuplicate`): an automatic Yes whose source
holds no borrowed photo is `"No"` (without `dupAuto`) — the same in the sheet's col 8 and the CSV.

**Build 122.** `photoFiles.arcflash` / `photoCaptured.arcflash` (the arc flash label, numbered after EE); on drive rows
`sources[].driveIsolates` (per unit `yes` / `no` / `cant_tell` / null; since build 170 never on a drive locked out
upstream, `VFD - Upstream Breaker` / `- Upstream Disconnect`, which has no own isolation to judge); `sources[].drainLocation.to` (Drains To);
`unitAnswers.arcFlashNone` and `unitAnswers.xfmr*`, plus the sheet's text as top-level `arcFlashNone` (ATS, Generator,
Transformer), `alternateSources`, `terminalAccess`, `transformerNameplate` and `spdCapacitorsGrounding` (§6 "Build 122").

**Build 123.** `sources[].drainLocation` only where the sheet's col 14 carries it: never on a source that takes no drain
question, such as an Electrical or exhaust row. Top-level `arcFlashNone` also on an ATS-template unit.

**Build 130.** On a Damper Actuator row `sources[].poweredBy`: `{ source, slot }` (the linked row's `sourceId` and its
number in the block) / `"unit"` / `"cant_tell"` / `null` (not answered); no key on other rows.

**Build 191.** A file beside the others, only when there is something on it: `office/Drawing_Checks_<MMDDYY>[_<facility>].xlsx`, the office's list of drawing checks (every Different / Can't see / unanswered line, warning not checked on site and ATS Look up later), named in the manifest as `files.drawingChecks` (`''` without one). Nothing in `entries.json` or the sheet changes; loto-web doesn't read it (§6 "Build 191").

**Build 190.** Inside `unitAnswers` only: `drawingCheck` (a unit checked against the facility's drawing register — its
tag as drawn, building, sheet and drawing set, each line's answer `matches` / `different` (with the panel / breaker typed)
/ `cantSee`, the drawing's warnings with the date each was checked on site), `drawingSkipped`, and an ATS's
`atsTransition` / `atsBypass`. No top-level key and no sheet cell changes; loto-web needs nothing (§6 "Build 190").

**Build 169.** On a Large Steam Boiler unit, top-level `purgeSeconds` (the sheet's U3 text: whole seconds, or blank), and
`sources[].magnitude` on its lines as on the sheet's column 24 (§6 "Build 169").

**Build 167.** `sources[].deviceRoom`: `{ building, room }`, the room the row's device sits in when it isn't the
unit's, as the sheet's column 25 sends it; no key when none, or on a linked row, a Kinetic / Thermal / Stored Electrical
Energy / Refrigerant row or the unit's own room (§6 "Build 167").

**Build 166.** `sources[].magnitude`: the pressure & temperature typed on an HHW / CHW / DHW / DW / Compressed Air row
(since build 181 also Condenser Water, Glycol HW / CHW, Energy Recovery Water, Geothermal Water, Feedwater, Condensate,
Natural Gas, Propane, Fuel Oil and Chemical, on every unit; a Large Steam Boiler's role rows on that template),
the same text as the sheet's column 24 (`45 PSI @ 180 F`, `90 PSI`); no key when none is typed, or on a linked or custom
row. The raw `typedMagnitude` `{ medium, psi, f }` rides along with the rest of the source (§6 "Build 166").

**Build 156.** Top-level `mainPhotoArrow`: `{ x, y, dir, len, layout: { arrow_x, arrow_y, arrow_dir, arrow_len } }` — the
arrow at this unit on its main photo (x, y = the tip; `layout` = loto-web's equipment-pointer override keys, the arrow's
top-left corner and length, thickness loto-web's default) — or `null`; only when the main photo is in the export (§6 "Build 156").

**Build 145.** On an Exhaust Fan template unit: top-level `biohazard` (the sheet's U8 text) and `bioHazardClass`
(`NONE` / `AII_TB` / `AEROSOL_GEN` / `LAB_BSL2` / `CYTO`), the key left out for `Can't tell` or no answer (loto-web's
2026-11-02 contract: no placeholder). loto-web's entries.json path fills an empty class only, never one set in loto-web.

**`sources[].valveState` (rev 6 — the loto-web contract).** Every source object
carries `valveState`, emitted on **every** source (defaulted on export, so an
ingester never has to handle a missing key):

| Value | Meaning |
| --- | --- |
| `"normal"` (default) | No special downstream handling. |
| `"normally_closed"` | loto-web maps to "Verify valve closed" (Section 2) and "Leave valve closed — do not open" (Section 4). |
| `"normally_open"` | **Reserved** — accepted by the schema, not offered in the collector UI yet. |
| `"mixed"` (build 146) | The row's valves differ: `unitValveStates` gives each one's state (`"normal"` / `"normally_closed"`), one per unit, unit 1 first. |

Absent/legacy sources are treated as `"normal"`. Captured structurally instead of
in free-text `notes` so a specific valve can be tied to it downstream. In the
collector: a per-source **Valve State** dropdown (with a red **NC** badge on the
collapsed summary) plus a one-tap **Split 1** action — shown when `quantity >= 2`,
it pulls one valve into its own `quantity: 1` source with its own photo marker,
defaulting to `normally_closed`, so a single bypass valve is stated and
photographed individually rather than inferred from notes text. The field also
rides in the CSV (`Valve State` column) and survives JSON backup/import.

**A state per valve (build 146).** A row of 2+ valves can instead keep both in one row
(the isolation valve and its normally closed bypass, one photo, two marks): Valve State
**Mixed** with a toggle per valve. `entries.json` then carries `valveState: "mixed"` and
`unitValveStates` (exactly Quantity entries, unit 1 first: Device ID's order, photo mark
#n.1, the In valve of an In/Out pair). Lock Open per valve is `unitLockOpen` (booleans,
e.g. `[false, true]`) and **no** `lockOpen`; `lockOpen: true` still means every valve. A
row whose valves agree is written exactly as before (`"normally_closed"`, no list), so
`"mixed"` always comes with a list that differs. The contract is loto-web's spec
`loto-web/docs/Field_App_Per_Unit_Valve_State_Spec_2026-11-02.md`; loto-web before its
change reads `"mixed"` as Normal, so build 146 releases only after loto-web reads it.

**Where it's written (builds 125–126).** The export writes a row's valve state (col 11, the CSV, `entries.json`)
only where loto-web's rule lets the row carry one — `takesValveState`, a mirror of loto-web's
`valve_state.takes_valve_state` checked by T290 — and Lock Open (col 15, `lockOpen`) only where the card offers it: that
rule, on a valve Device (or none yet, on a valve line); on a Large Steam Boiler's role rows, only the vent and the header
drain (`BOILER_LOCK_OPEN_ROLES`, build 169). Elsewhere col 11 and col 15 are blank, `valveState` is
`"normal"` and `lockOpen` is absent; the row's own data is untouched and its card says "Not on the sheet: …".
loto-web applies the same rule on its side: since 2026-10-26 its save hook (`valve_state.clear_on_flush`) never stores
either flag where the rule says no, whichever path writes the row.

### CSV column layout (`LOTO_FieldData_*.csv`)

One row per (equipment, source) pair. The equipment metadata repeats across all its sources:

```
Hospital Code, Equipment Type, Equipment Name, LOTO ID, Room, Building,
Template, Tied To, Tied To Equipment Name, Notes, Source #, Energy Source,
Device Type, Device ID, Quantity, Location, Duplicate, Verification,
Valve State, Photo Filename, Detail, Linked To, Main Photo Filename,
DataPlate Photo Filename, EE Photo Filename, Diagram Filename,
Misc Photo Filenames, Valve Marks, Arc Flash Photo Filename,
Main Photo Arrow, Magnitude, Device Room
```

A value containing a comma, a double quote **or a line break** is quoted
(`"…"`, quotes doubled). Line breaks weren't until build 94 — a note with one
split every source row of its unit in two.

The `Hospital Code` column (first) carries the entry's `hospitalCode`,
falling back to the current facility setting for entries saved before a
facility was picked (`entryHospitalCode()`). Maps to loto-web
`Hospital.key` — see §10.

The `LOTO ID` column carries `SavedEntry.lotoId` (blank if the user
didn't enter one). It's the intended dedup key on the loto-web
side — see §10 for how ingest should reconcile blank vs. populated.

`Linked To` is populated when a source is linked to another equipment's source (see `LinkedSourceRef`).

`Valve Marks` (build 92): the source photo's valve marks, `x,y`
fractions (`x,y; x,y` for several), same text as the XLSX's col 12. It was the last column until
build 122 added `Arc Flash Photo Filename` after it (the unit's arc flash label photo, on every row of the unit), which
was last until build 156 added `Main Photo Arrow` (`arrow_x,arrow_y,arrow_dir,arrow_len`, the same text as the name row's
col 14; blank without an arrow), which was last until build 166 added `Magnitude` (the row's typed pressure & temperature,
the sheet's col 24; blank when none), which was last until build 167 added `Device Room` (`building | room`, the sheet's
col 25; blank when none).

`Tied To Equipment Name` (build 174) may list several pieces of equipment with "; " between them ("AHU-1; AHU-2"), as
`tiedToName` holds them; `Tied To` is the one choice for all of them.

### XLSX Information Sheet

Professional formatted `.xlsx` mirroring the paper "LOTO Information Sheet" form used by field crews. Header rows for the equipment metadata, a source table of at least 10 row pairs (padded with blanks if fewer than 10 sources, one pair per source past 10), photo filename references, page numbering, and linked-source markers. Styled per-cell via ExcelJS. One sheet per survey date (build 93) **and facility (build 118)** — `Information_Sheet_{MMDDYY}_{facility}.xlsx`, the facility filename-safe as in the ZIP name; a unit with no facility at all keeps `Information_Sheet_{MMDDYY}.xlsx`. loto-web reads the date from the first six digits of the name and imports a sheet against the inventory of the hospital whose folder it sits in, so a day at two facilities used to put one facility's units in the other's folder. The unsaved open unit counts as today's even before its first photo (build 94).

**The Main Photo's arrow (build 156).** On a unit's two name rows, **col 14**: `Main Photo Arrow` on the
"Equipment ID/Name" row and `arrow_x,arrow_y,arrow_dir,arrow_len` under it (4 decimals, e.g. `0.4450,0.3500,down,0.2500`),
only on a block whose main photo carries an arrow — loto-web's equipment pointer for that photo (§6 "Build 156"). Col 14
of a source label row stays `Drain Location`.

**The Tied to cell (build 174).** Col 1 under the "Tied to Equipment" label is `"<tiedTo> — <tiedToName>"`; since
build 174 the name part may list several pieces of equipment with "; " ("Shut Down & LOTO — AHU-1; AHU-2"). loto-web
splits on ";" (`tied_to.split_names`, live 2026-11-24 00:48:44Z) and prints "AHU-1 and AHU-2"; a name with no
";" is one name.

**The answers for loto-web (build 118).** Label-gated cells: each value sits one row under its label (unit answers) or under its column header (source answers); loto-web reads a value only where the label matches, and a blank means "not asked". Rows in loto-web's numbering of a 10-source, 27-row block (row 24 = the `Tied to Equipment … Template` labels, 25 their values, 26 `Notes:`, 27 the notes). On a taller block both label rows move down with the Tied to row (T and T+2, below):

| Slot | Label cell | Label | Units |
|---|---|---|---|
| U1 | (24,10) | `Shop` | every unit (loto-web's 2026-10-09 contract) |
| U2 | (24,11) | `Change Later` | every unit: the tech's note + the automatic ones, joined with ` \| ` |
| U3 | (24,12) | `UV Lights` · `ATS Make` · `Capacitors` · `Exhaust` · `Alternate Sources` · `Purge Seconds` | Air Handler · ATS · Chiller · Medical Vacuum Pump · Transformer (build 122) · Large Steam Boiler (build 169: whole seconds 1–3600, blank otherwise) |
| U4 | (24,13) | `Confined Space` · `Backfeed` · `Union/Flange` · `Terminal Access` | Air Handler · ATS · Medical Vacuum Pump · Transformer |
| U5 | (26,10) | `Refrigerant` | the five refrigerant templates, and any unit with a Refrigerant row |
| U6 | (26,11) | `Refrigerant PSI` | the same |
| U7 | (26,12) | `Damper Actuators` = `None` (build 120; only with the "No damper actuators" choice) · `Transformer Nameplate` (build 122) | — · Transformer |
| U8 | (26,13) | `SPD / Capacitors / Grounding` (build 122) · `Biohazard` (build 145) | Transformer · the Exhaust Fan template (a slot of its own: since the build 145 review no other kind's answer can take its place — an Air Handler typed with the Exhaust Fan template keeps both) |

**Build 145: U8 `Biohazard`** on every Exhaust Fan template block: `None` · `AII/TB` · `Aerosol-generating` · `Lab BSL-2` · `Hazardous drug` · `Can't tell`, blank for not answered (`DATA.biohazard`, also `app-lists.json` `answers.biohazard`). loto-web (live 2026-11-03 02:22Z) reads the label in any slot into `Equipment.bio_hazard_class` (`NONE` / `AII_TB` / `AEROSOL_GEN` / `LAB_BSL2` / `CYTO`) under the build-118 rules: it fills an empty class, replaces it only when the field's answer changed since the last pull, never one set in loto-web; `Can't tell` and blank write nothing, and an unknown spelling warns on the pull. A class prints the two approved Section 2 CAUTIONs and a Section 4 NOTE at every site (`bio_control_library.FAN_PROCEDURE_TEXT`, the same text as the app's `BIOHAZARD_INFO`).

Per source, two columns after `Linked To`: **col 14 `Drain Location`** (`<choice>` or `<choice>: <detail>`, on a valve row of a water, steam, condensate, glycol or compressed-air line; since build 123 an answer held on a row whose Device is no longer a valve stays too; never on a source that takes no question, such as an Electrical or exhaust row) and **col 15 `Lock Open`** (`Yes` on a valve row; since build 126 only where the card offers it: loto-web's valve-state rule, on a valve Device; since build 146 a row whose valves differ writes one part per valve, `No; Yes`, unit 1 first, and only a row locked open on every valve skips the col 14 answer. A row whose Lock Open is written takes no col 14 answer, and a Lock Open the export doesn't write hides none). `UNIT_SHEET_SLOTS` / `unitSheetCells()` / `drainLocationSheetText()` / `lockOpenSheetText()` write them. **Build 119: col 16 `Existing Tag`** — on every source label row of a unit where the question applies (its facility asks, or one of its rows holds an answer), blank elsewhere; the data row holds one position per unit (unit 1 first, In then Out) joined `; `, `No tag` for a unit checked without one, an empty position for a unit not checked (trailing empties dropped), only Quantity positions, `;` removed and spaces collapsed (`existingTagCellText()`); loto-web reads it as `col_existing_tag` (`existing_tags.parse_sheet_cell`). **Build 120: col 17 `Spring Return`** — on every source label row of a unit with a Damper Actuator row, blank elsewhere; `Yes` / `No` / `Can't tell` on a Damper Actuator data row (`springReturnSheetText()`), and **U7 (26,12) `Damper Actuators` = `None`** when the tech chose "No damper actuators on this unit" and the unit has no damper row. **Build 121: col 18 `Label Wait` and col 19 `DC Bus V`** — on every source label row of a unit with a row that takes the label-wait question (Electrical + Device VFD, or Stored Electrical Energy; not on a Chiller / Mini Split, not linked), blank elsewhere; per unit `; `-joined minutes / `No label` / volts; and on such a row **col 10** (`Verification Photo #n`, always headed) holds the row's label photo file, named in the photo sequence like col 6 (`labelWaitCellText()`, `dcBusCellText()`, `map.labelHs`). **Build 122: col 20 `Drains To` and col 21 `Drive Isolates`**, each headed on its own row's label row only: col 20 on fuel oil and chemical rows that take the release question (`Containment` / `Floor drain` / `Hose` / `Other: <text>`, from a found drain only; `drainsToSheetText()`), col 21 on drive rows at every facility (per unit `; `-joined `Yes` / `No` / `Can't tell`; `driveIsolatesCellText()`; since build 170 not on a drive locked out upstream, whose row is its own isolation — `isDriveRow`; a `VFD - Breaker w/Padlock` row takes it as a VFD's does); col 14 also carries the release media's answers where the unit's facility asks, or where the row already holds one; and the name row's **col 13 `Arc Flash Label`** on ATS / Generator / Transformer blocks, and since build 123 on an ATS-template block of any other type (the file name, `No label` or blank; `arcFlashSheetValue()`) — not to be confused with the source rows' col 13 `Linked To`. Spec: `loto-web/docs/Field_App_Build_122_Sync_Spec_2026-10-24.md`. **Build 130: col 22 `Powered By`**, headed on a Damper Actuator's own label row only (as 20 and 21): `Source #n` (the linked row's number in its block), `Unit power`, `Can't tell`, or blank for not answered (`poweredBySheetText()`); loto-web reads it as `col_powered_by` (live 2026-10-27, 21:25:58Z; spec: `loto-web/docs/Damper_Actuator_Power_Link_Spec_2026-10-27.md`). The others: the values are `DATA.shops`, `DATA.atsBackfeed`, … (also in `app-lists.json` under `answers`). The spec: `loto-web/docs/Field_App_Build_118_Sync_Spec_2026-10-22.md`.

**Detail + Linked To (build 94):** column 7 of a source row is the source's own
detail and nothing else — loto-web stores it as `photo_detail`, a POSITION MARKER
(§10). Linked sources used to get `LINKED → <unit> Src#N | <detail>` there; the
link now has its own **column 13, header `Linked To`**, value
`<unit> / Source #N (<source label>)`. Since 2026-10-03 loto-web READS it
(`import_data._linked_photo`): a linked source — whose Photo # the app leaves
blank, the photo being the target's — takes the target row's photo reference,
detail (when its own is blank) and valve mark, so the office sees the shared
breaker's photo on both units and generation gives the device one ID. The target
is looked up by the unit name in this cell: on the same sheet first (two blocks
of that name → the one whose Location equals the linked row's), else among the
units already in loto-web; `Source #N` is checked against the label's energy
source (a target whose sources moved since the link is found by that energy).
Nothing is guessed — an unresolved link is a warning in the office pull. Keep
the unit NAME in this cell exactly as on the target's own block. The CSV's
`Linked To` and `entries.json`'s `linkedTo` are unchanged (loto-web's ZIP path
resolves `linkedTo.sourceId` within the bundle).

**One valve of an In/Out pair (build 151).** A link to a target that is an In/Out
pair (Quantity 2, e.g. "CHW In/Out") asks which valve it shares. **Both**: the row
is the pair, as before (energy "CHW In/Out", Quantity 2). **In / Out only**: the
row's OWN col 1 is that side ("CHW In" / "CHW Out"), col 4 Quantity 1, its Device ID
the valve's own from a "V-1; V-2" list, and col 13 says it inside the parentheses:
`Chiller 1 / Source #2 (CHW In/Out — Butterfly Valve — (V-1; V-2) — Out valve)`;
`entries.json` `linkedTo.valve` = `in` / `out`. The row's own side at Quantity 1
against a Quantity-2 pair is the contract; the suffix and `valve` are for people
and as a fallback. loto-web (live since 2026-11-04 01:53Z; §6 "Build 151") gives such a row that valve's mark only and that valve's ID.

**One valve of a row of several (build 195).** A link to any other row of 2 or more
asks the same way (Both / All, Valve 1, Valve 2 …; "device" on a row that is no
valve). One valve: col 4 Quantity 1, col 3 that valve's own tag, col 11 its valve
state, col 15 its Lock Open, and col 13 ends with the number inside the
parentheses: `HX-1 / Source #2 (MPS — Gate Valve — (V-1; V-2) — valve 2)`
(`— device 2` on a row that is no valve); `entries.json` `linkedTo.valve` = `2`, a
number (1 = the first). Here the number is the contract: the row's name has no
side. loto-web keeps it as `EnergySource.link_unit` and gives the row that unit's
mark and that unit's ID (live since 2026-12-18 21:05Z; §6 "Build 195").

**Valve Mark (build 92):** column 12 of every source row — header `Valve Mark`,
value `x,y` photo fractions where the tech tapped the valve (`x,y; x,y` for a
quantity-2 row), blank without a mark or without a photo. loto-web reads it as
`col_valve_mark` and starts the source's box + arrow there (§6 "Build 92").

**Mark Layout (build 135):** column 23, headed `Mark Layout` on a source's label row
only when one of its exported marks has a box the tech placed. Per mark, in column 12's
order and joined by `; `: `box_x,box_y,arrow_x,arrow_y,arrow_dir,arrow_len` (4 decimals;
`arrow_dir` = right / left / up / down, from the box to the valve), an empty part for a
mark without one. These are loto-web's own override keys. loto-web reads it since
2026-10-29 as `col_mark_layout` and prints each box there (§10). Never parse it with
`parse_marks_text`, whose pair regex would take the box numbers for marks.

**Device Room (build 167):** column 25, headed `Device Room` on a source's label row only when its device sits in another
room than its unit: `Main | 3C101`, or `3C101` alone (in the unit's building). Never on a linked row, the unit's own room,
or a Kinetic / Thermal / Stored Electrical Energy / Refrigerant row. It is the row's numbering room for loto-web (its tag
continues that room's E-/W-/S- sequence). loto-web reads it since 2026-11-11 18:46Z (§10).

**Magnitude (build 166):** column 24, headed `Magnitude` on a source's label row only when the tech typed a
pressure & temperature on it: `45 PSI @ 180 F`, or `90 PSI` on compressed air (whole numbers; PSI 1–300, F 32–450).
Only on HHW / CHW / DHW / DW / Compressed Air rows — since build 181 also Condenser Water, Glycol HW / CHW, Energy
Recovery Water, Geothermal Water, Feedwater and Condensate (pressure @ temperature) and Natural Gas, Propane, Fuel Oil
and Chemical (`10 PSI`), and a Large Steam Boiler's role rows there — never on a linked or custom one. It is the row's
`magnitude_override` for loto-web (Section 1's magnitude line, the Thermal row, the matrix caption). loto-web reads it
since 2026-11-11 18:07Z, a Large Steam Boiler's lines since 2026-11-12 00:22:50Z (§10). On a boiler's steam role a
typed pressure goes out as `90 PSI` and loto-web adds the saturation temperature (§6 "Build 169").

**Valve State (build 91):** column 11 of every source row — header `Valve State`,
value `Normally Closed` (blank = normal). This sheet is what the office actually
imports (loto-web's UI and SharePoint pull only take the XLSX), and it had no
valve state: a Normally Closed valve arrived as an ordinary one and its procedure
said to open it at restore. loto-web's `infosheet_parser.LAYOUT_FIELDAPP` reads it
as `col_valve_state` (loto-web change, deployed separately). Since build 146 a row
whose valves differ writes one part per valve, `Normal; Normally Closed` (unit 1 first,
exactly Quantity parts, `Normal` written, never a blank part); every other row is
unchanged. The CSV's `Valve State` gives the same list as `normal; normally_closed`.

**The block grows past 10 sources (`MIN_SHEET_SOURCE_ROWS`; build 127, §6).** A unit writes max(10, its sources) label / data row pairs: with the header at H and N pairs, source k's label row is H+2k and its data row H+2k+1, `Tied to Equipment` is T = H+2N+2 (Template col 8, the U1–U4 labels cols 10–13; values on T+1), `Notes:` and the U5–U8 labels T+2, the notes and U5–U8 values T+3, a blank row, and the next header at H+2N+7. A unit with 10 or fewer sources keeps the 27-row block every older sheet has, so such a sheet is byte for byte what build 126 wrote. There is no cap. **Only loto-web's new reader reads a taller block** (it finds each block by its header and its Tied to row, spec §3; live since 2026-10-27 17:45:43Z). The reader before it assumed blocks 27 rows apart and would misread every unit after a taller one. Builds up to 126 kept the block at 10: sources 11+ went to the CSV and `entries.json` only, the app toasted at the 11th source and the export confirmed, and loto-web's field review lists such sources at the top of its report (§13).

**A unit exported by build 126 or older with 11+ sources** needs nothing redone: its sources are all saved, so exporting it again from build 127+ (pick its date or "All"; an exported unit is skipped by "Not yet exported") puts them on a sheet. More rows can be added to a saved unit through Edit as usual. The re-export has the same file name (survey day + facility): keep both copies on SharePoint and never replace the original. loto-web ranks a "keep both" copy (`… 2.xlsx`, `… (1).xlsx`) after its original (`infosheet_parser.sheet_order_key`, live 2026-10-27), and a unit whose first pull sees both sheets takes the newer one: its rows 11+ are added and, since loto-web's rework live 2026-10-28 10:31:54Z, its corrected values on rows 1–10 land too, under the normal re-pull rule. If the office already added those sources by hand, loto-web marks the unit's sources edited: the sheet's new rows pair with the hand-added ones or warn, never duplicate.

**Equipment row col 6 — "Equipment Type" (build 109).** The cell holds the surveyed type (`entry.equipType`, a custom type's own text); its header read "Details", and loto-web stored the value as the main photo's position (`main_photo_detail`). Only the label changed — loto-web reads by position (§6 "Build 109", 3.3).

When a facility is known for the export, a **`Facility` banner row** (`{hospitalName} [{code}] · VA LOTO Collector build {N}`) is prepended above the column-title row (sheet-level, human-facing; the CSV/JSON carry the authoritative per-entry `hospitalCode`). Since build 118 it names the sheet's own facility (a sheet of units with no facility has none) and the build that wrote it; loto-web never reads its text (it finds the blocks by their headers).

### JSON backup (`Backup` button → `saveBackup`)

The **primary integration surface**. Format:

```json
{
  "version": 2,
  "exported": "2026-06-17T14:23:45.123Z",
  "hospitalCode": "Marion",
  "entries": [
    { "id": "b3f1c2a4-5d6e-4f70-8a91-2c3d4e5f6a7b", "hospitalCode": "Marion", "equipType": "Air Handler", "equipName": "AHU-1", ... }
  ]
}
```

`entries[]` is the array of `SavedEntry` objects **stripped of photo binary data** — thumbnails and `dbKey` references are preserved, but the ArrayBuffer bytes are not. That's why the JSON stays small (a full-day-of-entries backup is typically < 1 MB).

**`version` bumped to 2** (rev 4): the envelope gained a top-level `hospitalCode` (the facility setting at export time — a default for entries whose own `hospitalCode` is blank), and each entry now carries its own `hospitalCode`. Backward compatible — a v1 reader that ignores unknown keys still parses it.

**Backup round-trip fidelity:** `normaliseEntry()` (the import path) spreads the original entry before applying field defaults, so identity/integration fields — `id`, `lotoId`, `hospitalCode`, `savedAt`, `exportedAt`/`exportId` (build 77), `sketch`, `miscPhotos`, and per-source `sourceId`, `deviceId`, `detail`, `linkedTo` — survive an export→import cycle. (Prior to rev 4 it was a whitelist rebuild that silently dropped all of these.)

**For a downstream ingester** — the JSON gives you all the structural data (equipment, sources, sketches). The photo bytes live only in the ZIP export.

**Restoring a backup (build 89).** Import asks **Merge (recommended) / Replace the saved list / Cancel — change nothing**. (The old native confirm made its *Cancel* button mean REPLACE.) Merge adds entries this device doesn't have, matched by entry id (or `legacyId`). Replace makes the list the backup's entries, but an entry that also exists on the device keeps the DEVICE's version — its photo refs point at the shots actually on disk; the old Replace pointed retaken photos back at the rejected originals. Of a unit saved twice on the device, the NEWER copy is that version (build 99); a form open on the copy that leaves moves to the one that stays (build 97), and a form holding a unit Replace removes is closed (build 95). A backup includes an unsaved NEW form (with its id and photo refs) but never a second copy of an entry open for edit. `normaliseEntry` replaces a missing/malformed id with a UUID (old value → `legacyId`).

### File save behavior — web vs iOS

`saveBackup`, the web app's export and the in-memory export go through **`saveOrShare(blob, filename, mimeType)`**. Since build 134 the iPad app's Export ZIP is already a file in the Cache when it is done, and goes straight to **`shareExportFile(file, filename)`** — the same share step (`shareCacheFile`) and the same results:

- **Web (browser)** — classic `URL.createObjectURL(blob)` + `<a download>` + `.click()`. Works in Chrome / Safari / Firefox.
- **iOS (Capacitor WebView)** — `<a download>` is silently ignored in WKWebView. `saveOrShare` writes the blob to the app's Cache directory via `@capacitor/filesystem` — in 3 MB `writeFile`/`appendFile` pieces since build 89, then checks the file's size — and then opens the **native iOS share sheet** via `@capacitor/share`. User picks Save to Files, AirDrop, email, or any share-sheet destination.

Runtime detection is via `Capacitor.isNativePlatform()`.

---

## 8. iOS specifics

### Capacitor wrapper

- **Capacitor 8.3** with Swift Package Manager (no CocoaPods)
- WebView roots at `ios/App/App/public/` — synced from `www/` by `npx cap sync ios`
- **SHIP STEP (easy to miss):** the editable source is the REPO-ROOT `index.html`/`sw.js`;
  `www/` is a gitignored build copy. Before every archive run
  `cp index.html sw.js www/ && npx cap sync ios` — build 79's first archive
  shipped stale v7.72 assets because this step was skipped.
- Bundle ID `com.hgsengineering.lotofieldcollector`; display name "LOTO Collector"
- Plugins (`CapApp-SPM/Package.swift`, written by `cap sync`): filesystem, share,
  camera, and since build 101 **`@capacitor/app`** (the `lotocollector://` return
  from the backup sign-in) and **`@capacitor/browser`** (the sign-in sheet);
  `CapacitorHttp` (the backup's native HTTP) is part of the core
- **Scene life cycle (since build 189):** `Info.plist`'s `UIApplicationSceneManifest` names `SceneDelegate` (in
  `AppDelegate.swift`) and the Main storyboard. iOS 27 stops at launch any app built with the iOS 27 SDK without it
  (1.4 (188) did). `SceneDelegate` passes opened URLs and user activities to `ApplicationDelegateProxy` (the App
  plugin's `appUrlOpen`), one that launched the app once the scene is active; `AppDelegate`'s own open-URL methods are
  no longer called (§6 "Build 189").

### Custom Vision-framework OCR plugin

`AppDelegate.swift` defines `TextRecognition` — a `CAPPlugin` + `CAPBridgedPlugin` class that wraps `VNRecognizeTextRequest`. Exposes one JS method:

```javascript
Capacitor.registerPlugin('TextRecognition');
await TextRecognition.recognizeText({ base64Image })  // → { text, blocks }
```

Registered natively via a `LotoBridgeViewController: CAPBridgeViewController` subclass (in the same file), which calls `bridge?.registerPluginInstance(TextRecognition())` in `capacitorDidLoad()`. Main.storyboard's root VC points at that class so it initializes at app launch.

Used by the "📷 Scan" buttons next to Equipment Name / LOTO ID / Device ID / Source Detail and (build 102) the Panel / MCC ID — captures a photo via `@capacitor/camera`, hands the base64 to `TextRecognition`, drops the concatenated text into the input (the Panel / MCC ID takes the label's ID line instead — `pickLocationIdFromScan`). Since build 102 each returned line (`blocks`) also carries its place on the photo — `x`, `y` (Vision's normalized box, origin bottom-left) and `h` — so a label can be read top to bottom (`scanLinesTopDown`). Since build 184 each line also carries `w` (its width) and its top edge's corners `tlx, tly, trx, try` (`obs.topLeft` / `obs.topRight`), which the transformer's **Read the data plate** uses to turn a tilted plate's lines level and pair each value with its label (§6 "Build 184"); older callers ignore them. That reader calls the plugin directly (`plateRecognizer`, no camera plugin) on the stored Data Plate photo, twice when the plate is tilted.

Hidden on the web via `body.web-platform .scan-btn { display: none }` — a body-level class set in `init()` from `Capacitor.isNativePlatform()`.

### iOS Info.plist usage strings

Required by Apple even though the app only uses `<input type="file" capture="environment">`:

- `NSCameraUsageDescription` — photo capture + OCR
- `NSPhotoLibraryUsageDescription` — attaching existing photos
- `NSPhotoLibraryAddUsageDescription` — saving exported bundles
- `ITSAppUsesNonExemptEncryption` = `false` — bypasses App Store Connect encryption prompt (no custom crypto)
- `CFBundleURLTypes` — the `lotocollector` URL scheme (build 101): the backup sign-in page hands its one-time code back through `lotocollector://backup-link?code=…`

### Versioning

- `MARKETING_VERSION` — user-facing (currently `1.4`); bump for user-visible releases
- **SDK (since 2026-12-16):** archives come from **Xcode 27.3** (build 27C47, iOS 27.3 SDK); build 188 was the first,
  and its upload carried no warnings. Builds 174–187 came from Xcode 26.6 (iOS 26.5 SDK) and each drew warning 90725:
  from April 2027 App Store Connect accepts only apps built with the iOS 27 SDK. Xcode 26.6 does not launch on macOS
  27.3 (LaunchServices -10664; `npm run open` then hands the project to VS Code). A newly installed Xcode needs its
  license accepted (open Xcode once, or `sudo xcodebuild -license accept`; wilkins types the password) before `git` or
  `xcodebuild` will run. Check `xcodebuild -version` before `npm run open`. **Before every archive, launch the build in
  the newest iOS Simulator and run the suite there** (`SIMNAME=… tests/run-sim-suite.sh`): 1.4 (188), the first Xcode 27.3
  archive, compiled but closed at launch on iOS 27 (no scene life cycle; build 189). Build 189: 557 / 557 in the iOS 27.3
  and 26.5 Simulators.
- `CURRENT_PROJECT_VERSION` — build number (**189** on `ios-testflight-scaffold` since 2026-12-16 — the UIScene life cycle, because 1.4 (188) closes at launch on iOS 27; on TestFlight as 1.4 (189); before it **188** (2026-12-16) — the transformer's photo list asks for each breaker's mark; on TestFlight as 1.4 (188); before it **187**, **186**, **185** and **184** (2026-12-15), each on TestFlight under its own number (§2); before them **183** (2026-12-14) — the Group 1 equipment sheets; on TestFlight as 1.4 (183); before it **182** (2026-12-10, on TestFlight as 1.4 (182)); before that **181** (2026-11-27), **179** (2026-11-26, TestFlight 1.4 (180)), **178** with 177 (2026-11-26), **176** (2026-11-24), and **175** since 2026-11-24 — "AHU - Steam, CHW, HHW" retired, AHU - Steam prompt hint; pushed `8dd2c99..5c2c61a`, on TestFlight as 1.4 (175) 10:09:08Z; before it **174** since 2026-11-24 — Tied To names several pieces of equipment, carrying build 173 (the drain question follows the facility; no build 173 of its own); pushed `e8b3bc6..d0c8f9a`, Xcode opened for the archive; before it **172** since 2026-11-14 — the Exhaust Fan AII/TB contamination CAUTION reworded; pushed `9b06c42..7155e20`, on TestFlight as 1.4 (172) since 10:31:34Z; before it **171** since 2026-11-13 — a drive whose own isolation is a padlocked breaker on it; pushed `4e54a2e..5497de4`, on TestFlight as 1.4 (171); before it **170** since 2026-11-13 — a drive locked out upstream, and a drive's H/O/A switch + Start button; pushed `85a5219..906f939`, on TestFlight as 1.4 (170); before it **169** (carrying 168) since 2026-11-12 — Fuel Oil Pump, UPS and Steam Sterilizer, the Large Steam Boiler; pushed `4b90f4b..3e53fdf`, on TestFlight as 1.4 (169); before it **167** (carrying 166) since 2026-11-11 — typed pressure & temperature (sheet col 24), a row's device in another room (col 25); pushed `7f30931..15677cd`, on TestFlight as 1.4 (167); before it **165** since 2026-11-11 — build 164's review fixes; pushed `3706fcc..2810b31`, on TestFlight as 1.4 (165); before it **164** since 2026-11-11 — a Medical Vacuum Pump's inlet vent; pushed `923d3f7..9a114c9`, on TestFlight as 1.4 (164); before it **163** since 2026-11-10 — a link carries the existing LOTO tag, Discard and Delete keep the building and room; pushed `9e227c8..51be7e5`, on TestFlight as 1.4 (163) since 16:43:32Z; before it **162** since 2026-11-06 — a new Chemical In / Out row starts on Visual and condenser water's Visual chip; pushed `ef16889..6163c42`, on TestFlight as 1.4 (162) since 2026-11-07 04:59:50Z; before it **161**, Visual offered on chemical rows, pushed `2c4b8f3..90d08f4`, on TestFlight as 1.4 (161); before it **160**, Location's Custom… chip, pushed `0bf11b3..822d511`, on TestFlight as 1.4 (160); before it **159**, the Feedwater Pump's own rows, on TestFlight as 1.4 (159); before it **158**, on TestFlight as 1.4 (158); before it **157**, pushed 2026-11-06 — the Condenser Water Pump type and template and a Cooling Tower's condenser water checked "Visual" — on TestFlight as 1.4 (157) since 2026-11-06 03:10:51Z (the numbers match). Builds 144–162 were each bumped by one; 145 and 147 shipped only inside 146 and 148, and §2 gives each build's TestFlight upload. Earlier: **143**, pushed 2026-11-02 — the xhigh review of builds 141 and 142; archived by wilkins and uploaded the same day as TestFlight **143** (14:15:12Z, with warnings: validation skipped; processed, and on wilkins' iPad from TestFlight the same day — §6 "Build 143"). Before it **142**, on TestFlight as 1.4 (142) since 2026-10-30, and before it 140, 139 and 138 — the numbers line up (141 was archived but never uploaded), §2. Earlier: **136**, pushed 2026-10-29 — the AHU common-note menu; archived by wilkins and uploaded the same day as TestFlight **136** (14:47:37Z; the numbers line up). Before it **135**, pushed 2026-10-29 — placed valve-mark boxes and the source card's columns; archived by wilkins and uploaded the same day as TestFlight **135** (10:59:44Z; the numbers line up). On `ios-testflight-scaffold` **134**, pushed 2026-10-28 with **133** and archived by wilkins (§6 "Build 134"). Before them **132**, pushed 2026-10-28 — a drive feeder's Breaker / Bucket / Other; Xcode opened for the archive. Before it **131**, pushed 2026-10-28 and uploaded by wilkins the same day as TestFlight **131** (10:39:02Z) — the review of builds 127–130. Before it **130**, pushed 2026-10-27 and uploaded as TestFlight **130** (20:04:54Z; the numbers line up again) — what powers each damper actuator; before it **128**, pushed 2026-10-27 and uploaded by wilkins the same day as TestFlight **129** (18:38:32Z) — a drive with no ID. Xcode's upload renumbers a build whose number App Store Connect already has; TestFlight has run one ahead of the app since a second build-126 upload became 127 on 2026-10-26. To line them up again, the next build can take 130 in the project, `APP_BUILD` and the header. Before it **127**, pushed 2026-10-27 and uploaded to TestFlight by wilkins the same day (18:18:40Z) as TestFlight 128 — more than 10 sources per unit; before it **126**, pushed 2026-10-26 and uploaded to TestFlight by wilkins the same day (Xcode was opened for 123, 124 and 125 too; their uploads are unconfirmed) — before it, 122 was the last confirmed on TestFlight (uploaded 2026-10-25); 120 was never used — build 120 shipped inside 121); **must be strictly increasing** for the same `MARKETING_VERSION` or Apple rejects the upload. Bumped by +1 on every commit that goes to TestFlight. Both Debug + Release entries in `project.pbxproj` must match.

**TestFlight's number vs the project's, and testers.** The number TestFlight lists can be
higher than `CURRENT_PROJECT_VERSION`: when App Store Connect already has an upload's build
number, Xcode's Distribute App ("Manage Version and Build Number") renumbers it (first seen
2026-07-20: project 54, TestFlight 55; again from 2026-10-26 — §6 "Build 128"). Identify an
archive by its bundled `public/index.html`, not by the number. Internal testers get every
processed build. External testers (a coworker, with no App Store Connect account) get a
build only after it passes **Beta App Review** and is added to the External group — a
coworker's fresh install sat on 1.2 (25) until build 62 was submitted on 2026-07-21.

### Service worker cache

`sw.js` is network-first for every GET (it caches only OK / opaque responses —
an error page or a Wi-Fi captive portal never replaces the cached app — and falls
back to the cached `index.html` for navigations offline). It precaches the app,
JSZip **and ExcelJS** (build 91). It does not run inside the iOS app (no
App-Bound Domains). **`CACHE_NAME` must be bumped every time cached files
change.** Currently `loto-collector-v7.178` on `ios-testflight-scaffold` and on the web (build 184 ↔ v7.178, live on the web 2026-12-15; build 183 ↔ v7.177, live on the web 2026-12-14; build 182 ↔ v7.176, live on the web 2026-12-10; build 181 ↔ v7.175; build 162 ↔ v7.157, live on the web 2026-11-07; build 161 ↔ v7.156, live on the web 2026-11-06; build 160 ↔ v7.155, live on the web 2026-11-06; build 159 ↔ v7.154, live on the web 2026-11-06; build 158 ↔ v7.153; build 157 ↔ v7.152; build 156 ↔ v7.151; one per build back to build 144 ↔ v7.139 (builds 145 ↔ v7.140 and 147 ↔ v7.142 were never served on their own); earlier: build 143 ↔ v7.138; build 142 ↔ v7.137; build 141 ↔ v7.136; build 140 ↔ v7.135; build 139 ↔ v7.134; build 138 ↔ v7.133; build 137 ↔ v7.132, never served on its own; build 136 ↔ v7.131; build 135 ↔ v7.130; build 134 ↔ v7.129; build 133 ↔ v7.128; build 132 ↔ v7.127; build 131 ↔ v7.126; build 130 ↔ v7.125; build 128 ↔ v7.124; build 127 ↔ v7.123; build 126 ↔ v7.122; build 125 ↔ v7.121; build 124 ↔ v7.120; build 123 ↔ v7.119; build 122 ↔ v7.118; build 121 ↔ v7.117; build 120 ↔ v7.116; build 119 ↔ v7.115; build 118 ↔ v7.114; build 117 ↔ v7.113; build 116 ↔ v7.112; build 115 ↔ v7.111; build 114 ↔ v7.110; build 113 ↔ v7.109; build 112 ↔ v7.108; build 111 ↔ v7.107; build 110 ↔ v7.106; build 109 ↔ v7.105; build 108 ↔ v7.104; build 107 ↔ v7.103; build 106 ↔ v7.102; build 104 was v7.100 — 105 was an archive of 104's page, and v7.101 never shipped). It leaves alone
anything cross-origin, `/api/…` and `/.auth/…` (build 101: the backup's calls and
the Microsoft sign-in must always reach the network, never a cached answer).

The page's inline purge (unregister every worker, clear every cache, reload)
now runs **once per device** (`localStorage.sw_purged_v1`) and never offline
(`window.shouldPurgeServiceWorkers`). Keyed to `sessionStorage` it had run on
every cold start — offline, the reload found nothing and the web app could not
open.

---

## 9. Deployment topology

### Web (auto-deploys on push to `main`)

`.github/workflows/azure-static-web-apps.yml` — one job that runs Azure's `static-web-apps-deploy@v1` action. Config in the workflow: `app_location: "/"`, `skip_app_build: true`. That means Azure ignores everything Node-related (no `npm install`, no `www/` step) and just uploads the repo root as static files.

`staticwebapp.config.json` sets `Cache-Control: no-cache, no-store, must-revalidate` on `sw.js`, both HTML files, and both manifests. That's what fixes the "user stuck on old SW" bug. GitHub Pages is unaffected (no cache headers control) but users on that URL clear more slowly.

Since build 101 the workflow's `api_location: "api"` deploys the SharePoint backup
functions with the site (Azure builds them — no npm dependencies; Node 20 from the
config's `platform.apiRuntime`). The config limits `/api/device-token` to signed-in
visitors; `/api/upload`, `/api/upload-session` and `/api/device-pass` must stay open
(the iPad calls them with its device pass — each function checks its caller). The
functions' settings (`GRAPH_*`, `ALLOWED_DOMAIN`, `DEVICE_PASS_*`) are Application
settings of the Static Web App in the Azure portal — never in this public repo.
Until they are set, `GET /api/upload` answers `configured: false` and nothing is
written.

### Promoting a build to the web (`main`)

`main` is no longer the stale v7.0 line it was through July 2026. Since 2026-08-12 it
carries the same app as `ios-testflight-scaffold`, **promoted by copying the web files
across — never by merging**: the branches diverged long ago and `main` has no
Capacitor/iOS tree.

Since 2026-11-14 `main` is also an ancestor of `ios-testflight-scaffold`. Merge commit `d2111cb` (parents `8fce301`
and `68ccd12`) brought `main` in to clear the conflict on GitHub PR #1 ("Scaffold Capacitor 8 iOS wrapper for
TestFlight", head `ios-testflight-scaffold`, base `main`). The only clash was `.gitignore`, and this branch's copy was
kept because it already had `main`'s one addition (`local.settings.json`). Every other file `main` carries was already
byte-identical here, so the merged tree equals `8fce301`'s. Merging `main` into this branch is safe: it changes no
file here.
- **Never merge PR #1 itself.** GitHub now lists it as mergeable, but merging it would put the Capacitor/iOS tree, the
  tests and the docs on `main`.
- **Every push to `ios-testflight-scaffold` now builds an Azure preview.** The workflow's `pull_request`
  (`synchronize`) trigger runs the Build and Deploy job, which puts a copy of the branch on an Azure staging environment.
  GitHub had skipped that job since 2026-09-28 because the PR had conflicts. The first run, for `d2111cb`, succeeded
  in 43 s. The live site is untouched: production `sw.js` was still `v7.167` afterwards.
- Each later promotion commit puts `main` ahead again. Any later merge of `main` should be just as trivial, because
  promotions only copy files from this branch.

Promotion worktree: `~/Desktop/Claude Apps/loto-main-web` — a `git worktree` of this
repo on branch `main-promotion`, tracking `origin/main`.

1. Copy `index.html`, `FingerLakes_Information_Sheet.html`, `sw.js`, `manifest.json`,
   `manifest_fl.json` and (since build 93) `vendor/*.js` from the scaffold checkout into
   the worktree. **Since build 101 also** `backup-link.html`, `api/` (without
   `local.settings.json`, which is never committed), `staticwebapp.config.json` and
   `.github/workflows/azure-static-web-apps.yml` (`api_location: "api"`) — `main`'s
   copies of the last two matched the scaffold's until build 101.
2. `git add` **those files only** — never `git add -A`: untracked test harnesses
   (e.g. `tests/photo-regression.js` copied in for verification) must not ship to a
   public static site.
3. `git commit`, then `git push origin main-promotion:main`. Azure deploys automatically.
   Run the push inside `loto-main-web`. From anywhere else, use
   `git -C "/Users/whittw/Desktop/Claude Apps/loto-main-web" push origin main-promotion:main`;
   the Desktop `LOTO Information Sheet App` folder is not a git repository (2026-10-29).

> **Build 121 committed for promotion 2026-10-23 (`f17377c` on `main-promotion`)** — the app only (the two HTML copies,
> `sw.js` — from `ios-testflight-scaffold` `7861048`; `vendor/`, the manifests, `backup-link.html`, `api/`,
> `staticwebapp.config.json` and the workflow already identical; builds 120 and 121 load no new file). It carries
> builds 120 (damper actuators) and 121 (the label discharge wait), and sits on top of build 119's `11f3893`, which
> was never pushed — one push takes all three. Checked before the commit: suite 269 / 269 web and native-mock on
> `7861048`; loto-web cleared both builds end to end. The promoted page loaded from the worktree (header `b121`,
> `APP_BUILD` 121, cache v7.117, the damper and label-wait functions and the dampers Settings box present, the damper
> prompt on for Atlanta and off for Marion, a VFD row asking and a Chiller not, no console errors). **Live 2026-10-23:**
> the user pushed it (`44a1037..f17377c`, build 119 with it); GitHub Pages served `b121` at 18:08:25Z and Azure at
> 18:08:35Z — both `index.html` and the FingerLakes alias byte-identical to `f17377c`, cache v7.117; the API unchanged
> (`/api/upload` 401 unsigned, `POST /api/device-pass` 503).
> **Build 119 committed for promotion 2026-10-23 (`11f3893` on `main-promotion`)** — the app only (the two HTML copies,
> `sw.js` — from `ios-testflight-scaffold` `003e3cc`; everything else already identical; build 119 loads no new file).
> The promoted page loaded from the worktree (header `b119`, `APP_BUILD` 119, the existing-tag functions and Settings box
> present, the question on for Atlanta and off for Marion, no console errors). Never pushed on its own: it went live
> 2026-10-23 under build 121's push.
> **Build 118 committed for promotion 2026-10-23 (`44a1037` on `main-promotion`)** — the app only (the two HTML copies,
> `sw.js` — from `ios-testflight-scaffold` `e9bbb7c`; `vendor/`, the manifests, `backup-link.html`, `api/`,
> `staticwebapp.config.json` and the workflow were already identical; build 118 loads no new file). loto-web's side has
> been live since 2026-10-22 22:31Z (review fixes 2026-10-23 12:45Z). Checked before release: suite 257/257 web and
> native-mock on `e9bbb7c`, loto-web's `check_field_app_lists.py` 52 templates / 0 errors; the promoted page loaded from
> the worktree (header `b118`, no console errors). **Live 2026-10-23:** the user pushed it;
> Azure served `b118` at 13:29:37Z and GitHub Pages at 13:30:00Z, both cache v7.114 (FingerLakes too); the API unchanged
> (`/api/upload` 401 unsigned, `POST /api/device-pass` 503).
> **Build 117 committed for promotion 2026-10-22 (`2d3520a` on `main-promotion`)** — the app only (the two HTML copies,
> `sw.js` — from `ios-testflight-scaffold` `9430013`, code `d8cbfb9`; `vendor/`, the manifests, `backup-link.html`, `api/`,
> `staticwebapp.config.json` and the workflow were already identical). It brings builds 111–117 to the web (the new
> templates and types, the vacuum questions, the review fixes, Dental Vacuum / Air Compressor, DA Tank, Overhead
> Door). The promoted page was loaded from the worktree after the commit (header `b117`, the 10 new templates and the
> new functions present, no console errors). **Live 2026-10-22:** the user pushed it;
> GitHub Pages served `b117` at 15:44:30Z and Azure at 15:44:51Z, both cache v7.113 (the FingerLakes alias too); the API
> unchanged (`/api/upload` 401 unsigned, `POST /api/device-pass` 503).
> **Build 110 committed for promotion 2026-10-15 (`8dde58d` on `main-promotion`)** — the app only (the two HTML
> copies, `sw.js` — from `ios-testflight-scaffold` `363f9be`; `vendor/`, the manifests and `staticwebapp.config.json`
> were already identical): the 12 fixes of the 2026-10-15 review. The promoted page was loaded from the worktree
> after the commit (header `b110`, the new functions present, no console errors). **Live:** the user pushed it to `main`;
> on 2026-10-18 Azure and GitHub Pages both serve `b110` (the API not re-checked). iOS: archived and uploaded to TestFlight the same day.
> **Build 109 promoted 2026-10-09 (`48c02b9`)** — the app only (the two HTML copies, `sw.js`), with build 108 under it
> (Fire Pump and Lab Vacuum): the gap-review fixes 3.2 / 3.3 / 3.4 / 4.3 / 4.4; both deploys green; Azure and GitHub
> Pages serve `b109` / cache v7.105 (the FingerLakes alias too); the API unchanged (`/api/upload` 401 unsigned, `POST
> /api/device-pass` 503 — checked after the push). The push to `main` was run by the user: the session's permission check
> refuses a production deploy. iOS: `ios-testflight-scaffold` at `0b3bd66` — archived and uploaded to TestFlight by the user the same day.
> **Build 107 promoted 2026-10-07 (`42473fe`)** — the app only (the two HTML copies, `sw.js`): no Kinetic on pumps,
> fan-named Kinetic rows, the scoped no-Electrical warning at Save & New; both deploys green; Azure and GitHub Pages
> serve `b107` / cache v7.103; the API unchanged (`/api/upload` 401 unsigned, `POST /api/device-pass` 503 — checked
> after the push). iOS: `ios-testflight-scaffold` at `92fbd42` — archived and uploaded to TestFlight by the user the same day.
> **Build 106 promoted 2026-10-06 (`01e772f`)** — the app only (the two HTML copies, `sw.js`): one Device ID per
> unit when Quantity is 2+; both deploys green; Azure and GitHub Pages serve `b106` / cache v7.102; the API unchanged
> (`/api/upload` 401 unsigned, `POST /api/device-pass` 503 — checked after the push; a GET there is 404, the function
> binds POST only). iOS: `ios-testflight-scaffold` at `eb113af` — archived and uploaded to TestFlight by the user the same day (105 was archived before the sync).
> **Build 104 promoted 2026-10-01 (`e1fd2ce`)** — the app only (the two HTML copies, `sw.js`): Save & New warns about a
> missing Main Photo; both deploys green; Azure and GitHub Pages serve `b104` / cache v7.100; the API unchanged
> (`/api/upload` 401 unsigned, `/api/device-pass` 503 — checked after the push). iOS: `ios-testflight-scaffold` at
> `0a3575a` — archived and uploaded to TestFlight by the user the same day.
> **Build 103 promoted 2026-09-30 (`e782d71`)** — the app only (the two HTML copies, `sw.js`): the backup's
> buttons show only while it is on; both deploys green; Azure and GitHub Pages serve `b103` / cache v7.99.
> iOS: `ios-testflight-scaffold` at `9d55c75` — archived and uploaded to TestFlight by the user the same day (102 was never archived).
> **Build 102 promoted 2026-09-30 (`7b3d02e`)** — the app and the write-once `api/`
> (8 files changed: the two HTML copies, `sw.js`, `api/upload`, `api/upload-session`,
> `api/shared/graph.js`, `api/README.md`, the settings example); both deploys green;
> Azure and GitHub Pages serve `b102` / cache v7.98, `/api/upload` 401 unsigned,
> `/api/device-token` 401, `/api/device-pass` 503 — the admin setup is still to do
> (checked after the push). iOS: `ios-testflight-scaffold` at `c9df526`, synced.
> **Build 101 promoted 2026-09-29 (`2a2ac46`)** — the first promotion with `api/`,
> `backup-link.html`, `staticwebapp.config.json` and the workflow's `api_location`;
> the deploy built the functions (1 min 10 s); Azure and GitHub Pages serve `b101` /
> cache v7.97, `/api/upload` answers 401 unsigned, `/api/device-token` 401,
> `/api/device-pass` 503 until `DEVICE_PASS_SECRET` is set (checked after the push).
> **Build 100 promoted 2026-09-28 (`521bfe9`)** — Azure and GitHub Pages both serve
> `b100` / cache v7.96 (checked after the push). Before it: build 99 (`b23bc06`), build 98 (`c29f10d`), build 97 (`c424273`), build 96 (`372c9d3`), build 95 (`59f0eaf`),
> build 94 (`f8ee3e7`, the first with `vendor/`).

Existing web users migrate in place on their next load: the IndexedDB schema
(`loto_photos_v3`, version 2) is unchanged and the one-time photo-key migration (§6)
runs exactly as on iOS. This was verified before the first promotion by an in-browser
v7.0-upgrade simulation (4/4 legacy entries survived, a shared key became two
suspect-flagged copies, a localStorage-fallback-only photo migrated, no false
entry-loss banner).

### Build worktrees (housekeeping)

Each build is written in its own `git worktree` of this repo: a sibling folder
`~/Desktop/Claude Apps/loto-<topic>-<build>` (e.g. `loto-fold-182`) on its own branch (`fold-picked-182`). The
release pushes that branch's commits to `ios-testflight-scaffold`, and nothing removes the folder afterwards. A
worktree that ran `npm install` and `npm run sync` holds about 150 MB (`node_modules`, `www/`, the iOS copy). These are
not copies of `loto-web`, though the names look like it.

**Removing them** (run from the main clone; since 2026-11-19):
- Check first that each branch is on GitHub: `git merge-base --is-ancestor <branch> origin/ios-testflight-scaffold`
  (or `origin/main`).
- Then run `git worktree remove "<path>"`, **without `--force`**. Git refuses a worktree with modified or untracked
  files, and that refusal is the check that nothing unsaved goes. Ignored files (`node_modules`, `www/`,
  `ios/App/App/public/`) go with the folder. The branch stays in the main clone, so a build can be checked out again.
- **Quote the path.** `Claude Apps` has a space. On 2026-11-19 an unquoted `git -C $wt status` loop reported every
  worktree clean, and four were not. `git worktree remove` caught them.
- Keep `loto-main-web` (the promotion worktree, above) and the main clone.

**Cleanups so far:**
- **2026-11-19:** 38 worktrees removed (builds 102–172, about 3.8 GB).
  - 34 were clean.
  - 4 held uncommitted `ARCHITECTURE.md` drafts. Each was committed locally on its own branch first, and none was
    pushed: `0c1345f` on `arrow-dock-156` (rev 192), `17d9429` on `dup-id-check-158` (rev 195), `0cb1bce` on
    `energy-recovery-152` (rev 172) and `07b8cd5` on `fuel-oil-pump-168` (rev 245).
  - A follow-up chat folded those four into this doc as `507462b` ("ARCHITECTURE rev 247") on local branch
    `arch-port-drafts-247`, on top of `e8b3bc6`. That commit was never pushed, and rev 247 was later used for build
    173. **The text landed as rev 273 (2026-12-11)**, re-applied on top of rev 272 with only what was missing and
    still true.
- **2026-12-11:** 9 worktrees removed (builds 173–182: `loto-drain-173`, `loto-tied-names-174`, `loto-ahu-175`,
  `loto-card-176`, `loto-chiller-177`, `loto-hhw-178`, `loto-gaps-179`, `loto-c14-181`, `loto-fold-182`; about
  1.1 GB). All were clean and all were already on `origin/ios-testflight-scaffold`.

**The main clone is stale.** Its local `ios-testflight-scaffold` was still at `430f85e` (rev 156, 2026-11-03) on
2026-12-11, 218 commits behind `origin`, because releases push from the build worktrees. It also holds uncommitted
edits from 2026-11-03 08:55 that are not in the live docs:
- 46 changed lines of `ARCHITECTURE.md`, mostly the water-family Drain present / Gauge present gate.
- `README.md`'s Styling row: light theme by default, with the Dark toggle since build 82.

Look at those edits before fast-forwarding the main clone. Until then, cut new worktrees from
`origin/ios-testflight-scaffold`, not from the local branch.

### iOS (manual archive today; automated tag-triggered flow ready)

Today:
1. Edit `index.html`
2. `npm run sync` — copies `index.html`, `FingerLakes_Information_Sheet.html`, `sw.js`, both manifests into `www/`, then `cap sync` copies `www/` into `ios/App/App/public/`
3. Bump `CURRENT_PROJECT_VERSION` in `project.pbxproj` (both Debug + Release)
4. Bump `CACHE_NAME` in `sw.js` if any cached file changed
5. `npm run open` → Xcode → Product → Archive → Distribute → Upload
6. ~10 min later Apple emails "build ready to test"
7. iPad TestFlight app → Update

Automated (once secrets are set — see `IOS_RELEASE_SETUP.md`):

```bash
git tag ios-v1.3 && git push --tags
# GitHub Action runs fastlane on a macos-15 runner
# ~12 min later, TestFlight has the build
```

The workflow lives in `.github/workflows/ios-release.yml`. Uses `fastlane pilot upload` with an App Store Connect API key. Requires 6 GitHub secrets (Apple API key ID/issuer/content, iOS Distribution .p12 + password, KEYCHAIN_PASSWORD) — one-time setup.

---

## 10. Integration notes — for downstream ingesters (e.g. `loto-web`)

The field collector has no server-side API. All interop happens via files.

**The app's lists (build 109):** `app-lists.json` in the repo root holds the app's vocabulary —
`hospitals`, `equipmentTypes`, `typeToTemplates`, `templates`, `energySources`, `devices`,
`verifications`, `locations` and the `build` — written from `index.html` by `tools/gen-app-lists.js` at
every `npm run sync`; loto-web's list check reads it from this clone. **Template names are a contract:**
loto-web stores an exported unit's template as its type, so a name is never changed, and a new one is
agreed with loto-web before it ships. Build 111's six (Medical Vacuum Pump, Chemical Pump, Compressed Air Tank,
Blower, Switchgear, Electrical with Stored Energy) are loto-web's own `TEMPLATE_MAPPING` names, taken verbatim;
its `scripts/check_field_app_lists.py` resolves all 48 (0 errors). Build 114's "Dental Vacuum" was the app's proposal, shipped ahead at wilkins's call (2026-10-18); by 2026-10-19 loto-web's tree has a `Dental Vacuum` key and `Dental_Vacuum_TEMPLATE.xlsx`, and build 115's `Dental Air Compressor` is its own key — its check on build 115: **50 templates, 0 errors** (the deploy of both is the loto-web chat's to confirm).

**Fields agreed 2026-10-22 and built in build 118.** The 2026-10-18 proposal
(`LOTO Information Sheet App/Field_App_New_Fields_Proposal_2026-10-18.md`) became loto-web's approved sync spec,
`loto-web/docs/Field_App_Build_118_Sync_Spec_2026-10-22.md`: label-gated unit cells in columns 10–13 of rows 24 and
26 of the block and per-source columns 14–15 (§7 "XLSX Information Sheet"). Drive facts (a label's discharge wait)
and conductor configuration stay for later. **loto-web reads none of the new cells until its side of the spec ships
— and it must ship first** (its §4): on today's loto-web a Quick Disconnect on an air row prints the electrical
Method, and a `CAUTION:` line in Notes prints no band.

> ✅ **STATUS (2026-07-13): the ingester is built and live in production.**
> `POST /api/import/from-field-collector` exists in loto-web
> (`app/routers/import_data.py` → `import_field_collector_bundle`) and is
> deployed. It reads `entries.json` from a FieldExport ZIP, resolves the
> hospital from `hospitalCode` → `Hospital.key` (or a `hospital_id` form
> override; 400 if unresolved), keys `Equipment` by `loto_id`, maps sources
> 1:1, and binds photos to sources via each source's `photo_ref` (the H-number
> stem). A `replace_existing=true` flag overwrites an existing equipment's
> sources/photos; the default skips already-present `loto_id`s (metadata
> backfill only). The rest of this section is the design rationale behind that
> endpoint. **Caveat:** only `Marion` and `Kansas City` `Hospital` rows are
> seeded — the three Atlanta keys the picker offers must be created on the
> loto-web side before those facilities can import (else 400).

### Interop path (as implemented)

**Upload the ZIP export to a `POST` endpoint on the receiving system.** The ZIP contains:

- The JSON-equivalent data as CSV + XLSX
- All photo files (main, data plate, EE, per-source, misc, diagram)
- Filenames are stable and equipment-name-anchored

Best single ingestion strategy:

1. Field user completes their day, taps **Export** → gets ZIP in Files (iOS) or downloads folder (web)
2. From the iOS share sheet OR the web browser, user posts the ZIP to a new endpoint on the receiving system (e.g. `POST /api/import/from-field-collector` in `loto-web`)
3. Receiving system unpacks the ZIP, reads **`manifest.json`** first (bundle shape, facility/device, `exportId` for idempotency), then **`entries.json`** (the structured surface — prefer it over parsing `info_sheets/LOTO_FieldData_*.csv`), resolves the `photoFiles` / per-source `photoFile` paths against the `photos/` + `diagrams/` folders, and maps to its own schema. `EnergySource.photo_ref` / `Equipment.main_photo_ref` are derived from those photo-path stems, and `photo_detail` from each source's `detail` (this is the field-side equivalent of the office XLSX `photo_ref` cells — see the Step 4 note in the integration plan)

### Field mapping to loto-web `Equipment` + `EnergySource`

Field collector's shape lines up cleanly with `loto-web/models.py`. Roughly:

The mappings the deployed ingester actually applies:

| Field collector | loto-web | Notes |
|---|---|---|
| `hospitalCode` (or envelope) | (resolves to) `Hospital.id` | looked up by `Hospital.key`; `hospital_id` form param overrides |
| `lotoId`, else `field-<16 hex of id>` | `Equipment.loto_id` | dedup key; `field-` form fits the `String(30)` column and is stable across re-uploads |
| `equipName` | `Equipment.name` | |
| `template`, else name-based detect | `Equipment.equipment_type` | there is **no** `template` column — the field `template` (e.g. "AHU - Steam") *is* the loto-web type key; falls back to `detect_equipment_type(name, sources)` |
| `equipBuilding` | `Equipment.building` | |
| `equipRoom` | `Equipment.room` | |
| `notes` | `Equipment.notes` | filled only while the unit's stored notes are empty (`import_data.py`: a re-pull never replaces them, and a note the newest sheet deleted stays deleted). A line starting `NOTE:` / `CAUTION:` prints as a Section 2 band (builds 118, 136), unless the office attached procedure notes in loto-web's editor, which print instead. So a note added to a unit already pulled with notes is added in loto-web by hand (wilkins 2026-10-29: "Leave as is"). |
| `tiedToName` / `tiedTo` | `Equipment.tied_to_equipment` | stored as the sheet's cell, `"<tiedTo> — <tiedToName>"` (`tied_to.from_field_app`); since build 174 `tiedToName` may list several names with "; ", which loto-web splits (`tied_to.split_names`, live 2026-11-24 00:48:44Z) |
| `photoFiles.main` stem | `Equipment.main_photo_ref` | H-number stem |
| `sources[].energySource` | `EnergySource.source_type` | since build 149 a steam row's name carries its typed pressure, `^(LPS\|MPS\|HPS) <1–300> PSI$` ("MPS 30 PSI"); `_steam_name_mapping` prints it, but an exact Mapping Sheet row wins: live "MPS 50 PSI" prints 30 PSI, so the box refuses 50 on MPS (§6 "Build 149") |
| `sources[].deviceType` | `EnergySource.device` | |
| `sources[].quantity` | `EnergySource.device_qty` | a Qty n row is n devices: the generator gives each its own Section 1 row (a drive line also its own ES row) and Device ID position (`;` list); e.g. build 148's drives-together VFD line |
| `sources[].location` | `EnergySource.location` | |
| `sources[].verification` | `EnergySource.verification` | |
| `sources[].duplicate` (`"Yes"`) | `EnergySource.dup_photo` (`"Y"`) | |
| `sources[].detail` | `EnergySource.photo_detail` | field-side equivalent of the office XLSX detail cell |
| `sources[].photoFile` stem | `EnergySource.photo_ref` | drives photo→source binding |
| `sources[].valveState` (`"normally_closed"`) | `EnergySource.normally_closed` | since 2026-10-26 loto-web's save hook (`valve_state.clear_on_flush`) stores it only where `valve_state.takes_valve_state` lets the row carry one — the rule the app mirrors (`takesValveState`, T290) |
| `sources[].valveState` `"mixed"` + `unitValveStates` (build 146) | per-unit valve state (`unit_valve_states`, `unit_lock_open` beside the Booleans) | loto-web's spec 2026-11-02; **live since 2026-11-03 03:00:12Z** (its ZIP route also reads `lockOpen` / `unitLockOpen` since then). A loto-web before that read `"mixed"` as Normal |
| `sources[].lockOpen` (`true`) and, since build 146, `unitLockOpen` | `EnergySource.lock_open` / `unit_lock_open` | since 2026-11-03 03:00:12Z the endpoint reads `lockOpen: true` as every valve and `unitLockOpen` per valve (loto-web's end-to-end check of a build 146 export stored the same values as the sheet route). Before that it read Lock Open only from a reserved `valveState` of `"locked_open"` (still read), which the app never sends, so Lock Open never arrived by this route. The XLSX path the office uses reads col 15 |
| source ordering | `EnergySource.sort_order` | 1-based |
| Photo files (from ZIP) | `Photo` | UUID filename on disk + `Photo` row; source photos linked by `photo_ref` stem, others equipment-level |
| `equipType` | *(not stored directly)* | the human category; `template` carries the type key |
| `bioHazardClass` (build 145, Exhaust Fan) | `Equipment.bio_hazard_class` | fills an empty class only, never one set in loto-web; the office XLSX path reads the sheet's U8 `Biohazard` instead (§7) |

As of rev 4 the field app **does** carry a facility: `hospitalCode` (a
loto-web `Hospital.key`) is set via the Settings picker and stamped on
every entry/export. The ingester should resolve it to `Hospital.id` (look
up the `Hospital` row by `key`). It must exist on the loto-web side — the
field app's `HOSPITALS` roster only lists codes; a matching `Hospital` row
has to be created there with the identical `key` or the import won't match.
When `hospitalCode` is blank, fall back to the JSON envelope's top-level
`hospitalCode`, and failing that, prompt the user to pick a facility at
ingestion time (the pre-rev-4 behavior).

### Dedup between the manual (office) and field-collector paths

Because loto-web already keys `Equipment` rows by `loto_id` (see
`import_data.py` line 786), populating the field-collector's new
`lotoId` field is the single natural merge point between the two
ingest paths:

- **Office hand-fills XLSX with `loto_id = "BATH-AHU-001"`** → row created.
- **Field crew captures the same AHU-1 with `lotoId = "BATH-AHU-001"`** → same `loto_id` matches → row is updated in place, not duplicated.
- **Field crew leaves `lotoId` blank** → the ingester should fall back to the entry UUID as `loto_id` (creating a distinct row). Admin can merge later via the loto-web UI.

What the ingester does: if `entry.lotoId` is non-empty it becomes `Equipment.loto_id` (truncated to the 30-char column); otherwise `field-<16 hex of entry.id>` — a form that fits `String(30)`, is recognisable as origin=field-app, and is stable because `entry.id` is a stable `crypto.randomUUID()` (§5) preserved across edits. So re-uploading an edited entry updates the same row instead of duplicating. (`entry.id`'s full UUID is 36 chars, so the ingester derives a 16-hex slice rather than using it whole.) Each source also carries a stable `sourceId`, available for future source-level reconciliation. Existing `loto_id`s are skipped by default (metadata backfill only) unless the caller passes `replace_existing=true`.

### Build 89 changes visible downstream

- **Photo filenames** carry the device code: `0924_JW-a1b2_00001.jpg` (was
  `0924_JW_00001.jpg`). The stem is still what binds (`photo_ref`); the last-four-
  digits key loto-web also derives is unchanged. Misc and diagram files gain the
  entry id: `{safeName}_{id8}_Misc1.jpg`, `{safeName}_{id8}_diagram.png`.
- **Linked sources keep their photo** (`photoFile` is set) and `linkedTo` gains
  `entryId` + `sourceId` (older links carry only name + index). *(Since
  2026-10-03 loto-web resolves links — the XLSX `Linked To` column by name, the
  ZIP's `linkedTo.sourceId` exactly — and gives a linked source its target's
  photo; see §7 "XLSX Information Sheet".)*
- **Sources may carry `priorSourceIds`** (ids a source had before a duplicate-id
  split). `sourceId` is unique within an entry for anything saved by build 89;
  entries saved earlier may still repeat one.
- **Entries may carry** `updatedAt` (every save), `legacyId` (a malformed id that
  was replaced), and `exportIncompleteAt`.
- **`manifest.json`**: `counts.hashMismatches`; `photos[].entries[].hashMismatch`;
  `unsafe[].reason` can now also be *photo was taken for a different source of this
  unit* / *…a source no longer on this unit* (those photos are not in the ZIP).
- An entry id is either a UUID or (pre-UUID data) a 10–16 digit number.

### The OFFICE info-sheet path — `Information_Sheet_MMDDYY.xlsx` (field-app layout)

This app's XLSX export (§7) is also what loto-web's *office* importer consumes,
separately from the ZIP path. Anything that generates one of these sheets by hand
must match the layout exactly, because the importer derives geometry from it.
Established 2026-08-21 while reconstructing the Atlanta 06/18 survey from paper
forms; verified against `loto-web/app/routers/import_data.py`.

- **Detection anchors** (`_detect_info_sheet_layout`): the exact string
  `Equipment ID/Name` in column 1 of each block header, and `Device ID` in
  **column 3** of the first `Energy Source #N` header row — the latter is what
  selects the field-app column map (photo in col 6). Without it the sheet is read
  as the older *legacy* layout and every photo column shifts.
- **Geometry (a 10-source block):** block stride **27** rows; block *n* starts at `B = 1 + 27*(n-1)`.
  Since the more-than-10-sources change (§6, §7) a unit with N > 10 sources has a
  block 7 + 2N rows from header to header, its summary rows moved down by
  2(N − 10); loto-web reads it with the reader in
  `loto-web/docs/Field_App_More_Than_10_Sources_Spec_2026-10-27.md` §3
  (`infosheet_parser.grid_blocks`, live since 2026-10-27 17:45:43Z).
  Header `B+2`; equipment values `B+3` (name 1, location 4, main photo 5, details
  6, page 10); source *N* header at `B+4+(N-1)*2` with values one row below
  (1 type, 2 device, 3 device ID, 4 qty, 5 location, **6 photo**, 7 detail, 8 dup,
  9 verification); summary `B+24`/`B+25` (tied col 1, template col 8); `Notes:`
  `B+26` with its value at `B+27` col 1.
- **Photo cells carry the bare reference and nothing else.** Matching is
  `file_stem.endswith(ref)`, so any parenthetical (`4308 (left valve)`) matches
  nothing at all.
- **Column 7 is `EnergySource.photo_detail` — `String(20)`, a POSITION MARKER,
  not a comment field.** `procedure_generator._derive_annotation_position`
  exact-matches `L/LEFT/R/RIGHT/T/TOP/B/BOTTOM` and otherwise **silently defaults
  to `right`**, putting the source-ID box and arrow on the wrong side of a printed
  procedure with no error anywhere. It is also part of the shared-ID inheritance
  key `(energy_code, photo_ref, photo_detail)`, so free text there defeats
  `assigned_id` inheritance across equipment that photograph the same physical
  valve. Multi-device markers are house convention spelled **without** slashes —
  production holds `LR` 98, `RL` 71, `TB` 31, `BT` 30.
- **Binding:** blocks match inventory equipment **by name** (fuzzy substring
  fallback, disambiguated by building + room) and the sheet's date — taken from
  the first 6-digit run in the **filename** — must equal `equip.assessment_date`.
  Use the inventory's exact wording (`*_LOTO_Inventory.xlsx`) or a block binds to
  nothing. A unit with **no building and no room** matches the block with no
  location (loto-web `_loc_matches`, 2026-09-27 — it used to be unmatchable next
  to a same-named located unit).
- **Column 23 `Mark Layout` (build 135)** — and `photoMarks[k].layout` on the ZIP
  path — is where the tech placed each ID box (§7). **Read since 2026-10-29**
  (loto-web shipped 10:52Z, the around-placed-boxes rule 10:57:44Z, by its Status.md).
  A placed box prints where the tech put it; an editor placement still wins. Earlier
  loto-web ignored the header and the key and printed its own joint layout from
  column 12. The spec: `loto-web/docs/Field_App_Placed_Mark_Boxes_Spec_2026-10-29.md`
  (`LAYOUT_FIELDAPP["col_mark_layout"] = (23, "Mark Layout")`; a placed box becomes
  that copy's override with `fit_box`; the marks without one are laid out together
  around the placed boxes and off their valves (revised after the review); the
  editor seeded the same way; layouts added to stored marks on a
  re-import, never over a person's edit).
- **Column 25 `Device Room` (build 167)** — and `sources[].deviceRoom` on the ZIP path — is the room a row's device sits
  in when it isn't its unit's (§7). **Read since 2026-11-11 18:46Z** as `col_device_room` = (25, "Device Room") into
  `numbering_building` / `numbering_room`:
  - resolved to the site's spelling of that room, or stored as typed with a warning;
  - fill-blank, then its change rule, never over a person's setting (the Shared ID dialog's set/clear);
  - a blank cell never clears it;
  - skipped on linked rows, at `ids_per_equipment` sites and on the unit's own room (§6 "Build 167").
- **Column 24 `Magnitude` (build 166)** — and `sources[].magnitude` on the ZIP path — is the pressure & temperature
  the tech typed (§7). **Read since 2026-11-11 18:07Z**: `col_magnitude` = (24, "Magnitude") into
  `EnergySource.magnitude_override`. The value is checked and tidied (PSI 1–300, F 32–450), and only the 15 names
  take one (and a Large Steam Boiler's lines, read since 2026-11-12 00:22:50Z; field build 169). Build 181 asks loto-web to take it on every
  unit's Condenser Water, Glycol HW / CHW, Energy Recovery Water, Geothermal Water, Feedwater, Condensate, Natural Gas,
  Propane, Fuel Oil and Chemical rows too — **not live yet** (§6 "Build 181"); until it is, a value on those rows
  imports nothing and leaves a pull warning. A linked row is skipped silently; a bad value or one on another name imports nothing and leaves a pull
  warning. A blank or cleared cell never clears a stored value. A new value fills a blank one; after that loto-web's
  change rule applies. An office edit is recorded as a person's and never overwritten (§6 "Build 166").
- **The Large Steam Boiler (build 169)** — read since 2026-11-12 00:22:50Z (loto-web's spec rev 2, L1 / L2 / L5): a
  Template cell of `Large Steam Boiler` retypes a unit nobody typed by hand (with a warning); column 24 on the boiler's
  lines (above); U3 `Purge Seconds` into `boiler_purge_seconds`. The role names (`boilerRoleOf`, a mirror of
  loto-web's `boiler_source_role`) are checked by T290 (§6 "Build 169").
- **Column 13 `Linked To` (build 94)** is read since 2026-10-03: a linked row
  with a blank Photo # takes its target's photo ref, detail and valve mark (§7).
  Sheets from builds ≤ 93 carry the link in col 7 (`LINKED → X Src#N | L`);
  loto-web strips that prefix from the detail (`clean_photo_detail`) and, since
  2026-10-03, follows the link the same way.

> **Cross-date surveys (found + fixed 2026-08-21).** Crews routinely *start* a unit
> one day and *photograph* it the next, so the same unit appears in two sheets —
> the earlier structure-only, the later complete — while the inventory records the
> **start** date. The date guard above therefore bound the empty sheet and silently
> discarded the completed one: 18 Atlanta units, 71 photos stranded, every file
> present on SharePoint the whole time. `Information_Sheet_061526` vs `061626`
> carry the same 16 names with 9 vs 70 photo refs — **061626 is the authoritative
> record, not a duplicate.** loto-web now falls back to a campus-wide lookup when
> the date-scoped one finds nothing, binding only on an unambiguous single hit,
> and its photo puller runs a second campus-wide pass on *exact* filename-stem
> equality. Two traps worth remembering: loto-web's session uses
> `autoflush=False`, so cross-date binding **doubles** a twice-described unit's
> sources unless a `db.flush()` precedes the existing-sources query; and pass 2 of
> the photo pull must never use the `endswith` rule (Marion's bare numeric refs
> have 689 suffix collisions). Do **not** "fix" this class of problem by rewriting
> inventory dates — it falsifies when assessments happened.

### Auth options for automating the upload

The field collector has no login / no user identity. Bridging to loto-web's Entra ID auth:

1. **Share-sheet handoff** (simplest) — user hits Export on the field app, picks "loto-web upload page" from the iOS share sheet, their already-authed browser session on loto-web receives it. Zero new failure modes on the field app side.
2. **API key** — issue the field app a long-lived API key stored in Settings. Field app POSTs directly to `/api/import/from-field-collector` with the key. Truly automatic. Need to think about key rotation.
3. **Full OAuth in the field app** — most robust; real work; probably overkill for a field-data-entry app.

For iOS: 1 is a natural fit because the share sheet is the standard iOS pattern. For a fully-headless flow, 2 is the pick.

---

## 11. Where things live in code (spot check)

Approximate line numbers (they drift as edits accumulate) — every row refreshed for build 104 (2026-10-01) against the current `index.html`; a row naming a function points at its definition:

| Concern | index.html line |
|---|---|
| Global mutable state (`sources`, `photos`, `currentEntryId`, `savedEquipment`, `editingEntry`, `lastAutoFilledEquipName`) | 1772 |
| Export dialog filters: `populateExportFacilityFilter()` (two groups, build 185), `onExportFacilityChange()`, `getExportFilteredEntries()` | 20495 / 20536 / 20472 |
| `DATA.equipmentTypes`, `energySources`, `deviceTypes`, `locations`, `verificationTypes`, `templates` | 1099 |
| `EQUIPMENT_AUTO_SOURCES` | 1805 |
| `EQUIPMENT_TEMPLATE_MAP` | 2788 |
| `TEMPLATE_AUTO_SOURCES` | 4829 |
| `TEMPLATE_VOLTAGE_OVERRIDES` / `TEMPLATE_SKIPS_VOLTAGE_PROMPT` | 4644 / 4633 |
| `SOURCE_KINDS_WITH_PHOTO_TOGGLE` / `EQUIPMENT_ALLOW_PHOTO_FOR_SOURCE` | ~1519 |
| `applyTemplate()` — keeps photographed sources (build 89) | 4259 |
| `equipTypeChanged()` — keeps photographed sources (build 89) | 2380 |
| `handleEquipTypeChange()` (auto-fill Equipment ID/Name) | 4808 |
| `applyElectricalCountChoice()` — never removes a photographed source (build 89) | 4530 |
| **Source photos follow their source (build 89):** `rebindSourcePhotos` / `sourcesWithPhotos` / `dropStaleSourceRefs` | 4972 / 4980 / 4988 |
| **More than 10 sources (2026-10-27):** `MIN_SHEET_SOURCE_ROWS` / the Information Sheet's source-row loop (`sourceRows`, inside `runCombinedExport`) | 3013 / 14288 |
| Photo slot rendering by stored key (build 89): `photoSlotBadge` / `photoSlotInnerHtml` / `paintPhotoSlot` / `paintEquipPhotoSlots` | 5029 / 5038 / 5049 / 5059 |
| `renderSources()` (source cards, photo slot toggle) | 5061 |
| **Quick picks (builds 154–155; build 160: `paintQuickPickRow` also draws Location's Custom… chip, `.qp-custom`):** `quickPicksEnabled` / `openOnlySource` / `qpHistory` / `quickPickRank` / `attachQuickPicks` / `paintQuickPickRow` / `TEMPLATE_QUICK_ADD` / `quickAddChoices` / `renderQuickAdd` / `quickAddOther` / `quickAddSource` (line numbers as of build 162) | 9694 / 9703 / 9735 / 9772 / 9792 / 9840 / 9906 / 9916 / 9940 / 9960 / 9972 |
| `splitSource` / `removeSource` / `duplicateSource` / `moveSource` — all via `rebindSourcePhotos` | 5349 / 5550 / 5677 / 5714 |
| `applyLink()` — keeps the photo; `linkedTo.entryId` / `sourceId` (build 89) | 5867 |
| `showCopySourceDialog` / `pickCopySourceEntry` / `applyCopySource` — Copy Source per-card action (§5.5) | 5569 / 5603 / 5637 |
| `performSaveAndNew()` — canonical entry shape; replace-or-append BY ID (build 89) | 8409 |
| `formHasData()` — what counts as unsaved form data (photos alone count) | 8383 |
| `clearForm()` — new form session; sketch cleared before the autosave | 8485 |
| `isSavedToday` / `isSavedYesterday` / `setSavedFilter` / `setSavedSearch` / `matchesSavedSearch` — saved-panel filter + search predicates (§5.5) | 8549 – 8565 |
| `renderSavedPanel()` (saved list + filter bar + search + SAVED TWICE / exported-incomplete badges; SAME NAME since build 158) | 8592 |
| Same name, same room (build 158): `sameNameKeyPart` / `sameNamePlaceKey` / `sameNamePlaceClashes` / `unitsOnDevice` / `showSameNameUnits`, just above `buildAndSendExport` — the export's `export-same-name` question (§7) | ~17000 (build 158) |
| `editSaved()` / `duplicateSaved()` / `executeDuplicate()` — session-bound (build 89) | 8988 / 9084 / 9121 |
| `runCombinedExport()` — ZIP export (PASS 2B builds `entries.json`; `manifest.json` + `FieldExport_…` filename near the end) | 9569 |
| Export helpers (build 89): `snapshotFormEntry` / `entryRecency` / `getSeqUsed` / `reservePhotoSeq` | 9522 / 9548 / 9552 / 9558 |
| `resolveExportPhoto()` — owned-keys-only, source-binding check, hash-verified reads, sha256 manifest records (inside `runCombinedExport`) | 9709 |
| Export gates inside `runCombinedExport`: missing bytes, hash mismatches, `unsafeRefs` acknowledgement, and the hard **duplicate gate** | 10125 – ~10200 |
| `saveBackup()` — JSON backup (v2 envelope) | 10291 |
| `handleBackupFile()` — Merge / Replace / Cancel (build 89; Replace keeps the device's newer copy of a unit saved twice — build 99) | 10357 |
| `normaliseEntry()` — backup import (spread-preserves identity fields; validates ids) | 10468 |
| `setAutosaveStatus()` / `autoSaveCurrent()` — autosave indicator + save (§5.5; the form waits while a kept draft's save is pending — build 100) | 10572 / 10753 |
| `saveAll()` — the list write (§6 "The list write"): emergency copy, compare-and-set store write, localStorage fallback; resolves true once durable | 11132 |
| `mergeStoredEntryList` (the list write's merge, build 95 — it replaced mergeUnreadEntryStore; firstCopyIsNewer went with build 91's merge) / `entryListStamp` / `repairPhotoRefs` | 11249 / 10930 / 11265 |
| `loadAll()` — merges every stored copy, resolves the unit in progress, saves once (§6 "The launch") | 11366 |
| `mergeEntryCopies` (every stored copy; deleted ids dropped) / `keepWipAsRecoveredEntry` (a unit in progress becomes a recovered draft) | 10988 / 11339 |
| `saveOrShare()` — unified file save helper (chunked native write, build 89) | 12623 |
| **Build 134**: `EXPORT_BIG_BYTES` / `FS_WRITE_CHUNK` + `blobToBase64` / `crc32` / `makeCacheZipWriter` / `EXPORT_RUN_KEY` / `runCombinedExport` (the wrapper: one at a time, discard, record) / `reportUnfinishedExport` / `buildAndSendExport` (the export itself) / `saveOrShare` / `shareExportFile` / `shareCacheFile` | 13991 / 13996 / 14012 / 14036 / 14147 / 14152 / 14171 / 14190 / 17489 / 17530 / 17539 |
| **Form sessions + in-flight photo writes (build 89):** `formSession` / `beginNewFormSession` / `startPhotoWrite` / `photoWritesBusy` / `refuseIfPhotoWritesBusy` | 1812 / 1813 / 1817 / 1822 / 1827 |
| `askChoice()` — promise-based multi-choice dialog (tests answer via `window.__askChoiceAuto`) / `escHtml` | 1880 / 1847 |
| `isValidEntryId` / `ENTRY_ID_PATTERN` — UUID or numeric pre-UUID owner ids | 1793 / 1791 |
| **IndexedDB layer (build 89):** `openPhotoDB` / `withPhotoDB` (reconnect + retry) / `idbTx` / `getAllPhotoKeysStrict` | 6624 / 6675 / 6688 / 6832 |
| **Photo key core (§6):** `PHOTO_KEY_RE` / `photoStoreKey` / `parsePhotoKey` / `photoKeyOwnedBy` / `slotTokenForSource` / `slotTokenFor` / `mintMiscSlotToken` | 6862 / 6863 / 6868 / 6872 / 6881 / 6895 / 6948 |
| Source-binding check + human confirmation: `isRecordedDup` / `sourcePhotoBindingProblem` / `confirmSourcePhoto` / `auditKeepSourcePhoto` | 6911 / 6917 / 6931 / 7847 |
| Reversible FS filename encoding (§6): `photoFsRelPath` / `photoKeyFromFsName` | 6974 / 6980 |
| **Durable photo storage (§6):** `fsWritePhoto` (atomic) / `cleanupFsTempFiles` / `storePhotoBytes` / `loadPhotoBytes` (hash-verified) | 7025 / 7076 / 7095 / 7123 |
| Hashing (§6): `sha256HexJS` / `sha256HexOfBytes` / `recordPhotoHash` (serialized) / `showPhotoHashWarning` | 7183 / 7217 / 7237 / 7272 |
| Presence sets: `fsPresentKeySet` (null on failure) / `presentPhotoKeySet` (`.incomplete`) / `migratePhotosToFS` | 7295 / 7319 / 7341 |
| **Migration + quarantine + repair (§6):** `PHOTO_KEY_MIGRATION_FLAG` / `migrationRev` / `runPhotoKeyMigration` / `showPhotoStoreReport` / `collectMigrationSourceKeys` / `exportQuarantineZip` | 7385 / 7395 / 7400 / 7533 / 7577 / 7602 |
| Re-attach (reviewed, missing-only): `thumbnailFromBytes` / `findReattachCandidates` / `applyReattach` / `reattachOrphanedPhotos` / `showReattachReview` | 7669 / 7696 / 7746 / 7769 / 7785 |
| `runPhotoAudit()` — incl. "photos on the wrong source" | 7851 |
| `renderCapture()` — resize / encode / thumbnail; refuses a blank canvas | 7949 |
| `handlePhoto()` — capture pipeline: session + source-object binding, id-owned key, saving → saved/failed, hash warning | 7982 |
| Integrity: `allReferencedPhotoKeys` / `runIntegrityCheck` / `updateIntegrityBadge` | 8123 / 8152 / 8184 |
| `handleMiscPhoto()` / `removeMiscPhoto()` (reference only, never bytes) | 8204 / 8275 |
| Reuse-a-Photo (§7): `collectTodaysPhotos` / `showReusePhotoPicker` / `reusePhotoInto` | 5996 / 6016 / 6052 |
| Local-day date helpers (§7, build 74): `localDateStr` / `exportDateFrom` | 9312 / 9320 |
| Reference-aware photo deletion — **the only path that removes bytes**: `deleteEntryPhotos` (never while another row or the form has the id) | 8784 |
| Delete guards (§5.5, build 77): `deleteSaved` / `updateBulkDeleteSummary` / `exportBeforeBulkDelete` | 8828 / 8914 / 8947 |
| `scanTextToField()` — camera + OCR helper | 12759 |
| `init()` — startup: `ensureDeviceId()`, `updateFacilityBadge()`, dropdowns, `startBackup()` (build 101), the photo startup chain | 2282 |
| `genUuid()` / `ensureDeviceId()` / `ensureSourceId()` — stable UUID + device id (§1b/1c) | 1946 / 1989 / 2008 |
| `getCollectorTag()` — `TAG-dev4` (build 89) | 1967 |
| `HOSPITALS` roster + `getHospitalCode()` / `setHospitalCode()` / `entryHospitalCode()` (§2) | 2022 / 2032 / 2035 / 2080 |
| `updateFacilityBadge()` — header facility chip | 928 |
| Settings modal (markup `#settingsOverlay` / `showSettings` / `savePhotoSettings` — photo + facility) | 768 / 946 / 1032 |
| **Build 94:** `formHoldsEntry` (delete closes the form holding the unit) / `tabLockInit` · `pauseThisTab` · `takeOverThisTab` (one live tab) / `showWipReadBanner` / `quote` (CSV, line breaks) | 8813 / 2212 · 2274 · 2280 / 11060 / 10510 |
| `reconcileSourceMarks` — marks vs device count (Split, Quantity, Copy source, a link) / `escHtml` — every user value that goes into HTML | 6299 / 1847 |
| **Build 95 — tab claim:** `TAB_ID` / `claimThisTab` / `tabMayWrite` (every write) / `otherTabBusy` · `markTabBusy` (wait for the other tab's photo writes) / `tabLockInit` / `pauseThisTab` · `takeOverThisTab` | 2099 / 2107 / 2112 / 2133 · 2195 / 2212 / 2274 · 2280 |
| **Build 95 — entry list:** `writeEntryListMerged` (compare-and-set, `_entryStoreAt`) / `saveAll` / `writeEntrySnapshot` / `mergeStoredEntryList` | 11080 / 11132 / 11211 / 11249 |
| **Build 99:** `claimedMetadataTx` / `waitForOtherTabsPhotos` / `holdPhotoLock` / `eventTimeAfter` / `buildWipState` / `restoresFromList` | 10620 / 2147 / 2175 / 10896 / 10700 / 10872 |
| **Build 100:** `holdWipUntilSaved` / `releaseWipHold` / `formChangedSinceBoot` | 10746 / 10747 / 10731 |
| **Build 101 — SharePoint live backup** (module header "SHAREPOINT LIVE BACKUP") | 11801 |
| Backup state + records: `backupCfg` · `_backupSent` · `_backupDays` / `backupAvailable` / `loadBackupRecords` · `saveBackupRecords` | 11845 · 11846 · 11847 / 11862 / 11875 · 11888 |
| Backup transport (tests replace it): `backupTransport.api` · `.session` / `backupSend` (sends, checks the echo) | 11903 / 11963 |
| What goes where: `backupFolderOf` / `backupPhotoName` / `backupPhotoList` / `backupSlimUnit` / `backupIndexCsv` / `backupDayFiles` | 11977 / 11980 / 11987 / 12017 / 12023 / 12053 |
| The pass: `scheduleBackup` / `backupAttempt` (error classes) / `drainBackup` | 12111 / 12120 / 12141 |
| Export to SharePoint: `backupUploadBig` (upload session, QuickXorHash) / `sendExportToSharePoint` / the call in `runCombinedExport` (`opts.toSharePoint`) | 12245 / 12285 / 10219 |
| Sign-in: `refreshBackupUser` (web) / `signInForBackup` · `finishBackupSignIn` (iPad, PKCE) / `signOutBackup` | 12310 / 12327 · 12345 / 12370 |
| Badge + Settings: `paintBackupBadge` / `openBackupSettings` · `paintBackupSettings` / `setBackupOn` / `testBackup` / `backupEverythingAgain` / `startBackup` / markup `#backupBadge` · `#backupSettings` · `#exportCloudBtn` | 12385 / 12404 · 12409 / 12441 / 12456 / 12481 / 12493 / 485 · 856 · 730 |
| `qxhCreate` — QuickXorHash, the same as `api/shared/qxh.js` | 12507 |
| **Build 110:** `effectiveDuplicate` · `settleAutoDuplicates` (an automatic Duplicate = Yes needs its borrowed photo) / `sourceKindTakesPhoto` · `pickSharedPhoto` (markup `#dupPhotoBtn_<i>`, line 5364) / `askChoice` (`opts.input`) · `askSurveyDate` / `refreshSourceDependents` (runs `applySimpleVerifDefaults`) / `updateUnitDeviceId` (a `;` never replaces a later tag) · `splitSource` (keeps extra tags) / `collectTodaysPhotos` (taken today) / `deviceCameraCapture` · `inputIsCamera` / `UNATTACHED_OK_KEY` · `markUnattachedOk` · `emptySlotsWithUnattachedShots` (misc + "don't warn again") / `removeMiscPhoto` / `isSurveyedOn` (Today / Yesterday) / `executeDuplicate` (the copy counts as running before its first render) / `EXPORT_BIG_BYTES` · `runCombinedExport` | 1611 · 1619 / 1631 · 1634 / 1979 · 2031 / 5588 / 5688 · 5731 / 6419 / 8487 · 8492 / 8787 · 8792 · 8800 / 9004 / 9372 / 9945 / 10546 · 10548 |
| **Build 148:** `isAutoElectricalRow` · `pickElectricalCount` · `promptDrivesTogether` · `closeDrivesTogetherPrompt` / `applyElectricalCountChoice` (`opts.together`, `_drivesTogether`) / the closed card's `×N` (`.src-qty`, in `buildSourceCard`) | 7842 · 7849 · 7854 · 7874 / 7883 / 8950 |
| **Build 169 — Large Steam Boiler:** `DATA.energySources` (the roles) · `DATA.verificationTypes` (Sight Glass) · `DATA.templates` / `MAGNITUDE_MEDIA` (STEAM … CHEM) · `magnitudeMediumOf(name, template)` · `magnitudeStartPair` / `LARGE_STEAM_BOILER` · `boilerRoleKey` · `boilerRoleOf` · `BOILER_ROLE_SOURCES` · `BOILER_LOCK_OPEN_ROLES` · `boilerSteamRole` / `getTempSuffixFor` / `overrideAllowsSimple` / `TEMPLATE_SOURCE_DEVICE_OVERRIDES` · `…_VERIFICATION_OVERRIDES` / `sourceOffersLockOpen` / `EQUIPMENT_TEMPLATE_LABELS['Boiler']` / `plantBoiler` · `PURGE_SECONDS_MAX` / `drainCodeFollowsDrain` / `offeredEnergySources` / `magnitudeTempEmptied` / `unitSheetCells` U3 · the purge box / `applyTemplateVoltageChoice` (`keepVoltage`) / `TEMPLATE_AUTO_SOURCES['Large Steam Boiler']` / `useSimple` | 1312 · 1370 · 1405 / 1536 · 1551 · 1577 / 1601 · 1615 · 1622 · 1629 · 1632 · 1634 / 1756 / 1936 / 2262 · 2293 / 2368 / 3299 / 3532 · 3554 / 3673 / 4133 / 4320 / 5902 · 6021 / 8687 / 9322 / 10240 |
| **Build 168 — UPS / Steam Sterilizer:** `DATA.equipmentTypes` (UPS · Steam Sterilizer) / `DATA.energySources` (Battery 240V / 480V DC) / `DATA.templates` (Steam Sterilizer · UPS) / `TEMPLATE_DEFAULT_SHOP` (Clinical Engineering) / `EQUIPMENT_TEMPLATE_MAP` / `TEMPLATE_AUTO_SOURCES` (UPS · Steam Sterilizer) / sketch / `TEMPLATE_VOLTAGE_OVERRIDES` / `UPS_NAME_NOT` · the sterilizer words · the keyword matcher (`re`, `unlessRe`) / `LABEL_WAIT_SKIP` / `TYPES_WITH_ELECTRICAL_FEED` | 1296 · 1297 / 1307 / 1389 · 1395 / 3363 / 6481 / 8973 · 8983 / 6652 / 8416 / 9215 · 9260 · 9286 / 10897 / 15548 |
| **Build 168:** `DATA.equipmentTypes` · `DATA.templates` ("Fuel Oil Pump") / `TEMPLATE_DEFAULT_SHOP` (Boiler Plant) / `EQUIPMENT_TEMPLATE_MAP['Fuel Oil Pump']` / the pump sketch / `TEMPLATE_VOLTAGE_OVERRIDES` / `TEMPLATE_AUTO_SOURCES['Fuel Oil Pump']` / `CUSTOM_EQUIP_KEYWORD_TEMPLATE` (the five words) / `TYPES_WITH_ELECTRICAL_FEED` | 1292 · 1383 / 3353 / 6468 / 6627 / 8401 / 8943 / 9198 / 15491 |
| **Build 167:** `DEVICE_ROOM_BUILDING_MAX` · `DEVICE_ROOM_NOT_ON` / `deviceRoomTakes` / `roomKeyOf` (loto-web's fold) / `deviceRoomOf` · `deviceRoomForUnit` · `deviceRoomSheetText` (col 25, the CSV) / `roomNamedIn` · `roomPrefillOf` / `deviceRoomMenuLabel` · `deviceRoomControl` / `takeDeviceRoomBoxes` / `openDeviceRoom` · `commitDeviceRoom` · `clearDeviceRoom` / the room group in `refreshSourceDependents` / `countCopyOf` · `applyCopySource` · `duplicateSource` / the link's message in `applyLink` / the CSV header · `out.deviceRoom` · `deviceRoomCell` in the export | 4244 · 4248 / 4250 / 4261 / 4269 · 4276 · 4281 / 4289 · 4296 / 4300 · 4303 / 4328 / 4351 · 4364 · 4387 / 10495 / 8676 · 11622 · 11686 / 11999 / 18124 · 18222 · 18452 |
| **Build 166:** `MAGNITUDE_MEDIA` · `MAGNITUDE_WORDS` / `magnitudeMediumOf` · `magnitudeMediumOfRow` / `typedMagnitudeOf` · `magnitudeSheetText` (col 24, the CSV, `entries.json`) / `magnitudeMenuLabel` · `magnitudeControl` · `redrawMagnitudeControl` · `openMagnitude` / `magnitudeBoxReads` / `typeMagnitude` (asks above 212 F) · `commitMagnitude` / `confirmHotMagnitude` / `clearMagnitude` / the box group in `refreshSourceDependents` / `countCopyOf` · `applyCopySource` · `duplicateSource` / the link's message in `applyLink` / the CSV header · `out.magnitude` · `magnitudeCell` in the export | 1512 · 1519 / 1523 · 1530 / 1538 · 1546 / 4078 · 4088 · 4104 · 4109 / 4119 / 4152 · 4169 / 4194 / 4211 / 10488 / 8675 · 11618 · 11684 / 11997 / 18124 · 18219 · 18450 |
| **Build 163:** `takeLinkedExistingTag` · `sameExistingTagAnswer` (a link fills the unchecked existing LOTO tags from its target) / the call in `applyLink` and its toast / `discardForm` · `closeFormIfRemoving` (both go on through `startNextUnit`, keeping building and room) / review: `linkTargetSource` · `entrySourceById` · `copiedFromValue` · `LINK_FILL_FIELDS` (a re-link replaces the old target's copies) · `settleLinkedValve` (the copies follow a side change; also called from `handleEnergySourceChange`) · `unitWordOf` | 11618 · 11613 / 11473 / 15379 · 16006 / 11458 · 11455 · 11467 · 11471 · 11435 (10758) · 10538 |
| **Build 162:** `SOURCE_DEFAULTS['Chemical In']` / `['Chemical Out']` (`Visual`) / `simpleVerifExtras` · `pickSimpleVerifExtra` (the chips under the simplified checks) / the auto-fill in `updateSource` · `handleEnergySourceChange` (line numbers as of build 163) | 1459 / 1822 · 1834 / 10079 · 10758 |
| **Build 161:** `SOURCE_EXTRA_VERIFICATIONS` (`'Chemical': ['Visual']`) / `getFilteredVerifications` (unions it in by prefix) (line numbers as of build 162) | 1897 (1907) / 1629 |
| **Build 159:** `TEMPLATE_DEFAULT_SHOP` (Feedwater Pump under Boiler Plant) / `EQUIPMENT_TEMPLATE_MAP['Feedwater Pump']` / `TEMPLATE_VOLTAGE_OVERRIDES['Feedwater Pump']` / `TEMPLATE_AUTO_SOURCES['Feedwater Pump']` / `CUSTOM_EQUIP_KEYWORD_TEMPLATE` (its three words) / `handleCustomEquipTypeChange` (spaces, hyphens, underscores as one space) | 3243 (3257) / 6002 / 7947 / 8463 / 8712 / 8734 |
| **Build 157:** `EQUIPMENT_TEMPLATE_MAP['Condenser Water Pump']` / `TEMPLATE_AUTO_SOURCES['Condenser Water Pump']` / `CUSTOM_EQUIP_KEYWORD_TEMPLATE` (its four words) / `SOURCE_EXTRA_VERIFICATIONS['Condenser Water']` (`Visual`) / `EQUIPMENT_AUTO_SOURCES['Cooling Tower']` + `TEMPLATE_AUTO_SOURCES['Cooling Tower']` (as of build 159) | 5998 / 8429 / 8717 / 1872 / 2225 + 8490 |
| **Build 156:** `MAIN_ARROW_GEOM` · `cleanMainArrow` · `mainArrowAt` · `mainArrowOverride` · `mainArrowSheetText` · `exportMainArrow` / `openMainArrowDialog` · `saveMainArrow` / `_blockArrowPts` · `showPhotoLoupe` / markup `#arrowbtn_equip_main` / the export (CSV · entries.json · name row col 14) / `TEMPLATE_AUTO_SOURCES['Dock Leveler']` / `repaintQuickPicksOf` · `attachQuickPicks` / `.qp-chip.qp-more` | 12492 · 12503 · 12516 · 12526 · 12536 · 12547 / 12567 · 12738 / 12099 · 12130 / 677 / 17337 · 17430 · 17560 / 8485 / 9731 · 9691 / 395 |
| **Build 152:** `DATA.energySources` (Energy Recovery Water In/Out / In / Out) · `RETIRED_ENERGY_SOURCES` + `inOutSideNames` · `getSourceColorClass` (any "water") · T468 | 1283 · 10895 / 10900 · 8994 |
| **Build 151:** `_returnPlace` (line 2247) · `formPlace` · `returnPlaceFor` · `startNextUnit` / `editSaved` (captures it) / `closeFormIfRemoving` / `buildWipState`'s `returnPlace` + `loadAll` / `inOutSideNames` · `sideDeviceId` · `LINK_VALVE_WORDS` · `settleLinkedValve` · `applyLink` (async: the `link-valve` question) / the mark screen's `#valveMarkAsk` in its title row / `TEMPLATE_AUTO_SOURCES['Chiller']` · `VOLTAGE_PROMPT_CONFIG['Chiller'].ahead` (in `applyVoltageChoice`) · `addAfterElectrical` / `EQUIPMENT_TEMPLATE_MAP['Battery Charger']` | 2247, 5717, 5851, 8387, 10891–10918, 11801, 14658–14675, 15076, 17626 |
| **Build 150:** `TEMPLATE_COUNT_ON_ONE_LINE` · `pickElectricalCount` (Dental Vacuum → `applyElectricalCountChoice(n, { together: true })`) · `TEMPLATE_ELECTRICAL_COUNT_PROMPT['Dental Vacuum']` / `discardForm` (a changed edit → `startNextUnit({ building, room })`) · `startNextUnit(at)` | 7947–8070, 14334, 14536 |
| **Build 149:** `STEAM_NAME_RE` · `STEAM_LIST_NAMES` / `steamPressureOf` · `listEnergyName` · `sourceDefaultsOf` / `templateSourceOverride` (by list name) / `energyChoicesFor` / `steamPressureAtUsual` · `steamPressureControl` · `openSteamPressure` / `STEAM_NAMES_PRINTED_OTHERWISE` · `steamNameAskedIn` · `steamNameFromBox` · `typeSteamPressure` · `commitSteamPressure` / the More item and `energyChoices` in `buildSourceCard` / `refreshSourceDependents` (list + More menu) | 1428 · 1431 / 1434 · 1440 · 1445 / 2045 / 3797 / 3811 · 3815 · 3825 / 3841 · 3843 · 3849 · 3858 · 3871 / 9167 · 9145 / 9455 |
| **Build 146:** `unitValveStatesOf` · `rowValveState` · `unitLockOpenOf` (the per-valve reads) / `settleValveUnits` (a changed count: the Quantity menu, the automatic In/Out count, `applyLink`, `applyCopySource`, `splitSource`) / `updateValveState` · `toggleUnitValveState` · `setLockOpenPerValve` · `toggleUnitLockOpen` · `valveUnitToggles` (the card) / `valveStateBadgeText` (NC 1/2) / `lockOpenSheetText` · `lockOpenWholeRow` (the drain question) · `valveStateForExport` · `valveStateSheetText` · `csvValveState` / `valveMarkStateText` (the mark boxes) | 3500 · 3507 · 3514 / 3533 / 3555 · 3565 · 3576 · 3585 · 3599 / 3615 / 3459 · 3467 · 3471 · 3481 · 3475 / 11371 |
| **Build 145:** `BIOHAZARD_INFO` · `BIOHAZARD_CHOICES` (`DATA.biohazard`'s order) / `unitBiohazard` / `unitSheetCells` (U8 `Biohazard`) / `renderUnitQuestions` (focus kept only for a keyboard box on the screen) / `setUnitAnswer` · `unitQuestionsShape` · `desktopPointer` / the off-screen focus guard (`_offScreenCheck`, a `scroll` listener) / `countByFacility` · `facilityLabel` / `activeSavedFacility` · `followSavedFacility` · `populateSavedFacilityFilter` / `renderSavedPanel` / `populateBulkDeleteFacility(preferFacility)` / `collectIncompleteFields` (the Biohazard) | 4880 · 4896 / 4899 / 4907 / 4968 / 5124 · 5158 · 5164 / 10077 / 2563 · 2568 / 14235 · 14241 · 14248 / 14288 / 14606 / 13568 |
| **Build 144:** `RELIEF_JOINT_WORDS` · `RELIEF_JOINT_CHOICES` (beside `DATA`) / `VACUUM_PLAIN_TEMPLATE` · `onTemplateSelectChange` (the plain pick asks; `askVacuumCover`'s way-out label) / `TEMPLATE_NOT_CHOSEN_NOTE` (`changeLaterAutoNotes`) / `buildUnitQuestionsHtml` (`pick` labels) / `askReliefJoint` · `askOtherPower` · `addOtherPowerRow` · `settleOtherPowerRow` (from `closeLinkDialog`, line 10279) / `PUMPS_ON_RECEIVER_PROMPT` / `TEMPLATE_AUTO_SOURCES['Medical Vacuum']` / the exhaust line of `collectIncompleteFields` | 1375 · 1380 / 3065 · 3066 / 4787 / 4927 / 5217 · 5245 · 5267 · 5277 / 7539 / 7781 / 13479 |
| **Build 143:** the earlier building lists `keepCurrentBuildingList` · `settleEarlierBuildingLists` (line 8121) / `putBackEarlierBuildingList` (markup `#settingsBuildingsEarlier`, line 901) / `csvTextOf` · `csvDelimiterOf` · `sheetCellText` · `readBuildingFileRows` / `buildingLabelColumn` (`OTHER_PLACE_HEAD`, `NAME_WORD_HEAD`) / `goToSource` (line 4542) / `srcCardOf` · `redrawKeepingCard` · `isKeyboardBox` · `letGoOfBox` · `keyboardJustLetGo` · `whileKeyboardCloses` and the capture-phase click listener after them (line 9872) / `updateExportDateSummary` (line 14968) · `outdatedTwins` (line 15020) / the twin check's `replacedSaved` in `buildAndSendExport` (line 15454) | 8121–8360, 9807–9882 |
| **Build 142:** `renderBuildingOptions` · `importBuildingListFile` · `buildingListFromRows` (`BUILDING_HEAD`, `BUILDING_NAME_HEAD`) · `readBuildingFileRows` (`sheetCellText`, `parseCsvRows`) · `paintBuildingListSettings` · `redrawKeepingCard` | 8092, 9695 (build 142's lines) |
| **Build 141:** `unexportedSelection` (`entries` = the pending units only) · `openChangedEdit` · `updateExportDateSummary`'s "Only the N not yet exported go" line | 14584 |
| **Build 140:** `_openBaseline` (line 2165, cleared by `beginNewFormSession`) / `formIsUnchangedEdit` · `noteFormOpened` · `unitCompareJson` · `formAsUnit` · `OPENED_HASH_FORMAT` · `textHash` · `settleSavedUnit` · `formHasUnsavedWork` · `startNextUnit` / `answersAsSaved` (line 5040) / `buildWipState`'s `openedHash` / the baseline in `loadAll` (line 17369) | 13362–13490 |
| **Build 139:** `formEditTarget` · `stableJsonOf` · `formMatchesSavedEntry` (build 140: only without a baseline) · `closeUnchangedEdit` (build 140: `startNextUnit`) / `updateDiscardButton` (`#editBanner`) / the unchanged branches of `saveAndNew`, `discardForm` and the end of `loadAll` | 13308–13400, 17336 |
| **Build 138:** `buildSourceCard` (the sections, the header's More menu `#srcMore_<i>`) / `sourceCardTitle` · `closeSrcMenus` · `syncKindSections` (bands `.src-kind[data-kind]`) / `setDriveIsolates` (line 4261) / `feedersOfDrive` · `feederDrivesOf` · `feederDrivesByRule` · `feederFeedsDriveRow` / `feederGroupBlock` (`#feederGroup_<i>`, Fed by) · `feederForBanner` (`#feederFor_<i>`) · `summaryLinkChips` · `feederSitsUnderDrive` · `insertFeederRow` · `goToSource` | 4420–4550, 8175 |
| **Build 137:** `MAX_MISC_PHOTOS` = 30 | 12740 |
| **Build 136:** `COMMON_NOTES` · `commonNotesFor` · `formCommonNotes` / `syncCommonNotes(k)` (from `renderUnitQuestions`, line 4660) / `addCommonNote` (markup `#commonNotesRow`, line 716); `addNoteLine` (build 118) / `appendNotesLine` | 4880 / 4895 / 4905; 4859 / 4863 |
| **Build 135:** `.form-grid` (`minmax(0, 1fr)` columns) / `cleanValveMarks` (keeps `dir` · `len` · `off`) · `_vmPick` · `layoutValveMarks(marks, fixed)` / `_vmShaftCentre` · `_vmPlaceAt` · `_vmRelOf` · `valveMarkPlacement` · `valveMarkOverride` · `valveMarkLayoutFor` · `valveMarksForJson` · `valveMarkLayoutText` / `valveMarkBoxDraggedTo` · `openValveMarkDialog` (drags, loupe, Auto-place) / the sheet's `markLayoutCell` (col 23) | 257 / 9928 · 10071 · 10090 / 10109 · 10113 · 10135 · 10153 · 10166 · 10174 · 10187 · 10196 / 10299 · 10309 / 15122 |
| **Build 133:** `feederDeviceForWord` (an Other word's Device) | 3877 |
| **Build 132:** `FEEDER_KINDS` · `feederBreakerKey` (bkr / bucket as one point) / `addFeederForDrive` (the panel step's Breaker / Bucket / Other, `feeder-kind-other`) / `askChoice` (`{ typed, value }`) · `hookTyped` | 3867 · 3861 / 3492 / 2193 · 2189 |
| **Build 130:** `POWERED_BY_SHEET` · `rowCanPowerActuator` · `poweredByIndex` · `poweredBySheetText` · `poweredByForJson` / `updatePoweredBy` · `poweredByBlock` · `refreshPoweredBySelects` (called from `updateSource` / `updateSourceCustomField`); `removeSource` clears a removed row's links; `collectIncompleteFields` lists "Powered by" | 8458 / 8463 / 8470 / 8481 / 8488 / 8504 / 8517 / 8529 |
| **Build 128:** `noIdDriveFor` · `addFeederForDrive` ("No ID on the drive", the same-breaker join, `feeder-orphan-old`) / `orphanFeederRows` (a linked no-ID drive) · `feedersCoverDrives` (an unnamed feeder per untagged unit) · `feederLinksDrive` · `unitDrives` (`held`; the stricter untagged rule) · `feederOtherDrives` · `driveLabel` · `feederPanelText` / `syncFeederTags` (appends a later ID) · `pruneFeederLinks` (keeps a no-ID link) / `changeLaterAutoNotes` (the held note) / `drivesToAskAtSave` · `askBeforeSave` · `recordDrive` · `promptDriveFeeder` (held drives not asked) | 3486 · 3490 / 3998 · 4013 · 4025 · 4044 · 4068 · 4074 · 4079 / 3907 · 3982 / 4495 / 12371 |
| **Build 126:** `takesValveState` (loto-web's `valve_state.takes_valve_state`, the `LW_*` patterns) · `sourceOffersValveState` · `sourceTakesValveState` / `takeNewSourceDefaults` (one valve reset) / `sourceTakesDrainLocation` (a written Lock Open) / `lockOpenSheetText` · `valveStateForExport` · `valveAnswerNote` / the card's `#valveStateGroup_<i>` · `#lockOpenGroup_<i>` / `splitSource` (`sourceOffersValveState`) | 1953 · 1961 · 1968 / 3220 / 3295 / 3323 · 3326 · 3331 / 7968 / 8579 |
| **Build 125:** `takeNewSourceDefaults` (the old source's own defaults; returns the valve it replaced) · `flagPhotoRetake` (`retakeFor`) / `settleSourceChange` · `noteClause(notes)` / `collectSaveNotices` (the photo to retake) / export PASS 1 `map.retakeHs` → PASS 1C misc | 3188 · 3224 / 3234 · 3241 / 12064 / 13867 |
| **Build 124:** `getTempSuffixFor` (loto-web's release media first) / `takeNewSourceDefaults` (returns a swap) · `deviceSwapNote` / `clearMarksOf` / `settleCustomSource(src, photoMap, slot)` · `settlePendingCustomSources(list, photoMap)` / `handleEnergySourceChange` (ends a custom session) / `saveAndNew` (redraws after a save-time commit) | 1428 / 3180 · 3210 / 9603 / 7963 / 8589 / 12149 |
| **Build 123:** `typedOf` · `hookTyped` (the test hook's typed text) · `askChoice` (`needsCheck`) / `drainTakingSource` · `settleSourceEnergy` (the drain rule, every path) · `takeNewSourceDefaults` · `waterSpecificCode` (the code and Device rule: the picker, the custom box, a link) · `settleCustomSource` · `settlePendingCustomSources` (`_customFrom`) · `noteClause` · `undoDrainCode` · `nonValveDevice` · `releaseHeldNote` · `sourceTakesDrainLocation` · `updateDrainWhere` / `changeLaterAutoNotes` / `holdsArcFlashPhoto` · `arcFlashAskedFor(type, template)` / `askXfmrOtherSources` (OK waits for a tick) / `showDuplicateDialog` · `executeDuplicate` (skips `equip_arcflash`) | 2147 / 3137 · 3146 · 3174 · 7941 / 4242 / 3954 / 4215 / 12890 |
| **Build 193:** `readListFileSheets` / `firstSheetRowsWithText` · `ROOM_HEAD` / `roomTableOf` / `roomListFromSheets` · `importRoomList` (← `importBuildingListFile`) · `loadRoomLists` / `roomListsTx` / `storeRoomList` / `putBackEarlierRoomList` · `roomsFor` / `roomOnlyKey` · `roomListInput` / `roomMatches` / `pickRoomMatch` / `hideRoomList` · `roomAsListed` (← `#equipRoom` change, `performSaveAndNew`) · `paintDeviceRoomRooms` / `deviceRoomRoomsKey` · `paintBuildingListSettings` / `removeBuildingListForSettingsFacility` / `putBackEarlierBuildingList` (rooms) · T562–T566 | 12568 / 12576 · 12874 · 12901 · 12942 · 12783 · 12820 · 12990 · 13029 · 13065 · 13084 |
| **Build 195:** `linkUnitCount` / `linkUnitWord` / `unitDeviceIdOf` · `applyLink` (`link-unit`, `unitNo` / `allUnits`, `prevUnit`) · `settleLinkedValve` (numeric `linkedTo.valve`) · `LINK_VALVE_SUFFIX_RE` (… — valve N) · `takeLinkedExistingTag` (a numbered side) |
| **Build 194:** `readPlateText` (RISE label then °C on one line; the rounded tap table within a quarter step) |
| **Build 192:** `deviceRoomTidy` / `settleDeviceRoomTexts` (← `commitDeviceRoom`, `performSaveAndNew`) · `knownRoomPlaces` / `deviceRoomElsewhere` / `deviceRoomHintHtml` / `useDeviceRoomBuilding` · `roomKeyOf` (`ROOM_WORD_RE`, `buildingKeyOf`) · `linkOffered` (menu, `showLinkDialog`, `showLinkSourcePicker`, `applyLink`) · `sourcePhotoMoveKind` / `sourcePhotoMoveBlocked` / `moveSourcePhotoToMisc` · `linkedRowPhotoToMisc` / `askLinkedRowPhoto` (← `handlePhoto`) / `linkedRowNote` · `applyLink`'s `link-own-photo` | 4747 / 4785 · 4803 / 4839 / 4851 / 4863 · 4733 · 16254 · 16266 / 16292 · 16312 / 16320 / 16336 · 16583 |
| **Build 191:** `openDrawingLeft` (What's left) · `drawingSurveyed` / `drawingCheckIssues` / `drawingSurveyedText` · `drawingBuildingsOf` · `drawingPlaceFor` · `startDrawingUnit` / `_drawingStart` / `takeDrawingStart` (→ `maybePickFromDrawings`) · `drawingXrefOf` · `drawingLinkedUnits` / `offerDrawingNext` (← `performSaveAndNew`) · `drawingOfficeRows` / `drawingOfficeWorkbook` / `DRAWING_OFFICE_COLS` (the export, `files.drawingChecks`) · Settings `#settingsDrawingsLeft` · the export's office block | 13549 · 13451 / 13464 / 13478 · 13486 · 13494 · 13507 / 13539 · 12898 · 13613 / 13629 · 13657 / 13679 / 13653 · 1011 · 20244 / 23036 |
| **Build 190:** `DRAWING_COLS` · `drawingTableOf` / `readWorkbookSheets` · `drawingRegisterFromSheets` / `loadDrawingRegisters` · `drawingRegsTx` (→ `claimedMetadataTx`) · `storeDrawingRegisters` · `importDrawingRegisterSheets` · `putBackEarlierDrawingRegister` · `paintDrawingRegisterSettings` / `drawingShowText` · `drawingDevice` · `drawingMatches` · `drawingTagsMatched` / `drawingCardLines` · `drawingWarningsOf` · `drawingPrefillFor` · `drawingCheckOfForm` · `dropStaleDrawingCheck` / `pickFromDrawings` · `drawingCardDialog` · `checkUnitAgainstDrawings` · `fillFromDrawingsWhereMissing` · `maybePickFromDrawings` · `drawingIdInput` / `paintDrawingBanner` · `xfmrPhotoListWarnings` · `checkDrawingWarning` · `reopenDrawingCard` / hooks: `askXfmrFeed` (`prefill`) · `askPrimaryFeedForTemplate` · `askAtsFeeds` · `collectSaveNotices` · `answersAsSaved` / T549–T552 | 12665 · 12683 / 12715 · 12734 / 12611 · 12626 · 13256 · 13269 · 13309 · 13237 / 12767 · 12781 · 12799 · 12821 / 12834 · 12853 · 12878 · 12911 · 12920 / 12935 · 12986 · 13062 · 13120 · 13134 · 13148 / 13169 · 13188 · 13197 · 13211 / 6008 · 6171 · 7529 · 19620 · 7326 / 21483 |
| **Build 189:** `ios/App/App/Info.plist` `UIApplicationSceneManifest` / `AppDelegate.swift` `SceneDelegate` (`scene(_:willConnectTo:options:)` keeps a launch URL or activity · `sceneDidBecomeActive` hands it over · `scene(_:openURLContexts:)` · `scene(_:continue:)` · `openURLs` → `ApplicationDelegateProxy`) | Info.plist 29 / AppDelegate.swift 71 · 77 · 82 · 91 · 95 · 99 |
| **Build 188:** `anyDialogOpen(exceptId)` · `promptValveMarkAfterPhoto` (the photo list left out) / `xfmrPhotoItems` (`markable`, `marked`) · `paintXfmrPhotoList` (Mark, "not marked") · `xfmrPhotoMark` | 15991 · 16000 / 6220 · 6271 · 6330 |
| **Build 187:** `breakerStartsOnPanel` (from `handleDeviceTypeChange`, after the Device is set; focuses `src_locid_<n>`) | 14467 · 14435 |
| **Build 186:** `FEEDER_DEFAULT_OFF` · `feederDefaultOff` · `feederPromptOn` · `setFeederPrefForFacility` (`loto_feeder_prefs`) · `feederAskedOnForm` / the gates in `promptDriveFeeder` · `offerTemplateDrives` · `drivesToAskAtSave` · `collectIncompleteFields` ("Feeder for") · `feederGroupBlock` · `summaryLinkChips` / `vfdUnitDevice` (in `applyTemplate`) / Settings `#settingsFeeder` (in `showSettings`, `onHospitalSelectChange`, `savePhotoSettings`) / T545 | 3841 · 3843 / 5573 · 11257 · 18899 · 5799 · 5835 / 11063 / 985 / 21109 (tests) |
| **Build 184:** `PRIMARY_FEED_RE` · `isPrimaryFeedRow` / `plainPrimaryFeedRow` (Duplicate) / `askXfmrFeed` (`disconnect`, `voltages`) / `maybeAskTransformer` (the photo list) · `templatePrimaryRow` · `askPrimaryFeedForTemplate` (from `applyTemplate`) · `addPrimaryFeed` · `prefillXfmrVoltage` · `xfmrPrefilled` / `xfmrPhotoItems` · `openXfmrPhotoList` · `openCameraInto` / `plateSlant` · `readPlateText` · `combinePlateReads` · `plateReviewRows` · `askPlateReview` · `applyPlateValues` · `plateRecognizer` · `rotatedJpeg` · `readDataPlate` · `readDataPlatePhoto` / `xfmrQuestionsHtml` (Primary feed, Photos, Read the data plate) / `handlePhoto` (the read after its own camera's photo) · `executeDuplicate` / `TextRecognition` blocks `w`, `tlx`…`try` (`AppDelegate.swift`) · T538–T543 in `tests/photo-regression.js`, fixture `tests/contract/plate-ocr-2026-12-14.json` | 5658 · 5659 / 5890 / 5952 / 6052 · 6087 · 6111 · 6125 · 6158 · 6165 / 6178 · 6203 · 6252 / 6328 · 6372 · 6472 · 6490 · 6510 · 6551 · 6569 · 6582 · 6606 · 6621 / 7029 / 18223 · 19962 / — · 20750–21003 |
| **Build 183:** `SHEET_ROW_FIELDS` · `syncSheetRow` · `sheetFeedRow` · `unitFeedVoltage` / `GENERATOR_SHEET` · `FIRE_PUMP_SHEET` · `JOCKEY_SHEET` · `MINI_SPLIT_SHEET` · `COND_UNIT_SHEET` · `CHW_PUMP_SHEET` · `TOWER_SHEET` · `maybeAskTowerDrivesTogether` · `BOILER_SHEET` · `FEEDWATER_SHEET` · `DA_TANK_SHEET` · `PLATE_HX_SHEET` · `GROUP1_SHEETS` · `syncAnswerRows` · `group1SheetFor` / `group1TieWant` / `group1ChangeLaterNotes` / `group1QuestionParts` / `applyDriveAnswer` / `prefillChillerPumps` / `pickUnitSheetMulti` (`ui.multi`) / `ownUnitNoun` · `offerOwnPumps` · `startOwnPump` / `maybeAskUnitSheet` (the re-sync) · `afterTypeVoltage` (the generator) / `isAutoElectricalRow` (skips `_sheetRow`) · `promptDrivesTogether(n, opts)` / `genThroughSheet` · T527–T537 in `tests/photo-regression.js` | 7574 · 7580 · 7600 · 7604 / 7630 · 7683 · 7713 · 7736 · 7755 · 7782 · 7817 · 7857 · 7871 · 7900 · 7926 · 7955 · 7981 · 7995 · 8043 / 7083 / 6114 / 6491 / 6931 / 7298 / 7218 / 8104 · 8115 · 8141 / 8049 · 8208 / 10636 · 10649 / 20284 · 20317–20632 |
| **Build 182:** `_qpPicked` · `_qpSettled` · `qpPickedFields` · `qpAnswered` · `qpSettleAll` · `qpInherit` / `closeQuickPickRow` · `paintQuickPickRow` (the fold test) · the change listener in `attachQuickPicks` / `qpInherit` in `splitSource` · `applyCopySource` · `duplicateSource` / `qpSettleAll` in `editSaved` · `executeDuplicate` · `loadAll` · T505 (`__qpFoldAll`) · T526 in `tests/photo-regression.js` | 11888 · 11889 · 11890 · 11895 · 11899 · 11903 / 11918 · 11927 · 11781 / 12808 · 13362 · 13418 / 18502 · 18646 · 22009 · 19082 · 20188 |
| **Build 181:** `HOT_VERIFICATION_EQUIP` · `alwaysHot` in `getFilteredVerifications` (C3) / `MAGNITUDE_MEDIA` (CW, GHW, GCHW, ERW, GEO; FW / COND `fOpt: 'boiler'`) · `MAGNITUDE_NAMES` · `magnitudeMediumOf` · `magnitudeTempOptional` · `typedMagnitudeOf` · `magnitudeTempEmptied` (C14) / `magnitude_taken_answers` in `tests/contract/make_lotoweb_rules.py` · T524 · T525 in `tests/photo-regression.js` | 1850 · 1920 / 1602 · 1633 · 1648 · 1659 · 1684 · 4537 / — · 20083 · 20109 |
| **Build 179:** `TEMPLATE_AUTO_SOURCES` (the defaults, Refrigerator, Heat Exchanger - CHW/Glycol) / `CHEMICAL_VERIF_CHIPS` · `chemicalVerifChips` · `pickChemicalVerif` / `SOURCE_EXTRA_VERIFICATIONS` / `ARC_FLASH_TEMPLATES` · `arcFlashAskedFor` / `showVoltageDialog` · `applyVoltageChoice` · `cancelVoltageDialog` / `EQUIPMENT_TEMPLATE_SOURCE_EXCLUDE` / `applyTemplate` / `TEMPLATE_TYPE_VOLTAGE_PROMPT` · `EQUIPMENT_ELECTRICAL_DEVICE` · `typeRowsFor` / `afterTemplateVoltage` · `dialogShowing` · `offerTemplateDrives` / `TEMPLATE_QUICK_ADD` · T518 · T519 · T520 · T521 · T522 · T523 in `tests/photo-regression.js` | 10025 / 2100 · 2102 · 2107 / 2179 / 5553 · 5561 / 7526 · 7563 · 7612 / 7642 / 9476 / 9599 · 9604 · 9608 / 9779 · 9793 · 9796 / 11964 · 19840 · 19889 · 19921 · 19955 · 20011 · 20029 |
| **Build 178:** `HHW_SYSTEM` · `HHW_SYSTEM_ROWS` / `HHW_PUMP_TYPE` · `hhwPumpAnswered` / `HX_PUMPS` · `hxPumpList` / `unitTieWant` · `syncAppTiedTo` · `setUnitNames` · `UNIT_TIE_KEYS` / `openUnitSheet` · `paintUnitSheet` · `finishUnitSheet` / `CHILLER_SHEET` · `HHW_PUMP_SHEET` · `HX_SHEET` · `SYSTEM_SHEET` · `openSystemSheet` / `convertToHhwSystem` / `noteSystemHx` · `refreshSystemName` · `systemRowTag` / `maybeAskUnitSheet` (from `afterTemplateVoltage`) / `ownPumpsOf` · `offerOwnPumps` · `startOwnPump` · `stillToCaptureHtml` / the unit's box (`k.hhwPump`, `k.hxSteam`) / the change-later note (`hhwIsolationNote`) / the count prompt's `min` / the incomplete list's Pump tag / the card's Pump tag label · row tag / `updateSource` → `refreshSystemName` / `hhwUnit` · T513 · T514 · T515 · T516 · T517 in `tests/photo-regression.js` | 3401 · 3402 / 6789 · 6795 / 6811 · 6813 / 6828 · 6850 · 6873 · 6881 / 6903 · 6932 · 7001 / 7021 · 7057 · 7088 · 7126 · 7177 / 7191 / 7242 · 7252 · 7266 / 7284 / 7304 · 7330 · 7349 · 7390 / 6222 · 6231 / 5986 / 9706 / 17047 / 11206 · 6658 / 11971 / 19514 · 19538 · 19598 · 19669 · 19714 · 19764 |
| **Build 177:** `CHILLER_DRIVE_WORDS` · `CHILLER_COOLING` · `CHILLER_PUMPS` · `CHILLER_DRIVE_NOTE` / `chillerPumpList` · `chillerElectricalRow` / `applyChillerDrive` / `applyChillerCooling` / `askChillerSheet` (`CHILLER_SHEET` since 178) / the unit's box (`buildUnitQuestionsHtml`, `k.chiller`) / `changeLaterAutoNotes` (the drive note) / `collectSaveNotices` (the three chiller notices) / `performSaveAndNew` → `offerOwnPumps` / `renderSavedPanel` (Still to capture) / `chillerThroughSheet` · T508 · T509 · T510 · T511 · T512 in `tests/photo-regression.js` | 6703 · 6704 · 6705 · 6706 / 6720 · 6730 / 6738 / 6759 / 7054 / 6211 / 5984 / 17106 / 17340 / 17793 / 19267 · 19287 · 19345 · 19414 · 19441 · 19480 |
| **Build 176:** `.src-cols` (the two columns, container `srccard`) / `tapSimpleVerif` · `pickVerifFromList` / the Gauge / Drain / or None line (`useSimple` in `buildSourceCard`) / the "Same photo" box (`dupBlock`) / the Valve State buttons (`#src_valvestate_<i>`) / `QP_WATER_WORDS` · `qpShortLabel` · `qpChipLabels` · `qpFieldName` · `_qpOpen` · `openQuickPickRow` · `closeQuickPickRow` · `paintQuickPickRow` (the fold) / `qtyMax` · `stepQuantity` / `withRowsOpen` · T505 · T506 · T507 in `tests/photo-regression.js` | 431 / 2046 · 2062 / 10481 / 10335 / 10537 / 10809 · 10811 · 10825 · 10834 · 10844 · 10850 · 10860 · 10868 / 11160 · 11161 / 9340 · 19054 · 19140 · 19197 |
| **Build 175:** `DATA.templates` / `EQUIPMENT_TEMPLATE_MAP` / `EQUIPMENT_TEMPLATE_LABELS` (Air Handler) / `RETIRED_TEMPLATES` · `isKnownTemplate` / `keepTemplateOption` / T504 in `tests/photo-regression.js` | 1418 / 6717 / 3341 / 6874 · 6876 / 6884 / 18936 |
| **Build 174:** `tiedToNameGroup` (the boxes, + Add another, the datalist) / `handleTiedToChange` · `TIED_NAME_SEP` · `splitTiedNames` · `tiedToNameValue` · `setTiedToNames` · `addTiedToName` · `removeTiedToName` · `refreshTiedToSuggestions` / the sheet's Tied to cell (`metaLabels`, unchanged) / T503 in `tests/photo-regression.js` | 666 / 9382 · 9404 · 9405 · 9413 · 9418 · 9426 · 9440 · 9448 / 18958 / 18774 |
| **Build 173:** `DRAIN_DEFAULT_OFF` · `drainPromptOn` · `setDrainPrefForFacility` (`loto_drain_prefs`) / `sourceTakesDrainLocation` (the water family's question per facility) / Settings `#settingsDrain` (in `showSettings`, `onHospitalSelectChange`, `savePhotoSettings`) / T502 | 3625 / 3626 / 3633 / 3856 / 931 |
| **Build 172:** `BIOHAZARD_INFO` (`"AII/TB"`'s second CAUTION, reworded to loto-web's live text) / T443 (the new wording) · T290 (`bioCautions`, all 8 CAUTIONs against `FAN_PROCEDURE_TEXT`) in `tests/photo-regression.js` | 5903 / 17142 · 12148 |
| **Build 171:** `VFD - Breaker w/Padlock` in `DATA.deviceTypes` / `ELECTRICAL_DEVICES`, VFD's list (the alias) / `isPadlockBreakerDrive` · `driveOwnIsolationNoun` / `askDriveIsolates` / `driveIsolatesBlock` / `changeLaterAutoNotes` (the Can't tell note) / `sourceTakesLabelWait` / `collectIncompleteFields` ("Drive breaker answer") / `askBeforeSave` | 1682 / 4864 · 4865 / 5285 / 5357 / 5820 / 11132 / 15858 / 16061 |
| **Build 170:** the two Devices in `DATA.deviceTypes` / `ELECTRICAL_DEVICES`; `DEVICE_VERIFICATION_MAP` (the new code; the upstream alias after the literal) / `UPSTREAM_DRIVE_DEVICES` · `upstreamDriveKind` · `isUpstreamDriveDevice` · `driveTakesFeeder` · `isDriveRow` / `feederGroupBlock` / `syncKindSections` (`data-drive`) / `sourceTakesLabelWait` / `handleDeviceTypeChange` · `upstreamFeederAsked` · `leftoverFeedersOf` · `offerUpstreamFeederRemoval` / `removeSource` · `dropSourceRows` | 1678 / 4850 · 4851 · 4857 · 4858 / 5520 / 5616 / 11123 / 11607 · 11638 · 11639 · 11648 / 11854 · 11858 |
| **Build 122:** `isDriveRow` · `unitDrives` · `driveAnswerPosition` · `askDriveIsolates` · `recordDrive` · `promptDriveFeeder` (from `handleDeviceTypeChange`) · `addFeederFromCard` · `driveIsolatesBlock` / `ARC_FLASH_TYPES` · `syncArcFlashSlot` · `setArcFlashNone` · `arcFlashSheetValue` / `xfmrAltSheetText` · `xfmrNameplateText` · `xfmrStoredText` · `askXfmrFeed` · `addSecondaryMain` · `askXfmrOtherSources` · `maybeAskTransformer` (from `afterTemplateVoltage`) · `xfmrQuestionsHtml` / `releasePromptOn` · `RELEASE_POINT` · `drainCodeFollowsDrain` · `sourceTakesDrainLocation` · `drainsToSheetText` · `updateDrainTo` / `askBeforeSave` (from `saveAndNew`) / review: `isFeederRow` · `feederNamesTag` · `feederBreakerKey` · `orphanFeederRows` · `setDriveUnitTag` · `driveName` · `isUnitBreakerRow` (from `executeDuplicate`) · `sourceLocationForExport` (sheet, CSV, entries.json) · `getFacilityPrefs` (cached) · second review: `sourceRoleOf` · `clearSourceRole` · `clearSourceRoleAt` · `sourceRoleBlock` (the card) · `feederParenText` · third review: `isDriveDeviceRow` · `roleLive` · `SOURCE_ROLES` · `setDriveUnitTag` (list form) · whole review: `isDriveDevice` · `isDcBusRow` · `feederByText` · `liveRoleOf` · `addFeederLink` · `syncFeederTags` (from `renderSources`, `updateSource` deviceId) · `pruneFeederLinks` · `roleClearable` · loto-web's review: `feedersCoverDrives` · `drivesShareATag` · `VACUUM_EXHAUST_RE` · link review: `commitSourceLocation` (the Location boxes' change) · `renameDriveUnitTag` · `releaseHeldOnly` · fifth review: `linkCurrentTag` · `syncFeederTags(list, { prune })` · `releaseHeldNote` · loto-web's 2026-10-25 changes: `isVacuumExhaust` · `tagKey` / `pySpaces` (`PY_SPACE_RUN`) | 3370 / 3698 / 3745 / 3039 / 11747 / 3419 |
| **Build 121:** `sourceTakesLabelWait` · `formTakesLabelWait` / `labelWaitBlock` (the card) · `updateLabelMinutes` · `setLabelWaitNone` · `updateDcBusV` / `addLabelPhoto` (→ `handleMiscPhoto`, `misc.labelFor`) · `labelPhotoIndexOf` · `miscCaption` / `labelWaitCellText` · `dcBusCellText` · `labelWaitForJson` / export PASS 1 `map.labelHs` | 6887 / 6985 / 6975 / 6920 / 10468 |
| **Build 120:** `facilityPrefOn` · `setFacilityPref` (the per-facility setting both questions use) / `DAMPER_TYPES` · `damperPromptOn` · `damperAskedOnForm` · `isDamperRow` / `springReturnBlock` · `updateSpringReturn` · `sourceLocationChoices` / `changeLaterAutoNotes` (the Can't tell note) / `unitSheetCells` (U7) | 6818 / 6842 / 6860 / 3106 / 3134 |
| **Build 119:** `EXISTING_TAG_DEFAULT_ON` · `existingTagPromptOn` / `existingTagBlock` (the card) · `updateExistingTag` · `setExistingTagNone` / `existingTagCellText` · `existingTagsForJson` · `existingTagAppliesToEntry` / `collectIncompleteFields` (the tag gaps) | 6762 / 6853 / 6799 · 6808 / 10257 |
| **Build 117:** `EQUIPMENT_TEMPLATE_MAP['Overhead Door']` / `TEMPLATE_AUTO_SOURCES['Overhead Door']` | 2976 / 5261 |
| **Build 116:** `EQUIPMENT_TEMPLATE_MAP['DA Tank']` / `TEMPLATE_AUTO_SOURCES['DA Tank']` (the Heat Exchanger - Steam rows) | 2906 / 5025 |
| **Build 115:** `TEMPLATE_AUTO_SOURCES['Dental Air Compressor']` (the dryer rows) | 5111 |
| **Build 114:** `askVacuumRecord` (the question + the one pump's valve) / `VACUUM_COVER_CHOICES` (Dental) | 2698 / 2669 |
| **Build 113:** `afterTemplateVoltage` / `restoreTemplateSelect` (shared by `cancelTemplateChange` and the vacuum list pick) / `countCopyOf` · `countMayRemove` / `nameHasWord` / `placeKey` (one room rule) | 4843 / 4580 / 4932 · 4946 / 5342 / 3906 |
| **Build 112:** `VACUUM_COVER_CHOICES` · `askVacuumCover` · `onTemplateSelectChange` (the template list's own change) / `maybeAskVacuumExhaust` / `matchAutoKineticRows` (from `applyElectricalCountChoice`) / `collectSaveNotices` · `showIncompleteWarning(missing, notices)` | 2669 · 2681 · 2693 / 2715 / 4916 / 9349 · 9363 |
| **Build 111:** `EQUIPMENT_PROMPT_FOR_TEMPLATE` · `EQUIPMENT_TEMPLATE_LABELS` (Vacuum Pump, Transformer) / `CUSTOM_EQUIP_KEYWORD_TEMPLATE` (loto-web's name words) / `TYPES_WITH_ELECTRICAL_FEED` · `TEMPLATES_WITHOUT_ELECTRICAL_FEED` (Compressed Air Tank) | 2573 · 2600 / 5172 / 9145 · 9155 |
| **Build 109 — review fixes:** `pickTemplate` (an app-made template pick records the form's template first) / `rememberTemplateBefore` · `cancelTemplateChange` / `isIsoDay` (2000 on) · `settleSurveyDate` / `firstExportStamp` · `changedSinceExport` | 4336 / 4324 · 4424 / 10040 · 10092 / 10060 · 10072 |
| **Build 109:** `appListsSnapshot` / `isValveDevice` · `sourceTakesValveState` / `askSurveyDate` / `selectKeepingValue` / `rememberTemplateBefore` · `cancelTemplateChange` / `buildSourceCard` · `refreshSourceDependents` · `updateSourceCustomField` / `inOutSplitNames` · `splitSource` / `showReusePhotoPicker(slot, {forDuplicate})` · `dupOwnerLabel` · `reusePhotoInto` / `readJpegExifTime` · `captureTimeOf` · `buildExifApp1` · `jpegWithExif` / `photoSizeLimit` · `renderCapture` / `getPhotoSettings` (`PHOTO_DEFAULT_MOVE_FLAG`) / `emptySlotsWithUnattachedShots` / `discardForm` · `updateDiscardButton` / `getEntryDate` · `entryEverExported` · `changedSinceExport` · `handleSurveyDateChange` / `unexportedSelection` · `openNewUnitDay` / `scanPlugins` · `scanTextToField` | 1243 / 1737 · 1742 / 1983 / 2845 / 4329 · 4418 / 5277 · 5551 · 5837 / 5670 · 5675 / 6383 · 6423 · 6445 / 8364 · 8424 · 8439 · 8472 / 8497 · 8502 / 904 / 8692 / 9144 · 9159 / 10028 · 10042 · 10047 · 10073 / 10186 · 10195 / 13625 · 13643 |
| **Build 108:** `keepTemplateOption` (a saved template stays selectable on Edit / Duplicate / launch restore) / `CUSTOM_EQUIP_KEYWORD_TEMPLATE` (`unless`) / `handleCustomEquipTypeChange` / `TEMPLATE_ELECTRICAL_COUNT_PROMPT` · `promptForElectricalCount` | 2718 / 4892 / 4902 / 4517 · 4525 |
| **Build 107:** `kineticDefaultLocation` / `TYPES_WITH_ELECTRICAL_FEED` · `expectsElectricalSource` | 5376 / 8426 · 8438 |
| **Build 104:** `photoSlotTaken` (a slot holds a stored photo — the Main Photo; each source's through `sourcePhotoTaken`) / `collectIncompleteFields` (the Main Photo) | 1544 / 8310 |
| **Build 102:** `sourceExpectsPhoto` · `sourcePhotoTaken` (one photo rule: the source card + the Save & New prompt) / `collectIncompleteFields` / `scanLinesTopDown` · `pickLocationIdFromScan` · `scanTextToField(id, pick)` (asks before replacing a typed value) / `backupForgetDevice` ("Clear all data" stops the backup) | 1536 · 1548 / 8310 / 12730 · 12741 · 12759 / 12102 |
| **Build 102 — write-once:** `BACKUP_WIP_EVERY` / `backupSnapshotName` (a day file's snapshot name) / the snapshot marks + sends in `drainBackup` / an export's own name in `sendExportToSharePoint` / `testBackup`'s own name / the API: `api/upload/index.js` (409 → compare), `api/upload-session/index.js`, `graphFailure` (409) in `api/shared/graph.js` | 11844 / 12092 / 12141 / 12285 / 12456 |
| **Build 97:** `wipSlotTx` (claim checked in the transaction) / `backfillMarksShape` / `markTabBusy` / `beatTabBusy` / `clearOwnTabBusy` / `showToast` | 10643 / 6275 / 2195 / 2209 / 2164 / 12549 |
| **Build 96 — deletes as events:** `resetTombstoneMemory` / `tombstoneEvents` / `getTombstones` / `getRestores` / `clearTombstones` / `absorbTombstoneMirror` | 10819 / 10847 / 10854 / 10860 / 10914 / 10846 |
| **Build 96 — launch + tabs:** `settleWipSlots` / `emptyWipSlot` / `pauseLegacyTabs` / `loadAll` | 10649 / 10661 / 2235 / 11366 |
| **Build 95 — unit in progress + warnings:** `WIP_SUPERSEDED_KEY` · `noteWipWritten` / `autoSaveCurrent` / `loadAll` (WIP section: `mayWrite`, `superseded`) / `showStickyBanner` / `paintBottomAlert` | 10677 · 10688 / 10753 / 11512 / 11039 / 10562 |
| **Build 95 — rows + marks:** `formHoldsEntry` (the edited ROW) / `closeFormIfRemoving` / `marksFit` · `marksShapeOf` · `fittingMarks` · `MARKS_CLEARED_NOTE` / `reconcileSourceMarks(i, quiet)` / `sourceMarksForExport` / `saveValveMarks` (records `marksFor`) | 8813 / 8823 / 6262 · 6268 · 6291 · 6294 / 6299 / 6312 / 6587 |
| **Build 95 — escape by default:** `RawHtml` · `raw` · `htmlValue` · `html` · `jsArg` | 1861 · 1862 · 1863 · 1869 · 1874 |

---

## 12. Ingestion side — status

The 5-step field-app integration plan is complete and the loto-web ingester is
live. What's done vs. outstanding:

1. ✅ **ZIP unpacker + endpoint** — `POST /api/import/from-field-collector` in `loto-web/app/routers/import_data.py`, deployed 2026-07-13. Reuses loto-web's existing photo-binding path (`_import_photo_for_equipment` / `_build_ref_map`) rather than reinventing.
2. ✅ **`entries.json` + `manifest.json`** are the structured surfaces the ingester reads (Steps 3 + 5).
3. ✅ **Dedup key** — `loto_id` = `lotoId` or `field-<16 hex>` (Steps 1a/1c).
4. ✅ **Facility** — `hospitalCode` → `Hospital.key` (Step 2).
5. ✅ **Atlanta `Hospital` rows exist** and Atlanta imports. As of 2026-08-21, after the cross-date fix (§10): sources 269 → 652, photos 198 → 637, 0 duplicate source slots, Marion unchanged.
   - ⏳ Still unbound: `condensate return unit` and `chiller 2` — genuinely ambiguous (3 inventory rows each share the name), which is exactly the case the date guard protects. These need a human or an inventory correction; do not guess them.
   - ⏳ The reconstructed 06/18 sheet (`Information_Sheet_061826.xlsx`, built from the paper forms + Lumix photos) is ready but not yet placed on SharePoint — see `atlanta-main-campus-june-reconstruction` in project memory for the swap steps and the 15 Lumix frames that were deleted from SharePoint and are held locally.
6. ⏳ **Field-app "Send to loto-web" UX** — currently a manual share-sheet / browser upload of the ZIP to the endpoint (§10 auth option 1). A one-tap `saveOrShare` target is a future nicety, not required for the loop to function.

---

## 13. Related tooling outside this repo

The 2026 photo-corruption recovery produced tooling that lives beside the repo, not in it
(it holds facility data, and the repo is public — §3):

- **`~/Desktop/Claude Apps/LOTO Photo Recovery Center/`** — the working hub. `START_HERE.html`
  links everything: survivor-review sheets (Bath / iPad / phone) for deciding which unit a
  cross-linked photo really shows, with verified reference photos, dates and Information
  Sheet links per candidate; `MAINCAMPUS_LUMIX_MATCH.html` for matching the June Lumix roll
  to Main Campus units; needed-photo field lists; and the reconstructed
  `Information_Sheet_061826.xlsx` in field-app layout (§10).
- **`~/Desktop/Claude Apps/LOTO Information Sheet App/photo-recovery/`** — the generators
  (`recover.py`, `build_survivor_review.py`, `bath_scan_and_review.py`,
  `build_needed_photos.py`, `build_lumix_match.py`, `photo_geotags.py`) and local copies of
  the export snapshots, the Bath SharePoint data and the Lumix roll they read. It also holds
  15 Lumix frames that were deleted from SharePoint after being copied here.
- **`~/Desktop/Claude Apps/LOTO Information Sheet App/doc-tools/`** — generators for the
  Word auto-population / mapping reference (what every template, equipment type and list
  fills in, what does NOT auto-populate, known quirks). The July 2026 originals are
  `extract.js` + `gen_doc.js` (+ `loto_maps.json`); the maintained series is
  `mapping-reference-b176/`, `-b179/`, `-b181/`, each with a README giving its recipe.
  The tables regenerate from the app's code; the rules text has to be re-checked by hand
  against each new build.

One fact from that work matters to anyone matching photos to paper records: **the numbers
handwritten on the Main Campus paper forms are Panasonic Lumix frame numbers** —
`0001–0109 = P101xxxx` (camera clock unset), `4043–4278 = P617xxxx`, `4279–4356 = P618xxxx`,
so form "4335" is `P6184335.JPG`.

**loto-web's field review (since 2026-10-26).**
- **What it does:** `scripts/field_export_review.py` in loto-web takes a field export (the ZIP, the unzipped folder, or one
  Information Sheet) and runs it the way the office would, on a throwaway database:
  - the pull, with the campus inventory or one made up from the sheet;
  - the photos linked by name;
  - `_generate_core` for each unit;
  - the pre-QC validator.
- **Options:** `--live` runs the server's `app/` and `data/`, copied through Kudu (it needs a signed-in `az`).
  `--switch name=1` sets a site switch the model leaves off.
- **Its `review.md`:** for each unit, what the pull stored, what `entries.json` recorded beyond the sheet, Sections 1–4
  read back, and the pre-QC findings. Since 2026-10-27 it opens with the recorded sources the sheet couldn't carry.
- **Why it exists:** it was built for same-day checks during the 2026-10-27 Atlanta mobilization. It never opens the
  production database.

---

*This document is a living reference. When behavior changes materially — new equipment type patterns, new export formats, new iOS plugin, changes to the JSON schema — update the relevant section and the top-of-file date.*
