# [Game system name]

**At a glance.** [In one paragraph, explain what the system is, what the player does, and what they get out of it. Leave detailed rules for later.]

> Replace the bracketed prompts. Working sections contain only approved facts and decisions, including explicitly approved temporary settings, even in a draft. Never include AI proposals, alternatives, or unapproved values there, even with labels. Put them exclusively in Open Questions; in the related section, include only a Q ID reference when needed. Once approved, update every affected section, close the question, and log the change. For a small system you can combine sections, but keep the user stories, acceptance criteria, and tests. Remove sections that don't apply. Delete this note when the spec is complete. Replace the SYS prefix in each ID with the system's unique short code.

## 1. System overview

- **System code:** SYS.
- **Author:** [document author].
- **Document version:** [current version, e.g. 0.1.0].
- **Last updated:** [DD.MM.YYYY].
- **Document status:** [draft / in review / approved by design].
- **Stage:** [prototype / system].
- **Design owner:** [name or not assigned].
- **Audience:** [design / development / QA / other].
- **Design context:** [links to the problem, hypothesis, concept, and decisions].
- **Implementation under test:** [build link and version, or not yet built].

Document approval doesn't establish implementation readiness or mean tests have passed. Track these separately.

## 2. Purpose and scope

**Problem or goal:** [what should change in the game and why].

**Intended player experience:** [what players should understand, do, and feel; connection to design pillars].

**In scope:** [what the system owns].

**Out of scope:** [significant exclusions and links to related systems].

**Measure of success:** [observable behavior change or metric, how to compare, and data source; link to Q if undecided].

## 3. Player scenarios

**Write one scenario per completed player action.** Give each self-contained action its own goal, initial state, numbered steps (player action, system response, and feedback when needed), and observable end result. If it leads to another self-contained action, link to that separate scenario. Do not split individual steps or exceptions into separate scenarios. List exceptions separately and tie each to its step. The scenario shows the player’s path; link to the authoritative rule for behavior. Describe undecided cases only in Open questions and link to them from the relevant step or rule.

### SYS-US-01. [Short name for the player need]

**Story:** I want to [do something or have a capability] so I can [achieve something meaningful in the game].

**Context:** [when the need arises, which conditions matter, and the player's role if it affects the system].

**Preconditions:** [system state, available controls, required resources, and conditions for starting].

**Main scenario:**

| Step | Player action / event | Conditions checked | System response and state change | Feedback |
|---|---|---|---|---|
| 1 | [what starts the interaction] | [check and rule link] | [what the system does] | [what the player sees, hears, or feels] |
| 2 | [next action or event] | [condition for continuing] | [result of the step] | [player cue, or none] |

[Add as many steps as needed. For a simple story, a numbered list with the same details is fine. Don't replace the steps with a general description of the system.]

**Branches, alternatives, and rejected actions:**

| Branch / originating step | Condition | System response and feedback | Continue / end | Rule / criterion |
|---|---|---|---|---|
| 1a / step 1 | [condition for rejection or alternative] | [what changes, what stays the same, and the player cue] | [return to step N or end] | [SYS-R / SYS-AC / Q] |

[Cover only meaningful branches, including interruption and repeated input where relevant. If none apply, say so instead of including the table. Link unknown responses to Q.]

**End state on success:** [system state and outcome for the player; controls, resources, and temporary states if they changed].

**End state on rejection or interruption:** [for the relevant branches, or not applicable].  
**Links:** rules SYS-R-01; criteria SYS-AC-01, SYS-AC-02.

[Repeat for other player needs. Multiple tests for one need don't require separate stories.]

## 4. Entities, states, and rules

**Terms and entities:** [define the objects and conditions readers need to know].

| Starting state | Event / action | Conditions | New state and result | Rule |
|---|---|---|---|---|
| [state] | [event] | [conditions] | [changes] | SYS-R-01 |

<a name="sys-r-01"></a>

### SYS-R-01. [Rule name]

Keep the rule ID stable across renames and translations. Link directly to this section; in Markdown with explicit anchors, use `#sys-r-01`. When referencing another document, include the ID and point to the exact section. Don't redefine terms from the [glossary](../references/glossary.md).

- **Status:** [approval source].
- **Condition and action:** [what happens and under what circumstances].
- **Outcome:** [what changes and what important state stays the same].
- **Feedback:** [what the player sees, hears, or feels; link to UI or audio requirements if available].
- **Rejected action / conflicting conditions:** [rejection outcome, priority rules, or Q link].

## 5. Settings and math model

**Balance status:** [approved / explicitly approved temporary settings; version, scope and source link].

| ID / variable | Parameter and effect | Data type | Units | Default | Range / constraints | Status / source |
|---|---|---|---|---|---|---|
| SYS-P-01 / [name] | [what it controls and how it affects play or balance] | [float / integer / boolean / curve / other] | [units or not applicable] | [approved value or Q ID] | [limits and allowed range] | [decision / Q] |

**Designer access to settings:** [where each parameter is edited: table, profile, asset, inspector, or panel; global or per instance; when changes take effect]. Describe the approved configuration surface even if it has not yet been built; put undecided approaches in Open Questions. Keep data types and units separate.

**Parameter dependencies:** [dependencies, shared sources in other systems, combination limits, and, for curves, the meaning of the axes and where the curve applies].

**Test for each setting:** [scenario / AC / TC that checks the change; settings and build versions].

**Formulas:** [equations, variable definitions, limits, and worked example, or not applicable].

If parameters live in a separate table, link to the current source rather than copying the values.

## 6. Dependencies and meaningful edge cases

| Related system | Data or state read / changed | Risk or impact on the economy | How to test |
|---|---|---|---|
| [system] | [dependency] | [consequence] | [AC / TC / Q] |

**Edge cases:** [as applicable: interruption, repeated input, simultaneous events, save/load, and boundary values]. Link each important case to a rule and criterion or an open question.


## 7. Interface and content

[State and rule link → what the player needs to know or do → interface feedback → required copy, art, animation, effects, or sound. Include only needed assets and states; link to a separate asset list when useful.]

## 8. Analytics and telemetry

[For each metric, give the question, formula with numerator and denominator, observation window, and useful breakdowns. For each event, give the exact trigger, fields and join keys, duplicate handling, and a rule or test link. Distinguish player intent from a confirmed outcome. Don’t invent schemas or values; put undecided items in Open questions.]

Omit analytics when it is out of scope. If it is needed but not yet agreed, record the blocker in Open questions.

## 9. Acceptance criteria

### SYS-AC-01. [Successful action]

- **Story / rules:** SYS-US-01 / SYS-R-01.
- **Given:** [unambiguous starting conditions].
- **When:** [action or event].
- **Then:** [observable outcome and feedback; link to the parameter rather than copying its value].
- **Unresolved conditions:** [none / Q that blocks the test].

### SYS-AC-02. [Rejected action or boundary case]

- **Story / rules:** SYS-US-01 / [rejection rule].
- **Given:** [rejection condition or boundary].
- **When:** [action].
- **Then:** [what happened, what didn't happen, and what feedback the player received].
- **Unresolved conditions:** [none / Q].

Give every story enough criteria to test it. Include rejected actions and boundaries when they follow from the rules. Leave unconfirmed behavior open.

## 10. Test cases

### SYS-TC-01. [What the test checks]

- **Links:** SYS-US-01 → SYS-R-01 → SYS-AC-01.
- **Test type:** [manual / automated; positive / negative / boundary].
- **Preconditions:** [game state and reproducible setup].
- **Test data:** [settings, save, scenario, and seed if randomness is involved].
- **Environment:** [platform, controls, and other relevant conditions].

| Step | Tester action | Expected observable outcome |
|---|---|---|
| 1 | [specific action] | [verifiable outcome] |
| 2 | [next action] | [verifiable outcome] |

- **State after the test / reset:** [what remains and how to set up the next run].
- **Blocking questions:** [none / Q].

[Repeat for rejected actions, boundaries, and other criteria. Don't use “the system works correctly” as an expected outcome.]

### Test run log

| Test | Build / settings | Date / tester | Actual result | Status | Evidence / issue |
|---|---|---|---|---|---|
| SYS-TC-01 | [version / settings] | — | Not tested | Not run | — |

Statuses: Not run, Passed, Failed, Blocked. For a blocked test, record the reason. Fill in results only after running the test. Use a new entry for each rerun.

## 11. Requirements coverage

| Story | Rules | Criteria | Test cases | Gaps |
|---|---|---|---|---|
| SYS-US-01 | SYS-R-01 | SYS-AC-01, SYS-AC-02 | SYS-TC-01, [rejection test] | [Q / test missing / none] |

Check that the main scenario and meaningful branches of every story have acceptance criteria. Give each criterion a test or an explicit gap. Cite the story step or branch in criteria and tests when it helps identify the behavior being tested. Link only to existing IDs and leave blockers visible even when the coverage table looks complete.

## 12. Player experience validation

- **Playtest question:** [what you want to learn about player understanding or behavior].
- **Scenario and audience:** [test conditions].
- **Observations and metrics:** [what you measure and how you distinguish success, failure, and inconclusive evidence].
- **Result and design decision:** [not tested / evidence link and conclusion].

Keep **Works → Clear → Polished** distinct. Functional tests don't show whether the system is engaging or achieves the intended effect. Long-term impact may need to be tested after the implementation is ready.

## 13. Open questions

| ID | Question | What it blocks | Owner / resolution |
|---|---|---|---|
| SYS-Q-01 | [unknown] | [rule, implementation, criterion, test] | [if known / not assigned] |

**Readiness:** [what's defined, what still blocks implementation or acceptance, and the design decision].

## 14. Change history

| Version | Date | What changed | Why | Where to look and what to recheck | Status |
| --- | --- | --- | --- | --- | --- |
| [version] | [DD.MM.YYYY] | [substantive edit] | [reason] | [sections, rules, stories, and tests] | [draft / approved / etc.] |

Add an entry using the [document version and history guide](../references/document-history.md), or link to the project's shared log.

After a substantive change, review its impact across the document and all relevant roles. Update only affected material, bump the version, and log the change. Verify that links land in the format the team actually reads. Prepare a summary and share it only if authorized, following the [change handoff workflow](../references/document-history.md#change-handoff).
