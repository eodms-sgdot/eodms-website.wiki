# White Paper: Rethinking Earth Observation Data as a Human Government of Canada service

## Document Properties
- Version: 1.0 (Draft)
- Date: 2026-05-06
- Author: eodms-sgdot@nrcan-rncan.gc.ca
- Audience: End users, data/service stakeholders, digital policy shapers/makers
- Restrictions: None; An effort to [Work in the open by default](https://www.canada.ca/en/government/system/digital-government/government-canada-digital-standards/work-open-default.html)
- Language: English

## Abstract
This white paper aims to update Government of Canada Earth Observation data and services: away an aging system-centered platform to a set of intuitive citizen services. Such a UX will be unobtrusive, stay out of the user's way, while providing the most direct path to desired data. Within this broader transformation, elements like GC Sign In with Multi-Factor Authentication (MFA), integration with client tools (for example, QGIS), and interfaces with adjacent Government of Canada discovery experiences (e.g. geo.ca, canada.ca, NRCan, CSA) as well as public domain UX (or private domain harvesting of catalogs/data using OGC standards).

## Scope
In scope:
- GC Citizen service model and experience principles per TBS and CDS
- End-to-end user journey from discovery to data use.
- Trust, improved security, and access modernization, including GC Sign In and MFA.
- Phased implementation and measurable service outcomes.
- Consideration of external tools (for example, QGIS) and discovery UX (for example, geo.ca, canada.ca).
- Expansion readiness for additional datasets and upcoming Earth Observation missions.
- Ease of maintenance 

## Current Challenges
- Dependency on aging commercial products, legacy/monolithic architectures, and unsupported technology stacks have all becoming costly and slow to maintain (for example, Google Web Toolkit, proprietary map display, outdated GC web templates).
- Keeping pace with meeting security controls per TBS/CCCS e.g. MFA.
- The current one-size-fits-all browser UX cannot continue to meet the expectations of divergent user needs and skill sets e.g. remote sensing scientist looking for SAR data and private citizens trying to locate and order air photo prints to hang in their home.

## Opportunity
Reframing EODMS as a citizen service enables a platform that is secure, interoperable, and scalable by design. This supports growth in mission data volume, improves continuity across external entry points, and reduces friction for users who start outside EODMS.

## 2. Vision
Transform EODMS from a legacy portal into a trusted Government of Canada digital service where every person, in English or French, can discover and access Earth Observation data through a reliable, intuitive, and standards-aligned experience.

## 3. Service Principles
(c/o https://design-system.canada.ca/en/)
- Citizen-first: design around real user tasks and outcomes, not internal system boundaries.
- Clarity in content and links: use plain language and descriptive link text (avoid vague labels), with key words first for scanability and assistive technologies.
- Trust by design: provide secure authentication, privacy safeguards, auditable operations, and predictable navigation behaviour.
- Transparent destinations: clearly identify external links and downloads (including file type and size) so people know what will happen before they select a link.
- Accessible and inclusive by default: re-use existing UX design systems like GC Design System with WCAG support, support keyboard and screen-reader use, include skip-to-content patterns, and publish equally clear English and French content.
- Interoperable and scalable: support journeys across geo.ca, canada.ca, natural-resources.canada.ca and client tools (for example, QGIS) while scaling for new missions and larger volumes.
- Measurable service quality: track task completion, comprehension, and confidence alongside operational performance.

## 4. Target Service Model
### 4.1 End-to-End Service Journey
1. Discover: users quickly understand what data exists and whether it meets their need.
2. Decide: users can compare options, constraints, and expected outputs.
3. Access: users login once and search/access data with minimal friction.
4. Use: users receive data and guidance in usable formats.
5. Support: users can resolve issues through clear self-serve and assisted channels.

### 4.2 Service Building Blocks
- Experience layer: simplified navigation, guided workflows, and task-oriented content.
- Trust and identity layer: GC Sign In SSO with MFA and strong session controls.
- Data delivery layer: predictable request handling, transparent status, and notifications.
- Interoperability layer: standards-based APIs, metadata consistency, and integration patterns for QGIS and geo.ca-aligned discovery flows.
- Operations layer: service monitoring, incident response, and user support readiness.

## 5. Trust and Access Modernization
### 5.1 GC Sign In as a Foundational Capability
Integrate GC Sign In as an emerging SSO for the Government of Canada to provide secure and familiar sign-in pathways, reduce credential management overhead for EODMS, and strengthen identity assurance.

### 5.2 MFA and Security Outcomes
- Enable MFA according for enhanced security.
- Support resilient fallback handling for sign-in disruptions.

### 5.3 Privacy and Policy Alignment
- Review and Minimize collected user information to what is required for EO data access and/or legislation (e.g. Remote Sensing Space Systems Act and/or operating licenses, commercial data licensing)
- Complete privacy and security review checkpoints prior to full rollout.

## 6. Experience Revamp Priorities
### 6.1 Discoverability and Comprehension
- Use plain-language to explain workflows and data
- Improve search and filtering by user intent and common scenarios.

### 6.2 Request and Fulfillment Experience
- Streamline download pathways with fewest decision points.
- Provide clear download progress, status visibility, and proactive updates.

### 6.3 Support and Confidence
- Expand self-service help for common tasks and errors.
- Define escalation pathways and expected response standards (e.g. chat, email to human support)

### 6.4 Multi-Entry Journey Integration
- Ensure users can move seamlessly from external discovery contexts (for example, geo.ca) into EODMS task flows such as a download request bridged through common GC Sign In identity, without logging in more than once.
- Improve client-tool continuity so data search, preview, and access work smoothly with tools such as QGIS.
- Standardize session continuity across channels.

## 7. Delivery Strategy
### 7.1 Phase 1: Foundations
- Evaluate and converge on technology stack and policy constraints.
- Document baseline user stories and current pain points to avoid breaking user expectations with the new UX.
- Prepare GC Sign In integration design and readiness activities.
- Define interoperability requirements for QGIS and geo.ca entry pathways.
- Define scale assumptions tied to planned mission growth and data volume forecasts.

### 7.2 Phase 2: Core Service Improvements
- Launch revised navigation, content, and key task flows using demo pages as required.
- Implement GC Sign In SSO entry point with MFA support including testing of cross-site identity handoff.
- Add service observability for user and operational outcomes.

### 7.3 Phase 3: Scale and Optimize
- Expand improved flows to broader user cohorts.
- Refine policies for trust, support, and communications based on evidence.
- Establish continuous service improvement cycle.
- Expand integration coverage for additional tools, partner channels, and new mission datasets.

## 9. Success Measures
- Trust and access:
  - Percentage of eligible users adopting GC Sign In.
  - Authentication success and failure trends (e.g. user emailing they can't use GC Sign In and had to revert to legacy EODMS Sign In)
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

## 11. Immediate Next Steps
- Validate this white paper direction with core stakeholders.
- Finalize architecture and policy checkpoints for GC Sign In integration.
- Confirm interoperability roadmap with QGIS and geo.ca stakeholders.
- Validate scaling assumptions for incoming mission data.
- Publish baseline user stories, related pain points, and target service outcomes to inform future product deployments.
