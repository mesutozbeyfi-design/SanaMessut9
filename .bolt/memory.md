# Project memory

## Product intent & audience

- **Sanasto9** by Zehradgnozby Ux — vocabulary/word-learning app (Finnish "sanasto" = vocabulary list), Vite + React, running via Bolt/StackBlitz.
- App includes a game list, playable game sessions, a settings screen, signup/account creation, and an onboarding/repair flow.
- Backend: remote Supabase-like server + database for signup and data; server and anon key are hardcoded in app code (verified healthy).
- User communicates in Turkish; assistant responds in Turkish.
- User frequently transfers the project Bolt → GitHub → a new Bolt account, so cross-account portability is a core requirement.

## Brand personality & voice

- Not yet explicitly established; awaiting further design requests.
- User values non-breaking fixes ("değiştirmeden ve bozmadan") and clear root-cause explanations; also values avoiding wasted tokens on repeat debugging.

## Visual design & UX direction

- App shell: **top header bar** + **bottom navigation** on normal pages (game list, settings); both fully hidden during active game sessions for immersion, restored on completion/exit.
- Login screen has a **"Bağlantıyı test et" (test connection)** button; it now self-diagnoses mismatched server URL/key with an explicit message explaining the mismatch and the fix.
- A **repair (onarım) button** appears only when a service worker controls the page; its absence signals no worker control. `index.html` has a startup script for SW/cache cleanup.

## Decisions, constraints & rationale

- Stack: **Vite + React**, Tailwind CSS, Lucide React icons, JSX, `@/` path alias → `src/`. No additional UI packages (per `.bolt/prompt`).
- **Resolved root cause of "Failed to fetch":** `.env`-based server URL/key don't transfer with the project (not committed to GitHub), so bundles got `void 0`. Fix: values hardcoded in app code (public browser-safe anon key) across three files including image-generation flows.
- **Portability measures added:**
  1. Connection test distinguishes "wrong project key" from network failure, showing an actionable error message instead of generic "Failed to fetch".
  2. A transfer guide at the top of the project contains diagnosis, fix, and a **ready-to-paste message** for a new Bolt account to resolve the issue immediately without token waste.
  3. Guide warns that a new account usually means a new database project — user accounts and word data do **not** auto-transfer; the old project must stay alive to retain data.
- Builds verified after changes; no features altered during the fix. Hard refresh (Ctrl+Shift+R) may be needed after cache issues.

## Open questions & assumptions

- Full feature set beyond games, settings, signup unconfirmed; app UI language/locale unknown (Turkish-speaking user, Finnish-derived name).
- No explicit brand/design preferences yet — visual direction seed-stage.
- Service worker residue may still surface; repair button unverified in practice.
- Assumption: user will keep the transfer guide updated if server URL/key ever change; guide effectiveness on a fresh account untested.