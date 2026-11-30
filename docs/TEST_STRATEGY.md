# Test Strategy

Testing is planned for authorized implementation phases; this document does not assert that tests exist or have run.

## 1. Layers

- **Unit:** domain state transitions, intent validation, configurable scoring, reminder scheduling/timezones, contribution rules, source labeling.
- **Database/integration:** constraints, RLS, transaction boundaries, capacity reservation races, local-month period assignment, atomic reschedule transfer, reservation release/conversion, queue/job atomicity, idempotency.
- **API:** authentication, role checks, validation, safe errors, rate limits, request idempotency, privacy-preserving projections.
- **End-to-end:** student journey for all three modes; stage-specific profile fields before request, pending, accepted and post-meeting; alumni accept/decline/pause/opt-out; approved outreach; scheduling/reschedule/cancellation; separate referral progress.
- **Accessibility/usability:** keyboard and screen-reader paths, responsive layouts, consent comprehension, timezone clarity.
- **Security/privacy:** IDOR/cross-user access, storage ACLs, secret exposure, abuse/rate-limit, data export/deletion, logging redaction, AI prompt data minimization.
- **Operational:** Supabase Cron missed/failed invocation recovery; pgmq visibility-timeout redelivery; bounded retries/backoff, dead letters, cancellation, provider outage, idempotency, monitoring alerts, backup restore with deletion replay, and incident runbook. Supabase Cron is Beta and must pass these gates before pilot.

## 2. Critical invariants and cases

1. Parallel requests cannot reserve the last capacity unit twice; local calendar-month quota and separate concurrent pending limits both hold.
2. Decline, cancellation, expiry, and accepted-but-unscheduled 14-day expiry release capacity atomically; reconciliation detects mismatches.
3. Meeting scheduling assigns capacity to the meeting month; rescheduling across months performs an atomic capacity check; completion converts, but does not double-count, the reservation.
4. Accepting a networking request creates no referral commitment/status change.
5. Networking consent does not imply recruitment-assistance or referral consent; revoked consent prevents future contact.
6. Exactly two reminders maximum at Day 3 and Day 7; Day 10 expires the request without a third reminder; delivery/expiry occurs at the proposed 10:00 a.m. recipient-local time.
7. Response, cancellation, opt-out or expiry prevents a queued reminder from sending; retries and replays do not duplicate side effects.
8. Timezone changes, DST, month boundaries, and rescheduling preserve the agreed local-time policy and UTC due-time storage.
9. Alumni decline/non-response/pause does not reduce reputation or eligibility.
10. AI draft only uses approved context; model output is reviewable and cannot directly send.
11. Only approved sources publish career facts; official vs alumni insight labels and last-verified dates persist.
12. Profile projections disclose only fields allowed at each interaction stage; private notes, verification evidence, and another user's journey are inaccessible to unauthorized roles.
13. Deletion covers account data, notes, message content, audit data, queues, processors and backups; independently authored participant data and legal holds follow documented rules.

## 3. Test data and privacy

Use synthetic users, alumni and opportunities. Never use real student/alumni data in local fixtures. Keep small-cohort reporting aggregated to reduce re-identification. Redact personal content from logs and snapshots.

## 4. Review and release

Feature owner adds tests; QA agent independently plans/runs functional, integration and regression coverage; Database/Security owner reviews RLS and privilege cases; Independent Code Reviewer evaluates changes but cannot approve own code. Record environment, commands, results and unresolved defects. Block pilot on authorization bypass, overbooking, unauthorized outreach, duplicate delivery, exposure of private notes/evidence, or fabricated sourcing.

Before pilot, Hong Kong privacy/legal review must approve the privacy notice, direct-marketing classification, proposed retention/deletion periods, verification evidence and appeals, provider/data location, and processor deletion commitments. These review items are gates, not completed controls.
