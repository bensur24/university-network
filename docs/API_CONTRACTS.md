# API Contracts (Design Baseline)

These are logical contracts, not implemented endpoints. Proposed transport is same-origin Next.js server routes/actions with JSON for externalizable resources. All protected operations require authenticated identity, server-side authorization, input validation, RLS, correlation ID, and rate limits. Responses must not disclose whether another user's private record exists.

## 1. Common conventions

- JSON; UTC ISO-8601 timestamps; opaque UUID IDs; version contract before public integrations.
- Errors: `{ error: { code, message, field_errors?, request_id } }`; stable machine codes, safe messages.
- Mutating create/send operations accept an idempotency key. Replays return the original result.
- Pagination uses opaque cursor and bounded page size. No user-supplied user ID is trusted as authority.
- Permission checks combine server policy and RLS. Side effects enqueue durable jobs transactionally via outbox/queue.

## 2. Identity and profile

- `GET /api/me`: own account, membership/verification state and permissions.
- `PATCH /api/me/profile`: update permitted own profile fields.
- `POST /api/verification-cases`: submit verification method/evidence reference; response gives case state, not a claim of verified identity.
- `PATCH /api/me/preferences`: update assistance, exclusions, alumni discoverability, field visibility, contact preferences, monthly capacity, concurrent pending-request limit, IANA timezone and notification channels. Separate versioned consent operations for networking, recruitment assistance, referral, campaigns, notifications and discoverability.

## 3. Journeys and matching

- `POST /api/journeys`: create intent `{intent_type, objective, ...intent_details}`; enforce one valid detail shape per type.
- `GET /api/journeys/{id}` and `GET /api/journeys/{id}/candidates`: owner-scoped state and explainable eligible candidates; sensitive internal scores are not exposed. The candidate profile projection includes only alumni-approved fields and a concise match explanation; hide contact details, private notes and exact availability.
- `POST /api/journeys/{id}/match`: run/re-run matching, with idempotency key and policy version.
- `POST /api/journeys/{id}/requests`: select candidate and request creation. In one transaction verify current intent-specific consent, discoverability, capacity and pending limit; reserve provisional monthly capacity and create request; `409 CAPACITY_UNAVAILABLE` on race. The student projection remains limited to approved alumni fields; the alumni request view contains only student information explicitly shared for that request.
- `GET /api/requests/{id}`: requester or addressed alumni only, with role-appropriate field projection.
- `POST /api/requests/{id}/respond`: alumni accepts conversation or declines. Acceptance only changes conversation request state, never referral state. Accepted but unscheduled requests retain provisional capacity until scheduled or the proposed 14-day scheduling window expires; if it expires without a meeting being scheduled, close the request and release capacity.
- `POST /api/requests/{id}/cancel`: authorized requester/alumni cancellation; release reservation atomically where applicable.

## 4. Outreach and jobs

- `POST /api/requests/{id}/draft`: generate server-side personalized draft; returns source/provenance markers and requires review.
- `POST /api/messages/{id}/approve-and-send`: requester approval recorded before enqueue/send; revalidate consent and state. Return queued/delivered status separately.
- `POST /api/campaigns`: create scoped campaign; separate explicit approval endpoint and authorization.
- Internal worker contract `deliver(job_id, idempotency_key)`: Supabase Queues (pgmq) message contains only job/request ID and sequence. Verify due time, request nonterminal, current consent and recipient preference; record attempt; bounded retry/backoff for transient errors; dead-letter and alert permanent failures. Never expose as public endpoint. Supabase Cron dispatches server-side Edge Function workers and must pass reliability testing before pilot because Cron is Beta.
- Reminder sequence fixed to 1 (Day 3) and 2 (Day 7); Day 10 is request expiry, not a third reminder. Proposed event time is 10:00 a.m. recipient local time on Days 3, 7 and 10. Persist UTC `due_at` and recipient IANA timezone/timezone snapshot. Cancel or mark queued jobs stale on response, cancellation, opt-out or expiry; worker rechecks state immediately before sending.

## 5. Meetings, referral, applications

- `GET/POST /api/availability-slots`: alumni-owned availability; prevent overlaps and invalid past slots.
- `POST /api/meetings`: participant-authorized slot reservation with timezone-aware display and UTC storage. Move the alumni capacity reservation to the meeting's local calendar month in the same transaction.
- `POST /api/meetings/{id}/reschedule` and `/cancel`: participant permission; reschedule performs an atomic target-month capacity check and transfer; cancellation releases the reservation before completion; notify consentingly.
- `POST /api/meetings/{id}/notes`: private by default; author-only access unless explicit share ACL is set. Other participant's independently authored information is handled separately during deletion.
- `POST /api/referrals`: create/update authorized separate referral progression (`discussion`, `offered`, `submitted`, `outcome`). Never infer from request accepted/completed.
- `POST /api/applications`, `POST /api/applications/{id}/events`: owner-only tracker and append-only stage events.

## 6. Career intelligence, practice, community

- Read endpoints expose only published, sourced career information with source type, reference and last-verified date.
- Admin/editor mutations require scoped role and audit event.
- Practice sessions use original exercises; feedback is structured coaching and not hiring prediction.
- Community/event visibility and membership are enforced per community.

## 7. Error semantics

Use `401` unauthenticated, `403` unauthorized (or `404` where existence must be concealed), `409` state/capacity conflict, `422` validation failure, `429` rate limit, `5xx` transient infrastructure. A delivery queued response is not a successful send. A request acceptance response must be labeled conversation acceptance only.

## 8. Stage-based profile projections

Every endpoint uses server-side authorization and an explicit field allowlist for the current interaction stage; do not serialize full profile rows and hide fields in the client.

- **Before request:** alumni-approved professional fields (industry, function, company, experience band and other enabled fields) plus concise match explanation; no contact details, private notes or exact calendar availability.
- **Pending:** student still receives only the approved alumni profile and request state. Alumni receives only student identity/profile and objective/job context explicitly approved for that request.
- **Accepted:** add only meeting-coordination information, such as agreed slots and meeting details. Do not reveal personal contact data automatically.
- **After meeting:** no automatic profile expansion. Notes remain author-only unless explicitly shared; personal contact data requires explicit disclosure.

## 9. Deletion and retention operations

`POST /api/data-requests` creates an export/deletion request with status and category tracking. Deletion immediately hides the profile, revokes sessions, suppresses matching and cancels unsent outreach; background deletion follows the provisional category rules in `SECURITY.md`, including processor/backup handling and legal-hold audit. Restore workflows reapply completed deletion requests before data is made accessible. Retention durations remain provisional pending Hong Kong privacy/legal review.
