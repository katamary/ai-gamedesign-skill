# Don Duality: choosing jobs and rolling the die

[Русская версия](don-duality-job-resolution.md)

**At a glance.** Each turn, the player chooses one job based on its risk, assigns and confirms its crew, then rolls the die and receives the result. Upon success, the reward is added to the player's currency counter.

This teaching example is based on an idea from Don Duality. The turn economy, job generator, and throwing gesture belong to the teaching model only; they do not describe the released game.

## System overview

- **System / ID:** choosing and resolving jobs (DD).
- **Document version:** 0.1.16.
- **Last updated:** 2026-12-29.
- **Author:** Sergey Himmelreich, Codex.
- **Audience:** game design, development, QA.
- **Settings:** [fixed board DD-P-01](#dd-p-01) for the first build, followed by [generator DD-P-06](#dd-p-06).

## 1. Purpose

The player decides whether to seek a more reliable payout or take a risk for a larger reward. Before committing the crew, they should understand what is at stake; after rolling, they should understand why the job succeeded or failed. The gesture gives the player the experience of throwing the die without changing the odds.

**System scope:** one turn, from entering the job selection system to returning to the main game screen. At most one job can be completed per turn. The next turn starts separately.

On entry, the player has a pool of available crew members and a current currency balance. The system uses the size of the crew pool to determine eligible jobs. Currency does not affect job generation; on success, the reward is added to the current balance.

## 2. Player scenarios

<a name="dd-us-01"></a>

### DD-US-01. Choosing a job

> I want to compare available jobs, their risks, and possible payouts so I can choose one job.

**Context and preconditions:** the player enters the job selection system with their current resources. The main test scenario uses [fixed board DD-P-01](#dd-p-01) and [DD-P-02](#dd-p-02) test data.

| Step | Action or event | Conditions | System response | Player feedback |
| --- | --- | --- | --- | --- |
| 1 | The player enters the job selection system | A new turn has started | The game generates and saves the offers ([DD-R-01](#dd-r-01)) | Each job's crew requirement, payout, risk, and roll ranges are visible |
| 2 | The player compares available jobs and decides what they want to achieve | The board is ready | The game shows each job's conditions before assignment | The player can compare crew requirements, risks, and potential income |
| 3 | The player chooses a job (the big job in the main scenario) | The job is on the board | The game immediately opens crew assignment for the selected job ([DD-R-02](#dd-r-02)) | The required number of crew members is visible: three for the big job |

**Branches:**

| Branch | Condition | Response and feedback | Continuation or exit |
| --- | --- | --- | --- |
| 1a | Reload after the board is generated | The same offers are restored ([DD-R-01](#dd-r-01)) | Step 2 |
| 3a | The player chooses one of the small jobs instead of the big job | The selected job's conditions and crew requirement are visible | [DD-US-02](#dd-us-02) |
| 3b | The player clicks **Skip jobs** on the board | The game ends the turn without a roll or reward, releases the crew, and returns to the main game screen ([DD-R-05](#dd-r-05)) | Turn ends |

**End state:** the player has chosen one job to assign crew to. Continue with [DD-US-02](#dd-us-02). If the player skips jobs, the turn ends under [DD-R-05](#dd-r-05) without opening the result scenario.

<a name="dd-us-02"></a>

### DD-US-02. Assigning crew members

> I want to choose who goes on a job and adjust the crew before confirming the crew if necessary.

**Context and preconditions:** the player has chosen a job ([DD-US-01](#dd-us-01)) and can change crew assignments. On the fixed board, four members are available and the big job requires three.

| Step | Action or event | Conditions | System response | Player feedback |
| --- | --- | --- | --- | --- |
| 1 | The player sees crew assignment for the selected job | The selected job is not confirmed | The game displays the Crew assignment interface ([DD-R-02](#dd-r-02)) | The selected job's crew slots are on the left; available crew members are on the right |
| 2 | The player clicks an available crew member on the right | The crew has a vacant slot | The game places the member in a vacant slot on the left and removes them from the list on the right | The crew and the assigned and available member counts update |
| 3 | The player repeats the selection until the crew is complete | The big job requires three | The full crew is assigned. The fourth member remains free | The crew is visibly complete |
| 4 | If needed, the player clicks an assigned member on the left, then selects another from the list on the right | Crew assignments can be changed | The first click empties the slot and returns the member to the available list. The second follows step 2 | The same screen first shows the empty slot and both available members, then the new crew |
| 5 | The player clicks Confirm crew | The selected job has a complete crew and no one is assigned more than once | The game locks the crew and immediately opens the roll interface for the selected job ([DD-R-02](#dd-r-02)) | The die, risk, and possible payout are visible |

**Branches:**

| Branch | Condition | Response and feedback | Continuation or exit |
| --- | --- | --- | --- |
| 2a | The crew member is already assigned to a job | Double assignment is prohibited. Assigned members are absent from the available list and visible in crew slots | Step 2 |
| 2b | The crew is already complete | Clicking an available member does not change the crew. To replace a member, first empty a slot | Step 4 |
| 3a | The player tries to confirm an incomplete crew | The Confirm crew button is disabled. The number of members still to assign is shown | Step 2 |
| 4a | The player removes the last assigned member | All slots are empty, all members available, confirmation disabled; the interface stays open | Step 2 |
| 4b | The player clicks Back before confirming the crew | The game clears assignments, cancels job selection, and opens the same board | [DD-US-01](#dd-us-01), step 2 |

**End state:** the selected job's crew is confirmed and locked. The roll interface is open for that job. Continue with [DD-US-03](#dd-us-03).

<a name="dd-us-03"></a>

### DD-US-03. Rolling the dice

> I want to roll the die myself to resolve the assigned job.

**Context and preconditions:** the crew is confirmed ([DD-US-02](#dd-us-02)) and the roll interface is open for the selected job. In the main scenario, the player rolls for the big job.

| Step | Action or event | Conditions | System response | Player feedback |
| --- | --- | --- | --- | --- |
| 1 | The player sees the roll interface for the selected job | The crew is confirmed | The game enables roll input ([DD-R-04](#dd-r-04)) | The die, failure threshold, roll ranges, potential payout, and gesture hint are visible |
| 2 | The player holds the die, pulls it back, and releases it in the tray | The pull meets the minimum distance | The game draws one face, saves the outcome and credit, and starts the animation ([DD-R-03](#dd-r-03), [DD-R-04](#dd-r-04)) | While pulling, an arrow shows the intended flight direction; after release, trajectory and bounces reflect the gesture |
| 3 | The die stops | The outcome is saved | The game finishes the animation and displays the face in the same roll interface; it replaces the roll button with View result | The player sees the actual roll; View result is available |

**Branches:**

| Branch | Condition | Response and feedback | Continuation or exit |
| --- | --- | --- | --- |
| 2a | The player cancels (Esc or loss of focus), pulls too little, or releases outside the tray | The die returns to its starting position; the outcome and income do not change ([DD-R-03](#dd-r-03)) | Step 2 |
| 2b | The player chooses **Roll die** without a gesture or via the keyboard | The roll starts with the same odds ([DD-R-03](#dd-r-03), [DD-R-04](#dd-r-04)) | Step 3 |
| 2c | The game closes before the outcome is saved | There is no outcome or payout; the job still needs a roll ([DD-R-04](#dd-r-04)) | Step 2 after reopening |
| 3a | Repeated input during the animation or holding the key until the die stops | Another roll is unavailable; repeated input does not open the result ([DD-R-04](#dd-r-04)) | Step 3 |
| 3b | The game closes after the outcome is saved | The game restores the completed roll interface with the saved face and View result, without rolling or paying out again ([DD-R-04](#dd-r-04)) | [DD-US-04](#dd-us-04), step 1 after reopening |
| 3c | The animation is interrupted after the outcome is saved | The game shows the saved face and View result without another roll or credit ([DD-R-04](#dd-r-04)) | [DD-US-04](#dd-us-04), step 1 |

**End state:** the selected job's outcome has been determined and saved together with its payout. The die has stopped in the roll interface; View result is available. Continue with [DD-US-04](#dd-us-04).

<a name="dd-us-04"></a>

### DD-US-04. Receiving the outcome and reward

> I want to see whether the job succeeded, how much currency I received, and how much currency I now have.

**Context and preconditions:** the die has stopped in the roll interface ([DD-US-03](#dd-us-03)) and View result is available, or the game restored the already opened result window. The outcome and payout have already been saved. In the main scenario, the big job receives a test roll of 11 and the initial currency counter is 0.

| Step | Action or event | Conditions | System response | Player feedback |
| --- | --- | --- | --- | --- |
| 1 | The player clicks View result | The roll is complete and the outcome is saved | The game closes the roll interface, opens the result window, and shows the credited reward ([DD-R-04](#dd-r-04), [DD-R-05](#dd-r-05)) | Success; required 11–20, rolled 11; reward 8, currency counter 8; Continue is available |
| 2 | The player clicks Continue | The result window is open | The game closes the window, ends the turn once, and returns to the main game screen. The current turn's offers expire and crew members return. The currency counter retains its current value ([DD-R-05](#dd-r-05)) | The current currency counter and available crew members are visible |

**Branches:**

| Branch | Condition | Response and feedback | Continuation or exit |
| --- | --- | --- | --- |
| 1a | The big job rolls 10 | Defeat; required 11–20, rolled 10; reward 0. The currency counter does not change ([DD-R-04](#dd-r-04), [DD-R-05](#dd-r-05)) | Step 2 |
| 1b | An already opened result window is restored | The saved result, reward and currency are shown; no second roll or credit | Step 2 |

**End state:** the player has seen the result and clicked Continue. The turn has ended and the main game screen is open. The reward has been added to the currency counter. All crew members are available, and offers from the completed turn expire.

## 3. Rules and states

<a name="dd-r-01"></a>

### DD-R-01. Board generation and reloading

On entry, the game receives the player's current available crew pool and currency balance. G is the number of crew members in that pool at entry. Currency does not affect the board. The game generates and saves the board using [DD-P-01](#dd-p-01) or [DD-P-06](#dd-p-06). Each job's required crew size k must satisfy 1 ≤ k < G: there are enough people for the job and at least one remains outside that job's crew, allowing the player to choose its members. With G ≥ 4, the board contains two small job cards and one big job card; with G = 3 it contains only two small cards; with G ≤ 2 no jobs are offered (for the current catalog). If there are no eligible cards for part of the board, those offers are omitted ([DD-P-06](#dd-p-06)). Each shows the crew requirement, payout, chance of failure, and roll ranges. Reloading doesn't change the offers.

<a name="dd-r-02"></a>

### DD-R-02. Crew assignments and confirmation

The player can confirm and complete at most one job per turn. In this system, crew members are interchangeable: the choice of individual members does not change the job's success odds or reward. The player chooses specific available crew members for that job in the Crew assignment interface. The selected job's crew slots are on the left and the list of available crew members is on the right. Clicking an available member on the right places them in a vacant slot on the left and removes them from the list. If all slots are occupied, the click does not change the crew. Before confirmation, clicking an assigned member on the left empties their slot and returns them to the list on the right. The player can click another available member to fill the slot. These changes take place in the same interface; counts and lists update after each action. Upon confirmation, the assigned number must equal that job's crew requirement; assigning more is not allowed. Removing the last assigned member leaves all slots empty and the assignment interface open. Back is available before confirmation: it clears all assignments, cancels job selection, and returns to the same board. No member can be assigned twice.

If the selected job lacks a full crew, the Confirm crew button is disabled. The game shows how many members still need to be assigned.

Once the crew is confirmed, the game locks it and immediately opens the roll interface for the selected job. No other job can be selected and crew assignment cannot be reopened until the turn ends. The board offers **Skip jobs**: it ends the turn without a roll or reward ([DD-R-05](#dd-r-05)).

<a name="dd-r-03"></a>

### DD-R-03. Throw input and cancellation

Before the roll, the tray shows the hint “Pull the die back and release.” The player holds the die, pulls it back, and releases it inside the tray. While pulling, an arrow shows the intended flight direction, opposite to the pull. The die moves in the direction shown by the arrow; pull distance changes the force and bounces. [DD-P-05](#dd-p-05) defines the minimum pull distance for the first build. Before the roll is accepted, pressing Esc, losing window focus, releasing outside the tray, or pulling less than the minimum returns the die to its starting position without a roll. The **Roll die** control supports keyboard and non-gesture play with the same odds.

<a name="dd-r-04"></a>

### DD-R-04. Roll outcome and recovery

For each valid throw, the game draws one uniformly random integer from 1 to 20. Rolls in different turns are independent. If the drawn number x ≤ f, the job fails; if x > f, the job succeeds, where f is the card's number of failing faces. The game saves the outcome and the update to the currency counter together before playing the animation. On success, the counter increases by the reward shown on the card; on failure, it remains unchanged. Another throw can't start while the animation is playing. If the animation is interrupted after the outcome is saved, the game immediately shows the completed roll with the saved face; no new roll or credit occurs. Until the die stops, the interface does not show the final face, reward, or updated currency value. When the die stops, the final face is visible in the roll interface, the roll control is replaced by View result, and another roll is unavailable. The reward and saved currency value become visible only after a fresh, deliberate press of View result. If the shared currency counter is visible outside the roll window, it shows the pre-credit value until that press, including after reloading.

Every player-initiated transition requires a fresh, deliberate press or gesture. Holding a control, repeated input, or a double click from the preceding action must not activate a control in the new state.

The game saves the turn state after each accepted action: board generation, job selection, adding or removing a crew member, canceling job selection, crew confirmation, saving the roll outcome, opening the result window, and ending the turn. On reopening, restore the latest saved state:

- Board: the same offers, currency counter, and available crew members.
- Crew assignment: selected job, occupied and empty slots, roster, and confirmation availability.
- Crew confirmed, roll outcome not saved: the roll interface for the same job with the die reset to its initial position.
- Outcome saved, result window not yet opened: the completed roll interface, with the saved die face and View result. The animation does not restart; no new roll or reward is credited. If the shared counter is visible, it shows the pre-credit currency balance.
- Result window opened, turn not ended: the result window with the saved roll, payout and currency total. No new credit occurs.
- Turn ended: do not reopen the previous job's result; the crew is available and the currency total is retained. Open the main game screen. Generate a new board only when the player enters the job selection system separately on the next turn.

<a name="dd-r-05"></a>

### DD-R-05. Reward and turn end

After the die stops, the player clicks View result to close the roll interface and open the result window. The transition is saved. Its heading is **Success** or **Defeat**. The window shows the range of rolls required for success and the actual roll; Continue is available. The reward amount and current currency counter appear separately, outside the result window. The reward is credited once when the outcome is saved ([DD-R-04](#dd-r-04)); displaying the same result again does not change the counter.

The result remains open until the player clicks Continue. On clicking it, the game saves the completed turn once, closes the window, and returns to the main game screen. Skipping jobs returns directly to the main game screen without a result window. The next turn starts separately. All offers from the completed turn expire and all crew members return, regardless of the outcome. The currency counter retains its current value.

**Job and turn states:**

| Initial state | Event | New state |
| --- | --- | --- |
| Board | Job selected | Crew assignment open ([DD-R-02](#dd-r-02)) |
| Crew assignment | Add or remove a member | Crew assignment; roster updated |
| Crew assignment | Back | Same board; all crew members available |
| Crew assignment | Full crew confirmed | Waiting for roll; roll interface open ([DD-R-02](#dd-r-02)) |
| Waiting for roll | Canceled or invalid gesture | Waiting for roll ([DD-R-03](#dd-r-03)) |
| Waiting for roll | Valid throw and save | Result saved; animation playing ([DD-R-04](#dd-r-04)) |
| Result saved | Animation ends, is interrupted, or the game state is restored before the result window opens | Completed roll; View result available ([DD-R-04](#dd-r-04)) |
| Completed roll | View result | Result window open ([DD-R-05](#dd-r-05)) |
| Result window | Continue | Turn ended; main game screen, crew available, currency counter retained ([DD-R-05](#dd-r-05)) |
| Board | Skip jobs | Turn ended without reward; main game screen ([DD-R-05](#dd-r-05)) |
| Turn ended; main game screen | Separate entry into the system on the next turn | New board using the current crew pool and settings ([DD-R-01](#dd-r-01)) |

## 4. Settings and math model

The values below are inputs for the teaching model.

<a name="dd-p-01"></a>

### DD-P-01. Fixed board for the first build

| Job | Crew needed | Failure rolls on a d20 | Payout on success |
|---|---:|---|---:|
| Small A | 2 | 1–4 (20%) | 5 |
| Small B | 2 | 1–7 (35%) | 6 |
| Big | 3 | 1–10 (50%) | 8 |

This is a fixed test configuration with G=4; it does not prescribe the player's resources. This board is used for [DD-R-01](#dd-r-01); see [DD-AC-01](#dd-ac-01) and [DD-AC-04](#dd-ac-04).


| ID | Parameter and effect | Type / units | Value | Status | Constraints / links |
| --- | --- | --- | --- | --- | --- |
| <a name="dd-p-02"></a>DD-P-02 | Test input resources | people; currency units | 4 crew members, currency counter 0 | Test data | Initial test state only, not a resource reset rule; [DD-R-02](#dd-r-02), [DD-R-04](#dd-r-04) |
| <a name="dd-p-05"></a>DD-P-05 | Minimum pull distance | fraction of die diameter | 0.5 | First build | Below minimum cancels the gesture; [DD-R-03](#dd-r-03) |

<a name="dd-p-06"></a>

### DD-P-06. Board generator

After the first build, use the board generator:

- Read the available crew pool size G on entry and exclude cards requiring G or more crew members ([DD-R-01](#dd-r-01)).
- Enumerate pairs of **distinct eligible small job cards** and combine each pair with each eligible big job card, if any exist. If no card remains for a job type, omit offers of that type from the board.
- Select one eligible combination uniformly.

**Configurable job profiles.** k is the required crew size (integer, people); f is the failure threshold (integer, d20 faces); N is the reward on success (integer, currency units).

| Job type | k | f | N |
| --- | ---: | ---: | ---: |
| Small | 2 | 2 | 4 |
| Small | 2 | 4 | 5 |
| Small | 2 | 7 | 6 |
| Small | 2 | 9 | 7 |
| Big | 3 | 10 | 8 |
| Big | 3 | 11 | 9 |
| Big | 3 | 12 | 10 |

Settings apply when the next board is generated; previously generated and saved offers do not change.

If no eligible combination remains, use the [fixed board](#dd-p-01) and omit cards failing the same crew-size filter. If no offers remain, the player can skip jobs. If the profiles change, recheck the risk and reward differences between small and big jobs.

### Reward math model

- Currency counter: Cnew = Ccurrent + R, where Ccurrent is the value before the reward and R is the reward for the job (N on success, 0 on failure). Skipping the job gives R = 0.
- For a job card with f failing faces and payout N: failure probability f/20; success probability 1 − f/20; expected income N × (1 − f/20). A failure pays 0. The game credits the payout once when saving the result ([DD-R-04](#dd-r-04)).
- On the fixed board: small A has 80% success chance, reward 5, expected income 4; small B has 65%, reward 6, expected income 3.9; the big job has 50%, reward 8, expected income 4.
- With four crew members, all 18 combinations are eligible. Small jobs have a 55–90% chance of success, payouts of 4–7, and expected income of 3.6–4; big jobs have 40–50%, 8–10, and 4–4.05 respectively. In every combination, a higher payout comes with lower success odds; expected income is close.

## 5. Interface and content

| State / rule | What the player needs to understand or do | Feedback and asset |
| --- | --- | --- |
| Board, before assignment ([DD-R-01](#dd-r-01)) | Compare risk and possible income | Eligible job cards; crew requirement, payout, failure chance, roll ranges; currency counter; **Skip jobs** |
| Crew selection ([DD-US-02](#dd-us-02), [DD-R-02](#dd-r-02)) | Select and replace specific crew members if needed | Left: selected job's crew slots and assigned count; right: available crew member list and count; clicking a member moves them between the list and a slot; confirmation button availability updates; Back cancels selection before confirmation |
| Incomplete crew ([DD-R-02](#dd-r-02)) | Understand how many slots still need to be filled | Number of crew members still to assign; confirmation disabled |
| Waiting for roll ([DD-R-03](#dd-r-03)) | Roll the die or use alternative input | Die, tray, “Pull the die back and release” hint, **Roll die** control |
| Accepted gesture / cancellation ([DD-R-03](#dd-r-03), [DD-R-04](#dd-r-04)) | Distinguish a roll from a canceled gesture | An arrow showing flight direction while pulling; trajectory and bounces after acceptance; die returns to its starting position on cancellation; final face stays hidden until the die stops; reward and currency update stay hidden until View result |
| Completed roll ([DD-US-03](#dd-us-03), [DD-R-04](#dd-r-04)) | See the actual roll and proceed | Final face; View result replaces Roll die |
| Roll result ([DD-R-05](#dd-r-05)) | Understand why the job succeeded or failed | Success or Defeat heading; required success range and actual roll; Continue ends the turn and returns to the main game screen |
| Receiving rewards ([DD-R-04](#dd-r-04), [DD-R-05](#dd-r-05)) | Understand how much currency was credited and the resulting total | Reward amount and updated currency counter outside the result window |

### Choosing a job ([DD-US-01](#dd-us-01))

**Job board.** The player compares required crew, risks, and possible rewards.

![Board with two small jobs and one big job](assets/ui/job-board.en.svg)

**Board with three available crew members.** The two small jobs retain their positions; the big card is absent.

![Board with two small jobs](assets/ui/job-board-small.en.svg)

**Board with no available jobs.** If no offers pass the generator filter, the player can skip jobs.

![Board with no available jobs](assets/ui/job-board-empty.en.svg)

### Assigning crew members ([DD-US-02](#dd-us-02))

**Selecting the crew.** The player selects three of four free crew members for the big job. The required and assigned numbers are visible.

![Initial crew assignment state](assets/ui/crew-initial.en.svg)

**Changing the crew.** A, B and C are assigned; D is available. The player clicks C in the third slot. The slot becomes vacant, C appears in the list on the right, and confirmation is disabled. Both C and D are now available for assignment.

![Crew assignment after emptying a slot](assets/ui/crew-selection.en.svg)

The player clicks D on the right. D fills the vacant slot, C remains available. The crew is complete and confirmation is enabled. Before confirmation, Back returns to the board and releases all assigned members; removing all members leaves the assignment interface open.

![Crew assignment after filling the vacant slot](assets/ui/crew-replaced.en.svg)

### Rolling the dice ([DD-US-03](#dd-us-03))

**Rolling the die.** Confirming the crew immediately opens the roll interface for the selected job. The die is in the tray before the roll; an accepted gesture makes it move and prevents another roll. Canceling the gesture returns it to the initial position shown on the left.

![Die before the roll and during the animation](assets/ui/dice-roll.en.svg)

**Pulling the die back.** The arrow shows the intended flight direction. Canceling the gesture restores the initial state.

![Roll interface while pulling the die back](assets/ui/dice-pull.en.svg)

**Completed roll.** The die stops at the rolled face. View result replaces Roll die. Clicking it closes this interface and opens the result window.

![Roll interface after the die stops](assets/ui/dice-roll-complete.en.svg)

### Receiving the outcome and reward ([DD-US-04](#dd-us-04))

**Job result.** Before rolling for the selected small job B, the currency counter is 5. The result window highlights Success or Defeat, the required range of 8–20, and the actual roll. On a roll of 8 the player gains 6 and the counter becomes 11; on a roll of 7 the reward is zero and the counter remains 5. Continue ends the turn and returns the player to the main game screen.

![Two states of the same job result window: success and failure](assets/ui/job-result.en.svg)

## 6. Acceptance criteria and linked tests

<a name="dd-tests"></a>

**Works.** Test rolls 4/5 (small A), 7/8 (small B), and 10/11 (big) apply to fixed board DD-P-01. Generated profiles use the number of failing faces for the specific card. 


| Criterion | Story / step / branch | Given → when → observable outcome | Test case |
| --- | --- | --- | --- |
| <a name="dd-ac-01"></a>DD-AC-01 | [DD-US-01](#dd-us-01): 1, 1a; [DD-R-01](#dd-r-01) | Board generated → reload → same three cards and settings | <a name="dd-tc-01"></a>DD-TC-01: record the offers, reload, and compare |
| <a name="dd-ac-02"></a>DD-AC-02 | [DD-US-01](#dd-us-01): 1; [DD-R-01](#dd-r-01), [DD-P-06](#dd-p-06) | 4 crew members → board selected from all 18 eligible combinations. For any G, no offer requires G or more crew members. In each of the 18 combinations, higher payout implies lower success probability; expected income spread is at most 0.45 | <a name="dd-tc-02"></a>DD-TC-02: enumerate 18 combinations at G=4 and verify all are eligible, compare risk, payouts and expected income; at G=3 verify exactly two small cards and no big card; at G≤2 verify no offers from the current catalog; verify fallback with the same crew-size filter; at the same G and with the same injected combination choice compare boards at different currency balances; change a profile setting after generation and verify that the current board stays unchanged and the next board uses the changed setting |
| <a name="dd-ac-03"></a>DD-AC-03 | [DD-US-01](#dd-us-01): 3, 3a; [DD-US-02](#dd-us-02): 5; [DD-US-03](#dd-us-03): 1; [DD-R-02](#dd-r-02) | At most one job can be confirmed per turn. Confirming a full crew immediately opens the roll for the selected job; selecting another job and changing the crew are unavailable | <a name="dd-tc-03"></a>DD-TC-03: select Small A, assign the full crew and confirm; verify the immediate transition to the roll for A, no job list or second crew assignment; repeat in a new turn with the big job |
| <a name="dd-ac-04"></a>DD-AC-04 | [DD-US-03](#dd-us-03): 2, 2a, 2b, 3; [DD-US-04](#dd-us-04): 1, 1a; [DD-R-03](#dd-r-03), [DD-R-04](#dd-r-04) | Invalid gesture → no roll; same injected test roll with different valid input methods → same outcome | <a name="dd-tc-04"></a>DD-TC-04: cancel using Esc and loss of focus, release outside the tray, pull below the minimum; verify that a pull exactly at the minimum is accepted; then on the fixed board inject 4/5 (small A), 7/8 (small B), and 10/11 (big), repeating with a short valid throw, strong throw, and keyboard roll; pull equal distances in opposite directions and verify that the arrow and initial flight direction oppose the pull |
| <a name="dd-ac-05"></a>DD-AC-05 | [DD-US-03](#dd-us-03): 1–3; [DD-US-04](#dd-us-04): 1, 1a; [DD-R-04](#dd-r-04), [DD-P-06](#dd-p-06) | Generated card with f failing faces → f fails and pays 0; f+1 succeeds and pays the card's payout | <a name="dd-tc-05"></a>DD-TC-05: check each profile's boundaries; check each job individually in a new turn |
| <a name="dd-ac-06"></a>DD-AC-06 | [DD-US-03](#dd-us-03): 2c, 3a, 3b, 3c; [DD-R-04](#dd-r-04) | Repeated input during animation cannot create another roll; closing before the save does not alter the currency counter; closing after the save restores the outcome without a duplicate credit; during animation the final face is hidden; once stopped, no reroll is available and View result is enabled. Reward and currency update stay hidden until a fresh press of View result; interrupting an accepted animation shows the saved face | <a name="dd-tc-06"></a>DD-TC-06: repeat input; interrupt before the save and after the save before animation ends; check that the final face is visible only after the die stops, View result is enabled, and reward and updated currency are hidden until clicking it; compare the result and currency counter; hold the roll key until the die stops, then release: the result stays closed until a fresh press; separately interrupt the animation after saving without closing the game and verify the saved face and no duplicate credit |
| <a name="dd-ac-07"></a>DD-AC-07 | [DD-US-01](#dd-us-01): 3b; [DD-US-04](#dd-us-04): 1, 1a, 1b, 2; [DD-R-04](#dd-r-04), [DD-R-05](#dd-r-05) | The currency counter increases by the reward for the selected job: on the fixed board starting at 0, the final value is 0, 5, 6, or 8. For any initial value C, the final counter is C + R. Skipping jobs does not change the counter. Clicking View result opens the result window once. The result stays open until Continue; one click ends the turn, returns to the main game screen, and releases all members. The result window contains the outcome heading, required success range, actual roll, and Continue; reward and currency are shown outside it | <a name="dd-tc-07"></a>DD-TC-07: check skipped jobs, big job rolls 10 and 11, success and failure on a small job in separate turns; repeat rewards with a nonzero starting counter; compare the currency counter and end state of the crew; click View result, inspect both result states and verify status, required range, roll, and separate reward/currency display; verify the result stays open until Continue and ends the turn and opens the main game screen after clicking; a double click does not trigger a new action; skipping returns directly to the main game screen without opening a result window |
| <a name="dd-ac-11"></a>DD-AC-11 | [DD-US-02](#dd-us-02): 1–5, 2a, 2b, 3a, 4a, 4b; [DD-R-02](#dd-r-02) | On the same screen, clicking available and assigned members respectively fills and empties slots; lists and counts update. The player can select any three of four available members, replace one or remove all without closing the interface; Back cancels selection and returns to the same board. At 2 of 3, confirmation is disabled. Excess or duplicate assignments are impossible; confirmation locks the crew | <a name="dd-tc-11"></a>DD-TC-11: assign A, B, C; click C on the left and check 2 of 3, C and D available, confirmation disabled; click D on the right and check 3 of 3, C available, confirmation enabled. Check that the screen and control positions stay the same. Check excess and duplicate assignment rejection. Remove all; check the same screen, empty slots, and all members available. Click Back and check the same board; repeat cancellation with a partially filled crew. Select a job, assign and confirm the crew again |
| <a name="dd-ac-13"></a>DD-AC-13 | [DD-US-01](#dd-us-01): 1a; [DD-US-02](#dd-us-02): 1–5, 4b; [DD-US-03](#dd-us-03): 2c, 3b; [DD-US-04](#dd-us-04): 1–2; [DD-R-04](#dd-r-04), [DD-R-05](#dd-r-05) | Reopening restores the latest saved state, preserves offers and crew assignments, cannot repeat rolls or credits, and never reopens a completed turn's result | <a name="dd-tc-13"></a>DD-TC-13: reload separately on the board, empty and partially filled crew, confirmed crew before rolling, saved completed roll before View result, open result window before Continue, and completed turn after Continue; compare state and currency; for a saved roll before View result verify the reward is hidden and the shared counter, if visible, shows the pre-credit value; after a fresh press verify the new balance without duplicate credit; a completed turn restores the main game screen |
| <a name="dd-ac-14"></a>DD-AC-14 | [DD-US-01](#dd-us-01)–[DD-US-04](#dd-us-04); [DD-R-01](#dd-r-01), [DD-R-04](#dd-r-04), [DD-R-05](#dd-r-05), [DD-P-01](#dd-p-01), [DD-P-02](#dd-p-02) | Four separate entries into the system with no external changes to test resources: success on small A → 5; defeat on small B → 5; success on small B → 11; skip → 11. After each turn, the main screen is open, the crew is available, and previous offers have expired | <a name="dd-tc-14"></a>DD-TC-14: start with G=4, C=0 and the fixed board; choose small A, assign crew, inject roll 5, view result and continue; separately enter the next turn with currency 5, choose small B, inject 7 and finish; enter again with currency 5, choose small B, inject 8 and finish; enter again with currency 11 and skip jobs. After every turn check the main screen, currency, available crew, and expiration of previous offers; on every separate entry verify a fresh board without resetting currency |

**Clear.** Reaching the goal alone does not demonstrate that the player understands and can use the mechanic independently.

| Criterion | Story / step | Given → when → observable outcome | Test case |
| --- | --- | --- | --- |
| <a name="dd-ac-08"></a>DD-AC-08 | [DD-US-01](#dd-us-01): 1–3, 3a | A new player sees the fixed board → independently explains that small A is more reliable than small B, small B pays more, and the big job yields the biggest reward at the lowest success chance; chooses a goal and one job | <a name="dd-tc-08"></a>DD-TC-08: do not assign a “correct” goal; ask what the player wants to achieve and what risk they are taking; record the choice and explanation separately |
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
| 0.1.12 | 2026-12-28 | Only one job may be completed per turn. Confirming the crew immediately opens the roll; the turn ends after the result. Removed the roll-order list, unreachable crew-shortage state and combined small-job payout cutoff. Updated the math model, sketches and tests. | Four player actions | Sections 1–6 |
| 0.1.13 | 2026-12-28 | Refined the result window: prominent Success/Defeat heading, required roll and actual roll; reward and currency displayed separately. | Readability of the result | [DD-US-04](#dd-us-04), [DD-R-05](#dd-r-05), section 5, [DD-AC-07](#dd-ac-07) |
| 0.1.14 | 2026-12-28 | Specified direct transitions, assignment cancellation, turn completion, state restoration, and reward display timing. Rebalanced job risk and payouts; updated sketches and related tests. | Complete loop and comparable risk choices | Sections 1–6 |
| 0.1.15 | 2026-12-28 | Added the completed roll state and View result action; updated result-window transition, recovery and related tests. | Let the player inspect the die face before opening the result | [DD-US-03](#dd-us-03), [DD-US-04](#dd-us-04), [DD-R-04](#dd-r-04), [DD-R-05](#dd-r-05), sections 5–6 |
| 0.1.16 | 2026-12-29 | Clarified input resources, return to the main game screen, skipping, outcome rule, separate input actions, when settings apply, throw hint and direction, animation interruption and currency recovery; added wireframes and an end-to-end test. Balance unchanged. | Clarified system coverage | Sections 1–6, [DD-TC-14](#dd-tc-14) |
