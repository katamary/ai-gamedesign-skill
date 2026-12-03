# Game Design Skill for Codex

[Русский](README.md) · English

`$game-design` helps you frame game design problems, explore gameplay ideas, design and review mechanics, and write testable specifications. Bring a rule, a gameplay scenario, or an observation. Codex will help you trace what players do, how the game responds, and what to test or change first.

## What you can ask for

| Task | What you'll get |
| --- | --- |
| Frame a problem | A problem statement, a testable hypothesis, a plausible alternative explanation, and a way to tell them apart. |
| Explore ideas | Options that give players different actions or decisions, with a risk and a quick test for each. |
| Design a mechanic | A gameplay example, the rules, the main trade-off, and the smallest useful prototype. |
| Review an existing design | A walkthrough of what works, where the design falls short of its intent, and what to test first. |
| Write a development spec | Conditions, states, system responses, feedback, acceptance criteria, and test cases. |

Codex chooses the mode based on the request. A quick discussion doesn't need a full spec. Use the [compact feature spec](locales/en/game-design/assets/feature-specification-compact.md) when the scenarios and tests fit alongside the rules. Use the [full system spec](locales/en/game-design/assets/system-specification-template.md) when dependencies, requirements coverage, or the test run log need separate sections.

## Install the English edition

1. Copy the entire [English `game-design` folder](locales/en/game-design) into `.agents/skills/` at the root of your project. You should end up with `.agents/skills/game-design/SKILL.md` and the accompanying `assets` and `references` folders.
2. Open the project in Codex and select `$game-design`. You can also describe the design task in plain language. If the skill doesn't appear, restart Codex.

Install only one language edition per project: both use the same skill name. For the Russian edition, follow the [Russian README](README.md). See the [Codex skill discovery docs](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) for other installation locations.

## Try it

```text
$game-design The player has four available crew members. Small jobs take two each, and a big job takes three. The player can see the failure odds and payout before rolling. Propose rules for generating jobs and resolving them. Show how the player chooses between reliable income and a bigger payoff, and how they throw the die with a gesture.
```

[Don Duality: choosing jobs and rolling the die](examples/don-duality-job-resolution.en.md) is a worked teaching example covering job generation, crew assignments, a gesture-based die roll, and edge cases.

## How to check readiness

**Works → Clear → Polished.** First check that the mechanic does its job. Then see whether players can use it without help. Finally, assess tuning, feedback, and game feel.

A walkthrough can expose contradictions and missing cases. To find out whether people understand and use the mechanic, test a playable build with players.

## References

- [Design principles and work modes](locales/en/game-design/SKILL.md)
- [Ideation techniques](locales/en/game-design/references/ideation-methods.md)
- [Mechanic walkthrough and hypothesis test card](locales/en/game-design/references/design-review-tools.md)
- [Game design documentation guide](locales/en/game-design/references/gdd-documentation.md)
- [Translation policy](AGENTS.md)
