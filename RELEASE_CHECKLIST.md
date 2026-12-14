# Release gates — 2.0
Development preview is NOT a Play release. Checkboxes remain open until evidence exists.

## Phase 1: playable web vertical slice
- [ ] Initialize Vite + TypeScript, modular engine and UI, scripts for typecheck/test/build.
- [ ] Functional matching, solvable stages, timer, combo, items, win/loss, restart, menu and settings; no fake buttons.
- [ ] Touch responsive and fast; 360–430 CSS pixel portrait widths and larger layouts; avoid accidental page scrolling and double taps.
- [ ] Unit tests for routing, timer, combo, shuffle, solvability, transitions, storage and ad state machine.
- [ ] GitHub Pages workflow deploys preview with no production dependencies or ads; owner manually enables Pages Actions if necessary.
- [ ] Document known limitations, actual test results and tuning assumptions; no claim of completion without evidence.

## Phase 2: polish and parity
- [ ] All 24 distinct coherent fruit assets, original/licensed art/audio and provenance.
- [ ] Modes, tutorial, 30-stage tuning, 4 locales, audio controls, persistent settings.
- [ ] Review original release source, exact scoring, boards, package ID, signing certificate and storage keys privately with owner; decide migration and ranking compatibility.
- [ ] Firebase emulator/staging only until explicitly approved; enforce auth, validated submissions, unique names, rate limits, privacy and offline retry.
- [ ] Manual Android-device testing for performance, accessibility, lifecycle and touch.

## Phase 3: Android and ads
- [ ] Verify original applicationId, Play App Signing and upload key, latest versionCode. Preserve identity and increment code. Keep signing material outside repo.
- [ ] Verify current Play target API/SDK requirements and supported Google Mobile Ads SDK version using official docs at implementation time.
- [ ] Integrate native ad bridge behind interface; use official test IDs/test devices during testing, no clicking live ads. Real IDs only in authorized release configuration.
- [ ] Read exact AdMob disapproval message and resolve each issue before requesting review. Do not assume rewrite resolves rejection.
- [ ] Confirm store listing, developer website and app-ads.txt publisher authorization, ownership verification and AdMob app readiness.
- [ ] Verify current policy requirements for intended audience, Families if applicable, regional privacy/UMP consent and privacy options; no ad request before allowed. Accurately declare target audience, data safety and privacy policy consistent with actual SDKs and data processing. Verify account/data deletion duties if applicable.
- [ ] Verify ads only at approved transitions, cap, opt-in reward, no accidental click placement, no duplicated ads, no blank screen, offline or no-fill graceful behavior, timer/audio restore and reward exactly once.
- [ ] Verify all third-party licenses and required notices, privacy policy links and actual in-app behavior.
- [ ] Internal test signed AAB, confirm existing install updates and data migration without loss; owner approves Play rollout and AdMob resubmission. No automated production upload or rollout.
- [ ] Monitor Play crashes/ANRs and AdMob policy status after rollout. Approval not guaranteed.

Official references to recheck at release: https://support.google.com/admob/ ; https://developers.google.com/admob/android/ ; https://support.google.com/googleplay/android-developer/ .
