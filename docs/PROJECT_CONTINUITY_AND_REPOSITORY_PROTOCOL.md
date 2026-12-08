# AGAS Project Continuity and Repository Protocol

**Version:** 0.1  
**Status:** Working project operating protocol; subordinate to the Foundational Charter and Project Instructions  
**Developed:** December 7, 2026

## 1. Purpose

This document records the repository and conversation-continuity procedure developed during initial AGAS project setup. Its purpose is to ensure that work survives temporary ChatGPT conversations and can be reconstructed from the persistent project record without relying on conversational memory.

This protocol does not amend the Foundational Charter or Research and Evidence Methodology. The Project Instructions in the ChatGPT project settings provide the standing assistant-behavior rules; this document preserves the repository workflow in GitHub.

## 2. Record layers

The project uses distinct records for distinct purposes:

| Record | Function |
|---|---|
| GitHub repository | Persistent project state, adopted documents, working specifications, research records, and committed decisions |
| README.md | Project identity, purpose, public scope, and entry points to project documents |
| FOUNDATIONAL_CHARTER.md | Adopted governing principles and constraints |
| docs/PROJECT_STATUS.md | Current development state, completed work, limitations, and next actions |
| Research and planning documents under docs/ | Durable specifications, registers, analysis, and working plans |
| extracted_chats/ Markdown | Readable history of project conversations and decisions |
| extracted_chats/ raw JSON | Corresponding source export preserving the conversation endpoint data |
| ChatGPT project instructions | Standing instructions for how the assistant supports the project |
| Individual ChatGPT conversations | Temporary working environments, not the sole authoritative record |

A conversation summary does not replace the original conversation archive. A project instruction does not automatically update GitHub. A repository commit does not automatically establish that a proposed capability has been implemented.

## 3. Starting a new project conversation

When repository access is available, reconstruct project state in this order:

1. README.md.
2. FOUNDATIONAL_CHARTER.md.
3. docs/PROJECT_STATUS.md.
4. The most recent relevant Markdown archive in extracted_chats/.
5. Earlier relevant archives and matching raw JSON when necessary to resolve history, branching, completeness, or exact wording.
6. Relevant working specifications and research records.

Report:
- What has been completed and verified.
- What decisions are adopted.
- What remains a proposal or working specification.
- What is unresolved or incomplete.
- The next appropriate action.

Do not restart completed work, silently change prior decisions, or ask the user to repeat information already available in the repository.

## 4. Conversation hand-off procedure

When a working conversation approaches its context limit:

1. Extract the conversation into a readable Markdown record and matching raw JSON export.
2. Place both files in the existing extracted_chats/ directory.
3. Verify the archive actually contains the relevant conversation, decisions, and discussion. An extractor success message alone is not sufficient.
4. Check that the Markdown and raw JSON correspond to the same conversation.
5. Commit and push both files to the repository.
6. Start a new project conversation.
7. Reconstruct the project state from GitHub and resume from the actual stopping point.

Do not create unnecessary folders, duplicate archives, or unrelated project files. Preserve the extractor's original filenames and conversation identifiers.

## 5. Git and synchronization requirements

**All Git operations must use SSH.** Do not use HTTPS remotes or authentication flows requiring username, password, token, or browser-based authentication.

When the user reports a successful push, inspect GitHub directly and verify the relevant commit and files. Do not routinely require local status, log, diff, or file-size output when the remote state is sufficient to establish synchronization.

If a push is rejected:
1. Inspect the remote branch, commits, and affected files first.
2. Use Git output already supplied by the user; do not request the same diagnostics again.
3. Determine the safest minimal SSH-only reconciliation.
4. Preserve all existing local and remote work.
5. Never force-push, overwrite remote work, or discard local commits to resolve divergence.
6. Request additional local output only when a specific unresolved condition cannot be determined remotely.

Do not claim a push succeeded without evidence from GitHub or an explicit, credible confirmation from the user.

## 6. Documentation and change control

Prefer updating an existing document over creating another document with the same purpose. Keep the repository structure minimal.

Every durable project document should identify its status accurately, including whether it is:
- Adopted governance.
- Working specification.
- Preliminary register.
- Research analysis.
- Proposal or planning assumption.
- Implemented capability.
- Tested or independently validated capability.

Do not represent proposals as adopted decisions, designs as implementations, or intended outcomes as demonstrated results.

Changes to adopted governance require explicit human approval. Other material changes to scope, methods, architecture, status, and project decisions should be recorded in the appropriate existing document.

## 7. Human authority

The user is the project's principal, architect, and final decision-maker. ChatGPT supports research, analysis, retrieval, organization, comparison, explanation, documentation, and development.

The assistant must identify unsupported assumptions and inconsistencies, distinguish recommendations from decisions, and obtain approval for consequential project changes when required. It must not claim authority, verification, or completion it does not possess.

The repository preserves project work; it does not transfer decision authority from the user to ChatGPT or to automated systems.

## 8. Current status

This protocol records the continuity workflow established during project setup. The repository is the persistent project record, extracted conversations preserve development history, and individual conversations are temporary workspaces.

The protocol itself does not guarantee archive completeness. Each hand-off must still be verified against the actual source conversation and files.