# AGAS Structured Knowledge and RAG Architecture

**Version:** 0.1  
**Status:** Conceptual architecture specification; not implemented or validated  
**Developed:** December 7, 2026

## 1. Purpose

AGAS will organize a large, interconnected body of legal, institutional, operational, financial, historical, and oversight evidence. The eventual system may use retrieval-augmented generation (RAG), but RAG is not the authoritative data store.

The architecture must preserve original evidence, structured records, relationships, temporal history, and human review independently of any particular language model, embedding model, vector database, or retrieval technology.

## 2. Four-layer architecture

### Layer 1 — Original evidence repository

Preserve constitutional and legal sources; government manuals and organizational charts; position records; budgets and appropriations; financial, contract, grant, and award records; program and operational records; GAO and inspector general reports; congressional and judicial records; historical archives; independent corroboration; and lawfully submitted material.

Retain original files or faithful representations, source metadata, acquisition information, integrity information where available, and version history. Summaries, OCR, extracted text, and embeddings do not replace original evidence.

### Layer 2 — Structured knowledge records

Create stable records for:
- Institution.
- Organizational unit.
- Office.
- Position.
- Person or occupant.
- Assignment or delegation.
- Legal authority.
- Function.
- Program.
- Funding stream and appropriation.
- Contract, grant, and other agreement.
- Recipient and subrecipient.
- Transaction and expenditure.
- Evidence source and passage.
- Claim.
- Review.
- Finding.
- Response and corrective action.
- Event and temporal interval.

Support many-to-many relationships and multiple simultaneous classifications.

### Layer 3 — Retrieval and analysis corpus

Derived resources may include full-text indexes, passage indexes, embeddings/vector indexes, lexical and semantic search, entity and relationship indexes, temporal and jurisdiction filters, source metadata, and cross-references to structured records.

Every retrieved passage must retain a route to its source record and original evidence. Retrieval resources should be reproducible from preserved sources and structured records to the extent practical.

### Layer 4 — Public research and inspection

The intended public system may support:
- Questions about institutions, offices, positions, and legal authorities.
- Movement from legal requirements to responsible institutions and positions.
- Comparison of required and demonstrated government structure and conduct.
- Funding traceability from appropriation to recipient and final identifiable use.
- Reverse tracing from expenditures, contractors, programs, or audits to authority and responsible offices.
- Historical comparison across administrations, Congresses, organizational changes, and legal versions.
- Inspection of evidence, sources, uncertainty, and conflicts.
- Public questions, challenges, corrections, and participation under applicable safeguards.

These are intended capabilities, not claims that a public system currently exists.

## 3. Common identifiers and relationship model

Stable identifiers enable navigation across the system. Support:
- Unique identifiers for entities and records.
- Many-to-many relationships.
- Time-bounded relationships.
- Source-backed relationships.
- Relationship type and direction.
- Evidentiary status and confidence where relevant.
- Explicit distinction between verified, inferred, disputed, and unknown relationships.
- Version history and supersession.
- Cross-references to original sources and specific passages.

Conceptual paths:

Institution → organizational unit → position → assigned responsibility → legal authority → evidence of conduct.

Appropriation → program → award → recipient → subrecipient/subcontractor → transaction → final identifiable use.

Program → oversight committee → hearing/investigation → report → finding → agency response → corrective action.

These are conceptual paths, not implemented queries.

## 4. Temporal integrity

Preserve history rather than overwrite it. Record effective date/interval, source creation/publication date, AGAS acquisition date, coverage period, supersession/termination date, version history, and reason for correction.

A current organization chart must not erase a prior structure. A current statute must not replace the earlier text applicable to historical conduct. A current occupant must not be projected backward into a prior vacancy or appointment period.

Support uncertainty in dates and intervals. Do not manufacture precision.

## 5. Provenance and epistemic separation

Every material claim and relationship must trace to evidence. Maintain distinct categories for:
- Legal requirements and authority.
- Institutional statements and representations.
- Demonstrated conduct.
- Factual observations.
- Allegations and unverified submissions.
- Analytical interpretations.
- Findings made by authorized human reviewers or external authorities.
- Unresolved questions.
- Missing evidence and limitations.

An AI-generated summary is not proof. A retrieval result is not a legal determination. Institutional explanations establish the institution's position, not necessarily the truth of that explanation or fulfillment of an obligation.

Material research statements should trace to source, passage, date, jurisdiction, and review status.

## 6. RAG behavior and human-authority safeguards

RAG may assist with retrieving, organizing, comparing, and summarizing evidence. It must not independently determine legal validity, liability, guilt, misconduct, or misuse; convert allegations into findings; treat absence of evidence as evidence of absence; resolve conflicts without disclosure; authorize consequential actions; or certify its own outputs.

AI-assisted results should identify sources, source types, dates, passages, uncertainty, conflicts, and missing information. Consequential conclusions require substantive human review by an appropriately qualified and authorized person.

## 7. Source preservation and derived data

For each derived artifact, preserve source identifiers, extraction method/version, transformation history, generation date, material software/model information, human review status, and known limitations.

If an embedding model, RAG framework, or database is replaced, AGAS should be able to rebuild derived retrieval resources from preserved evidence and structured records to the extent practical.

## 8. Security, access, and lawful restrictions

The architecture must accommodate lawful access restrictions, privacy protections, classified or controlled information boundaries, and security controls. Public access does not mean unrestricted disclosure of protected information.

Controls must apply to source records and relevant derived representations so restricted content is not exposed through summaries, embeddings, metadata, or retrieval. Record unavailable or restricted evidence and do not imply review of material that cannot be accessed.

## 9. Implementation sequence

1. Define and test source/evidence record formats.
2. Define core entity and relationship schemas.
3. Define temporal and provenance requirements.
4. Implement preservation and integrity mechanisms.
5. Build a bounded structured dataset from a limited research exercise.
6. Build retrieval indexes from that dataset.
7. Test source-to-answer traceability, historical retrieval, and conflict handling.
8. Validate human review, correction, and public-inspection workflows.
9. Expand after documented testing and approval.

## 10. Current status

The four-layer architecture, common identifiers, temporal integrity, provenance, epistemic separation, and RAG-as-derived-retrieval principles were developed and accepted as working design requirements in the December 7, 2026 conversations.

No production database, evidence repository, RAG corpus, public interface, or validated retrieval workflow has been implemented through this work. This document records intended architecture, not deployed capability.