# Project memory

## Product intent & audience

- HelvetiaFlow / Filiale Financière Helvetia — French financing site with private client portal and admin management.
- Next.js, React, TypeScript, Node 22; Webpack dev/build, `npm run dev:bolt` for preview.
- Public `/demande` and PDF exports remain browser-local: no silent data collection, no database submission.
- Preserve existing business rules and light visual design.

## Brand personality & voice

- French-language, institutional/financial tone for a Swiss audience (client-facing and admin texts).

## Visual design & UX direction

- Established light visual design is to be preserved; no redesign assumed.

## Decisions, constraints & rationale

- **Database target**: new Bolt Database installation per `docs/bolt-database.md`; canonical migrations are `supabase/migrations/202611300001_group_finance.sql` (ADMIN) and `supabase/client-migrations/` 002–010 (CLIENT, runtime RPC v9).
- Fresh install only: one atomic transaction per target, refuses replay or existing application schemas; no fake Auth objects, demo users, opening funds, public storage, or automatic financial activation.
- Architecture requires two distinct identity projects (ADMIN and CLIENT) with compatible PostgreSQL/RPC and Auth/PKCE/invitation/TOTP APIs; a plain SQL database is insufficient. Code explicitly rejects a single shared identity.
- First owner requires an explicitly verified ADMIN UUID present in CLIENT staff via private provisioning; never grant privileges from client metadata or email-only match.
- Generated SQL/verification/manifest live in `.cache/bolt-database/` (ignored, regenerated from canonical sources via `npm run db:prepare:bolt`).
- `.env.example` lists variables; `npm run db:check-config` checks offline syntax/opt-ins without logging values — success does not verify remote access.
- Elevated keys must stay server-only, outside Git/chat/browser bundles; secrets must reach the Next.js runtime, not only Edge Functions.
- KYC, email, scanner, avatars and public registration are separate explicit opt-ins; new clients stay pending with four zero-balance wallets until manual review.
- Platform constraint observed: migrations containing their own `begin/commit` are rejected by the migration tool on this target.
- Local tests (embedded PostgreSQL + simulated Auth contract) prove nothing about real remote deployment, external payments, or bank holdings.

## Open questions & assumptions

- **Blocked install (nothing modified)**: no `.env` exists (only the template) — all identity/URLs/emails/portal-server-key/opt-in variables unset; no server-side secrets configured (client portal elevated key, admin email list).
- Only one identity/database space is available in the account, but the guide demands two separate ADMIN/CLIENT projects — architectural requirement unmet.
- Target database is not blank: admin group schema (202611300001) and a financing-requests table already exist, so the fresh-only installer refuses to run.
- Pending decision with the user: either provide private env vars and provision a second compatible identity project in Bolt, or adapt the architecture to a single-database setup. No writes until that decision.
- Confirm actual Bolt capabilities (Auth/PKCE/invitation/TOTP APIs, two-project support) before any execution.