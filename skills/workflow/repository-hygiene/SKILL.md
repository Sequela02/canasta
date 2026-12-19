---
name: repository-hygiene
description: Keep a repository you own clean, portable and free of generated output, secrets, database dumps and private material. Use when setting up a new project, adding .gitattributes, .gitignore or CI workflows, committing, making it public, or checking what a change adds to Git.
tags:
  - git
  - maintenance
  - privacy
---

# Repository hygiene

For repositories you own or maintain. In someone else's repository its own
conventions win; use `upstream-contribution`. An organization's own skill or
the repository's `AGENTS.md` adds or overrides rules (which names are private,
which identity to commit with, where credentials come from); follow it.

## What a repository holds

Access to a repository is access to that system, not to the people or
organization behind it.

- **Holds:** its code, tests, schemas, configuration, design notes and ADRs,
  how to run it and how to contribute.
- **Leaves out:** other projects and their clients, people or domain rules;
  strategy, finances and plans; internal infrastructure (hosts, accounts,
  secret-store names, an operator's machine or paths); real personal data,
  test fixtures included (use invented names and `example.com`); agent
  transcripts, session history and personal notes.
- **A public repository** shows everything: files, commits, pull requests,
  issues, comments, release notes and workflow logs. Describe private things
  without naming them: "a private project", "a secret store", "a short-lived
  token read at publish time". A workflow names only the secret it reads.
- **When something private is published,** editing doesn't remove it: hosts
  keep earlier versions of descriptions and comments. Delete the issue or
  comment, replace a pull request with a clean one, rewrite an unmerged branch,
  and tell the owner, who may ask the host to purge it. Rotate a leaked
  credential at once.

## Files

- **`.gitattributes` at the root:** `* text=auto eol=lf`; `*.bat`, `*.cmd` and
  `*.ps1` with `eol=crlf`; `*.sh` with `eol=lf`; binary assets, archives,
  fonts, databases and compiled output marked `binary`. Git LFS patterns go
  after this baseline so they take precedence. Fix drift with
  `line-ending-drift`.
- **Ignored:** dependency folders and build output; local app state, tool
  caches and test reports; `.env`, `.env.local`, `.env.*.local` and any file
  that holds a secret; database dumps (`*.sql.gz`, `*.dump`, `*.backup`).
- **Agent files:** commit the shared ones (`AGENTS.md`, `CLAUDE.md`,
  `.claude/settings.json`, `.mcp.json` without secrets). Ignore the personal
  ones (`.claude/settings.local.json`, `CLAUDE.local.md`).
- **A committed generated file** has an owner and a reason written in the
  repository, such as a package's `dist/` that consumers install.
- **Binary sources people edit** (game assets, art sources, audio) go in Git
  LFS, with unmergeable formats `--lockable`. Lock before editing, unlock once
  pushed, and agree before breaking someone's lock. CI leaves LFS objects out
  unless a job needs them.
- **Editor settings committed** to the repository change only code and tooling
  (format on save with the repository's formatter, lint fixes, language
  servers, tasks), never theme, fonts or keymaps. Formatting rules stay in the
  tool's own config.

## Credentials and identity

- Secrets never enter Git. A committed `.npmrc` or similar holds only
  placeholders such as `${PACKAGES_TOKEN}`.
- Commit as the person who runs the agent, with the address they choose for
  commits (often the host's private no-reply address). A shared identity is
  for automation only. Don't rewrite history to change an old identity.
- Database dumps are never committed, even compressed. A dump that was
  committed is removed in its own commit and its credentials rotated.

## CI

- Use the latest major release of each action
  (`gh api repos/<owner>/<action>/releases/latest`) and a supported LTS
  runtime (`https://nodejs.org/dist/index.json`, field `lts`); new projects
  start on the Active LTS. Review behavior changes on a major upgrade.
- Lock actions to commits with GitHub's workflow lockfile: run
  `gh actions-lock` (extension `github/gh-actions-lock`) after any change to
  `uses:` and commit `.github/workflows/actions.lock`. Workflows keep readable
  version tags; a run whose action no longer matches its locked commit fails.
  An action on a branch, such as `@stable`, moves only with
  `gh actions-lock --relock`. A reusable workflow from another repository
  still takes a full commit SHA.
- Let a bot propose action updates: Dependabot's `github-actions` ecosystem,
  or Renovate. Both regenerate the lockfile in the same pull request, and
  Dependabot waits three days after a release by default. Merge or close its
  pull requests; ones left open are how a repository falls majors behind.
- Give `GITHUB_TOKEN` only what a job needs: a top-level `permissions:` block,
  widened per job.
- Keep caching explicit; turn an action's automatic cache off when the
  workflow doesn't mean to cache.
- Never set flags that re-enable an unsupported runtime. A run that fails
  before any job starts is an account or platform matter: keep the workflow,
  add no weaker duplicate to hide it, and tell the owner.

## Review gate

Before a commit or release:

```bash
git diff --check
git diff --ignore-cr-at-eol --name-only
git status --short
```

Expect a short list of intended changes. A large diff of equal adds and
deletes is a blocker until line endings are fixed or it is reviewed as
generated output.
