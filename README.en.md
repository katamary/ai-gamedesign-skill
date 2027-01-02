# Game Design Skill for Codex

[Русский](README.md) · English

`$game-design` helps you frame game design problems, explore gameplay ideas, design and review mechanics, and write testable specifications. Bring a rule, a gameplay scenario, or an observation. Codex will help you trace what players do, how the game responds, and what to test or change first.

## Ferrets on Game Design

[**17 principles illustrated with two-panel comics**](PRINCIPLES.en.md) — practical design guidance shown through gameplay situations.

## What you can ask for

| Task | What you'll get |
| --- | --- |
| Frame a problem | A problem statement, a testable hypothesis, a plausible alternative explanation, and a way to tell them apart. |
| Explore ideas | Options that give players different actions or decisions, with a risk and a quick test for each. |
| Design a mechanic | A gameplay example, the rules, the main trade-off, and the smallest useful prototype. |
| Review an existing design | A walkthrough of what works, where the design falls short of its intent, and what to test first. |
| Write a development spec | Conditions, states, system responses, feedback, acceptance criteria, and test cases. |

Codex chooses the mode based on the request. A quick discussion doesn't need a full spec. Use the [compact feature spec](locales/en/game-design/assets/feature-specification-compact.md) when the scenarios and tests fit alongside the rules. Use the [full system spec](locales/en/game-design/assets/system-specification-template.md) when dependencies, requirements coverage, or the test run log need separate sections.

## Quick start: English edition

1. [Download the ZIP](https://github.com/katamary/ai-gamedesign-skill/archive/refs/heads/main.zip) and extract it. On GitHub, you can also choose **Code → Download ZIP**.
2. Copy the entire [English `game-design` folder](locales/en/game-design) from `locales/en/` into `.agents/skills/` at the root of your project. To try it without touching an existing project, use a new empty folder. You should end up with `.agents/skills/game-design/SKILL.md` and the accompanying `assets` and `references` folders.
3. Open that project in Codex, type `$`, select **game-design**, and send the [first prompt](#try-it).

If the skill doesn't appear, check that Codex opened the right folder and that you don't have two nested `game-design` folders. Then restart Codex. If you have both a project and a user-wide installation, the skill picker may show two entries with the same name.

Both editions use the same skill name. To switch languages, replace the whole project skill folder rather than mixing files from the two editions. For Russian, follow the [Russian quick start](README.md#быстрый-старт-русская-версия). [Where Codex looks for skills](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills).

## Try it

```text
$game-design The player has four available crew members. Small jobs take two each, and a big job takes three. The player can see the failure odds and payout before rolling. Propose rules for generating jobs and resolving them. Show how the player chooses between reliable income and a bigger payoff, and how they throw the die with a gesture.
```

[Don Duality: choosing jobs and rolling the die](examples/don-duality-job-resolution.en.md) is a worked teaching example covering job generation, crew assignments, a gesture-based die roll, and edge cases.

## How to check readiness

**Works → Clear → Polished.** First check that the mechanic does its job. Then see whether players can use it without help. Finally, assess tuning, feedback, and game feel.

A walkthrough can expose contradictions and missing cases. To find out whether people understand and use the mechanic, test a playable build with players.

## References

- [Illustrated game design principles](PRINCIPLES.en.md)
- [Design principles and work modes](locales/en/game-design/SKILL.md)
- [Ideation techniques](locales/en/game-design/references/ideation-methods.md)
- [Mechanic walkthrough and hypothesis test card](locales/en/game-design/references/design-review-tools.md)
- [Game design documentation guide](locales/en/game-design/references/gdd-documentation.md)
- [One-pager](locales/en/game-design/references/one-pager.md): the game's essence and key facts at a glance.
- [Concept document](locales/en/game-design/references/concept-document.md): the high-level GDD.
- [Glossary](locales/en/game-design/references/glossary.md): project terminology and how to approve new entries.
- [Translation policy](AGENTS.md)
- [Document versions and change history](locales/en/game-design/references/document-history.md)

## License

Skill author: [Serge Himmelreich (@katamary)](https://github.com/katamary). The skill instructions, references, templates, and original text of the teaching examples in both languages are licensed under [CC BY 4.0](LICENSE). You can copy, adapt, and redistribute them, including commercially, as long as you credit the author, link to the license, and indicate any changes.

The license for the Don Duality teaching example covers the text of the example, not the game itself, its logo, or other game materials. It does not grant any third-party rights.
