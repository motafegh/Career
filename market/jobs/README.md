# Serious Vacancy Records

**Status:** Active Career market record system  
**Purpose:** Preserve reusable public-safe history for vacancies that become important enough to justify their own durable record.

## Admission rule

Create one file in this directory when a vacancy reaches at least one of these states:

- **APPLICATION TRACK / APPLICATION READY**;
- **SERIOUS HIGH-PRIORITY or HIGH-STRETCH HOLD** with enough native-JD evidence that Career may realistically revisit it;
- **SCREEN / INTERVIEW / TAKE-HOME / OFFER** stage.

Do **not** create one file for every discovered vacancy, ordinary unresolved title, low-priority hold, rejection, benchmark, or stale listing. Those remain in dated market-refresh evidence under `../../tracking/research/`.

## What a job record owns

A job record is the durable public-safe lifecycle index for one vacancy. It should preserve:

- employer and role identity;
- source and last verified current/open evidence;
- current Career decision for that vacancy;
- concise responsibility/fit interpretation;
- important access or ownership-stretch boundary;
- links to claim audits, application packages, dated market research, and later public-safe feedback;
- status-history entries when the vacancy materially changes;
- the exact trigger for the next update.

It does **not** replace:

- `../EMPLOYABILITY_AND_MARKET_PLAN.md` for market/application policy;
- `../ALI_RAJABI_MASTER_CV.md` for canonical CV claims;
- `../../tracking/CAPABILITY_EVIDENCE_LEDGER.md` for capability ownership;
- `../../CAREER_STATE.md` for overall live Career position and next Career action;
- vacancy-specific claim-audit files for detailed evidence reasoning;
- application-package files for employer-facing tailored copy.

Link instead of duplicating those artifacts.

## Privacy boundary

These records must remain public-safe. Do not store:

- phone, email, home address, or private location details;
- compensation discussions;
- recruiter/private correspondence;
- private eligibility or legal details;
- private interview questions/material unless explicitly safe to publish;
- private submission screenshots or account data.

Public-safe outcome summaries such as `submitted`, `screen`, `interview`, `rejected`, `withdrawn`, `stale`, or `offer` may be recorded when actually evidenced.

## Lifecycle states

Use the smallest accurate state:

```text
SERIOUS_HOLD
APPLICATION_TRACK
APPLICATION_READY
SUBMITTED
SCREEN
INTERVIEW
TAKE_HOME
OFFER
REJECTED
WITHDRAWN
STALE_OR_CLOSED
```

Do not mark `SUBMITTED` until actual submission is privately evidenced.

## December 3 application-readiness freshness rule

See [public-safe readiness review](../../tracking/CAREER_REVIEW_LOG.md#2026-12-03--verified-application-readiness-milestone). Sahab exact employer-hosted form and separate board deadline verified; Punez native Quera role and matching company site retrieved. Private feasibility and approval remain open. Quera final authenticated submission not tested. No deadline inferred from listing age. Basalam both drafts reserve until independent trusted employer-linked route and location requirements established. Older October records remain historical materials, not current/open evidence. Failed retrieval is not closure. Private drafts stay outside Git.

## Current admitted records

- [SAHAB_SAHABINO_JUNIOR_PYTHON_DEVELOPER.md](SAHAB_SAHABINO_JUNIOR_PYTHON_DEVELOPER.md) — APPLICATION_TRACK, employer form verified, board deadline 2027-01-04.
- [PUNEZ_AI_JUNIOR_BACKEND_DEVELOPER.md](PUNEZ_AI_JUNIOR_BACKEND_DEVELOPER.md) — APPLICATION_TRACK, native Quera role; practical feasibility/approval pending.
- [BASALAM_PRODUCT_BUILDER_INTERNSHIP.md](BASALAM_PRODUCT_BUILDER_INTERNSHIP.md) — SERIOUS_HOLD, reserve.
- `RAHYAB_AI_SPECIALIST.md`, `HELMAN_AI_SOFTWARE_AUTOMATION.md`, `TEJARAT_HOOSHMAND_AI_SOFTWARE_INTERNSHIP.md` — historical prepared materials, current opening unverified.
- `JOOYESHGAR_PARDIS_ERAM_AI_ENGINEER.md` — SERIOUS_HOLD / HIGH-STRETCH, current opening unverified.

Synapse and Dropp are conditional alternatives; retained in bounded readiness review, not additional automatic applications.

## Normal workflow

```text
dated discovery / market refresh
→ native-JD resolution
→ if admission threshold is crossed: create/update job record
→ claim audit when needed
→ tailored application package when applying
→ private submission / employer interaction
→ update only the public-safe lifecycle result here
→ aggregate meaningful feedback back into Career review when warranted
```

The goal is durable continuity without creating a large application tracker or company-dossier system.