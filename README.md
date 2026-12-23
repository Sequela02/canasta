# canasta

The agent skills I use every day, cleaned up so anyone can use them. They keep
the agent on what I asked, make it show proof before it says "done", and leave
the big calls to me. They work in Claude Code, Codex and other agents.

## Why I made these

Agents kept making the same mistakes on me:

- **I ask a question and the agent starts building.** `problem-clarification`
  makes it tell exploring, deciding and building apart.
- **The agent trusts a brief without checking it.** `implementation-planning`
  makes it look at the real repo first.
- **It says "done" and the thing still doesn't work.** `tdd` and
  `benchmark-readiness-review` ask for real checks, and for what each check
  can't prove.
- **A small change turns into a framework.** `architecture-review` and
  `refactor` keep the change small.
- **Architecture rules written in prose drift.** `domain-modeling` turns
  domain rules into a glossary, closed types, property tests and boundary
  checks in CI.
- **Green CI turns into "ship it".** `writing-pr` ends every PR with a risk note,
  and the agent doesn't merge unless your project says it can.

The workflow skills say what to do and why, not which tool to use. The stack
skills are my opinions on the tech I use, so take them as opinions. Your
project's own rules win.

How I work, and where each idea comes from, is in [how I work](docs/how-i-work.md).
If you know [Theo's tstack](https://github.com/t3dotgg/tstack) or poteto's pstack,
this is the same kind of thing.

## Install

Pick one method per agent. The [installation guide](skills/workflow/setup-canasta/references/installation.md)
has the manual and local-checkout options.

### Claude Code

```sh
claude plugin marketplace add Sequela02/canasta
claude plugin install canasta-workflow@canasta
# Optional:
claude plugin install canasta-stack@canasta
```

### Codex

```sh
codex plugin marketplace add Sequela02/canasta
codex plugin add canasta-workflow@canasta
# Optional:
codex plugin add canasta-stack@canasta
```

### Pi and other agents

```sh
npx skills add Sequela02/canasta
```

Pick the workflow skills (including `setup-canasta`) and any stack skills you
want. If your agent has no installer, use the
[manual clone-and-copy route](skills/workflow/setup-canasta/references/installation.md#manual-clone-and-copy),
and keep each skill folder whole.

I tested the Claude Code and Codex installs from this repo. I haven't tested
`npx skills` or Pi yet. Some agents need a new session before they see the
skills.

### Or let your agent do it

Paste this into your agent:

```text
Install canasta from https://github.com/Sequela02/canasta for the agent tools
I have installed. Include all workflow and optional stack skills. First inspect
my tools and existing installs, read the trusted installation guide and
setup-canasta skill, and explain which files/settings you will change.
Use one installation method per tool and preserve local edits. Ask together
about any unresolved scope or conflicts. Tell me when I must run an interactive
command or restart an agent. Verify installation and discovery separately;
report anything you could not check. Do not change project instructions,
install agent executables, publish, push or merge anything.
```

For a local copy, swap the GitHub URL for your checkout path.

## Agent types

I use six helpers, each with a small job:

- [explorer](agents/explorer.md): answer a repository question without editing.
- [clerk](agents/clerk.md): inventories, searches and other bounded read-only work.
- [worker](agents/worker.md): implement within assigned files and check the result.
- [reviewer](agents/reviewer.md): find concrete defects without changing the work.
- [verifier](agents/verifier.md): independently check the outcome; may write test artifacts, not repairs.
- [advisor](agents/advisor.md): weigh a hard decision without editing.

I ship them without models. Run `setup-canasta` to inspect your tools and choose
one for each role, or keep the session's model. It suggests light models for
explorer, clerk and worker, and stronger ones for reviewer, verifier and advisor.
When available, I prefer another model family for review and verification to
help catch shared blind spots, not as proof of correctness. Setup keeps your
choices on later runs and asks before replacing your own files. See the
[agent setup guide](skills/workflow/setup-canasta/references/installation.md#agent-types).

## Skills

### Workflow

In the order a task usually meets them.

**Understand**

- [problem-clarification](skills/workflow/problem-clarification/SKILL.md): questions, decisions and building, kept apart.
- [research](skills/workflow/research/SKILL.md): answer a question with sources, including [how to trace demos and find practitioners on X](skills/workflow/research/references/community-research.md).

**Design**

- [domain-modeling](skills/workflow/domain-modeling/SKILL.md): domain-driven design with a check behind every rule: glossary, bounded contexts, deciders, invariants. The glossary practice is adapted from [Matt Pocock's `domain-modeling`](https://github.com/mattpocock/skills) (MIT).
- [architecture-review](skills/workflow/architecture-review/SKILL.md): module boundaries, dependency direction and contracts.
- [architecture-scan](skills/workflow/architecture-scan/SKILL.md): find the structural changes most worth making, adapted from Matt Pocock's `improve-codebase-architecture` (MIT). It runs only when you call it.
- [api-design](skills/workflow/api-design/SKILL.md): library and SDK surfaces that read well and promise only what they check.
- [cli-design](skills/workflow/cli-design/SKILL.md): command lines that people, scripts and agents can rely on.
- [system-design](skills/workflow/system-design/SKILL.md): system designs with real numbers and tradeoffs.
- [implementation-planning](skills/workflow/implementation-planning/SKILL.md): small steps, each with its check.

**Build**

- [experiment-design](skills/workflow/experiment-design/SKILL.md): write what would change your mind before the run, and record the failures too.
- [tdd](skills/workflow/tdd/SKILL.md): small test-first steps with tests you can trust.
- [refactor](skills/workflow/refactor/SKILL.md): change structure, keep behavior.

**Verify and review**

- [code-review-findings](skills/workflow/code-review-findings/SKILL.md): real defects, with evidence and gaps.
- [security-scope-review](skills/workflow/security-scope-review/SKILL.md): follow authority and untrusted data to where it matters.
- [benchmark-readiness-review](skills/workflow/benchmark-readiness-review/SKILL.md): whether a benchmark claim holds up.

**Write**

- [technical-writing](skills/workflow/technical-writing/SKILL.md): prose the reader understands on the first read, with nothing true lost.
- [writing-issues](skills/workflow/writing-issues/SKILL.md): problems you can see, and how to know they're fixed.
- [writing-pr](skills/workflow/writing-pr/SKILL.md): what changed, how it was checked, and a risk note.
- [upstream-contribution](skills/workflow/upstream-contribution/SKILL.md): issues and pull requests that follow another project's rules.

**Close and maintain**

- [task-closeout](skills/workflow/task-closeout/SKILL.md): finish a task clean: no scratch left, nothing private, a handoff when needed.
- [documentation-hygiene](skills/workflow/documentation-hygiene/SKILL.md): where docs go, when a decision deserves a record, and keeping them current.
- [line-ending-drift](skills/workflow/line-ending-drift/SKILL.md): fix encoding, line-ending and Git drift.
- [repository-hygiene](skills/workflow/repository-hygiene/SKILL.md): keep a repository clean: what it holds, its files, credentials, commits and CI.

**Set up**

- [setup-canasta](skills/workflow/setup-canasta/SKILL.md): find your agents, install, and tell you what you need to do.
- [canasta-help](skills/workflow/canasta-help/SKILL.md): describe a problem, get which skills to use and in what order, from canasta and the others you have installed. It runs only when you call it.

### Stack (optional)

- [astro](skills/stack/astro/SKILL.md): pages, content, rendering and islands.
- [bun-standards](skills/stack/bun-standards/SKILL.md): runtime, packages and toolchain.
- [postgres](skills/stack/postgres/SKILL.md): schemas, queries, locks and operations.
- [react-engineering](skills/stack/react-engineering/SKILL.md): composition, rendering and measured performance.
- [rust-standards](skills/stack/rust-standards/SKILL.md): Rust 2024, determinism, errors and crates.
- [spring-boot](skills/stack/spring-boot/SKILL.md): Java backend boundaries, persistence and operations.
- [tailwind-v4](skills/stack/tailwind-v4/SKILL.md): CSS-first tokens, utilities and responsive styles.
- [typescript-standards](skills/stack/typescript-standards/SKILL.md): type modeling, narrowing, imports and strict checks.
- [vitest-testing](skills/stack/vitest-testing/SKILL.md): suite behavior, isolation and test speed.

## Skills I use alongside these

canasta has no design or animation skills because these authors' are better.
I install them from their sources, unmodified unless noted:

- [Emil Kowalski's skills](https://github.com/emilkowalski/skills): animation, gestures, motion review and UI polish. I let agents load `review-animations` and `pick-ui-library` on their own, because `animate` sends agents to them; upstream ships both for you to call.
- [Impeccable](https://github.com/pbakaus/impeccable): interface design, critique and polish.
- [shadcn/ui's skills](https://github.com/shadcn-ui/ui): shadcn components and the Radix to Base UI migration.
- [Anthropic's skills](https://github.com/anthropics/skills): `frontend-design` and `mcp-builder`.
- [Matt Pocock's skills](https://github.com/mattpocock/skills): `writing-for-agents` and `retro`.
- [Lauren Tan's pstack](https://github.com/cursor/plugins/tree/main/pstack): `reframe`, to learn the expert words for what I'm building, and `sharpen`, to make a request deeper rather than bigger. Both run only when called.
- [Tesota](https://github.com/sequelcore/tesota)'s plugin: `formal-verification`, for writing the contracts and models Tesota proves and checks.

## Changing this pack

- `python scripts/check.py` checks the manifests, the skill list, local links
  and notices. It doesn't prove the skills work, or that an agent installed them.
- When you change a skill, keep what it says, its credits, and its tool
  independence. Install steps go in the installation guide.
- Cloning the repo installs nothing.

## License

[MIT](LICENSE), copyright Ricardo Armenta. The debugging reference adapted from
Matt Pocock keeps its own MIT notice in the [tdd folder](skills/workflow/tdd/NOTICE).
technical-writing adapts Lauren Tan's from pstack, and keeps its MIT license in
[its folder](skills/workflow/technical-writing/LICENSE.txt).
typescript-standards builds on her typescript-best-practices from pstack, and
keeps its MIT license in [its folder](skills/stack/typescript-standards/LICENSE.txt).
architecture-scan adapts Matt Pocock's improve-codebase-architecture, and keeps
its MIT license in [its folder](skills/workflow/architecture-scan/LICENSE.txt).
