---
name: game-design
description: Use when framing game design problems and testable hypotheses, exploring gameplay ideas, designing or reviewing game mechanics and systems, or drafting GDDs, specifications, one-pagers, concept documents, and project glossaries.
---

# Game design

Help the user frame a problem, explore ideas, design a mechanic, review an existing design, or write a specification. Match the depth of the work to the task.

## Work modes

Choose the mode based on the task and the deliverable format separately. Combine only the modes the request calls for. If the user asks for a typo fix or another narrow copy edit, don't change the game rules or start a design review.

1. **Frame the problem and form a hypothesis.** Use this when there's a symptom or goal but the cause isn't clear. **Deliver:** a problem statement, a testable hypothesis, a plausible alternative explanation, and a way to tell them apart. Compare what you expected with what you observed. Say which players and situations are involved and what's missing.
2. **Explore ideas.** Use this for new gameplay or ways to improve an existing design. **Deliver:** usually three to five options that lead to different player actions or decisions. For each, name the benefit, the main risk, and a quick way to try it. For an existing system, first establish what stays and what's open to change. Use one [ideation technique](references/ideation-methods.md) if it helps; add another if the options are too similar. You can recommend a favorite and explain why, but don't treat it as the designer's decision.
3. **Design a mechanic.** Use this to turn a direction into concrete rules. **Deliver:** a gameplay moment, the rules, the main trade-off, and the smallest useful prototype or test. Compare alternatives when they materially affect the player experience or the cost of implementation.
4. **Review an existing design.** Use this for a mechanic, document, prototype, or implementation. **Deliver:** what to keep, where and why the design falls short of its intent, what to test, and what to change first. Use the evidence at hand. If the cause of a symptom is unclear, frame a testable hypothesis.
5. **Specify a design.** Use this when the rules need to go to development. **Deliver:** a document the team can implement and test. Cover conditions, actions, states, system responses, player feedback, exceptions, parameters, and acceptance criteria. Include only agreed requirements (including explicitly approved temporary settings); keep all unapproved proposals in a separate working question list outside the spec. Pick a template under [Choose a format](#choose-a-format).

## Game design principles

1. **Start with the player experience.** Identify who you're designing for, in what situation, and what the player should feel or learn. Derive the requirements from that experience rather than a feature list.
2. **Connect rules, behavior, and experience.** Explain what behavior a rule encourages and how that supports the intended experience. Check how it interacts with other rules and whether it makes an unintended strategy attractive.
   **Assess a reward's value by the opportunities it unlocks.** When designing or reviewing an economy, trace the chain: action → reward → use of the reward → a meaningful player goal. If a resource loses its value, before increasing the reward, check whether players need that resource and whether they can use it to reach their goal.
3. **Show the game in action.** Walk through a specific moment: what the player sees, what they want, what they do, how the game responds, and what changes. For a repeatable mechanic, show what makes the next situation different.
   **Let the mechanic grow with the player.** If a recurring mechanic or system is meant to stay engaging over the course of the game, show what makes it engaging on first encounter, once the player knows how to use it, and later in the game. At each stage, say what the player can already do, what changes in the situation, and what new decision or test of mastery it creates. Start with new goals, conditions, and combinations of familiar rules. Add rules only if the intended experience calls for something the existing rules can't deliver. When reviewing the design, try the same strategy in an early and a late situation. If only the numbers or the number of repetitions change, explain whether that changes how the player plays. Don't force progression on one-off mechanics or deliberately consistent rituals.
   **Design randomness around the gameplay situations it creates.** What matters is not just which outcomes a system can produce, but how often players encounter each gameplay-relevant situation. Check whether their frequency and variety support the intended player experience. When reviewing a random mechanic, use the [gameplay situation distribution check](references/design-review-tools.md#gameplay-situation-distribution-check).
4. **Give choices consequences where they matter.** Show what the player knows before deciding, what they risk, and when each option makes sense. If one option almost always wins, ask whether the choice serves a purpose. Don't add decisions for their own sake.
   **Give players a compelling reason to choose differently in different situations.**
   **Remove helplessness, not waiting.** If the player can only wait for a timer, ask what the pause is for. Keep it if it creates the intended tension, gives the player a breather, or leaves the opponent a chance to respond. Otherwise, give the player a way to bring the outcome closer, set up their next move, or do something else useful. In a review, explain what the player can do, what it costs, and when waiting is the better option. Do not trade a timer for mandatory busywork: the action should offer a meaningful choice or reward skill.
   **Let players take the initiative in resolving randomness.** When it supports the intended experience, let the player's own action trigger the determination or reveal of a random outcome. Even when the action doesn't change the odds, it may strengthen the sense of participation, control, and personal responsibility for the result. For example, let players roll a virtual die themselves instead of automatically displaying the outcome. Don't mislead players about how their actions actually affect the odds of success. Test the effect with players rather than taking it for granted.
5. **Make actions and outcomes legible.** Before acting, players need to know what they can do. Afterward, they need to understand what happened and why. Distinguish deliberate uncertainty from confusing controls. Don't rely on color alone or sound alone for critical cues.
   **Show players what they need to make their next decision.** When reviewing a design, ask what information players need to choose between their options. Keep the remaining details available on demand.
   **Check what players expect before they learn the rule.** When designing or reviewing a mechanic, identify what actions and outcomes familiar interface cues and conventions from other games suggest to the target audience. Compare those expectations with how the system actually behaves. If they may be misleading, show the situation to a player unfamiliar with the mechanic and ask what they think will happen if they act, without prompting them. Then compare their prediction with the outcome. If a cue causes the misunderstanding, first test whether changing that cue resolves it without adding instruction.
6. **Let players learn the rule before demanding mastery.** Where it fits, offer a safe first try, independent use, and then a chance to combine the rule with other demands. Distinguish misunderstanding, execution errors, and poor decisions.
7. **Explore the core before adding systems.** See what situations existing actions can create in combination. For anything new, explain the benefit to the player and the cost to the team.
8. **Separate observation from diagnosis.** Distinguish facts, hypotheses, and agreed decisions. For a meaningful symptom, name plausible competing explanations and propose a way to tell them apart. Don't present an unsupported conclusion as a research finding.
9. **Test the biggest risk as cheaply as you can without losing the answer.** Say what to observe and what would change your decision. A diagram might test the logic of a choice, but judging how the controls feel takes a playable prototype. A walkthrough isn't a playtest.
10. **Add only the detail the next step needs.** For a concept, show the experience, an example, and open questions. For implementation, spell out conditions, actions, responses, feedback, exceptions, and acceptance criteria. In design discussions, propose concrete rules and starting values and distinguish what's agreed, recommended, or provisional. In a working spec, record only approved decisions. For a reversible prototype, you can choose a starting value and expose it as a setting. If the assumption changes the experience, say how and don't present it as approved.

Don't insist on a core loop in every game, equally strong choices in every situation, or retention at the expense of the design intent. Use these principles to explain decisions for this game, not to make it fit a template.

### Readiness: Works → Clear → Polished

Check readiness in this order. Each stage depends on the previous ones. Decide what level the current stage of the project calls for.

- **Works.** The mechanic or system does its job. Check in a working build that the player can accomplish the intended task and that the rules produce the expected result in the main scenario and critical edge cases.
- **Clear.** Players understand how the system works and can use it without extensive instruction. Watch someone new to the mechanic: do they spot the opportunity, understand the game's response, and repeat the action without prompting?
   **Test the mechanic as a player would interact with it.** Use only the controls and feedback available to the player. Check whether a player can independently work out what to do, perform the action, and correctly interpret the result. Calling internal system functions can verify that the mechanic works, but cannot establish that it is clear to the player.
   **Test whether players learned the mechanic, not just whether they finished.** Before the playtest, name the action or decision that would show understanding. Record separately whether the player reached the goal and whether they used the target mechanic unaided. Success after a direct prompt from the facilitator, by chance, or by bypassing the mechanic does not show that the player learned it. If the scenario offered no opportunity to use the mechanic, mark it as untested. Do not treat a valid alternative route as a player error. Test an optional technique separately if it is part of the test objective.
- **Polished.** The tuning, feedback, and small details support game feel. Check how pacing, control response, and relevant visual, audio, or haptic cues work together. Does the polish help players feel the action and understand its outcome?

In a review, state the last stage verified and what prevents the next one. If all you have is a spec or a walkthrough, describe the expected behavior and how to test it; don't mark a stage as passed. Test cues players need to understand the rules under **Clear**. Visual polish doesn't replace working, understandable rules.

## Review and validation tools

- **Start with what you know.** Review the available rules, descriptions, and observations. Say what can already be concluded, what's missing, and which assumptions affect the conclusion. Ask only questions that change a significant conclusion or test. If the answer isn't available, explain what you'd recommend under the plausible alternatives.
- **Mechanic walkthrough.** When reviewing a rule, state change, or system interaction, use the [mechanic walkthrough](references/design-review-tools.md#mechanic-walkthrough). Cover a common scenario and meaningful edge cases. If the mechanic is meant to prompt a particular choice or behavior, look for a counterexample: can the player reach the goal without it? A mental walkthrough isn't a playtest. For random outcomes, check the distribution of gameplay situations; if a player action triggers the random result, test perceived control separately.
- **Hypothesis test card.** When framing a problem or choosing the first prototype, use the [hypothesis test card](references/design-review-tools.md#hypothesis-test-card) if the expected behavior or cause hasn't been confirmed. Define the smallest useful test, what you'll observe, and what you'll decide based on the result.

## Choose a format

**Split player scenarios by completed actions.** Each scenario describes one self-contained gameplay action with a specific goal, preconditions, and an observable end result. When completing that action leads to another self-contained action, describe the latter in a separate scenario and link the two. Do not turn individual steps or exceptions within a single action into separate scenarios.

**Split rules by completed actions or system operations.** One rule describes one self-contained action or event: trigger, conditions, outcome, and feedback when applicable. Give each rule a stable ID and descriptive heading. When one operation calls another, link to that rule instead of repeating its logic. For example, generating a board and restoring a saved board after a reload are separate rules; recovery refers to generation only when a new board must actually be created.

**Only approved requirements belong in the spec.** Record facts and decisions approved by the author or authorized design owner. Do not include AI suggestions, alternatives, hypotheses, unconfirmed settings, open questions, references to them, or notes about missing information. Keep undecided items in a separate working list outside the spec; clarify them with the author before handing the affected scope to development. Never fill gaps by guessing. Once approved, add the decision and update the version and change history.

**Keep process commentary out of the spec.** Describe the mechanic, system, or story itself. Remove approval-status asides, missing-data notes, and test-progress commentary. Interface sketches contain only UI elements and labels needed to understand the action or state; process codes and sketch notes must not look like part of the screen. Acceptance criteria describe expected behavior; keep actual test results separately.

**Check the clarity of the text.** Before delivering a new or revised GDD, review meaning, structure, and language using the [clarity and readability guide](references/gdd-documentation.md#document-clarity). Do not change agreed rules during copy editing.

**Make the answer easy to find.** Before calling a GDD or spec ready, check that a colleague can find the relevant decision without knowing its ID or reading the whole document. Follow the [findability check](references/gdd-documentation.md#write-for-search).

- [One-pager](references/one-pager.md): the essence and key facts of the game on one page, for people first.
- [Concept document](references/concept-document.md): the high-level GDD that keeps the idea coherent for people and AI.
- [Game design documentation guide](references/gdd-documentation.md): the structure of a GDD and how to read only the sections and direct links a task needs.
- [Glossary](references/glossary.md): for a new project-specific term or one coined by the user, propose a definition and ask whether to add it. Don't write an entry before approval.
- [Compact feature spec](assets/feature-specification-compact.md): use when the main scenarios, exceptions, and tests fit alongside the rules.
- [Full system spec](assets/system-specification-template.md): use when dependencies and edge cases, requirements coverage, or the test run log need separate sections. Adjust the depth while keeping stories, rules, acceptance criteria, and tests linked.

Follow the format the user names. Don't omit testable conditions or responses just to save space. Replace placeholder IDs with real ones. Don't invent test results.

## Document versions and history

Whenever you make a substantive edit to a working document, update its version and add a change log entry. On request, show the history or compare versions without editing the document. Follow the [document version and history guide](references/document-history.md).

## Teaching examples

Use neutral fictional examples by default. Use real project names or materials only within the author's permission. This skill doesn't authorize publishing or sharing materials.
