# White Paper: Rethinking Earth Observation Data as a Human Government of Canada service

## Abstract
This white paper aims to update EODMS: away from an aging web application to a set of simple, secure, easy-to-use EO data services. Such a user experience (UX) will provide users with the most direct path to the data. It will also rely on established Government of Canada (GC) services (e.g. [GC Design System](https://design-system.canada.ca/en/) and Single Sign-On), established tools like QGIS, and interface well with adjacent discovery UXs (e.g. geo.ca, canada.ca, NRCan, CSA) as well as public domain UXs. 

## Scope
In scope:
- [GC service and digital guidance/policies](https://www.canada.ca/en/government/system/digital-government.html)
- End-to-end user journey from discovery to data use.
- Improved trust, security, and access modernization, including SSO.
- Phased implementation and measurable gains.
- Consideration of external tools (for example, QGIS) and discovery UX (for example, geo.ca, canada.ca).
- Expansion readiness/performance for additional datasets and upcoming EO missions.
- Ease of maintenance i.e. a small team of civil servants can evolve the new UX (with support through contracting and AI)

## Current Challenges
- Aging commercial products w/ legacy/monolithic architectures, and dead technology stacks have becoming costly and slow to maintain (e.g. Google Web Toolkit, proprietary mapping, outdated GC web templates).
- Meeting evolving cybersecurity expectations and compliance requirements.
- The current one-size-fits-all browser UX cannot meet all the needs of divergent user stories e.g. remote sensing scientist looking for SAR data and private citizens ordering air photo prints to hang in their home.

## Stock Taking

This is not NRCan's first orbit with EO UX :) NRCan's previous "portals" include CEOCat, NAPL Online, and NEODF - with the current EODMS replacing those. EODMS was conceived in 2013, deployed in 2018 and has marched on to today. The next UX should not allow legacy complexity to survive a rewrite.

<img alt="Previous NRCan CEOCat, NEODF, EODMS through the decades" src="https://github.com/user-attachments/assets/39ca5788-d109-4d56-a7c6-01082f4f1c2a" />

###### Figure: Previous NRCan EO portals: CEOCat, NEODF, EODMS through the decades  



Commercial platforms and national/public EO portals will also be considered as reference points for user expectations around discovery, evaluation, interoperability, and delivery, but it seems clear that no one has a silver bullet.

The challenge for EODMS is clear: the next iteration should not be framed as a simple portal replacement but rather **a set** of services that fulfill core EO tasks, reduces friction, improves interoperability, and uses sustainable technology and content patterns that a small public-sector team can maintain (or replace) over time.

## Opportunity
Reframing EODMS as a citizen service enables a platform that is secure, interoperable, and scalable by design. This supports growth in EO data volumes, improves continuity across external entry points, and reduces friction for users who start outside EODMS.

## Vision
Transform EODMS from a legacy portal into a trusted Government of Canada digital service where every person can discover and access Earth Observation data through a reliable, intuitive, and standards-aligned experience.

## Service Principles

- Task-first: design around core EO tasks such as searching, filtering, previewing, comparing, processing, and downloading data.
- Clarity at decision points: use plain language to explain datasets, coverage, licensing, formats, and delivery options so people can quickly decide whether data meets their needs.
- Trust by design: provide secure authentication, privacy safeguards, auditable operations, and predictable navigation throughout search and download workflows.
- Transparent search and download behaviour: make filters, availability, processing steps, file formats, file sizes, and expected delivery times clear before a user submits a request or starts a download.
- Accessible and inclusive by default: support keyboard and screen-reader use, clear link text, skip-to-content patterns, and equally clear English and French content for both novice and expert users.
- Interoperable where users work: support journeys that begin in geo.ca, canada.ca, or client tools such as QGIS, and preserve continuity into EODMS search, order, and download tasks.
- Measurable service quality: track whether users can successfully find the right data, complete common download workflows, and understand status, next steps, and outcomes.

(inspired by https://design-system.canada.ca)

## Targets
### End-to-End Services
1. Discover: users quickly find relevant EO data by area, time, sensor, product type, and coverage.
2. Assess: users can review preview imagery, metadata, licensing, quality, and delivery constraints to determine fitness for use.
3. Request: users authenticate once, refine their selection, and submit a download or processing request with minimal friction.
4. Receive: users get data, status updates, and delivery guidance in formats they can use in web and client-tool workflows.
5. Support: users can resolve issues through clear self-serve help, request status visibility, and assisted support when needed.

### Building Blocks
- Experience layer: simplified navigation, guided workflows, and task-oriented content.
- Trust and identity layer: Authentication APIs with support for SSO and MFA and strong session controls.
- Data delivery layer: predictable request handling, transparent status, and notifications.
- Interoperability layer: standards-based APIs, metadata consistency, and integration patterns for QGIS and geo.ca-aligned discovery flows.
- Operations layer: service monitoring, incident response, and user support readiness.

## Highlights
### Renewed UX as a Top Priority
Deliver a responsive, refreshed, task-first UX that simplifies EO search, assessment, request, and download workflows for both novice and expert users.

### SSO and MFA as a Foundational Capability
Integrate modern SSO and MFA capabilities to provide secure and familiar sign-in pathways, reduce credential management overhead for EODMS, and strengthen identity assurance.

### Privacy and Policy Alignment
- Review and minimize collected user information to what is required for EO data access and/or legislation (e.g. Remote Sensing Space Systems Act and/or operating licenses, commercial data licensing).
- Complete privacy and security review checkpoints prior to full rollout.

### Support and Confidence
- Expand self-service help for common tasks and errors.
- Define escalation pathways and expected response standards (e.g. chat, email to human support)

### Multi-Entry Journey Integration
- Ensure users can move seamlessly from external discovery contexts into EODMS UX. For example, initiate a download in geo.ca, transition to an EODMS download UX, enabled by SSO.
- Improve client-tool continuity so data search, preview, and access work smoothly with tools such as QGIS.

## Delivery Strategy
### Phase 1: Foundations
- Evaluate and converge on minimal technology stack considering web/accessibility constraints.
- Document baseline user stories to avoid "throwing the baby out with the bath water"
- Assess and prepare SSO and MFA integration design and readiness activities.
- Define interoperability requirements for QGIS and geo.ca entry pathways.
- Define scale assumptions tied EO data volume forecasts.

### Phase 2: Incremental Service Improvements
- Conduct piloting exercises for revised navigation, content, and key task flows, publishing production-ready demo pages.
- Implement SSO entry points, including testing of cross-site identity handoff.
- Add service observability for user and operational outcomes using automated metrics and reporting.

### Phase 3: Scale and Optimize
- Expand improved flows to broader user cohorts.
- Expand integration coverage for additional tools, partner channels, and new mission datasets.

## Success Measures
- Trust and access:
  - Percentage of eligible users adopting SSO.
  - Authentication success and failure trends (e.g. users unable to access SSO and reverting to legacy sign-in pathways).
- Service experience:
  - Completion rate for top baseline user stories.
  - Time to complete key request flows.
  - User-reported clarity and confidence indicators. (e.g. emails and GitHub feedback)
- Interoperability and expansion readiness:
  - Percentage of high-value workflows supported through QGIS and related client tools.
  - Successful referral and handoff rate from discovery UX such as geo.ca.
  - Throughput, latency, and fulfillment trends as mission datasets grow.
- Operational performance:
  - Support volume for top issues and resolution time.
  - Incident frequency and recovery performance.

## Immediate Next Steps
- Validate this white paper direction by gathering feedback from core stakeholders, starting with end users.
- Converge on architecture and policy checkpoints.
- Confirm interoperability roadmap with QGIS and geo.ca stakeholders.
- Validate scaling assumptions for incoming EO data forecasts.
- Publish baseline user stories, related pain points, and target service outcomes to inform future product deployments.

## Document Properties
- **Version:** 1.0 (Draft)
- **Date:** 2026-05-06
- **Author:** eodms-sgdot@nrcan-rncan.gc.ca
- **Audience:** End users, data/service stakeholders, digital policy shapers/makers
- **Restrictions:** None; An effort to [Work in the open by default](https://www.canada.ca/en/government/system/digital-government/government-canada-digital-standards/work-open-default.html)
- Language: English (version française à venir)
