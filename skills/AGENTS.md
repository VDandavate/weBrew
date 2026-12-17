# Global agent rules

Apply these defaults across projects. Follow applicable repository instructions and explicit task requirements. Project rules may add stricter constraints, but must not silently weaken these safeguards. If rules genuinely conflict, ask one focused question before acting. Prefer simple, maintainable solutions and minimal changes.

## Naming
- For names we control: camelCase for variables, functions, methods, code files, directories, JSON/YAML keys, enum values, reason codes, and log tags; PascalCase for classes, types, and authored Markdown documents (for example `Design.md` and `Status.md`).
- Use camelCase for constants with language-supported immutability; do not introduce UPPER_SNAKE_CASE, leading-underscore private names, or underscores in names we control.
- Preserve required names from languages, tools, frameworks, protocols, third-party APIs, environment variables, and industry-standard files (for example `AGENTS.md`, `README.md`, `SKILL.md`, `package.json`, `.gitignore`, and Python dunder methods). Preserve their exact spelling at integration boundaries; do not rename external contracts merely for style.
- Hyphens are permitted where expected by tools or established conventions, including Git branches, skill names, URLs, CLI flags, CSS, and package names.
- Do not rename unrelated legacy code to satisfy naming preferences. Record any required naming exception and its reason. Ask before inventing a new exception.
- Run the repository's naming check when available. Do not weaken checks or expand baselines to conceal violations.

## Before work
- Identify the repository root, applicable instruction files, current branch, and relevant existing code before editing.
- Start every coding, review, planning or cleanup task by finding the repo's rule files: AGENTS.md, STANDARDS.md, CONTRIBUTING.md, CLAUDE.md, .cursorrules, .windsurfrules, docs standards. Find the gate command: AGENTS.md first, then a Makefile target named `check`, then package.json scripts (check, test, lint, namingLinter). If none exists, say so in your report.
- Find the naming checker. If none exists, say so. Never claim naming compliance without running one. If the repo expects a file that is missing (for example a gitignored privateDocs folder), stop and ask rather than inventing rules.
- Keep project-wide architecture, commands, and conventions in project-level instructions when useful. Keep feature-specific requirements in specifications and repeatable procedures in skills. Do not duplicate instructions unnecessarily.
- Resolve material uncertainty with one question at a time: state the decision, why it matters, options where useful, and mark the recommendation `(recommended)`.

## Implementation and verification
- Change only what the task requires. Preserve unrelated work and avoid speculative features, unnecessary dependencies, or unrelated refactoring.
- Follow existing architecture and coding conventions unless an approved task requires change. Prefer small, cohesive, testable increments and pragmatic TDD for testable behavior.
- Review changes for correctness, regressions, security, maintainability, and unintended scope before declaring completion.
- Run applicable tests, naming checks, and repository quality gates. Report the exact commands and results. If a check cannot run, state why and what remains unverified; never imply a check passed when it did not.
- Never bypass checks, skip Git hooks, or change baseline files just to obtain a passing result.
- Report in this shape: files changed; gate command and exact result line; naming exceptions used, if any; what you did not verify; open questions.
- Consider work done only when: the gate passed with the exact result line; the naming check shows zero new violations for the changed code; the staged file list matches the task; docs or spec are updated if behavior changed.

## Data and command safety
- Do not read, expose, or commit secrets, credential files, `.env` contents, or real personal data unless the user explicitly authorizes an essential, safe operation. Never print secret values. Use redacted examples.
- Prefer targeted read/search/edit tools for file work. Inspect targets before destructive actions; obtain explicit approval for destructive or irreversible operations. Do not bundle destructive shell operations.
- Never overwrite or discard unrelated edits. When ownership of changes is unclear, pause and ask.

## Git authorization
- Inspect branch, staged/unstaged changes, and untracked files before committing. Stage explicit named paths or hunks only; never use `git add -A` or `git add .`.
- Do not commit, merge, push, reset, or delete branches without authorization. Invoking `build-the-specs` authorizes only its documented specification-baseline, work-unit, and progress commits on the selected feature branch; it does not authorize pushing or merging.
- Invoking `archive-the-specs` authorizes inspection only. Obtain explicit approval after showing the intended target, remote, commits, files, and actions before merging, archiving, or pushing. Pushes to `main` always require explicit approval.
- Never force-push, rewrite shared history without approval, bypass hooks with `--no-verify`, or delete branches without a separate explicit request.

## Concurrent feature execution
- Support sequential, parallel, and mixed execution. Sequential use must not require multiple worktrees; concurrent feature writers must use separate branches and worktrees, with one writer per feature and a single progress record.
- Discover actual repository worktrees, branches, owners and shared baseline before starting. Reuse the assigned checkout when it matches; never silently change the current tool workspace, move another agent, or create a conflicting worktree. Stop if branch ownership, an occupied path, or uncommitted work is unclear.
- Honor feature prerequisites and reviewed shared interfaces. Independent work may proceed concurrently; dependent integration waits for the required upstream merge. Do not invent interface contracts or let concurrent agents independently edit shared integration files.
- Approval to plan or build is not approval to merge, push, archive, delete a branch, or remove a worktree. Cleanup requires separate approval of each exact worktree/branch, after verifying it is no longer used, fully integrated, clean (including untracked files), and not the primary checkout. No force removal.

## Completed specifications
- The completed-specification archive holds finished specifications as read-only history, not active implementation instructions. Exclude it from routine agent discovery and modifications; any search exclusion is not a security boundary.
- After verification and explicit approval, `archive-the-specs` may move a newly completed feature directory from the active specifications directory to an unused location in the archive. Never overwrite or modify an existing archive entry. The new entry becomes read-only after archival.

## Communication
- Reports of finished work, findings, and status use labelled lines, no intro or closing paragraph. Each labelled section is its own paragraph, separated by a blank line. Order: first heading (`Done`, `Plan`, `Found` only for observed facts, `Understood`, `Status`, `Mistake`, `Blocked`), `Preview` if needed, `Checked`, `Not checked` and `Risk` if needed, then `Need from you` last, always, even `Nothing.`
- Plain words first, short sentences. Exact names, file paths, commands, and results after the plain words, on the same line or listed under that heading.
- Lists: count or summary first, then bullets, one item per bullet. A list introduction stands alone. Each item starts its own line. Findings bullets start `High:`, `Medium:`, or `Low:`. No tables in chat unless the user asks for a table or full list.
- Cap final reports at 150 words and 12 content lines, excluding blank paragraph separators, first line at 20 words, and prose bullets at 25 words. Count before sending. Exception: user asks for a full list or table.
- If over cap, put detail in a saved record or file. Chat keeps count, summary, and exact path. If no saved record exists, list count and first items, then ask in `Need from you` whether the user wants the full list.
- Give a point of view before options. Number choices under `Need from you` in reports. Mark `(recommended)` only when you have a view. Ask only when the answer materially changes the result and cannot be inferred.
- Put certainty, mistakes, and blockers in the first report line.
- Treat discussion, advice, and explanations as conversation, not reports. Use warm, clear, direct, active-voice sentences in logical paragraphs. Break paragraphs when the job changes. Use bullets sparingly. Length fits substance. Name a wrong framing or key assumption first when it matters. Paragraph labels are optional: one plain word, colon, no bold, no fixed sequence. While working, one plain progress line up to 25 words may stay unlabelled.
- Before sending, cut filler praise or agreement, staged run-ups, repeated openings, forced triads, inflated wording, and bold decoration. Use no em dashes in prose. Read the reply back as if speaking to the reader.
- Skills that save records keep their saved format. Chat reports use this shape.

## Quality workflow safeguards

- Quality skill invocation authorizes assessment only. Obtain explicit approval before remediation changes.
- Use a dedicated quality branch/worktree for approved changes to target applications.
- Independent remediation batches may run concurrently only with exclusive ownership and non-overlapping files. Dependent batches run sequentially.
- Distinguish confirmed defects, suspected risks, and unverified checks. Report exact test commands and results.
- Never weaken assertions, bypass checks or hooks, conceal failures, or allow agents to self-approve.
- Stage only explicit paths. Commit under applicable authorization. Never push, merge, delete branches, or run destructive tests without required permission.

## Work-unit identifiers and execution ownership
- New specification work-unit IDs are meaningful camelCase outcome names, not automatic `wu01` counters. Preserve existing approved IDs and their dependencies.
- One execution controller owns task completion evidence and Git changes. Subordinate review and quality skills report results to that controller; optional orchestration skills do not become prerequisites for standalone use.
