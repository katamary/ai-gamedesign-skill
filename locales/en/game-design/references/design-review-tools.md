# Review and validation tools

## Mechanic walkthrough

1. State the player's goal, the known rules, who or what is involved, and the starting state.
2. Walk through one common scenario: **starting state → action or event → condition check → system response and visible feedback → new state**.
3. Check one or two cases that could change the conclusion, such as an interruption, a repeated action, simultaneous events, a rule conflict, or a rejected action. Don't expand the list without a reason.
4. **Try to find a counterexample to the intent.** Name the choice or behavior the mechanic is meant to prompt. Look for a legal way to reach the same goal without that choice or behavior. Show the starting state, the actions in order, and the outcome. If a reasonable strategy bypasses the intended choice, propose the smallest change at the right level: rule, level layout, objective, or incentive. Run through the same route again after the change. If you can't find a counterexample or don't have enough information, say what you checked and what remains open. Finding a bypass doesn't prove players will use it, and an intentional alternate route isn't a defect on its own.
5. For each important finding, say what the player sees, which rule produces it, and what you still don't know. Distinguish contradictions, missing rules, and untested hypotheses about the player experience. Say what to keep, what to clarify, and what to test or change first.

**Example.** A doorstop holds a door open. Remove it, and the unlocked door can close. Walk through the normal case and then the case where another character is in the doorway. Don't invent the response. Flag the gap, propose a response and explain why, and ask about it if the answer changes the analysis. If the answer isn't available, explain the consequences of the options: the door waits, or starts closing and stops when it makes contact. This is a walkthrough of rules, not an observation of players.

**Bridge counterexample.** The design is meant to make the player budget crossings for the return trip. If the shortest route from the start to the key and back always takes exactly two crossings and there's no other reason to use the bridge, the player benefits from going straight without planning. The bridge itself works. First change the map or the order of objectives so the player must decide whether to cross now or save the crossing for later. Then walk through the original direct route again.

## Hypothesis test card

- **Question and observation:** What's unknown, what have you seen, and in what context? If nothing has been measured, don't make up numbers.
- **Hypothesis and alternative:** If the proposed cause or mechanism is right, what difference in behavior would you expect? What else could explain it?
- **Smallest useful test:** What scenario, comparison, or prototype do you need? Who will you observe, what changes, and what stays the same? Choose a test that can distinguish the explanations. Walking through rules, prototyping controls, and testing with players answer different questions.
- **Observable signal:** What will you count or observe, for which players and at which step? If you use a rate, state the denominator. Name a secondary measure that shouldn't get worse if it matters to the decision.
- **Decision:** Say in advance what result supports the hypothesis, what would make you revise it, and what would leave you without enough evidence. Don't invent a numerical cutoff. If the comparison can't distinguish cause and effect, don't claim it can.

**Example.** Hypothesis: players rarely accept contracts because they don't fit in a short session. Alternative: players don't value the reward. Compare short and regular contracts with the same reward under otherwise comparable conditions. Duration also changes the effort required, so that comparison alone doesn't isolate remaining session time. Check whether the difference is greater when players have less time left, and whether it depends on how useful the reward is. Measure acceptance among players who saw the contract and completion among players who accepted it. If acceptance rises without a noticeable drop in completion, the shorter format is worth testing further. That doesn't rule out low reward appeal.
