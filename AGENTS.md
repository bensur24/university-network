# University Network — project instructions

## Mission and boundary

University Network is an independent intelligent networking engine for university ecosystems. The first target cohort is current HKUST MBA students and verified HKUST MBA alumni. Do not imply HKUST endorsement, privileged access, or access to institutional data. Verification must use sources and evidence the user has consented to provide or that are otherwise explicitly authorized.

This repository currently contains product foundation documentation only. Do not build application code, initialize a framework, add dependencies, create migrations, or deploy until the owner approves the next phase.

## Product invariants

- The three networking modes (referral networking, general industry networking, industry exploration) share a single intent-based Networking Orchestrator and journey model.
- Conversation acceptance is not a referral commitment. Track conversation, referral discussion, offer, submission, and application outcome separately.
- Networking, recruitment assistance, and referral consent are separate purposes. Alumni control discoverability and visible fields, can pause or opt out, and are never penalized for declining or not responding.
- Monthly alumni capacity uses the alumnus's IANA timezone and local calendar month. Pending requests reserve provisional capacity; decline, expiry, and cancellation release it. Accepted but unscheduled requests hold provisional capacity for a proposed 14-day scheduling window. Scheduling assigns capacity to the meeting month; rescheduling requires an atomic capacity check; completed meetings convert reservations into completed monthly units. Monthly capacity and concurrent pending-request limits are separate.
- Capacity reservations must be enforced transactionally. Matching weights are configurable and distribution must avoid overusing popular alumni.
- Alumni profile disclosure is staged by request state and always follows alumni field preferences. Server-side authorization and field-level projections are required; private contact details, exact availability, and meeting notes are not disclosed by default.
- Outreach drafts require student approval before sending. Campaigns require explicit approval. Never scrape LinkedIn or automate unauthorized LinkedIn interactions.
- Reminders use durable job records and queue references, idempotency, bounded retries/backoff, cancellation checks, dead-letter handling, monitoring, and alerts. Proposed initial direction is Supabase Queues (pgmq), Supabase Cron, and server-side Edge Function workers; Cron is Beta and must pass reliability testing before pilot. Queue payloads contain identifiers only, never message bodies or unnecessary personal data.
- AI runs server-side. Treat generated career information as unverified until sourced; distinguish official company information from alumni-reported insights and preserve verification dates.
- Do not imply AI predicts hiring outcomes. Practice material must be original and feedback is coaching.
- User-facing database tables require RLS and server-side authorization. Never expose service-role credentials in a browser.
- Retention periods in `docs/SECURITY.md` are provisional product proposals, not statutory requirements. Deletion, legal holds, backup expiry, processor deletion, restore behavior, and independently authored participant information require documented handling and Hong Kong privacy/legal review before pilot.
- Before pilot, review the privacy notice and direct-marketing scope, verification and appeals without institutional database access, notification preferences/opt-out, AI data minimization, matching fairness monitoring, and alumni discoverability/capacity governance.

## Collaboration and ownership

The Lead Orchestrator owns scope, sequencing, integration, and final decisions. Specialists own the responsibilities described in `.codex/agents/` and `docs/AGENT_WORKFLOW.md`. Assign each change set to one owner; do not have agents edit the same files simultaneously. Before parallel implementation, agree on and freeze the relevant schema and API contracts. The Independent Code Reviewer must not review or approve its own work.

## Engineering workflow (once development is approved)

- Read the relevant product, architecture, database, API, and security documents before implementation.
- Keep Next.js/TypeScript, Tailwind, Supabase Auth/PostgreSQL/Storage/Edge Functions as appropriate, OpenAI API server-side, and Vercel as the proposed baseline. Record a decision before adding another runtime, backend, or infrastructure service.
- Make authorization explicit at server boundaries and enforce row-level access in PostgreSQL. Treat browser input and model output as untrusted.
- Add tests with implementation work when the owner authorizes development; cover authorization, consent, transactional capacity, idempotency, cancellation, expiry, and timezone boundaries.
- Update contracts and docs when behavior changes. Keep secrets out of Git and logs.
- Never claim verification, endorsement, company recruitment facts, or integrations without evidence.

## Decision handling

If requirements conflict, preserve user consent, privacy, safety, transactional correctness, and explicit product invariants. Record unresolved decisions in `docs/ROADMAP.md` or the relevant design doc rather than silently inventing institutional data access or policy.
