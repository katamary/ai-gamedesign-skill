# Ferrets on Game Design

[Русский](PRINCIPLES.md) · English · [Game Design Skill](README.en.md)

17 principles for designing game mechanics and testing the experiences they create. The ferret in the hat is the game designer; the ferret without a hat is the player. Each two-panel comic illustrates a principle through a concrete gameplay situation. The original artwork uses Russian lettering; English translations and descriptions appear beneath the illustrations.

Author: [Serge Himmelreich (@katamary)](https://github.com/katamary). The illustrations were created with AI from approved story concepts.

## 1. Start with the player experience

Identify who you are designing for, in what situation, and what the player should feel or learn. Derive the requirements from that experience rather than a list of features.

![“I wanted to fly!” A complicated dashboard gets in the way. “Now I’m flying!” A simple controller delivers the intended experience.](assets/principles/01-player-experience.webp)

*“I wanted to fly!” A complicated dashboard gets in the way. “Now I’m flying!” A simple controller delivers the intended experience.*

## 2. Design rules that encourage the intended player behavior

Every game rule influences how players behave, and their behavior shapes their experience. When designing a mechanic, consider not only how it works, but also what actions it encourages and what those actions make players feel.

Suppose we want players to explore a dungeon. If every door opening earns a reward, they can keep opening the same door. If discovering new rooms earns the reward, the rule encourages exploration.

Ask yourself: if players pursue the most advantageous strategy, will they have the experience we intended?

![“A point for every jump”: the player jumps in place, bored. “A point for clearing an obstacle”: the player happily leaps across a chasm.](assets/principles/02-rules-behavior-experience.webp)

*“A point for every jump”: the player jumps in place, bored. “A point for clearing an obstacle”: the player happily leaps across a chasm.*

## 3. Assess a reward’s value by the opportunities it unlocks

When designing or reviewing an economy, trace the chain: action → reward → use of the reward → a meaningful player goal. If a resource loses its value, before increasing the reward, check whether players need it and can use it to reach their goal.

![“Where can I spend it?” A pile of coins is useless if the shop is closed. “Now that’s useful!” One coin opens a path to treasure.](assets/principles/03-reward-opportunities.webp)

*“Where can I spend it?” A pile of coins is useless if the shop is closed. “Now that’s useful!” One coin opens a path to treasure.*

## 4. Describe the game through concrete situations and player actions

Do not just list mechanics or promise exciting gameplay. Describe the problem the player is solving, what they see, the decision they make, what they do, and what follows. That is how you understand what people will actually play.

![“Deep stealth!” “But what do I do?” A concrete example: throw a stone to distract the guard, then sneak past to the treasure.](assets/principles/04-game-in-action.webp)

*“Deep stealth!” “But what do I do?” A concrete example: throw a stone to distract the guard, then sneak past to the treasure.*

## 5. Let the mechanic grow with the player

If a recurring mechanic or system is meant to stay engaging over the course of the game, show what makes it engaging on first encounter, once the player knows how to use it, and later in the game. At each stage, identify what the player can already do, what changes in the situation, and what new decision or test of mastery it creates. Start with new goals, conditions, and combinations of familiar rules. Add rules only if the existing rules cannot deliver the intended experience. When reviewing the design, try the same strategy in early and late situations. If only the numbers or the number of repetitions change, explain whether that changes how the player plays. Do not force progression on one-off mechanics or deliberately consistent rituals.

![“I learned it!” Moving one crate. “Now this is interesting!” Stacking familiar crates to solve a harder problem.](assets/principles/05-mechanic-growth.webp)

*“I learned it!” Moving one crate. “Now this is interesting!” Stacking familiar crates to solve a harder problem.*

## 6. Control the consequences of randomness, not just the probabilities

When designing random mechanics, assess not only the probability of individual outcomes, but also the situations those outcomes create for players. Check how often those situations arise and whether they support the intended player experience.

![Over two turns, both systems deal two swords and two shields. Left: turn one gives two swords, turn two gives two shields. Right: each turn offers one sword and one shield, so the player has a choice.](assets/principles/06-random-situations.webp)

*Over two turns, both systems deal two swords and two shields. Left: turn one gives two swords, turn two gives two shields. Right: each turn offers one sword and one shield, so the player has a choice.*

## 7. Give choices consequences where they matter

Show what the player knows before deciding, what they risk, and when each option makes sense. If one option almost always wins, ask whether the choice serves a purpose. Do not add decisions for their own sake.

![“What difference does it make?” Both doors offer the same coins. “Now that’s a choice.” One door offers risk and treasure, the other a safer, smaller reward.](assets/principles/07-choice-consequences.webp)

*“What difference does it make?” Both doors offer the same coins. “Now that’s a choice.” One door offers risk and treasure, the other a safer, smaller reward.*

## 8. Create situations where different choices pay off

Not every option has to be equally advantageous. What matters is that the value of each choice depends on the situation. If one strategy is always best, players have no reason to assess the circumstances and make a fresh decision.

![A motorcycle is a good choice for an urgent small parcel; a truck is better for a mountain of boxes.](assets/principles/08-situational-choices.webp)

*A motorcycle is a good choice for an urgent small parcel; a truck is better for a mountain of boxes.*

## 9. Build progress around player actions, not waiting

Players are more engaged when they feel their decisions, efforts, and skill bring them closer to a goal. Instead of mechanics in which progress comes simply from time passing, design tasks and conflicts that players can resolve to move forward.

Do not replace waiting with pointless busywork. Every action should either bring players closer to their goal or open up new possibilities.

Waiting can still be part of a game, but it should not substitute for gameplay.

![“Five more minutes.” Instead of waiting for a spacecraft to refuel, the player leaps across obstacles, collects fuel canisters, and fills the gauge through their own actions.](assets/principles/09-astronaut-fuel.webp)

*“Five more minutes.” Instead of waiting for a spacecraft to refuel, the player leaps across obstacles, collects fuel canisters, and fills the gauge through their own actions.*

## 10. Let players take the initiative in resolving randomness

When it supports the intended experience, let the player’s own action trigger the determination or reveal of a random outcome. Even when the action does not change the odds, it may strengthen the sense of participation, control, and personal responsibility for the result. For example, let players roll a virtual die themselves instead of automatically displaying the outcome. Do not mislead players about how their actions actually affect the odds of success. Test the effect with players rather than taking it for granted.

![Both outcomes are a roll of 1: failure. “The game is cheating!” versus “Oh, bad luck!” when the player rolls the die. The odds are unchanged.](assets/principles/10-initiative-randomness.webp)

*Both outcomes are a roll of 1: failure. “The game is cheating!” versus “Oh, bad luck!” when the player rolls the die. The odds are unchanged.*

## 11. Make actions and outcomes legible

Before acting, players need to know what they can do. Afterward, they need to understand what happened and why. Distinguish deliberate uncertainty from confusing controls. Do not rely on color alone or sound alone for critical cues.

![“What will happen?” An unlabeled button is unclear. “The tank is protected!” A shield icon and feedback make the effect understandable.](assets/principles/11-action-feedback.webp)

*“What will happen?” An unlabeled button is unclear. “The tank is protected!” A shield icon and feedback make the effect understandable.*

## 12. Show players what they need to make their next decision

When reviewing a design, ask what information players need to choose between their available options. Keep the remaining details available on demand.

![“Where do I go?” A mass of charts. “Now I see!” The costs of two routes are visible at the point of decision.](assets/principles/12-information-for-decision.webp)

*“Where do I go?” A mass of charts. “Now I see!” The costs of two routes are visible at the point of decision.*

## 13. Align game rules with player expectations

Players come to a game with existing ideas about how familiar objects, actions, and symbols work. Those expectations come from life experience and other games.

Before explaining a mechanic, show the situation to someone unfamiliar with it and ask what outcome they expect from their action. Compare that expectation with what the rule actually does.

If the mismatch is not intentional, first try changing the rule itself or how it is presented rather than adding another instruction. The more mechanics players understand without an explanation, the easier the game is to learn.

![A pale green pool appears safe to enter; a skull-and-crossbones sign, visible bones, and vivid green liquid communicate danger before the player jumps.](assets/principles/13-expectations.webp)

*A pale green pool appears safe to enter; a skull-and-crossbones sign, visible bones, and vivid green liquid communicate danger before the player jumps.*

## 14. Let players learn the rule before demanding mastery

Where appropriate, offer a safe first try, independent use, and then a chance to combine the rule with other demands. Distinguish misunderstanding, execution errors, and poor decisions.

![“How do I jump?” A daunting obstacle course. “I did it!” A safe first jump lets the player learn before tackling the course.](assets/principles/14-learn-before-mastery.webp)

*“How do I jump?” A daunting obstacle course. “I did it!” A safe first jump lets the player learn before tackling the course.*

## 15. Explore the core before adding systems

See what situations existing actions can create in combination before adding another system. For anything new, explain the benefit to the player and the cost to the team.

![“Let’s add more mechanics!” “I already found a combo!” The player uses a combination of existing elements instead.](assets/principles/15-explore-core.webp)

*“Let’s add more mechanics!” “I already found a combo!” The player uses a combination of existing elements instead.*

## 16. Prototype the key hypothesis, not the entire game

Before investing time in development, identify the untested idea at the heart of the intended player experience. Build the smallest prototype that can test that idea.

For example, when designing a card tactics game with directional arrows, a paper prototype is enough to find out whether card placement creates interesting tactical decisions. Art, a campaign, and progression are not needed yet.

The point is not to make the cheapest possible prototype. It is to avoid spending resources on implementing a game concept whose viability has not been tested.

![Before building an elaborate city, test swinging with a grappling hook between three gray blocks. “Let’s do it again!”](assets/principles/17-cheapest-test.webp)

*Before building an elaborate city, test swinging with a grappling hook between three gray blocks. “Let’s do it again!”*

## 17. Match the level of design detail to the stage of development

At the concept stage, understand the player experience you want to create. At the prototype stage, test whether the intended mechanic works. At the implementation stage, describe all the rules, states, and exceptions the team needs to build it.

For example, there is no point in describing dozens of cards, progression, and the economy while testing the combat mechanic. But once the mechanic is approved and handed to a programmer, describing just the idea is not enough.

Do not spend effort detailing decisions that still need to be tested, but fully specify the ones you are handing off to production.

![“Choose an idea!” A mountain of documentation. “That one!” A few clear concepts are enough to make this decision.](assets/principles/18-next-step-detail.webp)

*“Choose an idea!” A mountain of documentation. “That one!” A few clear concepts are enough to make this decision.*
