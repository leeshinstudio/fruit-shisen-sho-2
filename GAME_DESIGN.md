# Fruit Shisen Sho 2.0 — Game design
Status: initial specification; exact legacy parameters must be reconciled against the existing release before migration.

## Goal
Rebuild the existing fast fruit Shisen Sho mobile game as a polished commercial title. Preserve rapid tapping, continuous matching, combo satisfaction, recognizable fruit tiles and stage progression. Target smooth responsive Android and mobile web gameplay. No unrelated game mechanics.

## Experience
- Portrait-first, one-handed comfortable layout, responsive safe areas, readable Korean typography; do not waste board space.
- Bright natural theme, premium dimensional mahjong-style tiles, clear visual separation, coherent fruit colors and subtle depth. Original/local art; no platform emoji. Animation should feel fast rather than block the next tap.
- Title screen: Challenge, Stage, Settings, Rankings, Notices. Back navigation returns to appropriate screen; no unexpected app exit. No new notice content without approval.
- Matching: select two identical tiles connected by a clear horizontal/vertical path with no more than two right-angle bends, including the empty outer border. Show actual path in gold, short burst and optional vibration. Invalid matches give subtle feedback. No input lock from decorative effects.
- Clear all fruit to advance. Generate pair-balanced boards with a verified solvable construction or validated solution; detect deadlock and provide mode-appropriate recovery. Never present unavoidable unsolvable stages. Obstacles cannot be traversed. Tests cover boundaries, bends, deadlocks, shuffle and selection.

## Challenge
- Continuous stage progression, countdown timer, fast combos with 2-second window; preserve combo across successful stage transitions subject to the actual combo timing rule; reset on run end. No artificial transition delay.
- Items: hint (clearly mark pair), shuffle (preserve counts/obstacles and guarantee valid move), +15 seconds; start with one time item.
- Legacy tuning reference: time bonus at combo 5/10/15 = +1/+2/+3 seconds; item milestones 10/20/30; target score around 20,000 at 100 combo. Exact repeating rules, scoring formula, stage time bonuses and any cap remain unverified. Implement via data-driven tuning with explicit testable provisional defaults, not as confirmed final values.
- Show available matching pairs / total remaining pairs; define available count as disjoint playable pairs to avoid misleading numerator and document algorithm.
- 10-second warning sound and timer emphasis; BGM default 50%, separate SFX/BGM controls, optional vibration. Pause safely when backgrounded or native ad displayed.
- Result: score, maximum combo, stage, retry, menu and rankings.

## Stage mode
- 30-stage initial design target; stage select and time attack, per-stage top 10 ranking, no usable items during a ranked run. Clear popup: next stage / ranking / close. No forced ads during stage.
- Prefer square boards. Same dimensions per four-stage group as a legacy reference, increase fruit types gradually; 7–8 fruit types/difficulty to be tuned (not literal type counts); introduce obstacles at stage 9, avoid diagonal obstacle pair pattern, reduce fruit variety at 9, tile size reduction starting 11. Exact board layouts and challenge-vs-stage difficulty offsets require source reconciliation. Avoid sudden difficulty spikes.
- Do not reset existing stage rankings. Separate test namespace and use explicit versioned migration/leaderboard compatibility decision if scoring changes.

## Tutorial
First challenge map, progressive tasks with instruction then play: five adjacent pair matches; five separated pair matches including outside border; three combos (precise target to confirm); use each item once (hint, shuffle, time). Ends when first stage is cleared. No ads during tutorial. Ensure all tasks can be completed.

## Assets
Initial fruit set: strawberry, lemon, cherry, peach, apple, orange cross-section, banana, blueberry, mango cross-section, pineapple, watermelon cross-section, melon, dragon fruit cross-section, pomegranate cross-section, mangosteen cross-section, pear, starfruit, avocado cross-section, grapes, apricot cross-section, kiwi cross-section, coconut cross-section, passionfruit cross-section, olive. Verify readability at minimum tile size and distinguish similar colors by silhouette.
Three BGM progression bands (1–10, 11–20, 21–30) plus game-over cue; use original/licensed audio and optional silence if unavailable. Audio starts only after user interaction. Asset manifest records source/license.

## Players and rankings
Offline/local-first; anonymous auth when enabled, no Google sign-in required. Existing behavior to preserve after validation: unique player name, one permitted change with warning, previously ranked names not reusable. Use server-side unique reservation and validated score submission; queue/retry offline failures; distinguish synced and local data. Never let client overwrite arbitrary leaderboard entries. No existing rankings erased.
Persist preferences, tutorial completion and progress via versioned storage; app update needs legacy migration validation. A new score model may require separate leaderboard season, only after owner approval.

## Monetization
Ad-supported, no banners, no paid IAP. Interstitial only at a natural break after results, not at app launch, tutorial, active play, or stage transition. Proposed initial cap: after 3 completed/restarted challenge runs AND minimum 180 seconds since last interstitial, configurable. Explicit opt-in rewarded ad for a disclosed optional benefit in a non-ranked context (exact reward to confirm). No competitive advantage in ranked stage runs. No automatic rewarded ads. Resume safely on failure or dismissal. Browser preview uses no-op ad adapter.
