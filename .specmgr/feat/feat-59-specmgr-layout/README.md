---
classification: null
created: '2026-12-13T14:22:34.293+01:00'
id: feat-59-specmgr-layout
status: done
type: feat
updated: '2026-12-13T15:28:13.361+01:00'
version: 1.0.0
---

# Feature: Update specmgr to 0.40.0 and Move the Documents to the Language and Shard Layout

## Plan

### Overview

specmgr 0.39.0 and later require the layout `docs/<type>/<language>/<shard>/<file>.md` (the shard is the first two characters of the identifier). `specmgr lint` 0.40.0 reports 64 layout violations for the flat layout `docs/<type>/*.md` of this repository. This feature moves the documents, updates specmgr to 0.40.0 (which also has the French heading table, GitHub issue #4), and makes the gates read the new layout. GitHub issue #59.

### Requirements

- REQ-001: Each specmgr document in `docs/` is at the path that specmgr 0.40.0 gives (`docs/<type>/en/<shard>/<file>.md`), and specmgr 0.40.0 can parse it.
- REQ-002: `SPECMGR_VERSION` in `tools/versions.env` is 0.40.0, and `tools/python/specmgr.lock` is made with `tools/python/make-locks.sh`.
- REQ-003: The traceability gate reads the English documents in `docs/<type>/en/<shard>/`. A variant in another language folder is no document of its own (the rule does not change).
- REQ-004: The gate tests that name a document path use the new path.

### Acceptance Criteria

- [x] ACC-001: `specmgr lint` 0.40.0 for all documents in `docs/` and `.specmgr/` gives 0 failed and 0 layout violations (REQ-001, REQ-002).
- [x] ACC-002: `just check-pins` and `just validate` pass (REQ-002).
- [x] ACC-003: `just traceability` gives the same counts of documents and references as before the move, with 0 errors (REQ-003).
- [x] ACC-004: `just test-traceability-gate` passes, with a new case for the shard layout (REQ-003).
- [x] ACC-005: `just test-gates` and `just test-hooks` pass (REQ-004).

### Scope

#### Included

- The move of the documents with `git mv` (the history stays).
- The version of specmgr and its lock file.
- `tools/gates/traceability.py` and its tests, `tools/gates/selftest.sh`, `tools/gates/test-hooks.sh`.
- `docs/README.md` and `.specmgr/feat/feat-0-demoprep/TOOLS.md`.

#### Explicitly Out Of Scope

- A change of the content of a document.
- The paths in the Updates and other history entries of the plans of other features. They tell the state at their time.
- French or German variants of the documents.

### Dependencies

#### Depends On

- specmgr 0.40.0 on PyPI.

### Design Notes

The traceability gate keeps reading `docs/<type>/*.md` too, so the fixtures of its tests stay as they are. specmgr lint stops a document in that place (a layout violation), so `just validate` catches a document at the old place.

### Related Decisions

- DEC f21920d2-4da5-4cf7-bd94-2e9bcba77342: the traceability check.

### Task List

#### Phase 100: specmgr 0.40.0 and the Move

- [x] Task 100.100: Set `SPECMGR_VERSION=0.40.0`, run `tools/python/make-locks.sh`, and read the diff of the lock file.
- [x] Task 100.110: Move the 64 documents with the commands that `specmgr lint` gives.
- [x] Task 100.120: Replace the value `MUST` of `## Level` of the 6 REQs with the ISO 29148 kind of their tag (specmgr 0.39.0 changed the field).

#### Phase 110: Gates and Tests

- [x] Task 110.100: Make `tools/gates/traceability.py` read `docs/<type>/en/<shard>/*.md`, and add a fixture case for the layout.
- [x] Task 110.110: Update the document paths in `tools/gates/selftest.sh` and `tools/gates/test-hooks.sh`.
- [x] Task 110.120: Update `docs/README.md` and `TOOLS.md`.
- [x] Task 110.130: Run the gates of the acceptance criteria.

## Progress

### Current Status

**As of 2026-12-13**: All tasks are done and all acceptance criteria are met. The owner accepted the work and merged it into `dev`. The status is `done`.

### Blockers

- None.

### Updates

<!-- Newest entry first -- prepend new entries directly below this comment. -->

#### 2026-12-13 14:28:00.000Z - Accepted by the owner, status done

The owner merged the pull request of the feature on 2026-12-13 while the status was `review`, and then accepted the work (statement of the owner on 2026-12-13, in the chat: "#59: done"). The status is `done` (SOP 766e4c27-31e3-495f-9f37-307c5f3ee0e8, Step 8: the change goes into the next pull request). Open: DEC 00a85fb8-19a2-4850-bf5f-4a18e47d46e9 and the field `## Level` (see the entry of phases 100 and 110).

#### 2026-12-13 13:53:00.000Z - Phases 100 and 110 complete

Done: specmgr 0.40.0 (the lock file changes only the line of specmgr, no other package). The 64 documents are moved with `git mv`. specmgr 0.39.0 also changed `## Level` of a REQ: it is now the ISO/IEC/IEEE 29148 kind (`BRS`, `StRS`, `SyRS`, `SRS`), and the RFC 2119 keywords are gone. The 6 REQs had `MUST`, so they did not parse. The value is now the kind of the tag `iso29148:` of each REQ (4 `StRS`, 2 `SyRS`, DEC 00a85fb8-19a2-4850-bf5f-4a18e47d46e9). The statement of each REQ has the word "must", so the obligation stays. The documents did not parse, so the specmgr tools could not edit them: the value was changed by hand, as the recovery of specmgr tells. The frontmatter is not changed. The traceability gate reads `docs/<type>/en/<shard>/`, with two new test cases. Results: `specmgr lint` 0.40.0 for all documents: 78 linted, 0 failed, 0 layout violations. `just validate` (65 linted, 0 failed), `just check-pins`, `just traceability` (6 REQ, 10 VCR, 0 errors, the same as before), `just check-sudo`, `just test-traceability-gate` (79 ok), `just test-gates` (0 failed) and `just test-hooks` (9 cases) pass.

Open for the owner: DEC 00a85fb8-19a2-4850-bf5f-4a18e47d46e9 tells to give the level of a REQ with a tag, because specmgr had no field for it. specmgr now has the field `## Level`. The agent does not change the DEC (DEC cc4449cd-78fb-452a-904f-7efda89cf004).

#### 2026-12-13 13:22:34.000Z - Created

The owner told the agent to fix the documents so that all specmgr documents are correct (statement of the owner on 2026-12-13, in the chat).

### Decisions Made

<!-- Newest entry first -- prepend new entries directly below this comment. -->

#### 2026-12-13 13:53:00.000Z - The Level of a REQ comes from its tag iso29148

The new value of `## Level` of each REQ is the kind of its tag `iso29148:` (`strs` is `StRS`, `syrs` is `SyRS`). The tag is the source of the level in DEC 00a85fb8-19a2-4850-bf5f-4a18e47d46e9, so the value is a copy and not a new decision.

#### 2026-12-13 13:22:34.000Z - The traceability gate reads the two layouts

The gate reads `docs/<type>/en/<shard>/*.md` and `docs/<type>/*.md`. The second place keeps the 25 fixtures of the gate tests unchanged. The validate gate stops a real document at the second place.

### Related PRs / Commits

- None yet.
