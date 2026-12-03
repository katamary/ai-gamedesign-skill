# Document versions and change history

Keep the history in the GDD, mechanic spec, or other working document. If the project already uses a shared change log, record changes there and link to it from the document. Don't duplicate entries. Make the log useful even to readers who can't see the Git history. For a one-pager, use a short link to a separate log so the document still fits on one page. If the edit is only a chat draft, show the proposed version and log entry without claiming they're saved.

## When to add an entry

- Record each completed substantive edit: a change to the purpose or scope, a rule, a state or behavior, a parameter value, a dependency, an acceptance criterion, or a decision the team relies on. Group related edits made together in one entry.
- Typos, punctuation, and layout changes that leave the meaning intact don't need an entry or a version bump. A discussion or proposal in chat doesn't change the document. Don't log a proposal as an approved decision.
- Before editing, read the current document and recent entries. After editing, update **Document version** and **Last updated**, add the entry, and check links to affected rules, stories, and tests. Preserve earlier entries. If you revert the content, record the revert as a new version instead of replacing its history.

## How to change the version

Follow the project's convention. If there isn't one, use `MAJOR.MINOR.PATCH`. The document version is separate from the game, build, settings, and skill versions.

| Change | Version bump | Example |
| --- | --- | --- |
| A requirement or criterion is clearer, but the expected behavior hasn't changed | PATCH | 1.2.0 → 1.2.1 |
| A new rule, option, or parameter doesn't break existing agreed behavior | MINOR; reset PATCH to 0 | 1.2.1 → 1.3.0 |
| A change to the agreed goal, scope, or rules makes the previous implementation, integration, or acceptance criteria incompatible | MAJOR; reset MINOR and PATCH to 0 | 1.3.0 → 2.0.0 |

If an edit qualifies for several levels, use the highest one. For a new draft without a project convention, start at `0.1.0`. Record `1.0.0` as the first approved baseline only after explicit approval. For an existing unversioned document, retain any version you can verify. Otherwise, when you start the log, record the current version as the starting point. Don't assign versions retroactively or fill gaps with guesses.

If the user explicitly assigns a number, use it unless it conflicts with the log. Clarify a rename, reuse, or downgrade before applying it if it could make references ambiguous. Log a version-only change and its reason without suggesting that any rules changed.

## What to record

| Version | Date | What changed | Why | Where to look and what to recheck | Status |
| --- | --- | --- | --- | --- | --- |
| 1.2.1 | [DD.MM.YYYY] | Clarified the cue shown when the player can't remove a doorstop | Development and QA need the same expectations about the cue | SYS-R-01, SYS-AC-02, SYS-TC-02 | Draft clarification |

Link to sections, rule or test IDs, or the decision record. The version in the header must match the latest entry. Include who made the edit when known and useful; don't guess. Approved translations of the same document share its content version. Translation alone doesn't bump it again.

## How to show the history

On request, show the current version and entries for the relevant date range, version, or section. Start a brief summary with the latest changes: version, date, what changed, and why. If asked what changed between versions, compare the available entries and consult saved versions of the document when needed. Separate verified history from gaps. Viewing the history doesn't modify the document.
