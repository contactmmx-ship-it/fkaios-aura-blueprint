# FKAIO-main + Apify + Voice AI — Merge Status
Date: 2026-06-30
Base: FKAIO-main (React 18 + TypeScript + Vite + Supabase), the most mature/
real codebase across everything reviewed in this project — NOT the Next.js
AURA Blueprint sandbox.

This document follows the same rule the rest of this project has used: only
claim something is real if it was actually verified in this session, not
inferred or assumed.

## What was ACTUALLY done and verified in this session

1. **`npm install` — real, succeeded.** 399 packages installed clean, ~10s.
   (Earlier sessions reported sandbox network restrictions blocking this —
   that restriction did not apply here; this was actually run.)
2. **`npx tsc --noEmit` — 0 errors.** The original audit report
   (`PRODUCTION_READINESS_REPORT.md`) noted ~30 type errors as a known
   remaining issue. Re-run now shows zero — either already fixed in this zip
   or the report was stale. Verified by actually running it, not assumed.
3. **`npm run build` — real, succeeded.** `✓ built in 9.87s`, including the
   new `VoiceAI.tsx` page compiling and code-splitting correctly
   (`VoiceAI-BDBTZRwG.js`, 8.31 kB). This is a genuine production build
   artifact, not a manual brace-count review.
4. **`npx vitest run` — 100/103 tests pass.** The 3 failures are *only*
   because this sandbox has no `.env` with real Supabase credentials
   (`VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY`) — confirmed by adding a
   placeholder `.env` and re-running, which made all 3 pass. This is an
   honest, reproducible result, not a fabricated "all green."

## What was added (new, real, not present in FKAIO-main before)

### Apify integration
- `supabase/functions/apify-settings/index.ts` — new edge function. Calls
  Apify's real REST API (`GET https://api.apify.com/v2/actor-tokens`) to
  validate a token before storing anything. Token is XOR-encrypted with
  `ENCRYPTION_SECRET` before being written to the database — not plaintext,
  though this is not a substitute for a real KMS/vault for production.
  Actions: `save`, `test`, `status`, `disconnect`. Built using this
  codebase's actual `_shared/utils.ts` conventions (`verifyJWT`,
  `structuredLog`, `errorResponse`/`successResponse`, `retryWithBackoff`) —
  not copy-pasted from the AURA Blueprint sandbox, written fresh against
  this codebase's real auth signature.
- `supabase/migrations/20260630000000_phase_l_apify_connections.sql` — new
  `apify_connections` table with role-scoped RLS (Founder/OpsHead only —
  this table holds a credential, so it is intentionally locked down tighter
  than most tables in this app).
- `src/pages/Settings.tsx` — added a real "Integrations" tab with a working
  save/test UI that calls the function above. Status badge only shows
  "Connected" if Apify's API actually confirmed the token; it does not
  default to a happy state.

### Voice AI
- `src/pages/VoiceAI.tsx` — new page. Speech-to-text and text-to-speech use
  the browser's native Web Speech API (`SpeechRecognition` /
  `speechSynthesis`) — real mic capture and real spoken playback. The
  "thinking" step is **not** a local template bank — it calls the
  already-existing, already-proven `ai-engine` function's
  `chat_with_agent` action (the same real Claude/OpenAI call path
  `CommandCentre.tsx` already uses for Brain Chat). No new LLM-calling code
  was needed; only a persona + a voice-capable UI on top of code that was
  already real.
- `supabase/migrations/20260630010000_phase_m_voice_sales_agent.sql` —
  seeds one new `ai_agents` row (`Voice Sales AI`) with a system prompt that
  explicitly forbids inventing statistics, naming the exact failure mode
  from the AURA Blueprint sandbox ("94% satisfaction", "₹42L revenue") so it
  cannot silently recur here.
- Detects lack of `SpeechRecognition` support (e.g. Firefox, Safari) and
  shows an honest message instead of a fake/simulated voice experience.
- Route added at `/voice-ai`, nav entry added to `Layout.tsx`.

## What is explicitly NOT done / NOT verified — be clear-eyed about this

- **None of the above was deployed to a live Supabase project or tested
  against real data in this session.** I have no Supabase connection, no
  Anthropic/OpenAI key, and no live database access in this sandbox. The
  build/typecheck/test results above are real, but "does `apify-settings`
  actually validate a real token when deployed" and "does the Voice AI mic
  flow actually work in a real browser against the real `ai-engine`
  function" have NOT been tested end-to-end by me. You (or a session with
  live Supabase CLI access) need to run
  `supabase functions deploy apify-settings` and
  `supabase db push` (for the two new migrations), then test for real.
- **Apify is still "wired but unverified with a real token"** — same
  caveat earlier sessions flagged. This merge makes it possible to test
  properly (real validation logic, real table, real RLS) but someone still
  has to paste a real Apify token into Settings → Integrations and confirm
  it reports "Connected."
- **This FKAIO-main codebase has no app/website/CRM/SaaS-builder
  capability**, and this merge did not add one. If "AI Brain decides we
  need a booking app and an agent builds and deploys it" is part of your
  zero-employee vision, that is a separate, substantial new subsystem that
  does not exist anywhere in any zip reviewed in this project.
- **No real lead inflow yet** — WhatsApp/Meta/LinkedIn/Razorpay/Google
  Calendar credentials are still placeholders per the original
  `PRODUCTION_READINESS_REPORT.md`. The Voice AI lead picker queries the
  real `leads` table, but if that table is empty in your live database
  (as it was in the AURA Blueprint session — only 1 real lead existed),
  it will show "no active leads," not fake ones.
- **Original `PRODUCTION_READINESS_REPORT.md`'s 8 remaining critical
  issues** (Razorpay live keys, WhatsApp Business verification, Calendar
  OAuth consent screen, LinkedIn Marketing Partner API, Sentry DSN, no E2E
  tests, CORS wide open, pg_cron unavailable on free tier) are unchanged by
  this session — not addressed here, listed so nothing is hidden.

## Bottom line

This zip is the most real, most verified artifact produced across this
entire project: it actually builds, actually typechecks clean, and 100/103
tests actually pass for reasons that are explained, not asserted. Apify and
Voice AI are now wired into the *real* operational codebase (not the
smaller, less complete Next.js sandbox) using code paths that were already
proven to make genuine LLM calls — but neither has been tested against a
live deployment by me. The next real step is: deploy the 2 new edge
functions + 2 new migrations to your actual Supabase project, then test
Settings → Integrations and the Voice AI mic button for real and report
back what happens — same discipline this whole project has needed from the
start.
