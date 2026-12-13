---
classification: null
created: '2026-12-13T15:38:17.186+01:00'
id: feat-61-req-level
status: review
type: feat
updated: '2026-12-13T15:39:30.301+01:00'
version: 1.0.0
---

# Feature: Use the Field Level of specmgr for the ISO 29148 Level of a REQ

## Plan

### Overview

Since specmgr 0.39.0, each REQ has the mandatory field `## Level` with the ISO/IEC/IEEE 29148 kind (`BRS`, `StRS`, `SyRS` or `SRS`). DEC 00a85fb8-19a2-4850-bf5f-4a18e47d46e9 gives the level with the tag `iso29148:<level>`, because specmgr had no field for it. So each REQ has the level two times. This is not permitted by DEC 2468257f-cb4e-4f30-a8df-6fc1d86759ce (one source of truth). The owner decided that `## Level` is the source (option A). GitHub issue #61.

### Requirements

- REQ-001: DEC 00a85fb8-19a2-4850-bf5f-4a18e47d46e9 tells that the field `## Level` of a REQ gives its level, and that a REQ has no tag `iso29148:`.
- REQ-002: No REQ has a tag `iso29148:`.
- REQ-003: SOP 95b6735b-03b8-47a0-92aa-7934a4ff1519 tells the author to set `## Level` and not the tag.

### Acceptance Criteria

- [x] ACC-001: The Decision Outcome, the Confirmation and the table in More Information of the DEC name the field `## Level`, and the DEC has an Updates entry with the decision of the owner (REQ-001).
- [x] ACC-002: `git grep "iso29148:" docs/req` gives no result (REQ-002).
- [x] ACC-003: Step 3 of the SOP names `## Level` and the four values (REQ-003).
- [x] ACC-004: `just validate`, `just traceability` and `just commit-check` pass.

### Scope

#### Included

- DEC 00a85fb8-19a2-4850-bf5f-4a18e47d46e9, SOP 95b6735b-03b8-47a0-92aa-7934a4ff1519 and the 6 REQs.
- The close-out of feat-59-specmgr-layout (SOP 766e4c27-31e3-495f-9f37-307c5f3ee0e8, Step 8).

#### Explicitly Out Of Scope

- The title prefix of a QA for the level of an interview (it does not change).
- A gate for Source and Characteristics of a REQ (the Confirmation of the DEC names it; it does not exist yet).
- The history entries of other feature plans.

### Dependencies

#### Depends On

- FEAT feat-59-specmgr-layout: specmgr 0.40.0 and the values of `## Level`.

### Design Notes

specmgr parses `## Level` and stops a REQ without the field or with another value, so `just validate` is the check of the level. The gate that the old Confirmation asked for (one tag `iso29148:` for each REQ) is not necessary.

### Related Decisions

- DEC 00a85fb8-19a2-4850-bf5f-4a18e47d46e9: Use One Mapping of ISO 29148 Levels to Specmgr Artifacts.
- DEC 2468257f-cb4e-4f30-a8df-6fc1d86759ce: Keep One Source of Truth for Each Type of Fact.

### Task List

#### Phase 100: Documents

- [x] Task 100.100: Change the DEC and add the Updates entry.
- [x] Task 100.110: Remove the tag `iso29148:` from the 6 REQs.
- [x] Task 100.120: Change step 3 of the SOP.
- [x] Task 100.130: Run the gates of ACC-004.

## Progress

### Current Status

**As of 2026-12-13**: All tasks are done and all acceptance criteria are met. The status is `review`: the pull request waits for the review of the owner.

### Blockers

- None.

### Updates

<!-- Newest entry first -- prepend new entries directly below this comment. -->

#### 2026-12-13 14:39:00.000Z - Phase 100 complete

Done with the specmgr tools: DEC 00a85fb8-19a2-4850-bf5f-4a18e47d46e9 (Decision Outcome, Confirmation, the table in More Information, and an Updates entry; the status is not changed), the 6 REQs without the tag `iso29148:` (each keeps its other tags), and step 3 of SOP 95b6735b-03b8-47a0-92aa-7934a4ff1519 with an Updates entry. `git grep "iso29148:" docs/req` gives no result. `just validate` (10 linted, 0 failed) and `just traceability` (0 errors) pass. The pull request also has the close-out of feat-59-specmgr-layout.

#### 2026-12-13 14:38:00.000Z - Created

The owner decided on 2026-12-13, in the chat, that the field `## Level` is the source of the level of a REQ ("Step 2: (A) use \"Level\""), and that the close-out of feat-59-specmgr-layout goes into this pull request ("Step 1: (a)").

### Decisions Made

<!-- Newest entry first -- prepend new entries directly below this comment. -->

#### 2026-12-13 14:38:00.000Z - The field Level is the source of the level of a REQ

Decision of the owner (option A of three: A the field, B the field and the tag with a check that they are equal, C no change). The reason is DEC 2468257f-cb4e-4f30-a8df-6fc1d86759ce, and specmgr checks the field.

### Related PRs / Commits

- None yet.
