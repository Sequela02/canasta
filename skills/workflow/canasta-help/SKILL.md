---
name: canasta-help
description: "Recommend what to use first, next and last for a problem the user describes, drawing on this pack and any other skill available. Recommends only; runs nothing. User-invoked; use for /canasta-help or 'which skill should I use?'."
disable-model-invocation: true
---

# Canasta help

The user describes a problem in their own words and asks which skills fit. Give
them a short, ordered path. Run none of the skills; the user decides.

## 1. Understand the problem first

Restate the problem in one sentence. If you can't, or it could mean two
different things, ask one question and stop. Routing a guess sends the user
down the wrong path.

## 2. Use only skills that exist here

Work from the skill list this session shows you: names and descriptions. Never
recommend a skill that isn't in it. A skill marked user-invoked runs only when
the user types it; say so, since the user has to remember it.

## 3. Place the problem in the stages it needs

Most problems need two or three of these, not all, and in this order:

| Stage | Use when | canasta skills | Others, if installed |
|---|---|---|---|
| Name it | The user can't name what they want, or the request is vague | `problem-clarification` | `reframe` (expert words), then `sharpen` (a deeper request) |
| Find out | A decision waits on facts nobody has checked | `research` | |
| Design | Shape matters before code: domain, boundaries, interfaces, system | `domain-modeling`, `architecture-review`, `architecture-scan`, `api-design`, `cli-design`, `system-design` | interface design and UI skills |
| Plan | The work has dependencies, risk or a handoff | `implementation-planning` | |
| Build | Behavior changes, or structure changes without behavior | `tdd`, `refactor`, a stack skill for the language | UI, animation and library skills |
| Verify | The change is done and needs evidence | `code-review-findings`, `security-scope-review`, `benchmark-readiness-review` | verification skills for the app |
| Write | Someone else will read it | `technical-writing`, `writing-issues`, `writing-pr`, `upstream-contribution` | copy skills for interface text |
| Close | The task is ending | `task-closeout`, `documentation-hygiene` | |

Skip a stage when the problem doesn't need it: a small, clear fix goes straight
to Build. When an installed skill fits better than the table, prefer it and
say why.

## 4. Answer

Give at most three skills, in the order to use them. For each:

- the name and what to type, for example `/reframe the shot feels flat`;
- why it fits this problem, tied to the user's own words;
- whether it runs only when typed or loads on its own.

Then one line on what the user will have at the end of the path. If no skill
fits, say so and suggest asking plainly; don't force one.
