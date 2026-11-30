# System Architecture

## 1. Goals and constraints

Responsive web MVP for an independent product serving verified HKUST MBA students and alumni. Do not assume university endorsement, identity provider, roster, or institutional integration. Use a small, coherent managed stack: Next.js App Router and TypeScript; Tailwind; Supabase Auth, PostgreSQL, Storage, and Edge Functions where appropriate; OpenAI API only server-side; Vercel deployment; GitHub. No second application backend is proposed absent a documented need.

## 2. Logical components

```text
Browser (Next.js UI)
  -> Next.js server routes/actions (auth, validation, authorization)
      -> Supabase Auth / PostgreSQL (RLS, transactions, domain data)
      -> Supabase Storage (private, signed access)
      -> OpenAI API (server-side, minimized context)
      -> Supabase Queues (pgmq) + Cron + Edge Function worker (Beta scheduler; reliability gate before pilot)
      -> notification/email provider (consented delivery; vendor TBD)
```

The browser never holds service-role keys or OpenAI keys. Supabase user-scoped credentials are subject to RLS. Sensitive mutations run through server-side authorization and database transactions/RPC as suitable. Edge Functions are used only for bounded functions that benefit from the Supabase runtime; do not split domain logic across unnecessary backends.

Profile APIs return server-generated field projections for candidate discovery before request, pending request, accepted coordination, and post-meeting. Alumni visibility preferences filter every stage. RLS protects row access; server-side allowlists or views protect field-level disclosure. Never serialize full profile records and depend on client-side hiding.

## 3. Domain boundaries

- Identity, verification, membership and roles.
- Profiles, staged visibility, purpose-specific consent, preferences, availability and capacity.
- Networking Orchestrator: intent journeys, matching, reservations, requests and outcomes.
- Outreach: approved content, campaigns, scheduled follow-ups, notifications and delivery state.
- Meetings and referral tracking.
- Career intelligence and applications.
- Practice sessions and community.
- Contributions, moderation, reporting and audit.

All three networking modes use a shared `journey` with an `intent_type` and typed intent details. Candidate generation, reservation, outreach and conversation lifecycle are shared services with intent-aware policy.

## 4. Key flows

### Match and reserve

Server validates user, journey, intent-specific consent, discoverability and contact limits; calculates candidate scores using versioned configurable weights; filters eligibility and distributes load; transactionally reserves one provisional monthly capacity unit and creates a request. Monthly capacity is based on the alumnus's IANA timezone and local calendar month. Pending capacity and the concurrent pending-request limit are separate. Database constraints/locking prevent oversubscription. Decline, cancellation, and expiry release capacity atomically. Accepted-but-unscheduled requests retain provisional capacity for a proposed 14-day scheduling window. Scheduling assigns capacity to the meeting month; rescheduling transfers the reservation only after an atomic capacity check. Completion converts the reservation into a completed unit for that month. No penalty follows a decline or non-response.

### Outreach and reminders

Store approved draft and consent/provenance; create a durable `follow_up_jobs` row and a Supabase Queue (pgmq) message reference. Supabase Cron schedules server-side Edge Function workers. The database job row is canonical; queue payloads contain only job/request IDs and sequence, never message bodies or unnecessary personal data. Store UTC `due_at` plus recipient IANA timezone and the timezone snapshot used to calculate the due time. Proposed delivery time is 10:00 a.m. recipient local time on Day 3, Day 7, and Day 10. Day 10 expires the request and is not a third reminder; maximum two reminders remains.

Before sending, workers re-check request state, current consent, notification preference, and cancellation/expiry status. Use idempotency keys, persisted attempts, bounded backoff, dead-letter state, monitoring, and failure alerts. Cancel or mark queued messages stale when a response, cancellation, opt-out, or other terminal event occurs. Supabase Cron is currently Beta and must pass reliability, recovery, and alerting tests before pilot. Vercel Workflows remains an alternative if the scheduler fails those gates; review its separate run-data retention and processing before adopting it.

### AI assistance

Call OpenAI from a trusted server boundary. Send only the minimum relevant verified/profile and student-provided context. Treat model output as untrusted draft content; validate, preserve source/provenance, and require student approval before transmission. No hiring prediction. Define retention and provider data settings before pilot.

## 5. Stack review and decisions

- **Adopt as proposed baseline:** Next.js App Router, TypeScript, Tailwind, Supabase, OpenAI server-side, Vercel, GitHub.
- **No separate backend by default:** Next.js server routes/actions are the product API boundary; PostgreSQL transactions/RPC and selective Edge Functions support domain operations/jobs.
- **Initial job direction:** Supabase Queues (pgmq) + Supabase Cron + server-side Edge Function worker, backed by durable Postgres job records. Supabase Cron is Beta; pilot use is gated on reliability testing, retry recovery, cancellation, monitoring, and alerts. Vercel Workflows is the fallback alternative and requires separate data-retention/privacy review.
- **Email/notification provider TBD:** select based on consent, deliverability, data location, unsubscribe support, and operational needs.
- **Verification source TBD:** define evidence, manual review, retention, appeals, and impersonation controls before signup opens.
- **Retention and deletion:** provisional periods and deletion semantics are defined in `SECURITY.md`; legal/privacy review and provider/backup behavior must be confirmed before pilot.
- **No calendar sync in MVP.**

## 6. Environments and operations

Separate development, staging/pilot, and production projects/secrets. Use environment-specific Supabase projects and least-privilege credentials. Database schema changes later must be reviewed migrations with rollback strategy; none are created in this foundation. Add structured logs with sensitive-field redaction, metrics for job and reservation health, alerts for stuck jobs/over-capacity invariant failures, backups and recovery objectives before production. Deletion processing must cover active records, queue messages, provider copies, and restored backups; after a restore, reapply deletion requests before serving data.

## 7. Architecture quality attributes

Security and privacy by default; transactional consistency for reservations; idempotent asynchronous delivery; explainable configurable matching; accessibility; small operational footprint; graceful AI/provider degradation; auditability. Detailed entities are in `DATABASE.md`, API boundaries in `API_CONTRACTS.md`, and controls in `SECURITY.md`.
