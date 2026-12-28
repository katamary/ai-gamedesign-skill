# [Feature or system name]

**At a glance.** [In one paragraph, explain what the system is, what the player does, and what they get out of it. Leave detailed rules for later.]

A compact working spec for one feature, mechanic, or small system. Replace bracketed prompts with the details of the feature. Working sections contain only approved facts, rules, and explicitly approved temporary settings, even in a draft. Never put AI suggestions, alternatives, or unapproved values there, even with a Proposal label. Put them only in Open Questions; use a Q reference elsewhere when needed. After approval, update all affected sections, close the question, and log the change. For complex dependencies, many related stories, or a separate QA run log, use the [full template](system-specification-template.md).

## System overview

- **System / ID:** [name; replace the SYS prefix in all IDs with the system's short code].
- **Document version:** [current version, e.g. 0.1.0].
- **Last updated:** [DD.MM.YYYY].
- **Author:** [name / not specified].
- **Status and audience:** [draft, in review, or ready to implement; intended readers].
- **Build and settings under test:** [if applicable / not run].

## 1. Purpose

[What gameplay problem does the system help the player solve? What action or decision should it make meaningful?]  
**Scope:** [what belongs to the feature and what remains in related systems].

## 2. Player scenarios

**Write one scenario per completed player action.** Give each self-contained action its own goal, initial state, numbered steps (player action, system response, and feedback when needed), and observable end result. If it leads to another self-contained action, link to that separate scenario. Do not split individual steps or exceptions into separate scenarios. List exceptions separately and tie each to its step. The scenario shows the player’s path; link to the authoritative rule for behavior. Describe undecided cases only in Open questions and link to them from the relevant step or rule.

### SYS-US-01. [Name the player need]

> I want to [do something or have a capability] so I can [achieve something meaningful in the game].

**Context and preconditions:** [system state, resources, and whether the action is available].

| Step | Action or event | Conditions | System response | Player feedback |
| --- | --- | --- | --- | --- |
| 1 | [what happens] | [what the system checks] | [what changes; SYS-R-01] | [what the player notices] |

| Branch | Condition | Response and feedback | Continuation or exit |
| --- | --- | --- | --- |
| 1a | [meaningful rejection, alternative, or interruption] | [what the player sees and what stays unchanged; or SYS-Q-01] | [next step / end of scenario] |

**End state:** [what changes on success and what stays the same in a meaningful rejection case].  
**Links:** SYS-R-01, SYS-AC-01. Repeat this block for each distinct player need.

## 3. Rules and states

Give frequently cited rules a stable ID-based anchor and a descriptive heading. State the trigger, conditions, outcome, and feedback that matters; link unknowns to an open question. A table row is enough for a rule that doesn't need a direct link. For other systems, point to the exact rule, setting, or section instead of copying it.

| ID | Condition or event | Rule and state transition | Status / source |
| --- | --- | --- | --- |
| SYS-R-01 | [when and under what conditions] | [what changes and what stays the same] | [approval source] |

**States:** [states of key entities and allowed transitions]. Link to rules owned by other systems instead of duplicating them.

## 4. Settings and math model

| ID / variable | Parameter and effect | Type / units | Value | Status | Constraints | Where to configure / links |
| --- | --- | --- | --- | --- | --- | --- |
| SYS-P-01 / [name] | [what it affects] | [type and unit] | [approved value / Q ID] | [approved / explicitly approved for prototype / Q ID] | [range or condition] | [setting owner, rule, and criterion] |

If the mechanic calculates a resource amount or another value, state the calculation, when it applies, and the expected behavior if the action is rejected. Label example numbers as test data. If there are no settings or calculations, mark them as not applicable.


## 5. Interface and content

[State and rule link → what the player needs to know or do → interface feedback → required copy, art, animation, effects, or sound. Include only needed assets and states; link to a separate asset list when useful.]

## 6. Analytics and telemetry

[For each metric, give the question, formula with numerator and denominator, observation window, and useful breakdowns. For each event, give the exact trigger, fields and join keys, duplicate handling, and a rule or test link. Distinguish player intent from a confirmed outcome. Don’t invent schemas or values; put undecided items in Open questions.]

Omit analytics when it is out of scope. If it is needed but not yet agreed, record the blocker in Open questions.

## 7. Acceptance criteria and linked tests

| Criterion | Story / step / branch | Given → When → observable outcome | Test case |
| --- | --- | --- | --- |
| SYS-AC-01 | SYS-US-01, step 1; SYS-R-01 | [starting state → action → expected state and cue] | SYS-TC-01: [action and assertions] |

Cover a common scenario and a meaningful rejection or edge case. An unrun test hasn't passed; confirming technical behavior doesn't establish that the rule is clear or that the experience works as intended.

## 8. Open questions

| ID | Decision needed | What it blocks |
| --- | --- | --- |
| SYS-Q-01 | [open question; link from the related branch or rule] | [implementation, acceptance, or a specific test] |

**Readiness:** [what's specified and what still needs agreement or verification].

## 9. Change history

| Version | Date | What changed | Why | Where to look and what to recheck | Status |
| --- | --- | --- | --- | --- | --- |
| [version] | [DD.MM.YYYY] | [substantive edit] | [reason] | [sections, rules, stories, and tests] | [draft / approved / etc.] |

Add an entry using the [document version and history guide](../references/document-history.md), or link to the project's shared log.

After a substantive change, review its impact across the document and all relevant roles. Update only affected material, bump the version, and log the change. Verify that links land in the format the team actually reads. Prepare a summary and share it only if authorized, following the [change handoff workflow](../references/document-history.md#change-handoff).
