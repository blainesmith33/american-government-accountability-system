# Project Status and Development Direction

**Project:** American Government Accountability System  
**Repository:** `blainesmith33/american-government-accountability-system`  
**Status date:** 2026-12-09  
**Current phase:** Stage 1 — methodology adopted; operationalization and validation outstanding  
**Organizational development:** Nonprofit formation and funding-readiness planning in progress  
**Status:** Foundational Charter and Research and Evidence Methodology adopted; operational procedures, limited research testing, independent validation, and nonprofit formation remain outstanding

---

## 1. Executive status

The American Government Accountability System is an independent research and systems-design project intended to make the structure, authority, responsibilities, operations, and accountability of the United States government understandable and inspectable by the public.

The project begins by documenting the government as it legally and institutionally exists. It will establish a source-grounded baseline before proposing institutional, procedural, or legislative improvements.

The repository has been initialized with:

- A project README establishing purpose, scope, foundational principles, human-authority boundaries, evidence expectations, and the intended research sequence.
- An `extracted_chats/` archive containing 25 Markdown conversation records and 25 corresponding raw JSON exports. These preserve project formation, governance decisions, research architecture, nonprofit planning, and subsequent development discussions.

The project is **founded, with its Foundational Charter and Research and Evidence Methodology adopted, but not yet operationalized**. Its purpose, governing principles, accountability standard, human-authority boundary, legal-foundation approach, and research/evidence standards are established. Stage 1 remains active because operational procedures still require specification and testing against a limited research exercise. Recent conversations have produced working specifications for the federal institutional inventory and taxonomy, financial traceability, historical source acquisition, structured knowledge/RAG architecture, and a preliminary Congressional institutional register. The register now enumerates the House and Senate committee structures for the 119th Congress at directory level, including 20 House standing committees, two House select committees, 16 Senate standing committees, four Senate select/special committees, four joint committees, and the Senate directory's 70 subcommittee entries. These are standalone preliminary records, not complete legal/operational inventories or completed government research. The legal-source registry, complete federal institutional/position inventory, operational data structures, substantive funding-stream research, and public-facing system remain outstanding. A separate organizational-development workstream is documented as preliminary planning; it does not establish a legal entity or change the research sequence.

This document records that distinction so that plans are not mistaken for completed work.

### December 9, 2026 — Consolidated assessment

The current public-facing product objective remains unchanged: enable people to understand government, inspect evidence, monitor activity, ask questions, challenge discrepancies, and propose corrections under lawful human authority. Research infrastructure is the foundation, not the final product.

| Workstream | Current maturity |
|---|---|
| Foundational Charter and Research and Evidence Methodology v1.0 | Adopted December 6, 2026 |
| Institutional inventory, financial traceability, historical source acquisition | Documented working specifications |
| Congressional register and jurisdiction mapping | Preliminary research and crosswalks |
| Executive departments | Individual crosswalk documents for all 15 departments; not complete or independently validated inventories |
| Structured knowledge and RAG | Documented architecture; operational implementation outstanding |
| Public accountability platform | Intended product; not deployed |
| Nonprofit governance, staffing, compensation and financial planning | Preliminary proposals and planning assumptions; pre-formation |
| Operational research validation | Outstanding; Stage 1 exit condition not satisfied |

The December 9 artifact reconciliation (commit `c7c574e`) screened all 25 archived Markdown conversations and restored the [public introduction](AGAS_PUBLIC_INTRODUCTION_2026-12-07.md) and [historical nonprofit legal formation blueprint](AGAS_NONPROFIT_LEGAL_FORMATION_AND_GOVERNANCE_BLUEPRINT.md), synchronized the [Project Instructions reference](CHATGPT_PROJECT_INSTRUCTIONS_REFERENCE.md), and updated the [documentation audit](PROJECT_DOCUMENTATION_AUDIT.md). The original promotional image remains unrecovered. Operational Research Framework v1.0 remains an unfinished proposal, with related requirements distributed across existing documents. The legal blueprint is a historical working draft, not adopted corporate governance or legal advice.

Recommended next milestone: operationalize the adopted methodology and validate a bounded end-to-end research exercise. Define source, evidence, claim and relationship records; temporal and provenance requirements; preservation and integrity controls; human review and correction procedures; and measurable validation criteria. Implement a bounded evidence and structured knowledge dataset, test retrieval and source-to-answer traceability, and document review results before expanding. Organizational readiness may proceed in parallel through qualified legal and financial review, governance decisions and formation preparation. No incorporation, tax-exempt recognition, Board appointment, approved compensation or secured funding is established in the reviewed records.

These are assessment recommendations, not newly adopted specifications, technology selections, or authorization to advance the formal stage. The assessment is based on repository inspection and archived conversation screening, not an exhaustive line-by-line audit of every document or raw JSON branch, independent external-source verification, legal or financial validation, or runtime testing. Earlier dated development records below are retained as historical context. See the [root status summary](../PROJECT_STATUS.md) and [README](../README.md) for current public-facing summaries.


## 2. Why the project exists

The initial discussions began with a practical concern about the relationship between public assistance, government spending, economic conditions, and the everyday experience of ordinary people. That discussion developed into a broader question:

**Who is government accountable to, and how can the public establish what government is legally required to do, what it says it does, and what the evidence shows it actually does?**

The project is not founded on the assumption that every government institution or public official is corrupt. Nor will dissatisfaction, suspicion, political rhetoric, or an unexplained discrepancy be treated as proof of wrongdoing.

The project exists to make government claims testable against law and evidence, to identify where responsibility or authority is unclear, and to make unresolved discrepancies visible rather than allowing them to disappear between institutions.

The originating conversations are preserved as project history and motivation. They are not, by themselves, evidence establishing claims about government conduct, public spending, or legal violations. Those questions require independent research and traceable sources.

## 3. Established project decisions

The following decisions are established in the project README and originating discussions.

### 3.1 Document the existing system first

The initial task is to document the United States government as it legally and institutionally exists, including its actual structures, authorities, responsibilities, procedures, limitations, oversight mechanisms, and documented operations.

Proposed reforms must remain separate from the baseline description. The project must first establish what exists and what evidence supports that account.

### 3.2 Apply the three-part accountability standard

Every institutional examination must keep three records distinct:

1. **Legal authority and obligation** — what the Constitution, statutes, regulations, binding judicial decisions, and other applicable legal instruments authorize or require.
2. **Institutional representation** — what an office or institution says its responsibilities, procedures, interpretations, and performance are.
3. **Demonstrated conduct** — what reliable evidence establishes about decisions, actions, omissions, expenditures, outcomes, and performance.

The project must identify divergences among these records. An institution's explanation is evidence of its position; it is not, by itself, proof that its conduct was lawful or that it fulfilled its obligations.

A discrepancy is a matter requiring classification and examination, not an automatic finding of misconduct. Its possible explanations may include unlawful conduct, administrative failure, conflicting authorities, ambiguous or outdated law, incomplete evidence, legitimate legal disagreement, or other circumstances.

### 3.3 No unaccountable space between authority, representation, and conduct

Where the legal requirement, institutional representation, and demonstrated conduct do not align, the discrepancy must be:

- Recorded rather than silently reconciled.
- Supported by available evidence and linked to its sources.
- Classified according to what is known, alleged, disputed, or unresolved.
- Connected to the offices and human decision-makers with relevant authority and responsibility, where that can be established.
- Routed to the appropriate lawful review, oversight, or remedy process.
- Tracked until resolved by an authorized process or explicitly retained as unresolved.

An institution must not be able to close a discrepancy merely by supplying its own explanation. Its response must be preserved alongside the evidence and any independent review.

### 3.4 THA: Transparency, Honesty, and Agency

THA is the project's governing design orientation:

- **Transparency:** Make authority, responsibilities, decisions, resources, procedures, evidence, and limitations inspectable to the fullest extent compatible with applicable law and legitimate protections.
- **Honesty:** Distinguish verified facts, source statements, institutional claims, interpretations, allegations, uncertainty, missing evidence, and unresolved questions.
- **Agency:** Enable people to investigate, understand, question, challenge, and participate in lawful processes of public oversight and change, without making access dependent on wealth, credentials, or social position.

These principles must become testable requirements for the project's research practices, records, tools, and public interfaces.

### 3.5 Human authority is the root authority

AI is never a governmental authority and must never become an independent source of authorization.

AI-assisted tools may support research, retrieval, organization, comparison, analysis, explanation, monitoring, and coordination. They may identify apparent inconsistencies and prepare material for human review.

They may not independently authorize, approve, execute, or validate consequential governmental actions. An AI-generated assessment is not a legal judgment or an authoritative finding of misconduct.

Consequential decisions must remain with identifiable human decision-makers who possess the relevant lawful authority, can inspect the material evidence, and can reject the system's recommendation. Responsibility must not be obscured or transferred to an automated system. AI must not be the final judge of its own accuracy, conduct, or accountability.

### 3.6 Constitutional and institutional legitimacy

The project is not intended to replace the Constitution, establish an authority above it, bypass separation of powers, or disregard federalism, due process, jurisdiction, or lawful remedies.

The Constitution and applicable law remain the sources and limits of governmental authority. The project documents, analyzes, and makes that authority more inspectable; it does not grant itself governmental power.

### 3.7 Primary legal foundation and treatment of executive and administrative action

**Adopted decision:** The Constitution and enacted federal law are the project's primary legal foundation. Executive and administrative interpretations, instruments, policies, and actions must be documented separately and assessed according to their actual legal authority, scope, applicability, and effect.

This decision does not establish a simplistic universal ranking for every legal instrument. Regulations, judicial decisions, executive actions, administrative interpretations, and nonbinding guidance must each be classified according to their governing legal framework and actual legal effect. The project must not treat an institutional interpretation or assertion as proof that the interpretation is legally correct.

### 3.8 Preservation of historical legal sources and evaluation across legal changes

**Adopted decision (approved 2026-12-06):** Preserve original legal-source texts and historically applicable versions, together with sufficient provenance to establish the source, issuing authority, jurisdiction, publication or enactment date, effective dates, retrieval or verification date, and subsequent amendments, repeal, replacement, or judicial treatment.

Government conduct must be evaluated against the law applicable to that conduct at the time it occurred. A later amendment, repeal, replacement, or other legal change does not, merely by occurring, excuse, validate, or erase the legal significance of earlier conduct. Conduct continuing or occurring after a change must be evaluated against the law applicable to that later conduct. Whether a later legal change has retroactive effect is a separate legal question that must be analyzed under the governing rules and recorded with its supporting authority; retroactive effect must not be presumed either way.

Historical versions must remain available for comparison. Current law must not be substituted for the historically applicable text when examining earlier conduct. The project must preserve uncertainty and disputes about effective dates, applicability, transition provisions, and retroactivity for qualified human/legal review.

## 4. Current repository state

| Area | Current state |
|---|---|
| GitHub repository | Created; public repository on `main` |
| README | Present; establishes project purpose and foundational direction |
| Project history | 25 Markdown conversation archives and 25 matching raw JSON exports under `extracted_chats/` |
| Foundational Charter | Adopted; `FOUNDATIONAL_CHARTER.md` at repository root |
| Research methodology | `docs/RESEARCH_AND_EVIDENCE_METHODOLOGY.md` adopted December 6, 2026; operational procedures and limited research validation remain in progress |
| Evidence classification standard | Definitions and status vocabulary adopted in the Research and Evidence Methodology; record formats and operational application remain to be specified and tested |
| Legal-source registry | Not yet created; source architecture and requirements documented, but registry itself remains outstanding |
| Federal institution and office inventory | Scope, taxonomy, completeness standard, and initial three-branch baseline documented; complete entity/position inventory not yet established |
| Authority and responsibility records | Required-government/actual-government model and financial responsibility mapping specified; populated authority/position records not yet established |
| Spending and performance research | Financial traceability framework documented; no complete funding stream has yet been researched and traced |
| Public-facing software or platform | Not implemented |
| Independent validation process | Not yet established; limited methodology testing and independent validation remain outstanding |
| Nonprofit organizational direction | Nonprofit direction accepted in planning; legal structure and tax treatment require qualified review |
| Nonprofit formation and governance blueprint | Preliminary organizational development and funding plan committed as a working document; proposals remain unapproved and require professional review |
| Founding Board | No candidates recruited or directors appointed |
| Legal formation | No corporation formed; no EIN or IRS exemption application submitted |
| Funding and operations | No grants secured; no organizational operations or employment established |

The conversation archive preserves project formation and decisions. It is not a completed research corpus about the government. Seven AGAS Funding Strategy conversations provide the principal source history for the recent research-architecture and nonprofit-planning documents.

## 5. Intended scope and boundaries

### Initial scope: the federal government

The first research baseline will cover the United States federal government, including:

- The Constitution and amendments.
- The legislative, executive, and judicial branches.
- Constitutional offices and statutory offices.
- Departments, agencies, commissions, boards, government corporations, and other federal institutions.
- Officeholders, appointment and election mechanisms, terms, duties, and qualifications.
- Legal authority, delegated powers, jurisdiction, limitations, and interinstitutional relationships.
- Appropriations, budgets, expenditures, contracts, personnel, and other public resources.
- Reporting, oversight, audits, investigations, judicial review, complaints, appeals, and enforcement.
- Documented operations, decisions, omissions, and performance.
- Conflicts, overlaps, gaps, ambiguities, and discrepancies.

State, territorial, tribal, and local governments are relevant to the larger American governmental landscape, but they must be documented within their distinct constitutional and legal frameworks. They should not be treated as interchangeable with federal institutions or assumed to share the same authority structure.

### What the project will not presume

The project will not presume:

- That a policy outcome proves intent.
- That a discrepancy proves corruption or illegality.
- That an institution's own account is independently verified.
- That an allegation, investigation, audit observation, or lawsuit is equivalent to a final finding.
- That public support alone creates legal authority.
- That an AI assessment can determine legal responsibility or authorize a remedy.

## 6. Development direction

Work should proceed in controlled stages. Each stage should produce reviewable artifacts and explicit completion criteria. Later stages should depend on the evidence and decisions established in earlier ones.

### Stage 1 — Establish the project's governing framework

**Objective:** Define the rules that govern all subsequent research, documentation, analysis, and system design.

Planned artifacts:

- Foundational Charter.
- Research and evidence methodology.
- Source hierarchy and citation requirements.
- Evidence-status vocabulary and classification rules.
- Human authority and AI-use requirements.
- Privacy, security, and responsible disclosure principles.
- Scope, terminology, and change-control rules.

The adopted Charter makes the project's purpose and non-negotiable constraints explicit. The adopted Research and Evidence Methodology formalizes source selection, historical version control, evidence-status definitions, claim documentation, citation, legal analysis, conflicting evidence, review, challenges, corrections, privacy/security, AI-use boundaries, and change control. The remaining Stage 1 work is operational: define usable source and claim record formats, select and document preservation/integrity mechanisms, specify practical verification and review procedures, establish operational challenge/correction workflows, and test the methodology against a limited research exercise. Historical-source preservation and evaluation of conduct under the law applicable at the time are adopted requirements.

**Exit condition:** The adopted methodology's procedures are sufficiently specified to apply consistently, and a limited research exercise has tested those procedures. The project principal reviews the test results and any required revisions before Stage 1 is marked complete.

### Stage 2 — Build the constitutional and legal source foundation

**Objective:** Establish the authoritative source base from which institutional authority and obligations can be traced.

Initial source categories:

- Constitution and amendments.
- United States Code and relevant session laws.
- Code of Federal Regulations and Federal Register.
- Federal court decisions, with precedential status and jurisdiction identified.
- Congressional records, hearings, committee materials, and enacted legislation.
- Official agency authorities, organizational materials, directives, and reports.
- Government manuals and official directories.
- Inspectors general, Government Accountability Office, and other oversight records.
- Budgets, appropriations, procurement, contract, and spending records.

For each source, record its issuing authority, source location, date, jurisdiction, legal or evidentiary status, relevant version, effective dates, retrieval or verification date, and relationship to the claims it supports. Preserve original source texts and historically applicable versions, along with provenance and a record of subsequent changes. The source registry's versioning and preservation rules must implement the adopted requirement to evaluate conduct against the law applicable when it occurred.

Secondary sources may help locate, explain, or contextualize primary material, but their status must remain clear. Conflicts between sources must be recorded and examined rather than silently resolved.

**Adopted legal-foundation rule:** The Constitution and enacted federal law are the primary legal foundation. Executive and administrative interpretations and actions are recorded separately and assessed according to their actual legal authority, scope, applicability, and effect. Other legal instruments must be classified according to their actual legal status and effect; no simplistic universal ranking is presumed.

**Exit condition:** A usable source registry and citation practice exist, and the project's foundational legal claims can be traced to identifiable source material.
### Stage 3 — Inventory federal institutions and offices

**Objective:** Establish what institutions and offices exist, how they are constituted, and how they relate to one another.

The inventory must distinguish at least:

- Constitutional institutions and offices.
- Statutory institutions and offices.
- Departments and subordinate components.
- Independent agencies, commissions, boards, and government corporations.
- Administrative positions and other roles that exercise delegated authority.

For each entry, record its legal basis, organizational placement, jurisdiction, selection or appointment mechanism, term or tenure where applicable, responsibilities, authority boundaries, reporting relationships, and oversight mechanisms.

Do not treat an organizational chart or official directory as a complete account of legal authority. Organizational descriptions are source material to be checked against governing law.

**Exit condition:** The federal inventory has a defined coverage boundary, source-backed entries, explicit gaps, and a repeatable process for adding or revising records.



### Stage 3 working specifications now documented

The following preliminary documents now exist beneath the adopted Charter and Methodology:

- `docs/FEDERAL_INSTITUTIONAL_INVENTORY_FRAMEWORK.md` — federal scope, dual required/actual government models, taxonomy v0.1, every-position requirement, coverage and completeness rules, and initial institutional baseline.
- `docs/CONGRESSIONAL_INSTITUTIONAL_REGISTER.md` — preliminary Congressional structure and 119th Congress House and Senate committee/subcommittee directory enumeration.
- `docs/CONGRESSIONAL_JURISDICTION_AND_OVERSIGHT_MAP.md` — preliminary Rule X/Rule XXV subject-matter crosswalk for House and Senate committees, resolution-based select/special committee authorities, appropriations distinctions, and the separate demonstrated-oversight evidence model.
- `docs/FEDERAL_FINANCIAL_TRACEABILITY_FRAMEWORK.md` — three core financial questions, end-to-end traceability, reconciliation, and position-linked financial responsibility.
- `docs/HISTORICAL_RESEARCH_AND_SOURCE_ACQUISITION_FRAMEWORK.md` — prospective collection, retrospective reconstruction, temporal dates, source collections, acquisition, and historical coverage.
- `docs/AGAS_STRUCTURED_KNOWLEDGE_AND_RAG_ARCHITECTURE.md` — preserved evidence, structured records, derived retrieval corpus, and public inspection layers.

These documents establish working specifications, not completed inventories, a legal-source registry, an implemented database, or an operational RAG system. The current research sequence and Stage 1 exit criteria remain unchanged. The methodology must still be operationalized and tested before Stage 1 can be closed.

### Stage 4 — Map authority, responsibility, and accountability

**Objective:** Connect the legal source base and institutional inventory into a traceable model of public authority.

For each office or institutional role, document:

- Where its authority originates.
- What it is required or permitted to do.
- What it is prohibited from doing.
- What authority it has delegated or received.
- What approvals or constraints apply.
- Which other institutions it depends on or affects.
- Who is responsible for decisions and omissions.
- What reporting, oversight, review, and remedy mechanisms apply.

The mapping must preserve the difference between legal authority, institutional descriptions, and evidence of conduct. It must also represent uncertainty and contested interpretations rather than presenting one interpretation as settled without support.

**Exit condition:** A reviewer can trace a documented responsibility to its legal basis, responsible institution, relevant decision authority, and available oversight or remedy mechanisms.

### Stage 5 — Examine operations, resources, and demonstrated conduct

**Objective:** Compare documented obligations and institutional representations with available evidence of actual conduct.

Research workstreams will include:

- Budgets, appropriations, obligations, outlays, and expenditures.
- Procurement, contracts, grants, and significant recipients of public funds.
- Program administration and service delivery.
- Performance measures and outcomes.
- Audits, inspector general reports, investigations, and oversight findings.
- Decisions, omissions, delays, and documented institutional responses.
- Public access to records, explanations, complaint channels, and remedies.

Financial analysis must distinguish appropriated amounts, obligations, outlays, transfers, contract ceilings, actual payments, and other accounting categories. A budget allocation must not be described as money received by a particular entity unless the records establish that flow.

Research into incentives, influence, lobbying, conflicts of interest, or private beneficiaries must be based on traceable records and carefully qualified conclusions. Correlation, access, or financial benefit alone does not establish improper influence or intent.

**Exit condition:** Selected institutional and financial records can be evaluated against legal responsibilities and declared practices, with source provenance, limitations, and unresolved questions visible.

### Stage 6 — Design the public inspection and participation architecture

**Objective:** Translate the research model into a public system that makes government easier to understand and inspect.

The envisioned capabilities include:

1. **Government knowledge system:** Search and explore offices, laws, authorities, responsibilities, and evidence at different levels of detail.
2. **Government structure explorer:** Examine institutional relationships, delegation, jurisdiction, and decision paths.
3. **Accountability monitor:** Inspect responsibilities, decisions, spending, performance, audits, findings, responses, and unresolved discrepancies.
4. **Citizen inquiry and challenge system:** Identify the relevant institution and lawful route for questions, records requests, complaints, and challenges; track responses where possible.
5. **Public proposal system:** Develop and track proposals while identifying the lawful authority and process required to consider or adopt them.

The system must not imply that submitting a question or proposal creates legal standing, compels a particular result, or changes the law. It should explain the actual process and its limits.

**Exit condition:** Architecture, data requirements, workflows, accessibility expectations, security boundaries, and human decision points are documented and reviewable before implementation is treated as authorized project work.

### Stage 7 — Evaluate and propose improvements

**Objective:** Develop potential improvements only after the relevant baseline is sufficiently documented.

Each proposal should state:

- The evidenced problem or unmet need.
- The current legal and institutional baseline.
- The proposed change.
- The authority required to adopt it.
- Affected institutions and populations.
- Implementation steps, costs, trade-offs, and risks.
- Constitutional and statutory implications.
- Oversight, evaluation, and revision mechanisms.

Proposals must be clearly labeled as proposals. They must not be mixed into the baseline record or represented as current law.

**Exit condition:** Proposals are traceable to documented problems, legally routed, evaluated for consequences, and distinguishable from established facts and current policy.

### Stage 8 — Implement, validate, and maintain

**Objective:** Build and operate public-facing capabilities only after their requirements and governance controls have been defined.

Validation must cover legal and factual traceability, source freshness, accessibility, privacy, security, reliability, correction processes, and the human-authority boundary. The system must be testable for failure modes such as stale sources, misleading summaries, missing context, incorrect institutional relationships, and AI-generated claims without adequate support.

Independent review should be incorporated wherever feasible. The project must retain a record of corrections, limitations, incidents, and unresolved defects.

Expansion to state, territorial, tribal, and local government should follow explicit scope and methodology work for each jurisdiction.

## 7. Required record model

The eventual unit of accountability should be a traceable institutional or office record, not merely a descriptive webpage.

Each record should be designed to capture:

1. **Identity:** Official name, type, branch, institution, organizational relationships, and officeholder where relevant.
2. **Legal foundation:** Governing constitutional provisions, statutes, regulations, judicial decisions, and other applicable instruments.
3. **Purpose and responsibilities:** Public purpose, required duties, functions, deliverables, and reporting obligations.
4. **Authority boundaries:** Granted powers, delegated powers, limits, prohibitions, jurisdiction, and required approvals.
5. **Declared practice:** Official descriptions, policies, procedures, interpretations, and performance claims.
6. **Demonstrated conduct:** Source-backed decisions, actions, omissions, expenditures, outcomes, and performance.
7. **Resources:** Appropriations, obligations, outlays, contracts, personnel, assets, and other relevant resources.
8. **Oversight and remedies:** Audits, investigations, legislative oversight, judicial review, ethics mechanisms, complaints, appeals, and enforcement.
9. **Discrepancies and open questions:** Conflicts, missing evidence, disputed interpretations, and matters requiring review.
10. **Accountable human authorities:** Relevant decision-makers, appointing or supervising authorities, and lawful review bodies, to the extent established by evidence.
11. **Public access:** Routes for information, records requests, questions, complaints, challenges, appeals, and proposals.
12. **Provenance and revision history:** Source references, dates, verification status, changes, reviewer actions, and correction history.

This is a proposed record model, not an implemented database schema. It must be refined during Stage 1 and tested against real institutions and source material before being treated as final.

## 8. Evidence and finding discipline

The project should use explicit labels so that readers can distinguish what a record establishes from what it merely reports or suggests.

A starting vocabulary for the methodology is:

- **Primary-source text:** The source itself, such as enacted law, an official order, a filed record, or an original dataset.
- **Verified fact:** A proposition supported by identified evidence that has been checked under the project's methodology.
- **Institutional claim:** A statement made by the institution or official concerned; not independently established merely by publication.
- **Interpretation:** An analysis of the meaning or implications of source material, with reasoning and uncertainty disclosed.
- **Allegation:** An assertion of wrongdoing or other conduct that has not been established through an appropriate evidentiary process.
- **Authorized finding:** A conclusion issued by a body with relevant jurisdiction or authority; its scope, status, and review history must be identified.
- **Disputed:** Material claims or interpretations conflict and have not been resolved.
- **Unverified:** Available material is insufficient to establish the proposition.
- **Unknown / evidence unavailable:** The project cannot presently determine the answer or obtain the necessary records.
- **Superseded:** A source, rule, or finding has been replaced or materially changed; historical relevance may remain.

These labels must be defined precisely in the Stage 1 methodology. They should not be used interchangeably. In particular, a project's own analysis must never be mislabeled as an authorized legal finding.

## 9. Immediate next actions

The next work must preserve two distinct but coordinated tracks. Nonprofit formation planning does not replace or reorder the adopted research-development sequence.

### Research and methodology track

1. **Specify operational procedures.** Define source-record and claim-record formats, preservation and integrity mechanisms, practical verification procedures, review roles and thresholds, challenge/correction workflows, and privacy/security handling.
2. **Conduct a limited research exercise.** Apply the adopted methodology to a carefully scoped legal/institutional question; document failures, ambiguities, reviewer findings, and required revisions.
3. **Complete human review and validation.** The project principal must review the test results and any proposed methodology changes. Do not mark Stage 1 complete until its exit criteria are satisfied.
4. **Proceed to Stage 2 only after Stage 1 exit criteria are met.** Establish the legal-source registry using authoritative sources classified by actual legal status and effect.
5. **Design and test the federal inventory schema** against a small number of institutions after source and evidence methods are operationally usable.

### Nonprofit formation and funding-readiness track

6. **Resolve outstanding organizational design questions.** Confirm the proposed Arizona nonprofit structure, statutory membership approach, Board composition and terms, founder/Board relationship, public-access policy, and legally workable protection of the adopted AGAS Charter with qualified counsel.
7. **Prepare the counsel packet.** Consolidate the adopted Charter and methodology, organizational purpose, formation/governance blueprint, Board competency profile, staffing and compensation assumptions, preliminary budget, and legal questions.
8. **Obtain qualified legal and financial review before filing or public fundraising representations.** No incorporation, tax-exemption claim, hiring, or grant acceptance is authorized by planning documents alone.
9. **Recruit founding directors only after the governance requirements are sufficiently reviewed** so candidates understand the actual fiduciary responsibilities and independence expectations.


## 10. Project controls and integrity requirements

The following controls apply throughout development:

- **No unsupported conclusions:** Every substantive factual claim must be traceable to evidence or explicitly labeled as unverified, disputed, or interpretive.
- **No institutional self-validation:** An institution's own account is not independent verification of its conduct.
- **No AI authority:** AI may assist; it may not authorize consequential actions, issue binding determinations, or replace accountable human judgment.
- **No AI self-certification:** AI-generated work must be reviewable against source material and must not certify its own correctness or compliance.
- **Preserve disagreement:** Conflicting sources, interpretations, and official responses must remain visible.
- **Preserve provenance:** Source versions, retrieval dates, citations, and changes must be recorded.
- **Separate baseline from proposals:** Current law and documented practice must never be conflated with recommendations.
- **Respect lawful protections:** Privacy, due process, protected information, security, and legitimate legal restrictions must be addressed without using them as blanket excuses for avoidable opacity.
- **Make corrections visible:** Errors must be corrected with a record of what changed and why.
- **Do not overstate completion:** A plan, prototype, partial inventory, or AI-generated summary must not be represented as a completed or independently validated system.

## 11. What completion will mean

The project should not measure progress by the number of pages, institutions listed, or features implemented alone.

Meaningful progress means that a member of the public can select an institution or office and, with appropriate qualifications and source access, determine:

- What it is and where it sits in the governmental structure.
- What law creates it and what authority it possesses.
- What it is required, permitted, and prohibited to do.
- What it says its responsibilities and practices are.
- What the available evidence demonstrates about its conduct and use of public resources.
- Where the evidence is incomplete, disputed, or inconsistent with the legal or institutional account.
- Which human officials and institutions had relevant decision authority or oversight responsibility.
- What lawful mechanisms exist to obtain records, seek explanation, challenge action, or pursue a remedy.
- What remains unknown and what evidence would be needed to resolve it.

The project succeeds to the extent that these questions become answerable through transparent, honest, source-grounded records and lawful human accountability.

---


## 12. Nonprofit formation and organizational development

The project principal has accepted nonprofit development as the organizational direction for supporting AGAS. This is a planning direction, not a completed legal determination or authorization to operate. The organization and AGAS remain distinct: the nonprofit would be the legal entity, employer, grant recipient, and accountable operator; AGAS would be its principal research initiative and public-facing framework.

### Current planning assumptions

- Investigate an Arizona nonprofit corporation and federal recognition under Internal Revenue Code Section 501(c)(3), subject to qualified legal and tax review. Neither incorporation nor tax-exempt eligibility has been established.
- Preserve free public access to the public-facing research and educational work as the current direction. Exact eligibility rules for interactive participation and sensitive systems remain unresolved.
- A five-person independent founding Board is a working recommendation, not an adopted composition or legal requirement.
- Founder / Executive Director is the proposed initial executive role. Corporate authority, Board composition, statutory membership, Charter-protection mechanisms, and founder participation in Board governance require legal review and founder decisions.
- The $260,000 annual founder compensation figure is an accepted planning assumption for evaluation, not approved compensation or an entitlement. Any compensation must be independently reviewed and approved by disinterested directors using appropriate comparability information and documented procedures.
- Preliminary staffing and budget figures remain estimates requiring validation. Hiring must depend on actual workload, lawful authorization, and available funding.
- Donor and grant conditions must be evaluated for mission compatibility and must not control research conclusions.

### Proposed formation sequence

1. Resolve organizational design and tax-structure questions with qualified counsel.
2. Identify and screen independent founding Board candidates against documented competency and conflict criteria.
3. Prepare and review Articles, bylaws, conflict procedures, financial controls, and initial resolutions.
4. Incorporate only after the governing documents and statutory requirements are reviewed.
5. Establish the Board, officers, financial controls, banking, records, and compliance calendar.
6. Obtain an EIN after legal formation and prepare the appropriate IRS exemption application.
7. Complete applicable state, federal, employment, charitable solicitation, insurance, and grant-registration requirements.
8. Begin operations only when legally authorized, adequately funded, and governed by approved policies.



### Organizational planning document

`docs/ORGANIZATIONAL_DEVELOPMENT_AND_FUNDING_PLAN.md` consolidates the nonprofit direction and planning assumptions. Supporting working documents now separately preserve staffing/compensation, the multi-year financial model, Board recruitment and counsel preparation, nonprofit formation/funding readiness, and the proposed decision-rights matrix:

- `docs/AGAS_STAFFING_AND_COMPENSATION_FRAMEWORK.md`
- `docs/AGAS_MULTI_YEAR_FINANCIAL_PLAN.md`
- `docs/AGAS_FOUNDING_BOARD_AND_GOVERNANCE_PACKAGE.md`
- `docs/AGAS_NONPROFIT_FORMATION_AND_FUNDING_READINESS_PLAN.md`
- `docs/PROJECT_CONTINUITY_AND_REPOSITORY_PROTOCOL.md` — durable SSH-only repository and conversation hand-off procedure.
- `docs/CHATGPT_PROJECT_INSTRUCTIONS_REFERENCE.md` — reference copy of the compact instructions saved in ChatGPT project settings.
- `docs/AGAS_ORGANIZATIONAL_DECISION_RIGHTS_WORKING_DRAFT.md`

These are planning records only. The decision-rights matrix and detailed governance mechanisms remain unadopted proposals. It is a planning package only. It does not approve a legal structure, Board composition, salary, budget, grant request, hiring, incorporation, or rights transfer. The existing `docs/INTELLECTUAL_PROPERTY_AND_RIGHTS_INVENTORY.md` remains the dedicated preliminary IP record.

`docs/PROJECT_DOCUMENTATION_AUDIT.md` maps the conversation-level work products to their standalone documents and identifies remaining work.

### Status limitations

No nonprofit corporation has been formed. No directors have been appointed. No counsel or accountant has been formally engaged. No EIN, IRS exemption application, grant registration, bank account, grant award, employment relationship, or operational public platform has been established through this planning work. A fiscal sponsor has not been selected. The organizational formation and funding-readiness blueprint and Board recruitment package remain conversation-level working drafts until reviewed and explicitly approved for repository inclusion.

This organizational-development track does not alter the adopted Foundational Charter, Research and Evidence Methodology, or the research-development sequence. The nonprofit must implement the project's adopted principles; it must not silently redefine them.

## 13. Status maintenance

This document is a working status record, not a claim that the planned system exists. It should be updated when a stage begins or is completed, when scope or governing decisions change, and when a material limitation or dependency is discovered.

Status changes should identify:

- What artifact or capability changed.
- What evidence supports the reported status.
- What remains incomplete.
- Who reviewed or approved the change, where applicable.
- The next dependency or action.

**Historical position (2026-12-07; retained for continuity):** The repository contains the README, adopted Foundational Charter, adopted Research and Evidence Methodology, Project Status record, preliminary research-architecture and organizational-planning documents, and 16 Markdown conversation archives with matching raw JSON exports. The primary legal-foundation decision is adopted: the Constitution and enacted federal law form the primary legal foundation, while executive and administrative interpretations and actions are recorded separately and assessed according to their actual legal authority. Historical legal-source preservation is adopted: conduct must be evaluated against the law applicable when it occurred; later legal changes do not automatically excuse or validate earlier conduct, and any claimed retroactive effect requires separate legal analysis. Stage 1 methodology standards are adopted, but operational procedures, a limited research exercise, and validation remain outstanding; Stage 1 is therefore not complete. No legal-source registry, complete federal institution/position inventory, populated authority map, complete funding-stream trace, structured government spending/performance findings, public-facing platform, or independent validation process has been established. Working specifications and a preliminary House and Senate committee directory register have now been documented but are not complete or operational. A parallel nonprofit-development workstream has begun at the planning level: nonprofit direction has been accepted, and preliminary formation, Board, staffing, compensation, and funding frameworks have been documented in `docs/ORGANIZATIONAL_DEVELOPMENT_AND_FUNDING_PLAN.md`. These remain proposals and planning assumptions. No Board candidates have been recruited or appointed; no legal entity has been formed; no EIN or IRS exemption application has been submitted; no funding has been secured; and no organizational operations or employment have begun. The next actions are to operationalize and test the methodology while resolving nonprofit formation questions and obtaining qualified legal and financial review. Congressional committee work has advanced from directory-level enumeration to a preliminary House/Senate jurisdiction crosswalk and a first-pass federal agency-to-committee crosswalk for the 15 Cabinet departments and selected cross-cutting entities.  A USDA institution-level pilot has now been documented, including its mission-area/component baseline, the 2025–2026 reorganization timeline, preliminary House/Senate committee and subcommittee links, appropriations distinctions, selected program/account leads, and documented oversight records. It preserves the FNS-to-FNA transition and the Forest Service's separate appropriations path. The pilot remains preliminary; current post-reorganization structures, legal authorities, positions, full account identifiers, recipient-level financial flows, and later litigation developments require further verification. The agency crosswalk is a discovery aid, not a definitive jurisdiction assignment: component-, program-, function-, appropriations-account-, nomination-, statutory-reporting-, and demonstrated-oversight relationships remain to be verified. A [preliminary Department of Commerce institution-level crosswalk](COMMERCE_INSTITUTIONAL_AND_CONGRESSIONAL_CROSSWALK.md) has also been documented, covering the dated component baseline, statutory/function research leads, candidate House and Senate committee relationships, CJS appropriations, selected funding and recipient chains, and recent DOC OIG activity. It records FY2027 proposals—including proposed EDA/MBDA closures, MEP funding changes, and a proposed BLS transfer—as proposals rather than completed changes. Its component authorities, position inventory, subcommittee links, account reconciliation, recipient-level traces, and oversight history remain incomplete and require verification. A [preliminary Department of Education institution-level crosswalk](EDUCATION_INSTITUTIONAL_AND_CONGRESSIONAL_CROSSWALK.md) has now been documented, covering the FY2026 coordinating structure and 17-office directory, statutory/program research leads, candidate House and Senate committee relationships, LHHS appropriations, selected funding chains, 14 reported interagency agreements, workforce/contract/grant changes, and FY2027 OIG management challenges. It distinguishes ED's representations from OIG-reported conduct and unresolved legal questions. Its office-level authorities, suboffice and position inventory, individual IAA terms and transfers, account reconciliation, recipient-level traces, litigation updates, and oversight history remain incomplete and require verification. A [preliminary HHS institution-level crosswalk](HHS_INSTITUTIONAL_AND_CONGRESSIONAL_CROSSWALK.md) has now been documented, covering its operating divisions and staff offices, statutory program clusters, House and Senate jurisdiction candidates, the split appropriations paths for most HHS programs, FDA, and IHS/ATSDR, selected funding chains, FY2026 OIG management challenges, and the distinction between the FY2026 reported component structure and proposed FY2027 AHA/ACFC consolidations. Its legal/position inventory, restructuring implementation record, full account reconciliation, recipient-level traces, and committee oversight history remain incomplete and require verification. Provision-by-provision legal verification, complete subcommittee and resolution-based authorities, membership histories, staff/position inventories, budgets, and demonstrated oversight records remain subsequent research. Stage 1 must not be marked complete until its documented exit condition is satisfied.

## HUD institution-level research pilot (December 7, 2026)

A [preliminary HUD institutional, program, funding, and congressional relationship crosswalk](HUD_INSTITUTIONAL_AND_CONGRESSIONAL_CROSSWALK.md) has been added. It records HUD's 1965 establishment and statutory foundation; a headquarters-directory discovery inventory of program and support offices; major rental assistance, public housing, community-development, FHA, Ginnie Mae, fair-housing, Tribal housing, and lead-hazard program families; preliminary House Financial Services and Senate Banking jurisdiction relationships; THUD appropriations; major recipient and transaction chains; HUD's FY2026 Agency Financial Report; and HUD OIG's FY2027 management-challenge report and SAR 96.

The crosswalk distinguishes HUD from external PHAs, state/local and Tribal governments, grantees, landlords, lenders, contractors, FHFA, Fannie Mae, Freddie Mac, USDA Rural Development, VA, and other related entities. It records FY2027 budget requests and the House-reported H.R. 9170 separately from enacted FY2027 funding; P.L. 119-103 provides temporary continuing appropriations through December 11, 2026. The FY2026 AFR's aggregate budgetary-resource and financial-statement categories are not treated as final recipient expenditure or discretionary appropriations.

This is a fifth department-level pilot after USDA, Commerce, Education, and HHS. It remains preliminary. Component-specific statutory authorities and delegations, field/subordinate offices, every position and occupant, complete appropriations-account reconciliation, recipient/subrecipient/contractor/final-use traces, committee referral and demonstrated-oversight histories, historical reconstruction, and independent validation remain outstanding. The crosswalk does not amend the Charter or adopted Methodology and does not establish compliance or misconduct.

## Interior institution-level research pilot (December 7, 2026)

A [preliminary Department of the Interior institutional, program, funding, and congressional relationship crosswalk](INTERIOR_INSTITUTIONAL_AND_CONGRESSIONAL_CROSSWALK.md) has been added. It documents DOI's 1849 establishment and principal legal frameworks; a dated bureau/office discovery baseline; major public-land, parks, wildlife, water/reclamation, Indian trust/education, offshore minerals, royalty, insular-area, surface-mining, geological science, and wildland-fire functions; House Natural Resources and Senate Energy and Natural Resources/Indian Affairs jurisdiction leads; Interior appropriations; and selected funding, custodial-revenue, trust-account, grant, contract and recipient chains.

The crosswalk preserves the 2026 organizational transitions: USWFS implementation beginning January 2026 and Secretary's Order 3451 establishing MMA in July 2026, with the MMA transition still ongoing at the research cutoff. It distinguishes DOI from USDA Forest Service, EPA, IHS, NOAA Fisheries, Army Corps of Engineers, DOE/FERC, Tribes, states, counties, private operators, contractors, nonprofit partners, and related agencies/entities. It records the FY2026 AFR's budgetary resources, custodial collections, and audit opinions as separate categories, and distinguishes the FY2027 President's request and House-reported H.R. 9171 from enacted FY2026 appropriations and temporary CR funding through December 11, 2026.

This is a sixth department-level pilot after USDA, Commerce, Education, HHS, and HUD. It remains preliminary. Component-specific legal authorities/delegations, the complete bureau/office/field structure, every position and occupant, full MMA/USWFS transfer records, trust-account reconciliation, account-level funding and revenue traces, recipient-level expenditure chains, committee referral and demonstrated-oversight histories, historical reconstruction, and independent validation remain outstanding. The crosswalk does not amend the Charter or adopted Methodology and does not establish compliance or misconduct.

## State institution-level research pilot (December 7, 2026)

A [preliminary Department of State institutional, program, funding, and congressional relationship crosswalk](STATE_INSTITUTIONAL_AND_CONGRESSIONAL_CROSSWALK.md) has been added. It documents State's 1781/1789 institutional origins, principal statutory framework, Foreign Service history, statutory senior offices, chief-of-mission authority, and a dated bureau/office discovery inventory drawn from the Foreign Affairs Manual and Handbook. It records the PERT, GA, and GHSD organizational changes; the public organization-chart/data limitations; the USAID operational transition; and the distinction between State, USAID, USAGM, MCC, Peace Corps, DFC, EXIM, USTDA, international organizations, contractors, and other recipients.

The crosswalk maps House Foreign Affairs and Senate Foreign Relations jurisdiction, NSRP appropriations, State's FY2026 and FY2027 funding status, consular-fee resources, foreign-assistance and security-assistance delivery chains, embassy security/construction, international-organization contributions, and major external recipient layers. It distinguishes the FY2026 $50.07 billion net NSRP total from State Title I accounts and does not attribute the full measure to State. It records the FY2027 House-passed H.R. 8595, the Senate Appropriations Committee's November 16, 2026 bill/explanatory-statement release, and the temporary CR through December 11, 2026 as separate legislative statuses.

The conduct/oversight section incorporates State OIG's FY2026 management challenges, FY2026 financial-statement audit, December 2026 semiannual results, GAO-26-108607 foreign-assistance and workforce findings, and GAO-27-107900 congressional-notification findings. It preserves the scope and limits of each source and does not infer misconduct from missing records or oversight findings alone.

This is a seventh department-level pilot after USDA, Commerce, Education, HHS, HUD, and Interior. It remains preliminary. The current public organizational chart, full bureau/office and overseas-post structure, every position and occupant, the 2025–2026 reorganization and USAID transfer records, complete workforce data, account-level reconciliation, recipient/subrecipient/contractor/final-use traces, congressional referral and demonstrated-oversight histories, historical reconstruction, and independent validation remain outstanding. The crosswalk does not amend the Charter or adopted Methodology and does not establish compliance or misconduct.

## Treasury institution-level research pilot (December 7, 2026)

A [preliminary Department of the Treasury institutional, program, funding, and congressional relationship crosswalk](TREASURY_INSTITUTIONAL_AND_CONGRESSIONAL_CROSSWALK.md) has been added. It documents Treasury's 1789 establishment, statutory senior offices and Secretary authorities, seven operating bureaus, Departmental Offices, the IRS and its current organizational discovery baseline, OIG/TIGTA distinctions, and major historical transfers of functions. It distinguishes Treasury's own departmental operations from its government-wide fiscal-agent and custodial functions.

The crosswalk maps House Financial Services and Ways and Means, Senate Banking and Finance, FSGG appropriations, tax policy and collection, federal debt and cash management, central payments, sanctions and financial intelligence, currency and coinage, CDFI/SSBCI, pandemic-era assistance, international financial commitments, and asset forfeiture. It distinguishes the FY2026 FSGG Treasury appropriation ($12.7591 billion) from the full $50.071 billion FSGG measure and from Treasury's $1.759 trillion in total budgetary resources, $1.317 trillion in net agency outlays, and $4.917 trillion in net custodial revenue. It records the FY2027 Senate committee bill release and continuing resolution separately from enacted appropriations.

The conduct/oversight section incorporates Treasury OIG's FY2026 management challenges, Treasury's FY2026 financial-statement audit and management assurances, GAO's IRS tax-fraud estimate and IRS financial audit, the Fiscal Service debt audit, GAO's findings on government-wide consolidated financial statements, Treasury's payment-integrity concerns, pandemic-program recovery, and the Treasury–Education student-assistance agreement. Each finding is bounded by its source, scope, and accounting/legal meaning.

This is an eighth department-level pilot after USDA, Commerce, Education, HHS, HUD, Interior, and State. It remains preliminary. Full office/field and statutory-body enumeration, complete positions and occupants, Treasury directive/delegation histories, workforce records, account-level reconciliation, tax/custodial and debt transaction traces, payment recipient chains, grant/loan/guarantee final-use records, committee oversight histories, historical reconstruction, and independent validation remain outstanding. The crosswalk does not amend the Charter or adopted Methodology and does not establish compliance or misconduct.

## DoD institution-level research pilot (December 7, 2026)

A [preliminary Department of Defense institutional, program, funding, and congressional relationship crosswalk](DOD_INSTITUTIONAL_AND_CONGRESSIONAL_CROSSWALK.md) has been added. It documents the Title 10 statutory composition of DoD; the Secretary's authority; OSD, the military departments and services, Joint Chiefs and Joint Staff, combatant commands, Defense Agencies, and DoD Field Activities; the command-versus-force-generation distinction; National Guard and Coast Guard boundaries; and the 2025 executive-order secondary “Department of War” designation without treating it as a statutory renaming.

The crosswalk uses a dated 2023 organizational baseline and GAO's May 2026 count of 19 Defense Agencies and eight DoD Field Activities, while explicitly recording that organizational changes were underway. It maps House and Senate Armed Services jurisdiction, Defense and MILCON appropriations, FY2026 enacted funding, FY2027 request and legislative status, and the FY2027 continuing resolution. It distinguishes DoD from DOE/NNSA, DHS/Coast Guard, State, VA, other intelligence-community bodies, sovereign governments, and external contractors/recipients.

The conduct and financial sections incorporate DoD OIG's November 16, 2026 FY2026 financial-statement audit (disclaimer, 14 material weaknesses, five instances of noncompliance), GAO's September 2026 Defense Agency/Field Activity review, GAO financial-management and fraud-risk findings, weapon-system acquisition oversight, OTA prototype-to-production tracking, and F-35 parts data limitations. The document distinguishes audit limitations, management weaknesses, recommendations, and demonstrated noncompliance from allegations or findings of fraud.

This is a ninth department-level pilot after USDA, Commerce, Education, HHS, HUD, Interior, State, and Treasury. It remains preliminary. Current component and subordinate-command inventories, every position and occupant, military billet/end-strength reconciliation, contractor workforce and subcontractor inventories, force-assignment histories, account-level reconciliation, procurement and recipient-level tracing, congressional oversight histories, historical reconstruction, and independent validation remain outstanding. The crosswalk does not amend the Charter or adopted Methodology and does not establish compliance or misconduct.

## DOJ institution-level research pilot (December 7, 2026)

A [preliminary Department of Justice institutional, program, funding, and congressional relationship crosswalk](DOJ_INSTITUTIONAL_AND_CONGRESSIONAL_CROSSWALK.md) has been added. It documents DOJ's establishment in 1870; the Attorney General's general authority and statutory exceptions; litigation and prosecution authorities; U.S. Attorneys; investigative agencies; corrections; immigration adjudication; grants and assistance; forfeiture; and the boundaries separating DOJ from the federal judiciary, DHS, Treasury, Defense, independent commissions, State/local/Tribal justice systems, and external contractors and recipients.

The crosswalk uses the DOJ organizational chart signed February 17, 2026 and updated April 29, 2026, the Organization, Mission and Functions Manual, 28 C.F.R. Part 0, and the DOJ component directory as distinct discovery sources. It maps House and Senate Judiciary jurisdiction, relevant cross-cutting committees, FY2026 enacted CJS appropriations, the FY2027 DOJ request, and the FY2027 continuing resolution through December 11, 2026.

The financial section incorporates DOJ's FY2026 Agency Financial Report: approximately $86.4 billion in budgetary resources, $50.1 billion in net outlays, $57.1 billion net cost, and an unmodified financial-statement opinion with two material weaknesses (financial reporting controls and digital assets) and no reportable noncompliance in the financial audit. It distinguishes the annual discretionary appropriation from total resources and accrual-based costs.

The conduct section incorporates DOJ OIG's November 2026 six management challenges and April–September 2026 Semiannual Report, including the BOP First Step Act funding review, FBI construction-contract controls, questioned costs, recommendations, and the separate status of allegations, audit findings, and final legal determinations. The pilot remains preliminary. Component-level legal verification, every office/position and occupant, workforce and contractor inventories, full grant/subaward and contract traces, BOP custody/facility/healthcare inventories, forfeiture and victim-fund reconciliation, committee oversight histories, historical reconstruction, and independent validation remain outstanding. This is the tenth department-level pilot and does not amend the Charter or adopted Methodology.

**Governing objective:** Make government understandable to the people, make the exercise of public authority inspectable, and make every divergence between authority, representation, and conduct visible and answerable through lawful human accountability.

## DOL institution-level research pilot (December 7, 2026)

A [preliminary Department of Labor institutional, program, funding, and congressional relationship crosswalk](DOL_INSTITUTIONAL_AND_CONGRESSIONAL_CROSSWALK.md) has been added as the eleventh department-level pilot, following USDA, Commerce, Education, HHS, HUD, Interior, State, Treasury, DoD, and DOJ.

The crosswalk documents DOL's 1913 establishment and Title 29 authority; the Secretary and statutory Assistant Secretary offices; a dated FY2026 AFR organizational baseline; the principal program components and their legal research leads; the boundaries between DOL and independent labor institutions; federal/state UI and workforce relationships; House Education and the Workforce, Senate HELP, and LHHS appropriations relationships; FY2026 appropriations and FY2027 continuing-resolution status; FY2026 AFR financial measures and component budgetary-resource tables; and selected OIG findings concerning UI payment integrity, grants, Job Corps, worker safety, employee benefits, workers' compensation, foreign labor certification, BLS statistical integrity, and information systems.

The financial analysis distinguishes DOL's $76.5 billion in FY2026 total budgetary resources, $53.7 billion in net agency outlays, and $53.8 billion net cost of operations from the $15.6 billion in DOL budget authority in the FY2026 LHHS appropriations bill. It also distinguishes the FY2026 unmodified financial-statement opinion from the FY2025 qualified opinion and the separate FY2025 Payment Integrity Information Act compliance finding.

The crosswalk remains preliminary. Component-by-component legal verification, complete subordinate-office and position inventories, current delegation histories, state UI account and claimant-payment reconciliation, WIOA and apprenticeship grant/subrecipient traces, Job Corps contractor/facility records, workers' compensation and employee-benefit fund tracing, committee oversight histories, historical reconstruction, and independent validation remain outstanding. The crosswalk does not amend the Charter or adopted Methodology and does not establish compliance, misconduct, or overall program effectiveness.


## DOE institution-level research pilot (December 7, 2026)

A [preliminary Department of Energy institutional, program, funding, and congressional relationship crosswalk](DOE_INSTITUTIONAL_AND_CONGRESSIONAL_CROSSWALK.md) has been added as the twelfth department-level pilot, following USDA, Commerce, Education, HHS, HUD, Interior, State, Treasury, DoD, DOJ, and DOL.

The crosswalk documents DOE's establishment under the Department of Energy Organization Act; its statutory leadership; the dated DOE and NNSA organizational baselines; mission offices, staff offices, field organizations, laboratories, Power Marketing Administrations, and major site-management contracts; and the legal distinctions among DOE, NNSA, FERC, NRC, and external entities. It maps candidate House Energy and Commerce, Senate Energy and Natural Resources, House Science, and Armed Services relationships, as well as Energy and Water Development appropriations and FY2027 continuing-resolution status.

The financial analysis records approximately $49.124 billion in FY2026 DOE appropriations within Division B of P.L. 119-74, distinct from the total Energy and Water Development measure, DOE's total resources, prior-year IIJA balances, and NNSA reconciliation funding. It identifies selected NNSA, Office of Science, Environmental Management, and EERE account amounts while preserving the need for full account-level reconciliation. It does not treat FY2027 requests or House committee proposals as enacted appropriations.

The conduct section incorporates DOE OIG's FY2026 management challenges and April–September 2026 semiannual report, GAO's 2026 reviews of DOE/NNSA capital-project management and Environmental Management contractor-assurance systems, and DOE's latest located FY2025 Agency Financial Report. The official DOE AFR index reviewed for this pilot did not yet list a FY2026 AFR; no FY2026 department-wide financial statement totals or audit opinion are asserted.

The crosswalk remains preliminary. Full component, field-office, position, and workforce inventories; legal/delegation verification; DOE/NNSA contractor and subcontractor workforce records; NNSA, laboratory, EM, loan, grant, rebate, PMA, and reserve funding traces; account reconciliation; committee oversight histories; historical reconstruction; and independent validation remain outstanding. The crosswalk does not amend the Charter or adopted Methodology and does not establish compliance, misconduct, or overall program effectiveness.


## DOT institution-level research pilot (December 7, 2026)

A [preliminary Department of Transportation institutional, program, funding, and congressional relationship crosswalk](DOT_INSTITUTIONAL_AND_CONGRESSIONAL_CROSSWALK.md) has been added as the thirteenth department-level pilot, following USDA, Commerce, Education, HHS, HUD, Interior, State, Treasury, DoD, DOJ, DOL, and DOE.

The crosswalk documents DOT's establishment under the Department of Transportation Act of 1966 and Title 49 authority; its dated FY2026 AFR organization chart and DOT Order 1500.6E component baseline; the eight principal operating administrations, Great Lakes St. Lawrence Seaway Development Corporation, and staff offices; and the legal boundaries separating DOT from NTSB, STB, DHS/TSA/Coast Guard, Amtrak, state/local transportation agencies, and private operators.

It maps candidate House Transportation and Infrastructure, Senate Commerce, Science, and Transportation, Senate Environment and Public Works, and THUD appropriations relationships. It records FY2026 DOT Title I funding of approximately $108.426 billion ($25.136 billion discretionary and $83.290 billion mandatory), and distinguishes this from DOT's FY2026 AFR budget authority, budgetary resources, obligations, and net outlays. The FY2027 presidential request, House committee proposal, and continuing resolution through December 11, 2026 are separately classified.

The conduct section incorporates DOT's FY2026 Agency Financial Report and unmodified financial-statement opinion; DOT OIG's FY2026 and FY2027 management-challenge assessments; and its April–September 2026 semiannual report. It preserves the distinctions among audit opinions, management risks, investigations, indictments, convictions, audit recommendations, and financial-impact estimates.

The crosswalk remains preliminary. Complete legal/component verification, field and position inventories, DOT/state/local and contractor workforce records, highway/airport/transit/rail/maritime/pipeline grant and contract traces, project completion and outcome evidence, account-level reconciliation, committee oversight histories, historical reconstruction, and independent validation remain outstanding. The crosswalk does not amend the Charter or adopted Methodology and does not establish compliance, misconduct, or overall program effectiveness.


## VA institution-level research pilot (December 7, 2026)

A [preliminary Department of Veterans Affairs institutional, program, funding, and congressional relationship crosswalk](VA_INSTITUTIONAL_AND_CONGRESSIONAL_CROSSWALK.md) has been added as the fourteenth department-level pilot, following USDA, Commerce, Education, HHS, HUD, Interior, State, Treasury, DoD, DOJ, DOL, DOE, and DOT.

The crosswalk documents VA's status as an executive department under 38 U.S.C. §301; the Secretary's responsibilities under §303; the three service administrations (VHA, VBA, NCA); the Board of Veterans' Appeals; staff offices and OIG; and the limits of the March 2025 Functional Organization Manual as a dated baseline. It records the OIG-reported VISN reorganization from 18 networks to 5 while leaving the effective dates, affected positions, delegations, and operational consequences for further verification.

It maps the House and Senate Veterans' Affairs Committees and the House and Senate Military Construction, Veterans Affairs, and Related Agencies Appropriations Subcommittees. It distinguishes the FY2026 VA-only enacted appropriations baseline of $445.486 billion from the $449.082 billion total MILCON-VA measure, which includes non-VA titles and related agencies. It records the CRS September 2026 FY2027 request and House-passed proposal separately from the continuing resolution, P.L. 119-103, which provides funding through December 11, 2026.

The FY2026 AFR reports $535.491 billion in total budgetary resources, $453.563 billion in appropriations, $458.011 billion in new obligations/upward adjustments, and $415.791 billion in agency net outlays. These are different accounting measures and do not represent one interchangeable spending total. VHA component budgetary resources were $211.4 billion. The crosswalk also documents the FY2026 unmodified financial-statement opinion alongside three significant internal-control deficiencies and the FFMIA system-compliance finding.

The conduct review includes VA OIG FY2026 management challenges, its April–September 2026 semiannual report, the FY2026 financial audit, the Community Care processing audit, the Benefits Enterprise Platform modernization audit, the FY2025 FISMA audit, and GAO-26-107946 on Community Care payment-integrity risks. It preserves the distinction between OIG-reported monetary impact and cash recovered, and between control deficiencies, improper payments, fraud risks, and adjudicated misconduct.

The crosswalk remains preliminary. Full current component, field, and position inventories; effective-dated delegations; claims and benefit-payment traces; Community Care authorization/TPA/provider/reimbursement chains; loan-guaranty credit-reform tracing; grant/subrecipient tracing; construction and IT contractor/subcontractor records; account-level reconciliation; outcomes; committee oversight histories; historical reconstruction; and independent validation remain incomplete. The crosswalk does not amend the Charter or adopted Methodology and does not establish compliance, misconduct, or overall program effectiveness.


## DHS institution-level research pilot (December 7, 2026)

A [preliminary Department of Homeland Security institutional, program, funding, and congressional relationship crosswalk](DHS_INSTITUTIONAL_AND_CONGRESSIONAL_CROSSWALK.md) has been added as the fifteenth department-level pilot, following USDA, Commerce, Education, HHS, HUD, Interior, State, Treasury, DoD, DOJ, DOL, DOE, DOT, and VA.

The crosswalk documents DHS's establishment under the Homeland Security Act of 2002 and principal Title 6 authorities; the Secretary and major components including CBP, ICE, USCIS, TSA, Coast Guard, Secret Service, FEMA, CISA, FLETC, S&T, Management Directorate, I&A, OSA, and OIG; predecessor and transfer histories; and legal boundaries with DOJ, State, DoD, DOT, independent regulators, and state/local/tribal governments. It uses DHS's FY2026 Congressional Budget Justification as a dated organizational/budget baseline and does not treat its component groupings as a complete legal inventory.

The funding analysis distinguishes the FY2026 regular DHS appropriations act, P.L. 119-86, which excluded USBP and ICE; P.L. 119-98, which provided $69.545 billion in multi-year reconciliation funding for CBP, ICE, and DHS-wide purposes through FY2029; P.L. 119-21, which provided approximately $191.02 billion in FY2025 reconciliation funding for DHS; IIJA advance appropriations; prior-year balances; disaster resources; and fee-funded activities. FY2027 request ($118.39 billion total budget authority), House-reported proposal, and the continuing resolution through December 11, 2026 are separately classified.

The latest DHS Agency Financial Report located in the official report index was FY2025. The FY2025 independent auditor issued an unmodified opinion on DHS consolidated financial statements but an adverse opinion on internal control over financial reporting, identifying five material weaknesses and a significant deficiency in grant recipient monitoring, as well as FMFIA and FFMIA noncompliance. The FY2025 U.S. Government Statement of Net Cost reports DHS gross cost of $141.7 billion, earned revenue of $18.1 billion, and net cost of $124.1 billion; these are accrual-based cost measures, not appropriations or outlays.

The conduct review includes selected DHS OIG FY2026 audits and inspections involving ICE detention contracts, FEMA grants and disaster assistance, TSA and CBP IT access controls, CBP device-search documentation, Coast Guard cutter deficiencies, USCIS security positions, CISA cloud-security authority, Secret Service protective operations, and payment-integrity compliance. It also incorporates GAO findings on DHS financial-system modernization and 39 priority open recommendations. Findings are kept within their report scope and are not generalized to all DHS operations.

The crosswalk remains preliminary. Complete component and field-office inventories, position and delegation records, reconciliation-fund obligations and final-use tracing, detention and removal chains, FEMA disaster/grant subrecipient records, border infrastructure contracts, Coast Guard acquisition lifecycle, TSA screening and biometric systems, CISA cybersecurity outcomes, Secret Service staffing/support records, account-level reconciliation, FY2026 AFR/audit, the April–September 2026 DHS OIG semiannual report, historical reconstruction, and independent validation remain outstanding. The crosswalk does not amend the Charter or adopted Methodology and does not establish compliance, misconduct, or overall program effectiveness.
