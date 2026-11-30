# Development Roadmap

## Phase 0 — Product foundation (current)

Approve PRD, architecture, data boundaries, verification approach, privacy review plan, initial API contracts and agent workflow. No application code in this phase.

## Phases and priorities

1. **Foundation, authentication and user verification:** independent product disclosures, account lifecycle, verification evidence/review/appeal, role boundaries, consent and privacy notice.
2. **Student and alumni profiles:** controlled profile data, provenance, visibility and export/deletion.
3. **Alumni preferences, availability and capacity:** distinct networking/recruitment-assistance/referral consent, staged field visibility, scheduling slots, local-month capacity reservations, separate pending limit, pause/opt-out and proposed 14-day accepted-unscheduled window.
4. **Three networking modes:** shared journey and typed intent details for referral, general networking and multi-industry exploration.
5. **Intelligent matching and load balancing:** configurable versioned weights, explainable eligibility, transactional reservations, fairness and prior-interaction controls.
6. **Outreach and automated follow-ups:** generated draft review, explicit approval, consent-aware channel preferences, Supabase Queues + Cron + Edge Function workers, durable idempotent jobs, proposed 10:00 a.m. recipient-local Day 3/7 reminders and Day 10 expiry. Cron is Beta; reliability tests and alerts are a pilot gate. Vercel Workflows is the fallback alternative after privacy review.
7. **Meeting scheduling and referral tracking:** timezone-aware meetings, private notes, independent referral lifecycle and application outcomes.
8. **Contribution and reputation:** verified completed assistance, transparent criteria, disputes/appeals; no acceptance points or popularity ranking.
9. **Career Intelligence Hub:** sourced industry/company/role guides, last-verified dates, official vs alumni-reported labels, application tracker.
10. **Career Preparation and Practice:** original exercises, mock interview flow, rubric and coaching feedback.
11. **University Community:** cohorts, groups, events, sessions, competitions and opportunities; defer complex feeds/elections absent evidence.
12. **Admin dashboard:** verification, content, moderation, reports, job/reservation health and audited access.
13. **Testing, security audit and deployment:** accessibility, privacy/security review, operational readiness, pilot gates, backups and deployment.

## MVP boundary

Pilot MVP should prioritize phases 1–7: verified independent membership, profiles/preferences/capacity, all three journey modes, matching, approved outreach/follow-ups, meeting and referral separation. Phase 8 can follow once verification criteria are operational. Career intelligence may begin with a small manually sourced corpus only after editorial provenance and verification policy are defined. Do not include full social feeds, calendar sync, university SSO/data access, job board, or hiring prediction.

## Release gates

Each phase needs agreed acceptance criteria, schema/API review, security/privacy review for changed data flows, and implementation owner. Pilot requires capacity race correctness across local-month boundaries and rescheduling, staged profile projection authorization, consent withdrawal behavior, idempotent jobs, cancellation/dead-letter recovery, source provenance, approved retention/deletion workflow, support/report process, and recovery plan. Supabase Cron must pass reliability testing before pilot.

## Unresolved decisions

- Verification evidence, review/appeal policy, and retention, including deletion of any submitted evidence.
- Whether verified alumni/student status can be established without institutional partnership; likely manual evidence workflow for first pilot.
- Supabase project region and Hong Kong data residency/cross-border posture.
- Notification provider/channel availability and opt-out handling; Supabase Cron reliability evidence and operational monitoring; Vercel Workflows decision if the Beta scheduler fails acceptance gates.
- Matching weight governance and fairness metric thresholds.
- Consent language by purpose, campaign scope, privacy notice, direct-marketing classification, and lawful basis; Hong Kong legal/privacy review.
- Retention durations, deletion exceptions/legal holds, backup expiry, provider deletion commitments, and separate handling of independently authored participant information.
- AI data minimization and provider retention settings; matching fairness metrics and governance; alumni discoverability/capacity governance.
- Contribution verification and dispute policy.
- Career source editorial ownership, update cadence and citation standard.
- Pilot size, success thresholds, support coverage and abuse escalation.
- Whether calendar integration is justified after validating manual scheduling.

## Recommended next phase

Obtain product-owner review of this refinement, then complete Hong Kong privacy/verification feasibility and provider/data-flow review. Runtime discovery of local Codex specialist profiles must also be smoke-tested before relying on parallel agents. Once those gates are approved, authorize Phase 1 implementation with schema, field-projection rules, retention categories and API contracts frozen for the first work slice.
