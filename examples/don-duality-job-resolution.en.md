# Don Duality: choosing jobs and rolling the die

[Русская версия](don-duality-job-resolution.md)

**At a glance.** The player assigns crew members to jobs, weighs the risk, and rolls the die for each selected job. The outcome determines whether they can cover restaurant upkeep and buy an upgrade.

This teaching example is based on an idea from Don Duality. The turn economy, job generator, and throwing gesture belong to the teaching model only; they do not describe the released game.

## System overview

- **System / ID:** choosing and resolving jobs (DD).
- **Document version:** 0.1.1.
- **Last updated:** 2026-12-23.
- **Author:** not specified.
- **Status and audience:** teaching draft for review; game design, development, QA.
- **Build and settings under test:** [fixed board DD-P-01](#dd-p-01) for the first build, followed by [generator DD-P-06](#dd-p-06). Build tests and playtests have not been run.

## 1. Purpose

The player decides whether to seek a safer income or take a risk to buy an upgrade. Before committing the crew, they should understand what is at stake; after rolling, they should understand why the job succeeded or failed. The gesture gives the player the experience of throwing the die without changing the odds.

**Scope:** one turn, from generating job offers to settling up and releasing crew members. Carrying cash and debt forward, the effect of the upgrade, and other crew sizes are outside the model ([DD-Q-02](#dd-q-02)–[DD-Q-05](#dd-q-05)).

## 2. Player scenarios

<a name="dd-us-01"></a>

### DD-US-01. Choose a job and resolve it

> I want to see the risk before committing my crew and roll the die myself so I know what I'm risking and why the job succeeds or fails.

**Context and preconditions:** the turn starts on [fixed board DD-P-01](#dd-p-01); all crew members are available, and initial resources and costs are defined in [DD-P-02–04](#dd-p-02). In the main scenario, the player picks the big job and receives a test roll of 10.

| Step | Action or event | Conditions | System response | Player feedback |
| --- | --- | --- | --- | --- |
| 1 | The turn starts | New board | The game generates and saves the offers ([DD-R-01](#dd-r-01)) | Crew requirements, payouts, risk, roll ranges, and both costs are visible before assignment |
| 2 | The player assigns three crew members to the big job | Enough crew members are available | Three people are assigned; the one remaining is not enough for a small job ([DD-R-02](#dd-r-02)) | If the player tries to add a small job, the game shows how many people are missing |
| 3 | The player confirms the plan | Assignments are valid | Assignments are locked; the big job waits for a roll ([DD-R-02](#dd-r-02)) | A roll is available for the assigned job |
| 4 | The player pulls back the die and releases it in the tray | The pull meets the minimum distance | The game draws and saves one face and its payout, then starts the animation ([DD-R-03](#dd-r-03), [DD-R-04](#dd-r-04)) | Trajectory and bounces reflect the gesture |
| 5 | The die stops on 10 | The roll is above the big job's failure threshold | The job succeeds; 17 has already been credited ([DD-R-04](#dd-r-04), [DD-R-05](#dd-r-05)) | “Rolled 10. Success: +17” |
| 6 | All selected jobs are resolved | No jobs are waiting for a roll | The game deducts 5 for upkeep, leaving 12 ([DD-R-05](#dd-r-05)) | The player can buy the upgrade for 7 |
| 7 | The player buys the upgrade | There is enough cash | 5 remains; at turn end the offers expire and crew members return ([DD-R-05](#dd-r-05)) | — |

**Branches:**

| Branch | Condition | Response and feedback | Continuation or exit |
| --- | --- | --- | --- |
| 1a | Reload after the board is generated | The same offers are restored ([DD-R-01](#dd-r-01)) | Step 2 |
| 2a | The player tries to assign a big and a small job or assign someone twice | The invalid plan cannot be confirmed; if crew are short, the game shows how many are missing ([DD-R-02](#dd-r-02)) | Step 2 |
| 2b | Both small jobs are selected | Two separate crews of two form a valid plan ([DD-R-02](#dd-r-02)) | Step 3; at step 4, the player chooses the order of the two rolls |
| 3a | Empty plan; the player chooses **Skip jobs** | No rolls; income is 0 ([DD-R-02](#dd-r-02)) | Step 6 |
| 4a | The throw is canceled, the pull is too short, or the die is released outside the tray | The die returns to its starting position; no roll or payout changes ([DD-R-03](#dd-r-03)) | Step 4 |
| 4b | The player uses **Roll die** without a gesture or with the keyboard | The roll starts with the same odds ([DD-R-03](#dd-r-03), [DD-R-04](#dd-r-04)) | Step 5 |
| 4c | Repeated input during the animation | Another roll is unavailable ([DD-R-04](#dd-r-04)) | Step 5 |
| 4d | The game closes before the result is saved | No result or payout; the job still needs a roll ([DD-R-04](#dd-r-04)) | Step 4 after reopening |
| 4e | The game closes after the result is saved | The result is restored without another roll or payout ([DD-R-04](#dd-r-04)) | Step 5 after reopening |
| 5a | The big job rolls 9 | “Rolled 9. Failure: +0”; income is zero ([DD-R-04](#dd-r-04), [DD-R-05](#dd-r-05)) | Step 6 |
| 5b | Another selected job still needs a roll | The player rolls for the next job; outcomes are independent ([DD-R-04](#dd-r-04)) | Step 4 |
| 6a | Income is 0 or less than 7 remains after upkeep | Any upkeep shortfall is recorded as debt; the upgrade is unavailable ([DD-R-05](#dd-r-05)) | Turn ends |
| 7a | The player declines the purchase | Cash is retained; crew members return and the offer expires ([DD-R-05](#dd-r-05)) | Turn ends |

**End state:** on the successful branch with a roll of 10, the player covers upkeep and can buy an upgrade; failure on the big job leaves a debt of 5. Whatever the outcome, all crew members are available again, unselected jobs expire, and the upgrade offer disappears.

**Links:** [DD-R-01](#dd-r-01)–[DD-R-05](#dd-r-05), [acceptance criteria and tests](#dd-tests).

## 3. Rules and states

<a name="dd-r-01"></a>

### DD-R-01. Board generation and reloading

At the start of the turn, the game generates and saves two small job cards and one big job card using [DD-P-01](#dd-p-01) or [DD-P-06](#dd-p-06). Each shows the crew requirement, payout, chance of failure, and roll ranges. Reloading doesn't change the offers.

<a name="dd-r-02"></a>

### DD-R-02. Crew assignments and confirmation

The player can change assignments until they confirm the plan. A crew member can't be assigned twice. If there aren't enough people, the game won't confirm the plan and shows how many are missing. After confirmation, the assignments are locked and the chosen jobs wait for their rolls. With no jobs selected, the player can choose **Skip jobs** and go straight to settling up.

<a name="dd-r-03"></a>

### DD-R-03. Throw input and cancellation

The player holds the die, pulls it back, and releases it inside the tray. The die moves opposite to the pull; how far the player pulls changes the force and the bounces. [DD-P-05](#dd-p-05) defines the minimum pull distance for the first build. Canceling, releasing outside the tray, or pulling less than the minimum returns the die to its starting position without a roll. The **Roll die** control supports keyboard and non-gesture play with the same odds.

<a name="dd-r-04"></a>

### DD-R-04. Roll outcome and recovery

The player chooses the order in which to roll for assigned jobs. For each valid throw, the game draws one uniformly random integer from 1 to 20. Rolls for different jobs are independent. The game saves the result and credits the payout together before playing the animation. Another throw can't start while the animation is playing.

If the game closes before the save, the job still needs a roll. If it closes after the save, the game shows the result without rolling or paying out again.

<a name="dd-r-05"></a>

### DD-R-05. Payout and turn end

When the die stops, the game shows the face, success or failure, and the payout. Once all jobs are resolved, the game deducts upkeep up to the amount of cash on hand ([DD-P-03](#dd-p-03)) and records any shortfall as debt. If enough remains to buy the upgrade ([DD-P-04](#dd-p-04)), the player can buy one upgrade or keep the money. At the end of the turn, unselected jobs and the upgrade offer expire and all crew members return, regardless of the outcome.

**Job and turn states:**

| Initial state | Event | New state |
| --- | --- | --- |
| Offered | Valid plan confirmed | Waiting for roll ([DD-R-02](#dd-r-02)) |
| Waiting for roll | Canceled or invalid gesture | Waiting for roll ([DD-R-03](#dd-r-03)) |
| Waiting for roll | Valid throw and save | Result saved; animation playing ([DD-R-04](#dd-r-04)) |
| Result saved | Animation ends or game state is restored | Job resolved ([DD-R-04](#dd-r-04), [DD-R-05](#dd-r-05)) |
| All selected jobs resolved / jobs skipped | Upkeep and upgrade decision | Turn ended, crew available ([DD-R-05](#dd-r-05)) |

## 4. Settings and math model

The values below retain the baseline teaching scenario from 0.1.0; they are the inputs for the exercise, not approved requirements for the released game.

<a name="dd-p-01"></a>

### DD-P-01. Fixed board for the first build

| Job | Crew needed | Failure rolls on a d20 | Payout on success |
|---|---:|---|---:|
| Small A | 2 | 1–4 (20%) | 5 |
| Small B | 2 | 1–4 (20%) | 5 |
| Big | 3 | 1–9 (45%) | 17 |

This board is used for [DD-R-01](#dd-r-01); see [DD-AC-01](#dd-ac-01) and [DD-AC-04](#dd-ac-04).


| ID | Parameter and effect | Type / units | Value | Status | Constraints / links |
| --- | --- | --- | --- | --- | --- |
| <a name="dd-p-02"></a>DD-P-02 | Initial turn resources | people; currency units | 4 crew members, cash 0, debt 0 | Teaching model | One turn; other cases: [DD-Q-02](#dd-q-02), [DD-Q-03](#dd-q-03), [DD-Q-05](#dd-q-05); [DD-R-02](#dd-r-02) |
| <a name="dd-p-03"></a>DD-P-03 | Restaurant upkeep | currency units | 5 | Teaching model | Paid before purchase; [DD-R-05](#dd-r-05) |
| <a name="dd-p-04"></a>DD-P-04 | Upgrade cost | currency units | 7 | Teaching model | One upgrade, available this turn only; [DD-R-05](#dd-r-05), [DD-Q-04](#dd-q-04) |
| <a name="dd-p-05"></a>DD-P-05 | Minimum pull distance | fraction of die diameter | 0.5 | First build | Below minimum cancels the gesture; [DD-R-03](#dd-r-03) |

<a name="dd-p-06"></a>

### DD-P-06. Board generator

After the first build, enable the generator: take every pair of **distinct small job cards**, pair it with each big job card, and pick uniformly from the combinations that pass the filter. Profiles are listed as **number of failing faces / payout**:

- Small jobs, two crew members: **4/5, 4/5, 3/6, 5/6**. The first two are distinct offers with identical numbers.
- Big jobs, three crew members: **8/16, 9/17, 10/19**.

Discard boards where the two small jobs can pay 12 or more in total. If no combination passes, use the [fixed board](#dd-p-01). If the profiles change, recheck all three properties of the choice: the cutoff at 12 does not guarantee them on its own.

### Calculations

- For a job card with f failing faces and payout N: failure probability f/20; success probability 1 − f/20; expected income N × (1 − f/20). A failure pays 0. The game credits the payout once when saving the result ([DD-R-04](#dd-r-04)).
- For two independent small jobs, the probability of at least one success is 1 − p₁ × p₂, where p₁ and p₂ are the failure probabilities. Expected income is the sum of their expected incomes.
- On the fixed board, both small jobs give a 96% chance to cover upkeep, expected income of 8, and a maximum of 10. The big job gives a 55% chance to cover upkeep and buy the upgrade, expected income of 9.35, and a maximum of 17.
- Enumerating the profiles gives 15 valid combinations out of 18. The calculations confirm that on all 15, small jobs are more reliable for covering upkeep, the big job has higher expected income, and only the big job can earn enough to buy the upgrade. This is a calculation from the model, not an actual build test or playtest.

## 5. Interface and content

| State / rule | What the player needs to understand or do | Feedback and asset |
| --- | --- | --- |
| Board, before assignment ([DD-R-01](#dd-r-01)) | Compare risk and possible income | Two small cards and one big card; crew requirement, payout, failure chance, roll ranges; upkeep and upgrade costs |
| Invalid assignment ([DD-R-02](#dd-r-02)) | Understand why the plan cannot be confirmed | If crew are short, shows how many people are missing |
| Waiting for roll ([DD-R-03](#dd-r-03)) | Roll the die or use alternative input | Die, tray, **Roll die** control; **Skip jobs** is available with an empty plan before rolling |
| Accepted gesture / cancellation ([DD-R-03](#dd-r-03), [DD-R-04](#dd-r-04)) | Distinguish a roll from a canceled gesture | Trajectory and bounces; die returns to its starting position on cancellation |
| Roll result ([DD-R-05](#dd-r-05)) | Understand why the job succeeded or failed | Die face, success/failure, payout |
| Settling up ([DD-R-05](#dd-r-05)) | Buy the upgrade or keep the money | Upgrade availability depends on cash remaining |

## 6. Analytics and telemetry

Telemetry is outside the scope of this teaching example.

## 7. Acceptance criteria and linked tests

<a name="dd-tests"></a>

**Works.** Test rolls 4/5 and 9/10 apply only to fixed board DD-P-01. Generated profiles use the number of failing faces for the specific card. 


| Criterion | Story / step / branch | Given → when → observable outcome | Test case |
| --- | --- | --- | --- |
| <a name="dd-ac-01"></a>DD-AC-01 | [DD-US-01](#dd-us-01): 1, 1a; [DD-R-01](#dd-r-01) | Board generated → reload → same three cards and settings | <a name="dd-tc-01"></a>DD-TC-01: record the offers, reload, and compare |
| <a name="dd-ac-02"></a>DD-AC-02 | [DD-US-01](#dd-us-01): 1; [DD-R-01](#dd-r-01), [DD-P-06](#dd-p-06) | Generator catalog → board selection → no pair of jobs paying 6 and 6; selection only from the 15 valid combinations | <a name="dd-tc-02"></a>DD-TC-02: enumerate all 18 combinations; check the filter and fixed-board fallback with an empty set |
| <a name="dd-ac-03"></a>DD-AC-03 | [DD-US-01](#dd-us-01): 2, 2a, 2b, 3; [DD-R-02](#dd-r-02) | Four available crew members → big-plus-small plan cannot be confirmed, no double assignment; both small crews accepted and locked | <a name="dd-tc-03"></a>DD-TC-03: check both plans, the missing-crew cue, double assignment, and changing assignments before confirmation |
| <a name="dd-ac-04"></a>DD-AC-04 | [DD-US-01](#dd-us-01): 4, 4a, 4b, 5, 5a; [DD-R-03](#dd-r-03), [DD-R-04](#dd-r-04) | Invalid gesture → no roll; same injected test roll with different valid input methods → same outcome | <a name="dd-tc-04"></a>DD-TC-04: cancel, release outside the tray, pull below the minimum; verify that a pull exactly at the minimum is accepted; then on the fixed board inject 4/5 (small) and 9/10 (big), repeating with a short valid throw, strong throw, and keyboard roll |
| <a name="dd-ac-05"></a>DD-AC-05 | [DD-US-01](#dd-us-01): 4, 5, 5a, 5b; [DD-R-04](#dd-r-04), [DD-P-06](#dd-p-06) | Generated card with f failing faces → f fails and pays 0; f+1 succeeds and pays the card's payout | <a name="dd-tc-05"></a>DD-TC-05: check each profile's boundaries; with two small jobs, resolve them in the chosen order and check each separate outcome |
| <a name="dd-ac-06"></a>DD-AC-06 | [DD-US-01](#dd-us-01): 4c, 4d, 4e; [DD-R-04](#dd-r-04) | Repeated input during animation cannot create another roll; closing before the save pays nothing, closing after the save restores the result without a duplicate payout | <a name="dd-tc-06"></a>DD-TC-06: repeat input; interrupt before the save and after the save before animation ends; compare result and cash |
| <a name="dd-ac-07"></a>DD-AC-07 | [DD-US-01](#dd-us-01): 3a, 5a, 6, 6a, 7, 7a; [DD-R-05](#dd-r-05) | Income 0 → debt 5; income 5 → cash 0, no debt; income 10 → cash 5, upgrade unavailable; income 17 → cash 12, purchase leaves 5, declining leaves 12; crew always returns | <a name="dd-tc-07"></a>DD-TC-07: skip jobs, big job 9/10, success on one and both small jobs; check end state, upgrade availability and expired offers |

**Clear.** Reaching the goal alone does not demonstrate that the player understands and can use the mechanic independently.

| Criterion | Story / step | Given → when → observable outcome | Test case |
| --- | --- | --- | --- |
| <a name="dd-ac-08"></a>DD-AC-08 | [DD-US-01](#dd-us-01): 1–3 | New player sees the fixed board → independently explains that two small jobs cover upkeep more reliably but cannot pay for the upgrade; chooses a goal and plan | <a name="dd-tc-08"></a>DD-TC-08: do not assign a “correct” goal; ask what they want to achieve and what risk they are taking; record the choice and explanation separately |
| <a name="dd-ac-09"></a>DD-AC-09 | [DD-US-01](#dd-us-01): 4–5 | Before learning the rule, a new player predicts what a strong throw does → tries a throw without verbal help, explains the outcome using the face and threshold, and distinguishes throwing force from success odds on a subsequent independent attempt | <a name="dd-tc-09"></a>DD-TC-09: ask for a prediction without giving hints, observe input and explanation, check independent repetition. If the prediction is wrong, identify the cue that created that expectation; test whether the cue can be improved before adding more instruction |

**Polished.**

| Criterion | Story / step | Given → when → observable outcome | Test case |
| --- | --- | --- | --- |
| <a name="dd-ac-10"></a>DD-AC-10 | [DD-US-01](#dd-us-01): 4–5, 4b | Short valid and strong throws → noticeably different trajectory, bounces and sound; the die does not snap to another face at the end; effects do not obscure the result; a keyboard roll is equally clear | <a name="dd-tc-10"></a>DD-TC-10: compare two valid gestures and keyboard input; observe the animation and moment the die stops |

## 8. Open questions


| ID | Decision or check needed | What it blocks |
| --- | --- | --- |
| <a name="dd-q-01"></a>DD-Q-01 | Does the build follow the rules? Do players understand what's at stake, and can they feel the difference between a short valid throw and a strong throw? | Confirmation of Works > Clear > Polished |
| <a name="dd-q-02"></a>DD-Q-02 | How do we keep the choice meaningful when the player starts with money? For example, with 7 already in cash, one successful small job covers both upkeep and the upgrade. | Extending the model to turns with cash on hand |
| <a name="dd-q-03"></a>DD-Q-03 | When does debt carry over, how is it repaid, and what happens if the player comes up short again? | Subsequent turns |
| <a name="dd-q-04"></a>DD-Q-04 | What does the upgrade change in later turns, and when does it take effect? | Upgrade effects |
| <a name="dd-q-05"></a>DD-Q-05 | How does the board change with a different number of available crew members? With five, the player can take a big and a small job together. Which offers should compete for crew at that size? | Other crew sizes |

**Readiness:** the one-turn teaching model is specified, including numerical examples and reproducible checks. Actual test runs and playtests remain unverified. Questions about later turns and extending the model are excluded from the working rules.

## 9. Change history

| Version | Date | What changed | Why | Where to look and what to recheck | Status |
| --- | --- | --- | --- | --- | --- |
| 0.1.0 | 2026-12-10 | Recorded the teaching draft as the baseline. Added direct links to rules and gave open questions searchable IDs. No rule or balance value changed. | Find the evidence without reopening the whole document | Rules and open questions | Teaching draft |
| 0.1.1 | 2026-12-23 | Added the system overview, step-by-step scenario and branches, states, settings, interface details, linked acceptance criteria and test cases; clarified the boundary tests for generated cards and the player expectation check. Rules and balance retained. | Align with the current compact template | [DD-US-01](#dd-us-01), [DD-R-01](#dd-r-01)–05, [DD-P-01](#dd-p-01)–06, [DD-AC-01](#dd-ac-01)–10, [DD-TC-01](#dd-tc-01)–10, [DD-Q-01](#dd-q-01)–05 | Teaching draft |
