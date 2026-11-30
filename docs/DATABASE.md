# Database Design

## 1. Conventions

PostgreSQL relational model. UUID primary keys, UTC `timestamptz`, created/updated timestamps, explicit foreign keys, constrained status/type values, and soft-delete only where justified. Use normalized reference tables for universities, programmes, industries, companies and roles. Never infer an institutional data source. PII is minimized and access-controlled. Add RLS to every user-facing table and server-side authorization for privileged operations.

## 2. Core entities and relationships

### Identity and membership

- `users` maps auth identity to account state, locale/timezone and lifecycle.
- `profiles` holds display and professional attributes; profile visibility is controlled.
- `universities`, `programmes`, `cohorts`; `memberships` links user/programme/cohort and status.
- `verification_cases` stores method, user-submitted evidence reference, reviewer, decision, reason, timestamps and appeal state. Store minimal evidence in private storage; define retention before pilot.
- `user_roles` and `role_assignments` provide least-privilege role grants with scope and audit.
- `consent_records` append-only purpose/version/status/actor/time/source records; keep networking, recruitment assistance, referral, campaign, notification, and discoverability purposes distinct.

### Professional profile and availability

- `industries`, `companies`, `functions`, `roles`, `geographies` are controlled reference data with source metadata where curated.
- `profile_experiences` links profile to company/function/industry/role/geography, dates, seniority and provenance/verification state.
- `alumni_preferences` stores assistance types, intent preferences, excluded topics/companies/geographies, separate networking/recruitment-assistance/referral permissions, discoverability, per-field visibility, notification preferences, pause and opt-out state.
- `capacity_policies` stores monthly conversation limit, concurrent pending-request limit, IANA timezone, active window and effective dates. These are separate limits.
- `capacity_periods` (or an equivalent lockable aggregate) identifies each alumni local calendar month, its UTC boundaries, quota, reserved units, completed units and policy version. Derive period boundaries from the IANA timezone; do not use fixed UTC months as the alumni's quota month.
- `availability_slots` stores owner, UTC start/end, timezone label, status and meeting linkage.
- `capacity_reservations` stores alumni, request, units, provisional/current capacity period, state (`reserved`, `released`, `completed`), expiry, timezone snapshot, and idempotency key. Unique active reservation per request. Pending requests reserve provisional capacity. Accepted but unscheduled requests retain it for the proposed 14-day scheduling window. Declines, cancellations and expiry release it. Scheduling assigns it to the meeting month; rescheduling transfers it only after an atomic quota check. Completed meetings convert the existing reservation to one completed unit, without double counting. Enforce changes transactionally under row lock/serializable equivalent.

### Networking orchestrator

- `networking_journeys` stores student, `intent_type` (`referral`, `general`, `exploration`), status, objective, timezone, timestamps.
- `journey_intents` stores typed details with a one-to-one relation: role/company/location/deadline/job URL or description for referral; industry/company/role/geography for general; exploration targets for multiple industries.
- `journey_industry_targets` stores exploration journey industry, requested and completed counts.
- `matching_weight_sets` stores versioned configurable coefficients, effective period and editor.
- `match_runs` records intent, weight version, eligibility rules and execution time; `match_candidates` records alumni, score components/rationale, rank, state and prior-contact fairness inputs.
- `networking_requests` stores student/alumni/journey, request state, sent/expiry dates, reservation, response and idempotency data. Unique constraints prevent duplicate active request for the same journey/alumni.
- `networking_events` append-only lifecycle events: requested, accepted-for-conversation, declined, cancelled, expired, conversation completed, etc. Acceptance is not referral progress.

### Outreach and notification

- `outreach_campaigns` stores owner, explicit approval, scope, status, approved-at and audit data.
- `outreach_messages` stores request/campaign, recipient, channel, draft/body or protected reference, provenance, approval, send state, provider idempotency key and timestamps.
- `follow_up_jobs` stores request, sequence (1/2), due UTC, recipient IANA timezone and timezone snapshot, state, attempt count, next retry/backoff, cancellation reason, queue reference, idempotency key and dead-letter status. Unique `(request_id, sequence)`; no third reminder. Day 10 expiry is a separate request-expiry job, not a third reminder.
- Queue payloads contain only opaque job/request identifiers and sequence; message bodies, profile fields, and unnecessary personal information remain in access-controlled application tables.
- `notifications` stores recipient, purpose, channel, consent snapshot/reference, delivery state and timestamps.
- `job_attempts` stores sanitized errors, attempt timing and outcome, avoiding secret or message content leakage.

### Meetings, referrals, applications

- `meetings` links request, participants, selected slot, UTC start/end, timezone, status, reschedule/cancel metadata.
- `meeting_notes` is private to author and explicitly shared participants; separate access policy from meeting visibility.
- `referral_records` links a journey/request and company/opportunity; tracks discussion, offered, submitted and outcome separately with timestamps and optional evidence.
- `applications` links student, opportunity/company, current stage and dates; `application_events` append-only stage/source/outcome changes.
- `job_opportunities` stores company/role/geography/deadline/source and verification status.

### Intelligence, practice and community

- `career_guides`, `career_guide_sources`, `company_profiles`, `role_profiles` include source type (official/alumni-reported/editorial), URL/citation, author, last verified, confidence and status.
- `practice_exercises` stores original content, skill dimensions, version and author; `practice_sessions` and `practice_feedback` store session output, rubric scores and coaching.
- `communities`, `community_memberships`, `events`, `event_registrations`, `opportunities` support cohorts/groups/events, with moderation and visibility policies.
- `contributions` stores assistance type, completed event reference, verification evidence/status, verifier, dispute/appeal and recognition decision. No points for acceptance and no volume/popularity ranking.

### Governance

- `reports` stores reporter, target/type, status and resolution with restricted access.
- `audit_logs` append-only actor, action, object, timestamp, request correlation, and redacted metadata.
- `data_requests` tracks export/deletion requests, verification, completion state and timestamps.
- `retention_rules` (or an equivalent governed policy registry) records data category, purpose, proposed retention duration, deletion/anonymization action, processor/backup scope and review owner. Retention durations remain provisional until legal/privacy review.

## 3. Relationship overview

`user -> profile -> membership/preferences`; `student -> journey -> intent -> match_run/candidates -> request -> reservation -> outreach/jobs -> meeting`; referral and application records remain separate linked subdomains. Career guides link to sources; practice sessions link to original exercises; contributions link to verified completed assistance. All actor ownership and access derive from authenticated identity plus server-side policy.

## 4. Integrity and indexing

Use foreign keys and check constraints for valid status/sequence/time ranges; unique idempotency keys; unique reminder sequences; partial unique indexes for active requests/reservations; indexes for owner/status, due jobs, availability ranges, capacity periods, and RLS predicates. Capacity transaction locks the relevant `capacity_periods` row and capacity policy; checks monthly reserved plus completed units and concurrent pending requests; then inserts or transfers the reservation in the same transaction. A periodic reconciliation checks reservation/request/meeting consistency, capacity-period totals, expired jobs and queue references.

## 5. RLS outline

Users can view/update allowed own profile and preferences; student-owned journeys/applications/notes are private; alumni see requests addressed to them and only student details explicitly shared for that request; meeting participants see meeting details permitted by policy; notes default private; public guides expose only approved published records. Candidate/profile endpoints apply server-side, field-level projections by interaction stage (before request, pending, accepted, after meeting) using alumni visibility preferences. Do not rely on row-level security alone for field-level disclosure. Admin access is scoped, justified, and audited. Service credentials are never browser-side. Exact policies and threat review precede migrations.

Deletion handling must distinguish the account owner's personal data from another participant's independently authored information. Define cascades, redaction, anonymization, legal holds, queue/provider deletion and backup expiry before migrations; restore procedures reapply deletion requests before records become accessible.
