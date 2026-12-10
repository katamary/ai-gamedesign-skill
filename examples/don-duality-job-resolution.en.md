# Don Duality: choosing jobs and rolling the die

[Русская версия](don-duality-job-resolution.md)

**Teaching example · Draft for review.** This example starts from an idea in the game: each job requires a crew of a certain size and can fail. The turn economy, job generator, and throwing gesture below are proposals for a teaching prototype. They don't describe the released game.

**Document version:** 0.1.0 (first explicitly recorded revision).

## 1. Purpose and scope

The player starts the turn with **four available crew members, no cash, and no debt**. By the end of the turn, they need to pay **5** in restaurant upkeep. After paying, they can spend another **7** on an upgrade that's only available this turn. Both costs are visible before the player assigns anyone.

<a name="dd-p-01"></a>

| Job | Crew needed | Failure rolls on a d20 | Payout on success |
|---|---:|---|---:|
| Small A | 2 | 1–4 (20%) | 5 |
| Small B | 2 | 1–4 (20%) | 5 |
| Big | 3 | 1–9 (45%) | 17 |

Taking both small jobs gives the player a **96%** chance to cover upkeep, but pays at most 10. The big job has a **55%** chance to pay 17, enough for both upkeep and the upgrade. On failure it pays nothing. The big job has the higher expected payout: **9.35 versus 8**. The same board gives the player a choice between a safer income and a shot at a bigger payoff. The throwing gesture changes how the die moves, not the odds.

## 2. Rules and states

<a name="dd-r-01"></a>

### DD-R-01. Board generation and reloading

At the start of the turn, the game generates and saves two small job cards and one big job card. Each shows the crew requirement, payout, chance of failure, and roll ranges. Reloading doesn't change the offers.

<a name="dd-r-02"></a>

### DD-R-02. Crew assignments and confirmation

The player can change assignments until they confirm the plan. A crew member can't be assigned twice. If there aren't enough people, the game won't confirm the plan and shows how many are missing. After confirmation, the assignments are locked and the chosen jobs wait for their rolls. With no jobs selected, the player can choose **Skip jobs** and go straight to settling up.

<a name="dd-r-03"></a>

### DD-R-03. Throw input and cancellation

The player holds the die, pulls it back, and releases it inside the tray. The die moves opposite to the pull; how far the player pulls changes the force and the bounces. In the first build, a valid pull must be at least half the die's diameter. Canceling, releasing outside the tray, or pulling less than the minimum returns the die to its starting position without a roll. The **Roll die** control supports keyboard and non-gesture play with the same odds.

<a name="dd-r-04"></a>

### DD-R-04. Roll outcome and recovery

The player chooses the order in which to roll for assigned jobs. For each valid throw, the game draws one uniformly random integer from 1 to 20. Rolls for different jobs are independent. The game saves the result and credits the payout together before playing the animation. Another throw can't start while the animation is playing.

If the game closes before the save, the job still needs a roll. If it closes after the save, the game shows the result without rolling or paying out again.

<a name="dd-r-05"></a>

### DD-R-05. Payout and turn end

When the die stops, the game shows the face, success or failure, and the payout. Once all jobs are resolved, the game takes up to 5 from cash for upkeep and records any shortfall as debt. If at least 7 remains, the player can buy one upgrade or keep the money. At the end of the turn, unselected jobs and the upgrade offer expire and all crew members return, regardless of the outcome.

## 3. User story

**DD-US-01.** I want to see the risk before committing my crew and roll the die myself so I know what I'm risking and why the job succeeds or fails.

The player assigns three crew members to the big job. Only one person is free, so they can't add a small job. They confirm the plan, pull the die back, and throw it toward the side of the tray. On **10**, the game shows “Rolled 10. Success: +17.” They pay 5 and decide whether to buy the upgrade. On **9**, the game shows “Rolled 9. Failure: +0.” The turn ends with a debt of 5. Neither the force nor the direction of the throw can move the success threshold.

## 4. Job generation and settings

Use [the fixed board (DD-P-01)](#dd-p-01) for the first build. Then try the generator: take every pair of **distinct small job cards**, pair it with each big job card, and pick uniformly from the combinations that pass the filter. The profiles are listed as **number of failing faces / payout**:

- Small jobs, two crew members: **4/5, 4/5, 3/6, 5/6**. The first two are distinct offers with identical numbers.
- Big jobs, three crew members: **8/16, 9/17, 10/19**.

Discard boards where the two small jobs can pay 12 or more in total. With this catalog, **15 of 18** combinations pass. All 15 have been checked: small jobs are more reliable for covering upkeep; the big job has a higher expected payout and is the only way to earn enough for the upgrade. Repeat these checks if you change the profiles. The cutoff at 12 doesn't guarantee all three properties on its own. If no combination passes, use the fixed board.

## 5. Readiness criteria

### Works

- **Board and plan ([DD-R-01](#dd-r-01), [DD-R-02](#dd-r-02)).** The two small jobs paying 6 each never appear together. The board stays the same after reloading. The game rejects the big-plus-small plan and accepts two separate crews of two.
- **Input and boundaries ([DD-R-03](#dd-r-03), [DD-R-04](#dd-r-04)).** A short pull, a canceled gesture, and release outside the tray don't start a roll. For a small job, 4 fails and 5 succeeds. For a big job, 9 fails and 10 succeeds. Given the same test roll, a gentle throw, a strong throw, and the keyboard control produce the same result.
- **Interruption ([DD-R-04](#dd-r-04)).** Repeated input doesn't start a second roll. Closing after the save but before the animation finishes restores the result without paying twice. Closing before the save leaves no result or payout.
- **Settling up ([DD-R-05](#dd-r-05)).** Skipping jobs or earning 0 leaves a debt of 5. Earning 10 leaves 5 after upkeep, so the upgrade is unavailable. Earning 17 leaves 12 after upkeep. Buying the upgrade leaves 5; declining it leaves 12. The crew returns in every case.

### Clear

- Show new players the same board, including upkeep and the upgrade. Don't assign a “correct” goal. Before the roll, ask what they want to achieve and what risk they're willing to take. Do they see that two small jobs can cover upkeep but can't fund the upgrade?
- Check whether a player can make their first throw without verbal help and then explain the outcome using the face and the threshold. If they think a harder throw improves the odds, find out which cue gave them that impression.

### Polished

- Short and strong throws are noticeably different in trajectory, bounce, and sound. The die doesn't snap to a different face at the end of the animation.
- Players can read the die as it stops. Effects don't cover up the result, and a keyboard roll gives equally clear feedback.

## 6. Open questions

- **DD-Q-01. Build and playtest.** Does the build follow the rules? Do players understand what's at stake, and can they feel the difference between a short and a strong throw?
- **DD-Q-02. Cash on hand.** How do we keep the choice meaningful when the player starts with money? For example, with 7 already in cash, one successful small job covers both upkeep and the upgrade.
- **DD-Q-03. Debt.** When does debt carry over, how is it repaid, and what happens if the player comes up short again?
- **DD-Q-04. Upgrade.** What does it change in later turns, and when does it take effect?
- **DD-Q-05. Crew size.** How does the board change with a different number of available crew members? With five, for example, the player can take a big and a small job together. Which offers should compete for crew at that size?

## 7. Change history

- **0.1.0 · 2026-12-10.** Recorded the current teaching draft as the baseline. Added direct links to rules and gave open questions searchable IDs so readers can find the evidence without reopening the whole document. No rule or balance value changed.
