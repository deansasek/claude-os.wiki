# Labels and statuses

Audience: AI. Covers: issue statuses, issue types, issue labels, pull request labels, milestones and close reasons.

Every issue has one status and one type. Labels add area, kind and AI handling. Pull requests have labels but no status and no type. Sources: `.claude/skills/labels/SKILL.md` and `.github/labeler.yml`.

## Issue statuses

Set the status in the sidebar, or with the `setIssueStatus` GraphQL mutation.

| Status | Set it when | Close reason |
| --- | --- | --- |
| Backlog | The issue is new and nobody has planned it. This is the default. | None. The issue stays open. |
| Todo | The work is planned and will start soon. | None. The issue stays open. |
| In progress | A person or the AI has started the work. | None. The issue stays open. |
| In review | A pull request for the issue is open and not yet merged. | None. The issue stays open. |
| Done | The pull request has merged. | Completed. |
| Not planned | The work will not be done. The issue also gets the `dont-do` label. | Not planned. |
| Duplicate | Another issue covers the same work. Link the original in a comment. | Duplicate. |

Rules:

- Move an issue to In progress before work starts.
- Move an issue to In review when its pull request opens.
- Do not set Done by hand. The status becomes Done when the pull request merges.
- Close the issue with the matching close reason.

## Issue types

Every issue has one type. Set it in the sidebar.

- **Bug**: something does not work as it should. Pair it with the `bug` label.
- **Feature**: a new capability or a change to behaviour. Pair it with the `enhancement` label.
- **Task**: other work, such as cleanup, a refactor, a docs change or a setup step. Pair it with `documentation`, `ci` or `question` where one fits.

There is no Docs type. Use Task with `documentation`. Types are created in an organization. This repo belongs to a personal account, so no new type can be added.

Pull requests have no type. A pull request kind comes from its title prefix: `fix`, `feat`, `docs`, `ci`, `refactor`, `chore` or `test`.

## Issue labels

Add only the labels that fit. The labels skill sets the choices. The sources do not name one adder for each label, so the adder column names the rule the sources give.

| Label | Meaning | Who adds it |
| --- | --- | --- |
| `bug` | Pair with the Bug type. | A person or the AI, by the labels skill. |
| `enhancement` | Pair with the Feature type. | A person or the AI, by the labels skill. |
| `question` | More information is needed before anyone can act. | A person or the AI, by the labels skill. |
| `documentation` | Docs and README work. | A person or the AI, by the labels skill. |
| `needs-info` | The issue is missing template sections. Name them in a comment. | The AI, in the fix flow, when a section is missing. |
| `tablet` | Device and kiosk behaviour on the tablet. | A person or the AI, by the labels skill. |
| `android` | Code under `android/`, the Java app. | A person or the AI, by the labels skill. |
| `hub` | The PC server and host (`src/core/server`, `host/`). | A person or the AI, by the labels skill. |
| `claude-app` | The sessions screen and the PC link. | A person or the AI, by the labels skill. |
| `home` | The Home screen. | A person or the AI, by the labels skill. |
| `apps` | Weather, Calendar, Lists, Browser and the other apps. | A person or the AI, by the labels skill. |
| `voice` | Microphone and voice commands. | A person or the AI, by the labels skill. |
| `ci` | GitHub Actions and checks. | A person or the AI, by the labels skill. |
| `ai-fix` | Ask the AI to triage the issue and fix it in a pull request. | A person with write access. The fix flow checks this. |
| `ai-blocked` | The AI fix stopped at a gate. | The AI, at a gate stop, per the labels skill. |
| `dont-do` | The AI checked the issue and decided not to change anything. | The AI, in the fix flow, with a not planned close. |

Do not add `ai-fix` to work that a person should do. A PIN change, for example, is a task for a person.

The fix flow removes `ai-fix` when its run ends, even after a failure.

## Pull request labels

| Label | Meaning | Who adds it |
| --- | --- | --- |
| `ai-review` | Run the AI code review on this pull request. Only labeled pull requests are reviewed. | The fix flow adds it to AI pull requests. A person or the AI adds it to other pull requests. |
| `ai-generated` | The AI made this pull request. Its review can approve it. | The fix flow adds it. |
| `ci` | The change touches `.github/` or `scripts/`. | The labeler adds it from the changed paths. |
| `documentation` | The change touches `docs/` or a Markdown file. | The labeler adds it from the changed paths. |
| `android` | The change touches `android/`. | The labeler adds it from the changed paths. |
| `hub` | The change touches `src/core/server/`, `src/apps/*/server/` or `host/`. | The labeler adds it from the changed paths. |
| `tablet` | The change touches `src/core/web/` or `public/`. | The labeler adds it from the changed paths. |
| `claude-app` | The change touches `src/apps/claude/`. | The labeler adds it from the changed paths. |
| `home` | The change touches `src/apps/home/`. | The labeler adds it from the changed paths. |
| `apps` | The change touches `src/apps/`. | The labeler adds it from the changed paths. |
| `voice` | The change touches `src/core/web/voice*.ts` or `android/VOICE.md`. | The labeler adds it from the changed paths. |

The labeler rules come from `.github/labeler.yml`. The `apps` rule matches every file under `src/apps/`, so a change to `src/apps/home/` also gets `home` and `apps`.

The labels skill also names `github_actions` and `dependencies` for pull requests. `.github/labeler.yml` has no rule for either label, so the labeler does not add them.

## Milestones

A milestone groups work toward one goal. The open milestone is:

- **Deprecate the PC app**: work that removes or replaces the PC hub.

Set a milestone only when the item belongs to it. Do not create a milestone without asking first. People set milestones.

## Relationships

- **Close an issue from a pull request**: put `Fixes #N` as the last line of the PR body, once. Merging closes the issue as completed, and its status becomes Done.
- **Reference**: put `#N` in a body or comment to link another issue or PR. A reference does not close anything.
- **Duplicate**: set the status to Duplicate, close the duplicate, and link the original in a comment.
- **Block**: use the sidebar sub-issue and blocked-by fields when one item must finish before another. Name the blocker in the body too.

## How the AI uses these

- **Fix flow**: a person adds `ai-fix`. The AI sets In progress, then In review when it opens the pull request. The pull request gets `ai-generated` and `ai-review`. A run with no change adds `dont-do`, sets Not planned and closes the issue. A gate stop adds `ai-blocked`. See the fix flow page.
- **AI review**: it runs only on pull requests with `ai-review`. An `ai-generated` pull request can be approved, like any other pull request.
- **Limits**: people set milestones and types. The AI sets only the status and the labels above.

## Choosing

1. Set the type: Bug, Feature or Task.
2. Set the status: Backlog for new work, Todo when planned, In progress when started.
3. Add area labels, then one kind label.
4. Add `needs-info` when a required section is missing.
5. Add `ai-fix` only when the AI should do the work.
6. For a pull request, add the area labels, and `ai-review` when it needs an AI review.

## Sources

- `.claude/skills/labels/SKILL.md`
- `.github/labeler.yml`
- `.github/workflows/claude-fix.yml`
