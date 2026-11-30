# Product Requirements Document

## 1. Overview

**Product:** University Network
**Positioning:** An Intelligent Networking Engine for University Ecosystems.
**Initial audience:** current HKUST MBA students and verified HKUST MBA alumni.
**Status:** foundation only; no application implementation is authorized yet.

University Network turns a student's professional networking intention into relevant conversations with willing alumni. It is not a social network, alumni directory, or job board. The platform is independent: it must not imply HKUST endorsement or institutional data access.

## 2. Problem and outcomes

Students need a reliable way to identify relevant alumni, make respectful requests, coordinate conversations, and turn conversations into actionable career learning. Alumni need control over what help they offer, how often they are contacted, and when they participate.

**Product outcomes:** more relevant conversations completed; less manual search and coordination; equitable distribution of requests; clear consent and boundaries; actionable, sourced career information. Measure request-to-acceptance and request-to-completed-conversation rates, time to first response, capacity utilization and distribution, opt-out/complaint rate, and student-reported usefulness. Do not optimize for referral volume or raw popularity.

## 3. Users and permissions

- **Student:** verified member who creates networking journeys, approves outreach, manages applications, meetings, and notes.
- **Alumnus/alumna:** verified member who controls discoverability, visible profile fields, assistance types, exclusions, availability, monthly and concurrent capacity, notification settings, pause, and opt-out.
- **Administrator/moderator:** limited operational role for verification, reports, abuse response, and curated content. Actions are audited and least-privileged.
- **Public visitor:** may see only explicitly public product information; no member data.

Verification is an application workflow based on user-provided evidence and defined review policy. No university system or data feed is assumed.

## 4. Product pillars

1. Intelligent Networking Engine.
2. Automated Outreach Engine.
3. Career Intelligence Hub.
4. Career Preparation and Practice.
5. University Community.

The first MVP centers on verified membership, profiles, preferences/capacity, all three networking intents, matching, consent-based outreach, and conversation tracking. Other pillars follow the roadmap.

## 5. Core user journeys

### 5.1 Referral networking

Student provides company, job title, location, job description or URL, deadline, and objective. The orchestrator identifies willing alumni and presents a ranked, explainable set. Student reviews a personalized draft and explicitly approves sending. Alumni may accept a conversation, decline, or not respond. Conversation acceptance never means a referral commitment. Record conversation, referral discussion, referral offer, submission, and application outcome as separate events/states.

### 5.2 General industry networking

Student specifies industry, company, desired role, geography, and career objective. The same orchestrator finds suitable alumni and coordinates requests, scheduling, conversations, and follow-up.

### 5.3 Industry exploration

Student selects multiple industries and a target number of conversations for each. A journey contains per-industry goals and distinct alumni conversations; the orchestrator prevents unnecessary repeat contacts, manages outreach and scheduling, and tracks completion against each target.

### 5.4 Alumni participation

Alumni create or edit verified professional profile attributes, choose intent and assistance preferences, set monthly capacity and concurrent pending-request limits, publish availability, configure notification channels, and pause or opt out. Networking, recruitment assistance, and referral consent are separate controls. Alumni select discoverability and field visibility. Declining or ignoring a request does not reduce reputation or future eligibility.

### 5.5 Profile visibility by interaction stage

- **Before a request:** verified students see only alumni-approved fields, such as industry, function, company, experience band, enabled programme/graduation fields, approved assistance types, and a concise match explanation. Hide contact details, private notes, and exact calendar availability.
- **While pending:** students continue to see only the approved alumni profile and request state. Alumni see only the student information and request context explicitly shared for that request.
- **After acceptance:** reveal only information needed to coordinate the meeting, such as mutually relevant availability and meeting details. Do not automatically disclose personal contact information.
- **After a meeting:** do not automatically expand profile visibility. Meeting notes are available only to their authors unless explicitly shared with authorized participants.

At every stage, alumni discoverability, field preferences, intent and assistance preferences, exclusions, pause, and opt-out controls govern disclosure and matching.

## 6. Functional requirements

### Identity and profiles

- Authenticate users and record verification status, evidence provenance, reviewer, timestamps, and appeal/review state.
- Represent university/programme/cohort membership without implying institution integration.
- Let users control discoverability, profile fields, consent, data export, and deletion requests.

### Matching and orchestration

- Match on intent-specific industry/function, company, geography, seniority/experience, preferences, availability, capacity, pending requests, prior interactions, and fair distribution.
- Keep scoring weights configurable and versioned; expose appropriate match rationale.
- Monthly capacity is set by each alumnus and measured by the alumnus's IANA timezone and local calendar month. Pending requests reserve provisional capacity. Declined, expired, and cancelled requests release reservations; accepted-but-unscheduled requests keep provisional capacity for a proposed 14-day scheduling window. Scheduling assigns the reservation to the meeting month; rescheduling moves it only after an atomic capacity check. A completed meeting converts its reservation into one completed unit for that month.
- Monthly networking capacity and the concurrent pending-request limit are separate controls. Reserve and transfer capacity transactionally; reject concurrent overbooking. The lifecycle and reconciliation are auditable. Declining or not responding never penalizes alumni.
- Do not penalize decline, silence, pause, or opt-out. Exclude unavailable/opted-out users and honor contact limits.

### Outreach and follow-ups

- Generate drafts only from verified profile facts and student-provided context; mark unverifiable content for review.
- Require student approval before initial send. Campaign outreach requires explicit campaign approval and auditable scope.
- Day 0 initial request, Day 3 first reminder, Day 7 final reminder, Day 10 expiry. At most two reminders; the Day 10 event is expiry, not a third reminder. Proposed notification time is 10:00 a.m. recipient local time on Days 3, 7, and 10.
- Initial background-job direction is Supabase Queues (pgmq), Supabase Cron, and server-side Edge Function workers. Durable job records, queue references, idempotency keys, bounded retries/backoff, cancellation checks, dead-letter handling, monitoring, and alerts are required. Supabase Cron is Beta and must pass reliability testing before pilot.
- Store UTC due timestamps and the recipient IANA timezone used to compute them. Keep private message bodies and unnecessary personal information out of queue payloads. Re-check request state, consent, and notification preferences immediately before delivery.
- Use consent-based in-product/email notifications subject to preferences. No LinkedIn scraping or unauthorized automated interaction.
- Provide notification-channel preferences and an accessible opt-out path. Review privacy notice and any direct-marketing use separately from service messaging before pilot.

### Meetings and referrals

- Manage availability slots, timezone-aware booking, confirmation, reminder, reschedule, cancellation, private notes, and meeting history.
- Keep referral progress independent from meeting status and conversation acceptance.
- Google Calendar and Outlook integration are later-phase options and require separate authorization and review.

### Contribution and reputation

- Record verified completed assistance (mentoring, mock interview, career guidance, recruitment insights, referral-process assistance) with evidence/verification and dispute path.
- No points for accepting requests; no penalties for declining/non-response; no alumni leaderboard by referral volume/popularity.
- Explain contribution criteria and provide correction/appeal mechanisms.

### Career Intelligence Hub

- Support industry/company profiles, role descriptions, recruitment guides, application trackers/stages, source references, and last-verified dates.
- Initial industries: consulting, product management, finance, marketing, operations, general management. Example companies include McKinsey, BCG, Bain, Amazon, Google, Microsoft.
- Label official company information separately from alumni-reported insights; do not invent processes or requirements. Track source, author/type, date, confidence and verification status.

### Preparation and community (later phases)

- Original consulting case, product exercise, behavioral interview practice and AI mock interviews with structured coaching on structure, clarity, reasoning, communication, relevance. No hiring prediction or confidential employer questions.
- Communities, cohorts, industry groups, clubs, events, career sessions, case competitions and opportunities. Keep complex social feeds and elections out of MVP unless validated.

## 7. Non-functional requirements

- Responsive web experience; accessible keyboard navigation, semantic structure, clear consent and error states.
- Server-side permission checks, RLS, secure key handling, rate limiting, audit logging, export/deletion workflow.
- Transactional capacity; durable, observable, idempotent background jobs.
- Minimize data collection and retention; protect private meeting notes and sensitive career intent.
- Support deletion requests with immediate profile hiding, session revocation, matching suppression, and cancellation of unsent outreach. Proposed retention periods are provisional and subject to Hong Kong privacy/legal review; see `SECURITY.md`.
- AI failures must not block manual profile, matching, or outreach review flows where feasible.

## 8. MVP acceptance outcomes

An authorized pilot user can be verified, manage profile and purpose-specific consent, create any of the three journey intents, receive explainable suitable candidates without exceeding capacity, approve a draft, receive and respond to a request, schedule/complete a conversation, and track any referral independently. Alumni can govern discoverability and field visibility, pause/opt out, and set separate monthly and pending limits. Reminders follow the local-time schedule, cancel when appropriate, and expire at Day 10. Unauthorized users cannot access records. Company and alumni intelligence is sourced and labeled.

## 9. Out of scope for initial MVP

Institutional single sign-on or data feeds, job board, LinkedIn automation/scraping, calendar synchronization, social feed/elections, broad multi-university rollout, hiring prediction, and unreviewed AI-sent messages.

## 10. Retention and deletion requirements

On deletion request, immediately hide the profile, revoke sessions, stop matching and cancel unsent outreach. Track deletion requests and process account/profile data within a proposed 30-day window. Proposed retention is 12 months after a meeting for private notes, 12 months after request closure for sent outreach content, and 12 months for restricted security/admin audit events. Prefer verification decision metadata over document copies; if copies are necessary, propose deletion within 30 days after the decision and appeal period. These are provisional product targets, not statutory requirements; see `SECURITY.md` for backups, processors, legal holds, and independently authored participant data. Hong Kong privacy/legal review is required before pilot.

## 11. Success and guardrail metrics

Track activation and verification completion; relevant-candidate selection; acceptance and completed conversations; time to schedule; student usefulness; response burden and capacity fairness; declines/non-response without punitive scoring; opt-outs, complaints, privacy/security incidents, and notification delivery failures. Segment by intent while protecting small cohorts from re-identification.
