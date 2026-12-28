# Don Duality: choosing jobs and rolling the die

[Русская версия](don-duality-job-resolution.md)

**At a glance.** The player chooses jobs based on their risks, assigns crew members, and rolls the die for each job. Upon success, the reward is added to the player's currency counter.

This teaching example is based on an idea from Don Duality. The turn economy, job generator, and throwing gesture belong to the teaching model only; they do not describe the released game.

## System overview

- **System / ID:** choosing and resolving jobs (DD).
- **Document version:** 0.1.11.
- **Last updated:** 2026-12-28.
- **Author:** Sergey Himmelreich, Codex.
- **Audience:** game design, development, QA.
- **Settings:** [fixed board DD-P-01](#dd-p-01) for the first build, followed by [generator DD-P-06](#dd-p-06).

## 1. Purpose

The player decides whether to seek a more reliable payout or take a risk for a larger reward. Before committing the crew, they should understand what is at stake; after rolling, they should understand why the job succeeded or failed. The gesture gives the player the experience of throwing the die without changing the odds.

**System scope:** one turn, from generating job offers to receiving rewards and releasing crew members.

## 2. Player scenarios

<a name="dd-us-01"></a>

### DD-US-01. Choosing a job

> I want to compare available jobs, their risks, and possible payouts so I can decide which ones to take.

**Context and preconditions:** a new turn starts. On [fixed board DD-P-01](#dd-p-01), the player has four available crew members. Initial resources are defined in [DD-P-02](#dd-p-02).

| Step | Action or event | Conditions | System response | Player feedback |
| --- | --- | --- | --- | --- |
| 1 | The turn starts | New board | The game generates and saves the offers ([DD-R-01](#dd-r-01)) | Each job's crew requirement, payout, risk, and roll ranges are visible |
| 2 | The player compares available jobs and decides what they want to achieve | The board is ready | The game shows each job's conditions before assignment | The player can compare crew requirements, risks, and potential income |
| 3 | The player chooses a job (the big job in the main scenario) | The job is on the board | The game shows the chosen job and its crew requirements ([DD-R-02](#dd-r-02)) | The required number of crew members is visible: three for the big job |

**Branches:**

| Branch | Condition | Response and feedback | Continuation or exit |
| --- | --- | --- | --- |
| 1a | Reload after the board is generated | The same offers are restored ([DD-R-01](#dd-r-01)) | Step 2 |
| 3a | The player chooses small jobs instead of the big job | The selected jobs' conditions and crew requirements are visible | [DD-US-02](#dd-us-02) to assign crew to the chosen jobs |
| 3b | The player assigns nobody to any job and chooses **Skip jobs** | No rolls; income is 0 ([DD-R-02](#dd-r-02)) | [DD-US-04](#dd-us-04), step 2 |

**End state:** the player has chosen one or more jobs to assign crew to. Continue with [DD-US-02](#dd-us-02). If the player skips jobs, end the turn with [DD-US-04](#dd-us-04), step 2.

<a name="dd-us-02"></a>

### DD-US-02. Assigning crew members

> I want to choose who goes on a job and adjust the crew before confirming the plan if necessary.

**Context and preconditions:** the player has chosen a job ([DD-US-01](#dd-us-01)) and can change crew assignments. On the fixed board, four members are available and the big job requires three.

| Step | Action or event | Conditions | System response | Player feedback |
| --- | --- | --- | --- | --- |
| 1 | The player starts assigning crew to the selected job | Crew assignments can be changed | The game opens the Crew assignment interface ([DD-R-02](#dd-r-02)) | The selected job's crew slots are on the left; available crew members are on the right |
| 2 | The player clicks an available crew member on the right | The crew has a vacant slot | The game places the member in a vacant slot on the left and removes them from the list on the right | The crew and the assigned and available member counts update |
| 3 | The player repeats the selection until the crew is complete | The big job requires three | The full crew is assigned. The fourth member remains free | The crew is visibly complete |
| 4 | If needed, the player clicks an assigned member on the left, then selects another from the list on the right | Crew assignments can be changed | The first click empties the slot and returns the member to the available list. The second follows step 2 | The same screen first shows the empty slot and both available members, then the new crew |
| 5 | The player confirms the plan | Every selected job has a complete crew and no one is assigned more than once | The game locks the crews; assigned jobs wait for rolls ([DD-R-02](#dd-r-02)) | Rolls are available for the assigned jobs |

**Branches:**

| Branch | Condition | Response and feedback | Continuation or exit |
| --- | --- | --- | --- |
| 2a | The crew member is already assigned to a job | Double assignment is prohibited. Assigned members are absent from the available list and visible in the crew of the corresponding job | Step 2 |
| 2b | The crew is already complete | Clicking an available member does not change the crew. To replace a member, first empty a slot | Step 4 |
| 3a | The player tries to confirm a plan with an incomplete crew | The Confirm plan button is disabled. The number of members still to assign is shown | Step 2 |
| 3b | The player wants to assign crew to another job | The player selects a job from the board and allocates the remaining crew. When both small jobs are selected, two separate crews of two form a valid plan | [DD-US-01](#dd-us-01), step 3; then step 1 of this scenario |
| 3c | The player tries to assign a big and a small job with four crew members | The plan cannot be confirmed; the game shows that one crew member is missing ([DD-R-02](#dd-r-02)) | The player changes the selected jobs or assignments |
| 4a | The player removes all crew members from a job | They become available for assignment again; the job is removed from the plan | [DD-US-01](#dd-us-01), step 2, or **Skip jobs** with an empty plan (branch 3b of DD-US-01) |

**End state:** every selected job has a crew of the required size. Once the plan is confirmed, crew assignments are locked. Continue with [DD-US-03](#dd-us-03).

<a name="dd-us-03"></a>

### DD-US-03. Rolling the dice

> I want to roll the die myself to resolve the assigned job.

**Context and preconditions:** the plan is confirmed ([DD-US-02](#dd-us-02)). At least one assigned job is waiting for a roll. In the main scenario, the player rolls for the big job.

| Step | Action or event | Conditions | System response | Player feedback |
| --- | --- | --- | --- | --- |
| 1 | The player selects a job to roll for | A job is waiting for a roll | The game enables roll input for that job ([DD-R-04](#dd-r-04)) | The failure threshold, roll ranges, and potential payout are visible |
| 2 | The player holds the die, pulls it back, and releases it in the tray | The pull meets the minimum distance | The game draws one face, saves the outcome and credit, and starts the animation ([DD-R-03](#dd-r-03), [DD-R-04](#dd-r-04)) | Trajectory and bounces reflect the gesture |
| 3 | The die stops | The outcome is saved | The game finishes the animation and displays the face | The player sees the roll result |

**Branches:**

| Branch | Condition | Response and feedback | Continuation or exit |
| --- | --- | --- | --- |
| 2a | The player cancels, pulls too little, or releases outside the tray | The die returns to its starting position; the outcome and income do not change ([DD-R-03](#dd-r-03)) | Step 2 |
| 2b | The player chooses **Roll die** without a gesture or via the keyboard | The roll starts with the same odds ([DD-R-03](#dd-r-03), [DD-R-04](#dd-r-04)) | Step 3 |
| 2c | The game closes before the outcome is saved | There is no outcome or payout; the job still needs a roll ([DD-R-04](#dd-r-04)) | Step 2 after reopening |
| 3a | Repeated input during the animation | Another roll is unavailable ([DD-R-04](#dd-r-04)) | Step 3 |
| 3b | The game closes after the outcome is saved | The game restores the result without rolling or paying out again ([DD-R-04](#dd-r-04)) | [DD-US-04](#dd-us-04), step 1 after reopening |

**End state:** the selected job's outcome has been determined and saved together with its payout. The roll is complete. Continue with [DD-US-04](#dd-us-04).

<a name="dd-us-04"></a>

### DD-US-04. Receiving the outcome and reward

> I want to see whether the job succeeded, how much currency I received, and how much currency I now have.

**Context and preconditions:** the player has completed a roll for a job ([DD-US-03](#dd-us-03)). The outcome and payout have already been saved. In the main scenario, the big job receives a test roll of 10 and the initial currency counter is 0. If the player skipped the jobs, start at step 2.

| Step | Action or event | Conditions | System response | Player feedback |
| --- | --- | --- | --- | --- |
| 1 | The player receives the job result | The roll outcome is saved | The game shows the result and the credited reward specified by the card ([DD-R-04](#dd-r-04), [DD-R-05](#dd-r-05)) | With a roll of 10 on the big job: “Rolled 10. Success: +17”; the currency counter shows 17 |
| 2 | All assigned jobs are resolved | No jobs are waiting for rolls, or the player skipped jobs | The turn ends. Unselected jobs expire and crew members return. The currency counter retains its current value ([DD-R-05](#dd-r-05)) | The current currency counter and available crew members are visible |

**Branches:**

| Branch | Condition | Response and feedback | Continuation or exit |
| --- | --- | --- | --- |
| 1a | The big job rolls 9 | “Rolled 9. Failure: +0.” The currency counter does not change ([DD-R-04](#dd-r-04), [DD-R-05](#dd-r-05)) | Step 2 if no jobs remain without a roll; otherwise branch 1b |
| 1b | An assigned job still needs a roll | The player chooses the next job. Outcomes are independent ([DD-R-04](#dd-r-04)) | [DD-US-03](#dd-us-03), step 1 |
| 2a | The player skipped the jobs | No rewards; the currency counter does not change ([DD-R-02](#dd-r-02)) | Turn ends |

**End state:** results for all selected jobs have been shown. The total rewards have been added to the currency counter. All crew members are available, and unselected jobs expire.

## 3. Rules and states

<a name="dd-r-01"></a>

### DD-R-01. Board generation and reloading

At the start of the turn, the game determines the total number of crew members G, then generates and saves the board using [DD-P-01](#dd-p-01) or [DD-P-06](#dd-p-06). Each job's required crew size k must satisfy 1 ≤ k < G: there are enough people for the job and at least one remains outside that job's crew, allowing the player to choose its members. With four crew members, the board contains two small job cards and one big job card. If there are no eligible cards for part of the board, those offers are omitted ([DD-P-06](#dd-p-06)). Each shows the crew requirement, payout, chance of failure, and roll ranges. Reloading doesn't change the offers.

<a name="dd-r-02"></a>

### DD-R-02. Crew assignments and confirmation

The player chooses specific available crew members for each job in the Crew assignment interface. The selected job's crew slots are on the left and the list of available crew members is on the right. Clicking an available member on the right places them in a vacant slot on the left and removes them from the list. If all slots are occupied, the click does not change the crew. Before confirmation, clicking an assigned member on the left empties their slot and returns them to the list on the right. The player can click another available member to fill the slot. These changes take place in the same interface; counts and lists update after each action. Upon confirmation, the assigned number must equal that job's crew requirement; assigning more is not allowed. Removing all crew members from a job removes it from the plan. No member can be assigned twice. The generator restriction in [DD-R-01](#dd-r-01) applies to each offer individually; the total assigned across multiple jobs may equal the total number of crew members.

If a selected job lacks a full crew or the overall plan requires more people than are available, the Confirm plan button is disabled. The game shows how many members still need to be assigned; if no crew members are available, it shows the shortfall.

Once the plan is confirmed, its crews are locked. Assigned jobs wait for rolls. With nobody assigned to any job, the player can choose **Skip jobs** and end the turn without earning rewards.

<a name="dd-r-03"></a>

### DD-R-03. Throw input and cancellation

The player holds the die, pulls it back, and releases it inside the tray. The die moves opposite to the pull; how far the player pulls changes the force and the bounces. [DD-P-05](#dd-p-05) defines the minimum pull distance for the first build. Canceling, releasing outside the tray, or pulling less than the minimum returns the die to its starting position without a roll. The **Roll die** control supports keyboard and non-gesture play with the same odds.

<a name="dd-r-04"></a>

### DD-R-04. Roll outcome and recovery

The player chooses the order in which to roll for assigned jobs. For each valid throw, the game draws one uniformly random integer from 1 to 20. Rolls for different jobs are independent. The game saves the outcome and the update to the currency counter together before playing the animation. On success, the counter increases by the reward shown on the card; on failure, it remains unchanged. Another throw can't start while the animation is playing.

If the game closes before the save, the job still needs a roll. If it closes after the save, the game shows the result without rolling or paying out again.

<a name="dd-r-05"></a>

### DD-R-05. Reward and turn end

When the die stops, the game shows the face, success or failure, the amount credited, and the current value of the currency counter. The reward is credited once when the outcome is saved ([DD-R-04](#dd-r-04)); displaying the same result again does not change the counter.

When all assigned jobs are resolved or the player skips jobs, the turn ends. Unselected offers expire and all crew members return, regardless of the outcome. The currency counter retains its current value.

**Job and turn states:**

| Initial state | Event | New state |
| --- | --- | --- |
| Offered | Valid plan confirmed | Waiting for roll ([DD-R-02](#dd-r-02)) |
| Waiting for roll | Canceled or invalid gesture | Waiting for roll ([DD-R-03](#dd-r-03)) |
| Waiting for roll | Valid throw and save | Result saved; animation playing ([DD-R-04](#dd-r-04)) |
| Result saved | Animation ends or game state is restored | Job resolved ([DD-R-04](#dd-r-04), [DD-R-05](#dd-r-05)) |
| All selected jobs resolved / jobs skipped | Turn ends | Turn ended, crew available, currency counter retained ([DD-R-05](#dd-r-05)) |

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
| <a name="dd-p-02"></a>DD-P-02 | Initial resources for the teaching turn | people; currency units | 4 crew members, currency counter 0 | Teaching model | Initial test state; [DD-R-02](#dd-r-02), [DD-R-04](#dd-r-04) |
| <a name="dd-p-05"></a>DD-P-05 | Minimum pull distance | fraction of die diameter | 0.5 | First build | Below minimum cancels the gesture; [DD-R-03](#dd-r-03) |

<a name="dd-p-06"></a>

### DD-P-06. Board generator

After the first build, use the board generator:

- Determine total crew size G and exclude cards requiring G or more crew members ([DD-R-01](#dd-r-01)).
- Enumerate pairs of **distinct eligible small job cards** and combine each pair with each eligible big job card, if any exist. If no card remains for a job type, omit offers of that type from the board.
- Exclude boards where two small jobs can pay 12 or more in total.
- Select one eligible combination uniformly.

Profiles are listed as **number of failing faces / payout**:

- Small jobs, two crew members: **4/5, 4/5, 3/6, 5/6**. The first two are distinct offers with identical numbers.
- Big jobs, three crew members: **8/16, 9/17, 10/19**.

If no eligible combination remains, use the [fixed board](#dd-p-01) and omit cards failing the same crew-size filter. If no offers remain, the player can skip jobs. If the profiles change, recheck the properties of the choice: the cutoff at 12 does not guarantee them on its own.

### Reward math model

- Currency counter: Cnew = Ccurrent + R, where Ccurrent is the value before the reward and R is the reward for the job (N on success, 0 on failure). With several jobs, the final value equals the initial value plus the sum of rewards for all resolved jobs.
- For a job card with f failing faces and payout N: failure probability f/20; success probability 1 − f/20; expected income N × (1 − f/20). A failure pays 0. The game credits the payout once when saving the result ([DD-R-04](#dd-r-04)).
- For two independent small jobs, the probability of at least one success is 1 − p₁ × p₂, where p₁ and p₂ are the failure probabilities. Expected income is the sum of their expected incomes.
- On the fixed board, choosing both small jobs gives a 96% chance of receiving at least one reward, expected income of 8, and a maximum of 10. The big job has a 55% chance of receiving a reward, expected income of 9.35, and a maximum of 17.
- With four crew members, enumerating the profiles gives 15 valid combinations out of 18. In all 15, choosing both small jobs gives a better chance of receiving at least one reward; the big job offers higher expected and maximum income.

## 5. Interface and content

| State / rule | What the player needs to understand or do | Feedback and asset |
| --- | --- | --- |
| Board, before assignment ([DD-R-01](#dd-r-01)) | Compare risk and possible income | Eligible job cards; crew requirement, payout, failure chance, roll ranges; currency counter |
| Crew selection ([DD-US-02](#dd-us-02), [DD-R-02](#dd-r-02)) | Select and replace specific crew members if needed | Left: selected job's crew slots and assigned count; right: available crew member list and count; clicking a member moves them between the list and a slot; confirmation button availability updates |
| Invalid assignment ([DD-R-02](#dd-r-02)) | Understand why the plan cannot be confirmed | If crew are short, shows how many people are missing |
| Waiting for roll ([DD-R-03](#dd-r-03)) | Roll the die or use alternative input | Die, tray, **Roll die** control; **Skip jobs** is available with an empty plan before rolling |
| Accepted gesture / cancellation ([DD-R-03](#dd-r-03), [DD-R-04](#dd-r-04)) | Distinguish a roll from a canceled gesture | Trajectory and bounces; die returns to its starting position on cancellation |
| Roll result ([DD-R-05](#dd-r-05)) | Understand why the job succeeded or failed | Die face, success/failure, payout |
| Receiving rewards ([DD-R-04](#dd-r-04), [DD-R-05](#dd-r-05)) | Understand how much currency was credited and the resulting total | Reward amount, updated currency counter |

### Choosing a job ([DD-US-01](#dd-us-01))

**Job board.** The player compares required crew, risks, and possible rewards.

![Board with two small jobs and one big job](assets/ui/job-board.en.svg)

**Board with no available jobs.** If no offers pass the generator filter, the player can skip jobs.

![Board with no available jobs](assets/ui/job-board-empty.en.svg)

### Assigning crew members ([DD-US-02](#dd-us-02))

**Selecting the crew.** The player selects three of four free crew members for the big job. The required and assigned numbers are visible.

![Initial crew assignment state](assets/ui/crew-initial.en.svg)

**Changing the crew.** A, B and C are assigned; D is available. The player clicks C in the third slot. The slot becomes vacant, C appears in the list on the right, and confirmation is disabled. Both C and D are now available for assignment.

![Crew assignment after emptying a slot](assets/ui/crew-selection.en.svg)

The player clicks D on the right. D fills the vacant slot, C remains available. The crew is complete and confirmation is enabled.

![Crew assignment after filling the vacant slot](assets/ui/crew-replaced.en.svg)

**Incomplete crew.** Two of the three slots in the selected big job are occupied, and no crew members are available on the right. One more member is needed. Plan confirmation is unavailable.

![Incomplete crew and missing-member cue](assets/ui/crew-incomplete.en.svg)

### Rolling the dice ([DD-US-03](#dd-us-03))

**Choosing the order.** If two small jobs are assigned, the player chooses which job to roll for first. Once the first job is resolved, the second is still available for a roll.

![Choosing the roll order for two small jobs](assets/ui/roll-order.en.svg)

**Rolling the die.** The die is in the tray before the roll; an accepted gesture makes it move and prevents another roll. Canceling the gesture returns it to the initial position shown on the left.

![Die before the roll and during the animation](assets/ui/dice-roll.en.svg)

### Receiving the outcome and reward ([DD-US-04](#dd-us-04))

**Job result.** Small A has succeeded, so the currency counter is 5. The same result window for Small B shows the outcome and the reward: on a roll of 5 the player gains 5 and the counter becomes 10; on a roll of 4 the reward is zero and the counter remains 5.

![Two states of the same job result window: success and failure](assets/ui/job-result.en.svg)

## 6. Acceptance criteria and linked tests

<a name="dd-tests"></a>

**Works.** Test rolls 4/5 and 9/10 apply only to fixed board DD-P-01. Generated profiles use the number of failing faces for the specific card. 


| Criterion | Story / step / branch | Given → when → observable outcome | Test case |
| --- | --- | --- | --- |
| <a name="dd-ac-01"></a>DD-AC-01 | [DD-US-01](#dd-us-01): 1, 1a; [DD-R-01](#dd-r-01) | Board generated → reload → same three cards and settings | <a name="dd-tc-01"></a>DD-TC-01: record the offers, reload, and compare |
| <a name="dd-ac-02"></a>DD-AC-02 | [DD-US-01](#dd-us-01): 1; [DD-R-01](#dd-r-01), [DD-P-06](#dd-p-06) | 4 crew members → board selected only from the 15 valid combinations; no pair yielding payouts of 6 and 6. For any G, no offer requires G or more crew members | <a name="dd-tc-02"></a>DD-TC-02: enumerate 18 combinations at G=4; at G=3 verify no big card and available small cards; at G≤2 verify no offers from the current catalog; verify fallback with the same crew-size filter |
| <a name="dd-ac-03"></a>DD-AC-03 | [DD-US-02](#dd-us-02): 2a, 3b, 3c, 5; [DD-R-02](#dd-r-02) | Four available crew members → big-plus-small plan cannot be confirmed, no double assignment; both small crews accepted and locked | <a name="dd-tc-03"></a>DD-TC-03: check both plans, the missing-crew cue, double assignment, and changing assignments before confirmation |
| <a name="dd-ac-04"></a>DD-AC-04 | [DD-US-03](#dd-us-03): 2, 2a, 2b, 3; [DD-US-04](#dd-us-04): 1, 1a; [DD-R-03](#dd-r-03), [DD-R-04](#dd-r-04) | Invalid gesture → no roll; same injected test roll with different valid input methods → same outcome | <a name="dd-tc-04"></a>DD-TC-04: cancel, release outside the tray, pull below the minimum; verify that a pull exactly at the minimum is accepted; then on the fixed board inject 4/5 (small) and 9/10 (big), repeating with a short valid throw, strong throw, and keyboard roll |
| <a name="dd-ac-05"></a>DD-AC-05 | [DD-US-03](#dd-us-03): 1–3; [DD-US-04](#dd-us-04): 1, 1a, 1b; [DD-R-04](#dd-r-04), [DD-P-06](#dd-p-06) | Generated card with f failing faces → f fails and pays 0; f+1 succeeds and pays the card's payout | <a name="dd-tc-05"></a>DD-TC-05: check each profile's boundaries; with two small jobs, resolve them in the chosen order and check each separate outcome |
| <a name="dd-ac-06"></a>DD-AC-06 | [DD-US-03](#dd-us-03): 2c, 3a, 3b; [DD-R-04](#dd-r-04) | Repeated input during animation cannot create another roll; closing before the save does not alter the currency counter; closing after the save restores the outcome without a duplicate credit | <a name="dd-tc-06"></a>DD-TC-06: repeat input; interrupt before the save and after the save before animation ends; compare outcome and currency counter |
| <a name="dd-ac-07"></a>DD-AC-07 | [DD-US-01](#dd-us-01): 3b; [DD-US-04](#dd-us-04): 1, 1a, 1b, 2, 2a; [DD-R-04](#dd-r-04), [DD-R-05](#dd-r-05) | The currency counter increases by the sum of rewards: starting at 0, the final value is 0, 5, 10, or 17 depending on the outcomes. For any initial value C, the final counter is C plus the sum of rewards. Skipping jobs does not change the counter. At turn end all crew members are available | <a name="dd-tc-07"></a>DD-TC-07: check skipped jobs, big job rolls 9 and 10, success on one and both small jobs; repeat rewards with a nonzero starting counter; compare the currency counter and end state of the crew |
| <a name="dd-ac-11"></a>DD-AC-11 | [DD-US-02](#dd-us-02): 1–5, 2a, 2b, 3a, 3c, 4a; [DD-R-02](#dd-r-02) | On the same screen, clicking available and assigned members respectively fills and empties slots; lists and counts update. The player can select any three of four available members, replace one or remove all. At 2 of 3, confirmation is disabled whether or not a member is available. Excess or duplicate assignments are impossible; confirmation locks the crew | <a name="dd-tc-11"></a>DD-TC-11: assign A, B, C; click C on the left and check 2 of 3, C and D available, confirmation disabled; click D on the right and check 3 of 3, C available, confirmation enabled. Check that the screen and control positions stay the same. Check excess and duplicate assignment rejection. Select both a small and a big job, fill the small job and two slots of the big job: none available, confirmation disabled, one member missing. Remove all, check availability; assign and confirm the crew again |

**Clear.** Reaching the goal alone does not demonstrate that the player understands and can use the mechanic independently.

| Criterion | Story / step | Given → when → observable outcome | Test case |
| --- | --- | --- | --- |
| <a name="dd-ac-08"></a>DD-AC-08 | [DD-US-01](#dd-us-01): 1–3, 3a | A new player sees the fixed board → independently explains that two small jobs offer a better chance of receiving at least one reward, while the big job can yield a larger reward; chooses a goal and jobs | <a name="dd-tc-08"></a>DD-TC-08: do not assign a “correct” goal; ask what the player wants to achieve and what risk they are taking; record the choice and explanation separately |
| <a name="dd-ac-09"></a>DD-AC-09 | [DD-US-03](#dd-us-03): 1–3; [DD-US-04](#dd-us-04): 1 | Before learning the rule, a new player predicts what a strong throw does → tries a throw without verbal help, explains the outcome using the face and threshold, and distinguishes throwing force from success odds on a subsequent independent attempt | <a name="dd-tc-09"></a>DD-TC-09: ask for a prediction without giving hints, observe input and explanation, check independent repetition. If the prediction is wrong, identify the cue that created that expectation; test whether the cue can be improved before adding more instruction |
| <a name="dd-ac-12"></a>DD-AC-12 | [DD-US-02](#dd-us-02): 1–5 | A new player chooses three of four specific crew members, replaces one in the same interface, and explains who is available and who is assigned, without hints | <a name="dd-tc-12"></a>DD-TC-12: ask a player to assemble and change the crew; observe actions and explanations without prompts |

**Polished.**

| Criterion | Story / step | Given → when → observable outcome | Test case |
| --- | --- | --- | --- |
| <a name="dd-ac-10"></a>DD-AC-10 | [DD-US-03](#dd-us-03): 2, 2b, 3; [DD-US-04](#dd-us-04): 1 | Short valid and strong throws → noticeably different trajectory, bounces and sound; the die does not snap to another face at the end; effects do not obscure the result; a keyboard roll is equally clear | <a name="dd-tc-10"></a>DD-TC-10: compare two valid gestures and keyboard input; observe the animation and moment the die stops |

## 7. Change history

| Version | Date | What changed | Why | Where to look and what to recheck |
| --- | --- | --- | --- | --- |
| 0.1.0 | 2026-12-10 | Recorded the first version of the teaching system and added direct links to rules. | Find the evidence without reopening the whole document | Rules |
| 0.1.1 | 2026-12-23 | Added the system overview, step-by-step scenario and branches, states, settings, interface details, linked acceptance criteria and test cases; clarified the boundary tests for generated cards and the player expectation check. Rules and balance retained. | Align with the current compact template | [DD-US-01](#dd-us-01), [DD-R-01](#dd-r-01)–05, [DD-P-01](#dd-p-01)–06, [DD-AC-01](#dd-ac-01)–10, [DD-TC-01](#dd-tc-01)–10 |
| 0.1.2 | 2026-12-28 | Editorial revision of the teaching example: clearer wording, explicit actors and system responses, clarification of a main-scenario branch. Rules, settings and tests unchanged. | Clarify wording | Scenario, rules, math model, interface |
| 0.1.3 | 2026-12-28 | Added the scenario for selecting specific crew members, a per-job crew-size restriction in the generator, linked feedback and tests. Existing numerical settings retained. | Let the player choose who goes on a job | [DD-US-02](#dd-us-02), [DD-R-01](#dd-r-01), [DD-R-02](#dd-r-02), [DD-P-06](#dd-p-06), [DD-AC-02](#dd-ac-02), [DD-AC-11](#dd-ac-11)–12 |
| 0.1.4 | 2026-12-28 | Split the end-to-end player flow into four separate scenarios: choosing a job, assigning crew, rolling the dice, receiving the outcome and reward. Updated acceptance criteria references; rules and balance unchanged. | Separate actions by player goal | [DD-US-01](#dd-us-01)–[DD-US-04](#dd-us-04), [acceptance criteria](#dd-tests) |
| 0.1.5 | 2026-12-28 | Added an SVG interface sketch for crew assignment and replacement. Rules, scenarios and math model retained. | Illustrate the crew's state before and after the action | [DD-US-02](#dd-us-02), section 5, [DD-R-02](#dd-r-02) |
| 0.1.6 | 2026-12-28 | Refined the document and SVG layout. Rules, scenarios, settings and tests retained. | Improve specification readability | Section 5, change history |
| 0.1.7 | 2026-12-28 | Added interface sketches for all four player scenarios and their meaningful states. | Make the game system easier to understand | Section 5, [DD-US-01](#dd-us-01)–[DD-US-04](#dd-us-04) |
| 0.1.8 | 2026-12-28 | Narrowed the system scope to job rewards and updating the currency counter. Updated the relevant scenario, rules, math model, criteria, and sketches. | Separate distinct game systems | [DD-US-04](#dd-us-04), [DD-R-04](#dd-r-04), [DD-R-05](#dd-r-05), sections 4–6 |
| 0.1.9 | 2026-12-28 | Refined the incomplete-crew sketch to show the selected job and list of available crew members. | Make crew assignment clearer | Section 5, [DD-US-02](#dd-us-02) |
| 0.1.10 | 2026-12-28 | Specified assignment and replacement using the same crew interface; illustrated the vacant and filled slot states and updated acceptance criteria. | One crew assignment interface | [DD-US-02](#dd-us-02), [DD-R-02](#dd-r-02), section 5, [DD-AC-11](#dd-ac-11)–12 |
| 0.1.11 | 2026-12-28 | Consolidated the success and failure states of a single job result window; moved explanatory captions outside the roll-order and die-roll panels. | Show only player-visible information in the interface | Section 5 |
