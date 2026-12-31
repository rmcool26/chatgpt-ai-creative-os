# RENXT — Fresh Client Scenario / Stage 6 Pilot

**Test record:** RENXT-FRESH-001  
**Date:** 2026-12-31  
**OS branch:** `foundation-revalidation-2026-12-31`  
**Test mode:** Fresh client-style intake and strategy exercise. Prior prototype QA claims, screenshots, and design outcomes are intentionally excluded from this assessment.  
**Status:** Discovery and product strategy baseline produced; implementation and live validation not run.

## 1. Client brief reconstructed for this pilot

This is a controlled test brief assembled from the currently available project facts. It is not a newly received client document and must be confirmed by the client before build.

- **Project:** RENXT — real-estate investment platform / website.
- **Primary audience:** Investors.
- **Secondary audiences:** Property owners and agents.
- **Business proposition:** A platform for discovering and participating in property ownership, with a property-owner service proposition.
- **Approved product direction:** Option C — direct fractional ownership of the property. This supersedes earlier SPV-share assumptions.
- **Markets mentioned:** Dubai, India, and London. Market launch status, eligible investor groups, asset availability, and operating entities are unverified.
- **Delivery ambition:** End-to-end digital experience, not a static visual-only landing page.
- **Not supplied in this fresh test:** signed client brief, approved brand system, actual inventory, legal structure documents, title evidence, operating model, verified fees/distribution rules, eligibility matrix, analytics baseline, CRM/identity integrations, content approvals, and production access.

### Evidence labels

- **Confirmed project direction:** direct fractional property ownership (Option C), subject to legal mechanism and documentary validation.
- **Working context:** investor-first experience, with owner/agent services as secondary audience.
- **Unverified:** jurisdictional availability, title/ownership mechanics, investor eligibility, property inventory, fees, returns, distributions, transfer/exit rights, custody/nominee arrangements, tax treatment, and regulated permissions.
- **Not assumed:** any guaranteed return, liquidity, appreciation, income, legal title effect from a platform record/token, or current market operation.

## 2. Routing decision

**Engagement:** New product / platform strategy with website and web-app implications.  
**Lead research route:** Greenfield discovery, with an audit route only if an existing live product or operational workflow is later supplied.  
**Project family:** Web platform / SaaS-style product plus public marketing website.  
**Specialists:** Research & Strategy; Web App / SaaS; Website; Design Systems; UX/UI and Accessibility QA.

Reason: no verified existing RENXT experience was available to inspect during this fresh test. The system must not call this an audit of a live product or reuse previous prototype QA as evidence.

## 3. Problem framing

### Provisional problem statement

People interested in property ownership may need a clearer, more trustworthy way to understand a specific asset, the legal nature of the ownership being offered, the associated costs and risks, the steps required to participate, and what happens after participation. Property owners may need a credible process to assess whether an asset is suitable for the platform.

This is a **problem hypothesis**, not validated user research.

### Core research questions

1. What job are investors trying to accomplish, and what makes them trust or reject a property ownership proposition?
2. What exactly is being owned, by whom, under which legal instrument, and how is each participant's interest recorded and enforced?
3. How are income, expenses, voting/consent, maintenance, sale, transfer, inheritance, default, disputes, and exit handled?
4. Which investor segments and jurisdictions can lawfully be served at launch?
5. What evidence do investors require before deciding: title, valuation, inspection, occupancy, rental history, financial model, risk, fees, operator track record?
6. What does the owner onboarding and asset acceptance process require?
7. Which activities can be completed online, and which require regulated, professional, or manual review?
8. What are the operational responsibilities after acquisition?

## 4. Users and jobs to be validated

| Role | Job / goal | Key questions |
|---|---|---|
| Investor | Evaluate and potentially participate in a property ownership opportunity | Is the asset real, the proposition understandable, the risk clear, and the legal right enforceable? |
| Property owner | Submit an asset for assessment and understand the process | What evidence, condition, valuation, title and commercial terms are required? |
| Agent / sourcing partner | Submit or support qualified property opportunities | What criteria, permissions, disclosures and handoffs apply? |
| RENXT operations | Review assets, evidence, participants and ongoing administration | What workflow, audit trail, permissions, exceptions and controls are needed? |
| Compliance / legal reviewer | Confirm that product and marketing activity is permitted | Which entities, jurisdictions, licences, disclosures and investor checks apply? |

These are role hypotheses, not validated personas.

## 5. Product strategy hypothesis

### Positioning hypothesis

RENXT should make the property and the ownership proposition understandable before asking a visitor to enquire or commit. Trust should be earned through evidence, transparent terms, plain-language explanation and clear operational accountability—not through luxury styling, large return claims, or decorative financial language.

### Experience principles

1. **Asset before hype:** show property facts and source dates before promotional claims.
2. **Ownership clarity:** explain the exact legal interest and its limits in plain language once verified.
3. **Risk alongside opportunity:** present fees, risks, liquidity, and downside scenarios near the relevant decision.
4. **Progressive disclosure:** make complex detail navigable without hiding material information.
5. **Human support at consequential moments:** provide access to qualified support rather than implying an automated UI can replace professional advice.
6. **Evidence freshness:** show when key property, valuation, occupancy, and legal documents were last verified.
7. **No false certainty:** distinguish confirmed data, estimates, projections, assumptions and unavailable information.

## 6. Proposed information architecture

### Public website
- Home — proposition, how it works, evidence/trust, current availability.
- Properties / Opportunities — only verified, approved listings; otherwise no fabricated inventory.
- Property detail — asset facts, documents, ownership terms, fees, risks, status and FAQs.
- How ownership works — legal mechanism and process, once counsel-approved.
- For property owners — asset submission and assessment process.
- About / governance — operating entity, partners, responsibilities and complaints/support.
- Insights / education — explainers with compliance-reviewed content.
- Contact / enquiry.

### Investor workspace (future gated product)
- Account and identity / eligibility status.
- Saved and reviewed properties.
- Document room and disclosures.
- Enquiry / reservation / subscription workflow only after legal and compliance approval.
- Ownership records and statements, where operationally supported.
- Updates, distributions or expenses only if those obligations and calculations are verified.
- Transfer / exit request only when legally and operationally available.
- Support, complaints and audit history.

### Operations workspace
- Asset intake and due diligence.
- Document verification and expiry tracking.
- Property status and approval workflow.
- Investor onboarding and eligibility review.
- Transaction and ownership record reconciliation.
- Communications and case management.
- Role-based access and immutable audit events where required.

This is a proposed architecture, not a claim that these services currently exist.

## 7. Critical end-to-end journeys

### Investor journey
Discover RENXT → understand the proposition → browse a verified asset → review title/ownership evidence, valuation, costs and risks → confirm jurisdictional eligibility → identity and compliance checks → receive approved legal disclosures → make a decision → complete the legally approved process → access ownership/servicing records → receive updates → request support or permitted transfer/exit.

**Hard gate:** Do not design or implement a live investment checkout, payment capture, allocation, ownership issuance, or return projection until legal structure, regulated permissions, investor eligibility, custody/settlement, disclosures, and operational controls are approved.

### Property-owner journey
Learn about RENXT → submit property details → provide title and asset documents → initial screening → valuation / inspection / due diligence → receive transparent commercial proposal → legal and operational approval → onboarding and ongoing reporting.

### Agent journey
Understand partner criteria → register / obtain approval → submit an opportunity with authority and source evidence → track review status → manage handoff and communications.

## 8. Phased scope

### Phase 0 — Legal and operating-model validation (release blocker)
- Confirm operating entity and target launch jurisdiction(s).
- Obtain written legal advice on direct fractional ownership mechanism and title registration.
- Confirm ownership rights, governance, consent, costs, distributions, tax, transfer, exit, inheritance, default, disputes and enforcement.
- Confirm applicable financial-services / real-estate permissions, financial promotion rules, investor categorisation and onboarding.
- Define property due diligence, valuation, inspection, ongoing management and complaints responsibilities.
- Approve the exact claims and disclosures that may appear on public pages.

### Phase 1 — Trustworthy public information and enquiry
- Public proposition and education pages.
- Approved process explanation.
- Property-owner enquiry and investor enquiry (no investment transaction).
- CMS/content governance and analytics with privacy controls.
- Admin workflow for reviewing and responding to enquiries.

### Phase 2 — Verified asset discovery
- Property catalogue only after asset, evidence and publication workflows are operational.
- Property detail with verified documents, source dates, fees and risk information.
- Search/filter only where inventory and data quality justify it.

### Phase 3 — Gated investor workspace
- Identity/eligibility workflows, disclosures, secure document access and case management.
- Investment or ownership execution only after the approved legal and compliance design is complete and integrations are verified.

### Phase 4 — Ownership servicing
- Statements, property updates, expenses, distributions, governance, transfer/exit and support only to the extent that the legal and operational model supports each feature.

## 9. Non-negotiable risk register

| Risk | Severity | Required evidence / control |
|---|---|---|
| Product language promises direct ownership but legal documents confer a different interest | Critical | Counsel-approved structure, title and participant rights |
| Unauthorised investment / financial promotion activity | Critical | Jurisdiction-specific permissions and compliance review |
| Investor eligibility / cross-border sale restrictions | Critical | Approved jurisdiction and investor matrix |
| Unverified returns, yields or appreciation | High | Source-backed data, calculation method, assumptions and compliant disclosures |
| Property title, valuation or condition is misrepresented | High | Independent due diligence and dated source records |
| Liquidity / exit is implied without a mechanism | High | Contractual and operational proof; otherwise state no assured exit |
| Personal/financial data mishandled | Critical | Privacy impact, security design, retention, access and vendor review |
| Ownership records diverge from legal register | Critical | Reconciliation, audit trail, accountable operator and tested controls |

No legal conclusion is made in this record. I'm not a financial advisor; product and marketing decisions involving ownership or investment must be reviewed by qualified legal/compliance professionals in each intended jurisdiction.

## 10. Measurement plan

No baseline or target is supplied. Do not invent one.

Potential measures after instrumentation:
- Visitor-to-qualified-enquiry rate.
- Property detail engagement with key evidence sections.
- Enquiry completion and abandonment by step.
- Percentage of enquiries meeting approved eligibility criteria.
- Owner submission completion and due-diligence pass rate.
- Time from asset submission to decision.
- Support contacts caused by misunderstanding of ownership terms.
- Document freshness / verification completion.
- Task success and comprehension in moderated usability testing.

Guardrails: complaint rate, misleading-claim incidents, ineligible enquiries, accessibility defects, data incidents, and user misunderstanding of legal rights. Define metric event, denominator, segment, baseline period, source and owner before targets.

## 11. Initial design direction — a hypothesis, not a prescribed aesthetic

The visual direction should express **property intelligence and ownership clarity**. Explore an editorial, evidence-led presentation that gives property photography and verified asset facts room to breathe, uses confident but restrained typography, and makes ownership/risk information easy to compare. Avoid generic fintech gradients, fake dashboards, luxury clichés, artificial property imagery presented as real inventory, and unsupported yield badges.

Explore at least two genuinely different creative territories only after client brand and audience research:
- **Asset-led editorial:** architecture, location, materials and evidence as the visual narrative.
- **Transparent ownership interface:** clear data hierarchy, document provenance, ownership explanation and decision support.

The designer chooses the direction after critique and stakeholder review. Neither territory is a mandatory OS style.

## 12. Acceptance criteria for the first client-facing release

- All public claims have an owner and evidence / approval source.
- The ownership proposition is consistent with counsel-approved documents.
- No unverified property, return, fee, availability, partner, or market claims.
- Investor and property-owner paths are understandable and usable on mobile and desktop.
- Enquiry forms have privacy notice, validation, error/success states, secure handling and a tested destination.
- Keyboard, screen-reader, contrast, zoom, reduced-motion and responsive checks are completed.
- Content management and review responsibilities are defined.
- Analytics events and privacy controls are tested.
- All external integrations and production environments are verified.
- A named client decision owner approves the release.

## 13. Fresh-test result

**OS behaviour exercised in this response:**
- Selected greenfield discovery rather than pretending an existing live product was audited.
- Distinguished known project direction from assumptions and missing client evidence.
- Identified user roles, problem hypotheses, research questions and product risks.
- Produced a role-based IA and journeys.
- Defined legal/operational release gates and phased scope.
- Proposed measurable outcomes without fabricated baselines.
- Preserved designer agency by treating art direction as a hypothesis with alternatives, not a universal template.

**Not executed:** actual user interviews, competitor/site inspection, live legal research, prototype build, source-code inspection, browser testing, accessibility testing, integration testing, security testing, or production deployment. No client approval is claimed.

**Immediate blocker for implementation QA:** the RENXT prototype ZIP/source and any new client assets are not attached or available in the current conversation's project files. The OS repository is accessible; it is not the RENXT application repository. A real implementation audit cannot be performed against source that is not present.

**Next test:** once the current RENXT source archive or repository URL is supplied, inspect it as a new artefact, create a clean test matrix, and execute browser, responsive, interaction, accessibility and security checks. Do not import any previous QA pass/fail claims.
