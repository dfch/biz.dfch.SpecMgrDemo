---
classification: null
created: '2026-11-02T14:43:12.143+01:00'
id: 00a85fb8-19a2-4850-bf5f-4a18e47d46e9
status: accepted
type: dec
updated: '2026-12-13T15:38:35.167+01:00'
version: 1.0.0
---

# Use One Mapping of ISO 29148 Levels to Specmgr Artifacts

## Context and Problem Statement

ISO/IEC/IEEE 29148 gives four levels of requirements: business (BRS), stakeholder (StRS), system (SyRS) and software (SRS). Specmgr has no document type for each level. The project must have one clear mapping.

## Decision Drivers

- Each requirement must show its level.
- Specmgr has no SRS document type.
- QA documents have the nine ISO/IEC 25010 categories for all four levels.
- A script must examine the mapping.

## Considered Options

- Use a REQ tag for the level and a QA title prefix for the level of the interview.
- Use the REQ field classification for the level.
- Use only SYSRS and do not use the stakeholder level.

## Decision Outcome

The project uses the field `## Level` of a REQ for the level and a QA title prefix for the level of the interview. The value of `## Level` is `BRS`, `StRS`, `SyRS` or `SRS` (specmgr 0.39.0 and later). A REQ has no tag that starts with `iso29148:`. Specmgr has no SRS type. Until it has one, one SYSRS for each software item holds the requirements of the SRS level.

### Consequences

- The field classification does not show the level. It shows the data class (see the DEC about data classification).
- A script can show each REQ with its level.
- The project must remove the SYSRS solution when specmgr has an SRS type.

### Confirmation

specmgr stops a REQ that has no field `## Level` or a value that is not one of the four levels, so `just validate` stops the pull request. A gate stops the pull request in each of these conditions. A REQ has no Source. A REQ has no entry for Characteristics.

## Roles and Responsibilities

### Accountable

Project owner.

### Responsible

- Maintainers of the gates.

## Tags

- process
- iso29148

## Source

Planning session of 2026-11-02.

## Related Artifacts

### Goals

- GOL b94e2758-3368-407e-8fee-827c897e192b: Show the Goal and the Test of Each Requirement

## More Information

| Level | Artifacts |
|---|---|
| BRS | GOL, PRB, and QA with the title prefix `BRS:` |
| StRS | QA with the title prefix `StRS:`, and REQ with `## Level` `StRS` |
| SyRS | SYSRS, REQ with `## Level` `SyRS`, and QA with the title prefix `SyRS:` |
| SRS | REQ with `## Level` `SRS`, and QA with the title prefix `SRS:` |

## Updates

<!-- Newest entry first -- prepend new entries directly below this comment. -->

### 2026-12-13 14:38:00.000Z - The field Level gives the level of a REQ

The owner decided on 2026-12-13, in the chat, that the field `## Level` of a REQ gives its level ("Step 2: (A) use \"Level\""; feat-61-req-level, GitHub issue #61). specmgr 0.39.0 added the mandatory field with the values `BRS`, `StRS`, `SyRS` and `SRS`, so the tag `iso29148:` was a second copy of the same fact (DEC 2468257f-cb4e-4f30-a8df-6fc1d86759ce). The agent changed the Decision Outcome, the Confirmation and the table in More Information. The tag is removed from the REQs. The status is not changed. The owner reviews the change in the pull request.

### 2026-11-02 00:00:00.000Z - Draft written

The first version of this decision is written.
