# Agent instructions — Fruit Shisen Sho 2.0

Read GAME_DESIGN.md and RELEASE_CHECKLIST.md before implementation. This is a clean-room rewrite of the developer's existing fruit matching game, not a change to the live app.

## Non-negotiable rules
- Mobile-first Korean portrait game; support Korean, English, Japanese, Traditional Chinese from a shared locale catalog.
- Preserve Shisen Sho (orthogonal paths, maximum two bends, no occupied intermediate cells, outside border allowed). Never substitute a different matching game.
- Preserve the existing live application ID, signing setup and production Firebase data when eventually integrating Android. Values must be verified with the owner; never invent or publish them. Never deploy to live Firebase or Play Console automatically.
- Use TypeScript, Vite, a deterministic pure game engine, separate UI/audio/storage/ad/ranking adapters, and a configurable balance table. Prefer lightweight dependencies. Keep web builds playable without ad or Firebase credentials.
- All gameplay fruit graphics must use consistent original/licensed local assets, not OS emoji or remote hotlinks. Track asset provenance. Do not imply placeholder assets are final.
- No production ad requests in development, automated tests or GitHub Pages. Native ads only through a verified Android SDK bridge. Consent and child/age treatment must be decided based on actual audience and applicable policy, not arbitrary age gates. No forced rewarded ads.
- Never commit credentials, signing keys, service-account files, personal/player data or production secrets. Public repository. Treat Firebase client config as public but enforce security server-side. Never loosen production rules to fix a test.
- Do not modify existing repositories, reset rankings, add notices, switch package identity, or publish releases without owner approval.
- Make a working implementation, not only a plan. Run unit tests, typecheck and build; test real touch-sized viewport where possible. Report tests actually run and unresolved work.
- Use PRs with clear scope, screenshots when feasible and a change log. Keep main deployable. Avoid unrelated changes. If a legacy rule is unverified, record assumptions and make them configurable rather than claiming parity.
- GitHub Pages is a separate preview environment; configure relative asset paths and an automated build/deploy workflow. No real ads or production ranking writes there.
