# Game design documentation guide

## Purpose and scope

A GDD is a maintained record of the player experience, rules, systems, and content. It should give the team enough information to implement and test the same design. A small project may use one document with sections; a larger team may use a linked set. Choose the level of detail based on the audience, stage, and cost of ambiguity. Don't create empty documents for systems that don't apply.

Read the current project material and the user's latest clarifications first. Preserve the established structure, terminology, and other people's edits. Agreed decisions take precedence over earlier drafts. If you can't resolve a conflict, point it out and ask for the decision you need; don't silently pick a side.

## Ground rules

- **Separate the design from process notes.** Keep asides such as “still a draft” or “checked on paper” out of mechanic, system, and story descriptions. Drop a note if it does not affect what happens next. Put any pending decision, unknown condition, or outstanding check in a single **Open Questions** section, one item per issue. Say what needs deciding or checking and, when relevant, what it blocks. For example, instead of writing “the build hasn't been tested” under readiness criteria, add this open question: “Check in the build that repeating the action doesn't grant the reward twice.” Leave the criteria themselves intact. If the document needs a test run log, keep actual results there.

- Put **Document version** and **Last updated** (DD.MM.YYYY) in the header. After a substantive edit, update both fields and the log using the [document version and history guide](document-history.md). Track tested build and settings versions separately so tests remain reproducible.
- Start with purpose: what gameplay problem the system addresses and what experience it creates. Then describe observable behavior, rules, and settings before exceptions and tests.
- Write for people who weren't part of the discussion. Use short, connected paragraphs, specific actions, and consistent terms. Define specialized terms on first use. Avoid marketing claims and vague requirements such as “intuitive,” “fun,” or “balanced” without criteria.
- **Record only approved design decisions in working sections, even in a draft.** Do not include competing versions, AI suggestions, or unapproved assumptions in scenarios, rules, settings, UI, content, telemetry, acceptance criteria, or tests, even with a `Proposal` label. Put each unresolved decision and any suggested solution in Open Questions, with a stable ID and what it blocks. In the relevant section, use only a Q reference if needed; retain any existing approved behavior until a change is approved. Examples illustrate agreed rules, not new requirements. A temporary prototype value belongs in the spec only when explicitly accepted for that scope.

  For example, if one reward per task is approved, keep that rule in the rules section. If AI suggests a speed bonus, record it only under the question “Should fast completion grant a bonus?”, not in a rule, scenario, or acceptance criterion. Until approved, the bonus is not an implementation requirement.
- For each rule, name the condition, action or event, outcome, and feedback. Explain rejected actions and conflicts if they affect implementation. Don't invent values or technical limits to fill a table.
- For parameters, specify agreed values, units, meaning, and the applicable range; link unresolved values to a Q ID without inserting a suggested value. For formulas, define terms and constraints and show a worked example. Label explicitly approved temporary tuning by its scope.
- Keep one current definition of each rule or parameter; link to it from elsewhere. If you need a temporary copy, link back to its source and version.
- Use tables for settings, states, and comparisons; lists for steps; and diagrams for complex transitions. Explain the logic in prose rather than turning a narrative into a wide table.
- Separate design requirements from implementation. Cover architecture, classes, and engine nodes only when necessary or requested; otherwise link to technical documentation.
- For a change, record the reason, status, and affected documents. Don't rewrite unrelated sections or claim the code or balance values are in sync unless you've checked.

<a name="document-clarity"></a>

## Clear, readable documentation

Write so that a colleague who wasn't part of the discussion can understand the system and explain its behavior unambiguously. Follow these rules when creating or updating any GDD document.

- **Start with the big picture.** Explain what the player does and why, then describe how the system works before going into detail.
- **One complete thought per paragraph.** Keep independent rules separate. Use headings that tell readers what each section covers.
- **Follow the logic of events.** Describe the condition, action, and outcome in that order. In player scenarios, list the steps in the order the player takes them and link exceptions to the relevant steps.
- **Name the actor.** The player selects a contract, the system creates a record, and the interface shows the result. Use specific verbs and name the object of each action.
- **One term, one meaning.** Don't vary approved entity names for stylistic variety. Use the existing glossary rather than coining new terms.
- **Write natural, plain language.** Avoid bureaucratic phrasing, cumbersome sentences, unnecessary jargon, filler, and repetition. Keep necessary technical terms.
- **Don't sacrifice precision for brevity.** Preserve conditions, exceptions, values, links, and the meaning of agreed rules. Copy editing isn't a design revision.

Example (assume this rule is agreed):

- Unclear: “Upon the player's execution of the contract acceptance action, the corresponding record is generated with the progress parameter initialized.”
- Clear: “When the player accepts a contract, the system adds it to the journal. Contract progress starts at zero.”

### Review before delivering a document

1. **Meaning.** Is the thought complete? Check conditions and outcomes against the authoritative sources. Are any requirements missing, conflicting, or unapproved? Put unresolved items in Open Questions rather than inventing answers.
2. **Structure.** Is the purpose of each section clear? Does the text move from the big picture to detail, with events and actions in logical order? Reorganize or split a section if the point gets lost.
3. **Language.** Read the text as a person would. Simplify cumbersome sentences and remove unnecessary words. Compare the revision with the source to ensure it preserves the meaning, conditions, and exceptions.

Check the result from the perspective of a colleague who wasn't part of the discussion. Take one or two realistic questions from a developer, tester, or another intended reader: who does what, under which conditions, and with what outcome? Make sure each answer is unambiguous and can be found in the document or via a precise link, without relying on the earlier conversation. If an approved decision is missing, point to the open question instead of making an assumption. For a narrow edit, review the changed blocks and affected sections rather than rewriting the entire GDD.

## Read only what the task needs

Use one working document for people and agents alike. A person can read it in order; an agent should be able to answer from the relevant section and its direct links.

1. Start with any material the user already supplied. If you don't know where the answer lives, look it up by document map, ID, or term. Use the concept for design intent, the spec for precise behavior, and the glossary for definitions.
2. Distinguish design intent, the current requirement, and behavior in a particular build. Check the rule's status and the document revision. A claim about a build needs evidence from that build or other evidence of implementation. Acceptance criteria alone don't prove anything passed.
3. Read the relevant rule and follow only the settings, definitions, dependencies, or tests that affect the answer. When sources disagree, check revisions and the decision record. Don't treat a newer draft as an approved rule. Name any gap you can't resolve.
4. Stop once you have enough evidence. In the answer, give the ID and a link to the relevant section. Read change history when asked what changed, when currency is uncertain, or when sources conflict.

<a name="write-for-search"></a>

## Write for search

1. **Find the source before adding a section.** Look for an existing rule, setting, or definition first. Update it at its authoritative location and link to it from other documents. The concept holds design intent and points to specs; the one-pager is not a GDD directory. If you add or move a document, update its entry in the document map.
2. **Use words a colleague would search for.** Name the object and situation: “Restore a job result after quitting” works better than “Interruptions” on its own. Keep the stable ID for exact links. The section should make sense on its own: state the trigger, decisive conditions, outcome, and feedback or unchanged state where relevant. Include scope or version when it changes the answer. Use approved aliases from the [glossary](glossary.md); ask before recording new project terms or definitions.
3. **Check that someone can find the answer.** Write one or two natural questions a developer or tester might ask without knowing the ID or heading. Use the project's search or follow headings, terms, and links. Check that the first useful source answers the question, points to a dependency, or makes an unresolved question visible. After a move or rename, check affected links. Without a search tool, this is a manual navigation check, not a token benchmark.

For example, “If I quit during the roll, can I get paid twice?” should lead to the rule for restoring a saved result. “Was that checked in a build?” should lead to the run record or to an explicit gap in the evidence, not back to the rule as proof.

Supporting conventions:

- Keep rule, setting, and question IDs stable across renames, translations, and moves. Never assign an old ID to a different rule. Update links when a section moves. Link to the exact rule, setting, or section rather than a whole file when possible.
- Name the object and situation in the heading. Give each rule enough local context: trigger and conditions, outcome, relevant state that stays unchanged, and feedback. Specify order or boundaries if they affect the outcome. Link to another rule's definition instead of restating it.
- In Markdown that supports explicit anchors, use a stable anchor derived from the ID, such as `#sys-r-01`. Otherwise link to the relevant section and give the searchable ID beside the link. A row is enough in the compact spec unless it needs a direct link of its own.
- On larger projects, you can build the map from document headers, purpose statements, and section headings. Don't maintain a parallel GDD for AI or require a separate machine format. Give table columns clear headers; don't make requirements depend on color, a screenshot, or an unlabeled column.

## Suggested document set

These are useful parts of a GDD, not a requirement to create every file. Combine related topics in smaller projects.

1. **GDD home page:** a map of current documents with their purpose, revision, and status. Link to the concept, glossary, and working specs. On a small project, the map can live in the concept; don't maintain duplicate maps.
2. **[Concept document](concept-document.md):** the high-level GDD and source of design intent for people and AI. It ties together the experience, pillars, loops, system interactions, progression, and scope. The [one-pager](one-pager.md) introduces the game and its key facts to a human reader; it is not the source of detailed rules. Keep project-specific and complex terms in the [glossary](glossary.md).
3. **System and mechanic specs:** a spec per self-contained system, without duplicating shared rules.
4. **Math models, balance, economy, and progression:** applicable formulas, resources, sources and sinks, parameters, pacing, and test scenarios. Spreadsheets can live separately and be linked.
5. **Game structure and level design:** map of episodes or levels, objectives, entry and exit conditions, alternate routes, threats, dependencies, and content needs.
6. **Narrative:** world, plot, character arcs, scripted events, dialogue, and the conditions that trigger them, at the depth the game needs.
7. **Controls, UI, and feedback:** player actions, screens, states, success and failure cues, onboarding, and accessibility. These can be working GDD documents without becoming new sections in the concept document.
8. **Content inventory:** entity types and instances, parameters, how they're used, and links to art, animation, audio, and text requirements. Separate scope estimates from the approved list.
9. **Testing and decisions:** acceptance criteria, scenarios, playtest records, hypotheses, findings, and a decision log. Link each to the version of the system under test.

Production plans, budgets, marketing, technical architecture, and art bibles are related documents. Don't use them in place of game design rules or copy them wholesale into the GDD.

## Working system specification

Use the [compact template](../assets/feature-specification-compact.md) when scenarios and tests fit alongside the rules. Keep each relevant step or branch linked to its rule, acceptance criterion, and test. Choose the [full template](../assets/system-specification-template.md) when dependencies, requirements coverage, or the test run log need separate sections.

The [system specification template](../assets/system-specification-template.md) includes user stories, rules, acceptance criteria, test cases, and a run log. It provides a structure, not approved requirements for a particular game.

Use the sections you need and keep simple mechanics concise. Every system spec needs user stories and linked acceptance criteria:

1. System overview: name, author, document version, last updated date, status, audience, and the responsible game designer if known. The author and owner can differ. Don't invent either.
2. Purpose, connection to the problem or hypothesis, and scope.
3. User stories: the player's role, what they want to do or be able to do, and why. Include a detailed scenario with preconditions, player actions or events, condition checks, system responses, feedback, branches, and an end state. Link it to acceptance criteria and planned test cases.
4. Entities and states, including the events, conditions, actions, and outcomes that cause transitions. When rules conflict, state their priority or flag the decision as open.
5. Rules, limits, rejection cases, and player feedback.
6. Settings and math model: include a table of tunable parameters with IDs or names, purpose and effect, type, units, default value, applicable range or limits, and status. Explain where the designer edits each value, what it affects, when it applies, and its dependencies and tests. Describe only the approved configuration method; send undecided methods to Open Questions. An approved method need not already be implemented. Add formulas, constraints, and a worked example where relevant. Don't duplicate other systems' parameters. If nothing is tunable, say so.
7. Dependencies on other systems, economy, and content.
8. Meaningful edge cases: for example, interruptions, repeated actions, and save/load behavior where relevant. Flag unresolved cases as questions, especially if they block implementation.
9. Acceptance criteria for each story: starting state → action → observable expected outcome. Link to the relevant stories and rules. The criteria should support reproducible test cases, including important negative cases.
10. Open questions: one entry per unresolved decision, including alternatives or an AI recommendation only here, what it blocks, and links to decisions. On approval, update every affected section, remove the resolved question from the active list, and log the change.
11. Change history: an entry for each substantive edit, or a link to the shared log.

An example of a clear rule: “If the doorstop is under load, the remove action leaves it in place.” Specify the rejection cue, how load is detected, and how it's relieved if those decisions are known. Otherwise, record them as open questions. The rule doesn't imply that a power outage closes the door or that an exoskeleton can relieve the load.

## User stories and test cases

Maintain the chain **user story → rules and acceptance criteria → test cases → test results**. A story describes a player need, not a programming task. Start each story with “I want to [do something or have a capability] so I can [achieve something meaningful in the game].” Don't add “As a player” or “As a [role].” If the role matters, put it in the story context.

Give each story a short ID, context, the action, its value, and acceptance criteria in Given → When → Then format or an equivalent. Cover the main uses, significant alternatives and rejections, and boundaries. Don't create a separate story for every exception. One story can have several criteria and tests.

**Split player scenarios by completed actions.** Each scenario describes one self-contained gameplay action with a specific goal, preconditions, and an observable end result. When completing that action leads to another self-contained action, describe the latter in a separate scenario and link the two. Do not turn individual steps or exceptions within a single action into separate scenarios. For example, choosing a job, assigning crew, rolling dice, and receiving the outcome and reward are four scenarios, not four steps of one scenario.

Every story needs a detailed scenario. The “I want to … so I can …” statement alone isn't enough. Include:

- **Preconditions:** system state, available controls, and resources needed to start.
- **Numbered steps:** player action or event → condition checked → system response and state change → observable feedback. Say which checks come first when order matters.
- **Branches:** the step number, condition for the alternative or rejection, system response and feedback, and whether it returns to a specific step or ends. Cover interruptions and repeated input when they matter.
- **End state:** success and significant alternatives, including what happens to controls, resources, and temporary states if they changed.
- **Links:** relevant rules and parameters, acceptance criteria, and tests. Give significant branches a criterion and a test or explicitly mark the gap.

A scenario should make sense on its own without becoming another source for shared rules or numbers. Link to their current definitions. Use a table or numbered list, whichever is easier to read without deep nesting. Mark an unknown response with a Q ID rather than inventing it. If there are no meaningful branches, say so. There's enough detail when developers and testers don't have to guess how the system behaves. The scenario describes an interaction; the criteria state what must happen; the test gives a reproducible check with concrete data.

Acceptance criteria should let a tester write a case with preconditions, test data, steps, and an observable expected outcome. Link the case to the story, criterion, and tested version. Record the actual result and status only after running the test. Don't mark unrun checks as passed. Build a full test catalog when needed, but always give the system spec stories and enough criteria to derive one.

**Example:** “US-01. I want to retrieve a doorstop after relieving the load so I can use it elsewhere.” If the governing rules are approved, the criteria cover removal without load and rejection under load. For rejection: **Given** a doorstop is installed and under load, **when** the player tries to remove it, **then** the doorstop stays in place. Use the requirements to define how to reproduce the load and what feedback to expect, or flag those as open questions blocking the affected tests. Don't invent them just to complete the test.

When a rule changes, check its stories, criteria, and tests. Stories complement the state and rule spec; they don't replace it. Functional tests don't show whether play is engaging.

## Match the stage of development

Documents gain detail through **Problem → Hypothesis → Prototype → System**:

- **Problem:** problem statement, evidence, audience, desired effect, and constraints.
- **Hypothesis:** possible solutions, why they might work, effects on related systems or economy, and how to test them. Don't write a full spec before choosing a direction.
- **Prototype:** a spec at the appropriate level, a provisional math model, settings, and test results.
- **System:** current integration spec, final balance values, acceptance criteria, and the analysis of the final playtest.

At each stage, capture the question, test, evidence, analysis, and design decision. For prototypes and systems use **Works → Clear → Polished**, without postponing feedback needed for understanding. Record implementation readiness separately from evidence that the design works as intended. Rule checks and simulations don't replace playtests with people. Attribute numerical findings and don't invent measurements.

## Document readiness check

Can readers understand the purpose, actions, rules, and consequences? Can developers implement the described cases and can QA tell what to expect? Before delivering a spec, verify that every working section contains only approved requirements and all proposals and alternatives are confined to Open Questions. Check that terms and examples match the rules and settings, dependencies are documented, and key rules have one source. Each user story needs acceptance criteria that support test cases, with unresolved test conditions clearly marked. A spec with open implementation blockers isn't ready to implement.
