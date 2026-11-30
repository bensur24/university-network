# Security, Privacy, and Permissions

## 1. Principles

Minimize collection; purpose-limit access; make consent explicit and revocable; enforce least privilege; secure by default; log auditable events without leaking sensitive content. The product is independent and must not imply HKUST endorsement or data access.

## 2. Identity and authorization

- Supabase Auth identifies users; verification is a separate status, never inferred from email domain alone without an approved policy.
- Check authentication and authorization server-side on every mutation and protected read. Apply RLS to all user-facing tables and storage objects; test cross-user access denial.
- Use scoped roles and auditable grants. Admin operations require justified, least-privilege access and review.
- Never expose Supabase service-role or OpenAI API keys to browsers. Keep secrets in managed server-side environment configuration, rotate and restrict access.

## 3. Consent and contact safeguards

- Keep separate, versioned consent for networking, recruitment assistance, referral discussion, campaign participation, notifications, and profile discoverability. Do not infer one purpose from another.
- Outreach drafts require student approval. Explicit campaign approvals are scoped and recorded. Re-check current consent and request state immediately before delivery.
- Honor alumni capacity, concurrent limits, availability, pause, opt-out and notification preferences. Declines and silence do not cause reputation penalties.
- Never scrape LinkedIn or automate unauthorized messages or connection requests.
- Day 0/3/7/10 schedule: Day 0 request, Day 3 and Day 7 reminders, Day 10 expiry; at most two reminders. Proposed delivery/expiry time is 10:00 a.m. in the recipient's IANA timezone. Day 10 expiry is not a third reminder. Cancel queued work on response, cancellation, opt-out or another terminal event; workers must re-check state immediately before sending.
- Alumni monthly capacity uses their IANA timezone and local calendar month. Pending requests reserve provisional capacity. Declined, cancelled and expired requests release it. Accepted-but-unscheduled requests retain the provisional reservation for a proposed 14-day scheduling window. Scheduling assigns capacity to the meeting month; rescheduling checks capacity transactionally; completion converts the reservation into a completed unit. Monthly capacity and concurrent pending limits are separate. Declines and non-response never cause penalties.
- Enforce stage-based profile visibility on the server. Return only alumni-approved profile fields before a request and while pending; reveal only coordination information after acceptance; never automatically disclose personal contact details or expand visibility after a meeting. Meeting notes are author-only unless explicitly shared.

## 4. Sensitive data and privacy

Professional identity, job search intent, private meeting notes, referral status and verification evidence are sensitive. Collect only needed fields, restrict them by role and journey, encrypt in transit and at rest through managed services, and avoid including private notes or verification evidence in AI prompts. Provide data export and deletion request workflows with defined purpose-based retention and documented legal holds.

### Provisional retention and deletion framework

The following are product proposals, not statutory periods or legal advice. Confirm purpose, duration, user notice, exceptions, and processor obligations with Hong Kong privacy/legal counsel before pilot. Hong Kong's PDPO requires erasure when data is no longer needed for its purpose, subject to exceptions; it does not prescribe one universal retention period. Apply data minimization and document each category's purpose and expiry.

- **Account/profile:** immediately hide the profile, revoke sessions, suppress matching and cancel unsent outreach after a deletion request. Proposed 30-day window to delete or irreversibly anonymize account/profile information, except narrowly scoped documented legal holds.
- **Meeting notes:** private by default; author can delete them at any time. Proposed 12-month retention after the meeting, then delete. On account deletion, remove the subject's personal data while preserving another participant's independently authored information only where justified, restricted and disclosed.
- **Outreach messages:** delete unsent drafts when the request closes or is cancelled. Proposed 12-month retention of sent message content after request closure, then delete content; retain minimal delivery metadata only where necessary. Honor deletion sooner absent a specific legal hold or other documented exception.
- **Security/admin audit events:** proposed restricted 12-month retention. Do not place message bodies or full profile snapshots in audit logs. Pseudonymous identifiers remain personal data if reasonably linkable; delete or anonymize when the security purpose ends.
- **Verification evidence:** prefer evidence type and reviewer decision metadata over identity-document copies. If copies are necessary, store privately and delete within a proposed 30 days after the decision and appeal period closes. Keep decision metadata for a separately justified, time-limited period.
- **Deletion workflow:** track requests, identity verification, category-level actions, processor acknowledgements, completion time and exceptions. Define cascade versus redaction/anonymization by data type. Separate the requester's data from another participant's independently authored notes/messages.
- **Backups and processors:** publish provider backup expiry and processor deletion commitments. Use deletion tombstones or equivalent tracking; after restore, reapply completed deletion requests before serving data. Do not promise immediate erasure from backups where provider lifecycle makes that impossible; disclose the verified expiry behavior.
- **Legal holds:** require a specific purpose, data scope, authorizing role, review date and release/deletion action. Do not use blanket indefinite holds.

Before pilot, Hong Kong privacy/legal review must cover the privacy notice and collection purposes, access/correction handling, direct-marketing classification and consent, retention periods and legal holds, data processor contracts, provider/backup deletion, cross-border processing, breach handling, and applicable obligations. This is a design checklist, not legal advice; obtain qualified review before launch.

## 5. AI controls

- Call OpenAI only from server-side code using minimum relevant context.
- Before OpenAI API calls, minimize student/alumni data, omit private notes, verification evidence and unnecessary identifiers, and document model/provider retention and processing settings. Do not use personal data for model training or unrelated purposes without an approved basis and appropriate notice/consent.
- Treat prompts and model outputs as untrusted; validate and label AI-generated drafts; student reviews before send.
- Do not produce unsupported claims, invent hiring criteria, predict hiring outcomes, or ingest confidential employer interview materials.
- Define model/data retention and provider settings, abuse controls, content logging/redaction, and fallbacks before pilot.

## 6. Abuse and application security

Validate inputs and URLs; rate-limit login, verification, matching, outreach, reports and AI endpoints; protect against enumeration, injection, XSS, CSRF, SSRF, replay and IDOR. Restrict outbound URL fetches or avoid server fetch where not needed. Use secure cookies, CSP and dependency review when app work begins. Use idempotency on requests and jobs. Store private uploads in private buckets with short-lived signed access and validation. Supabase Queue payloads contain only job/request IDs and sequence; never include message bodies or unnecessary personal data. Queue schemas/functions are not exposed to browsers; workers use least-privilege server credentials.

## 7. Audit and incident response

Audit verification decisions, role changes, consent changes, outreach approvals/sends, reservation changes, admin access, data exports/deletions and report resolutions. Logs must be access-restricted, tamper-resistant where feasible, retention-limited, and redacted. Define incident ownership, response timelines, notification duties, backup recovery and access revocation before production.

## 8. Security acceptance gates

Before pilot: threat model; RLS, storage and field-projection review; cross-tenant authorization tests; transactional monthly/pending-capacity race and rescheduling tests; consent cancellation and job idempotency tests; secret scan; rate-limit review; privacy notice and direct-marketing review; approved retention schedule; vendor/data-flow and processor deletion review; export/deletion exercise; backup restore that reapplies deletion requests; and incident-response runbook. Supabase Cron must pass reliability, retry, cancellation, dead-letter, alerting and recovery tests because it is Beta. Do not treat planned controls as implemented controls.
