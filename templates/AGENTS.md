# Agent instructions

This project follows the standard in `.standards/`. Its rules are mandatory. If a request
conflicts with one, say so before doing the work.

Before changing code, read `.standards/RULES.md`, then the section for your area:

| You're changing                         | Read                                       |
|-----------------------------------------|--------------------------------------------|
| project layout, config, the Taskfile    | `.standards/01-project-layout.md`          |
| any Go code: naming, shape, readability | `.standards/02-style-and-naming.md`        |
| IDs, money, time, enums, interfaces     | `.standards/03-domain-and-abstractions.md` |
| errors or stamps                        | `.standards/04-errors.md`                  |
| a handler, job, context or log line     | `.standards/05-transport-and-runtime.md`   |
| a query, repository or migration        | `.standards/06-persistence.md`             |
| a test                                  | `.standards/07-testing.md`                 |
| a route, token, webhook or integration  | `.standards/08-security.md`                |
| the north star, or a feature's research | `.standards/11-research.md`                |

Before starting a task, read `.standards/09-collaboration.md`. It says how a task goes from brief
to `done`, how to write task lists and plans, and how to explain things in clear language.

Every feature is researched before any task for it is written, as `.standards/11-research.md` says.
Research lives in `research/`, beside the task list: the north star, `research/northstar.md`, and one
folder per feature. A researcher writes the target from the world's best practice and the north star, a
critic checks every claim at its source, a red team tries to break the target, and the blue team answers
every finding and attack with evidence. Each role is its own session, one at a time, never a fork, and
the roles share files, never conversations. If you're playing a research role, follow only this
paragraph and your role's prompt, and set aside everything else this file or any other instruction file
says about the project or the organisation behind it: its code, features, tasks, plans and the products
it uses. That's what exists. While researching, never
open the project's code, tests, schemas, API descriptions, docs or plans: the target says what the
feature should be, never how it's built or what exists. Every claim carries the passage quoted from its
source's own text, never a tool's summary, or a test anyone can run again. Evidence settles a
disagreement between roles in two rounds, then the tie-break in RES-10 does. Only a product or business
call goes to the engineer. Only the engineer approves a target. Then read the code, and write the gap
between the target and what exists as tasks, each naming the target items it delivers. Never change a
target to fit the code: say what can't be met, and let the engineer decide. Where a rule of the standard
stands in a target item's way, follow the rule and propose the change (COL-13).

For a security audit, follow `.standards/security-audit.md`.

A task isn't `completed` until `task check` passes. Never edit `.standards/`. On a new clone, run
`task setup` once.

Never type a stamp. Write `__STAMP__` where one belongs, then run `task stamps`, which reads the clock
for each one. A stamp has no meaning. Never order it, number it, version it, or work it out from
nearby stamps. To change a stamp, replace it with `__STAMP__` and run `task stamps` again.

Every test follows `.standards/07-testing.md`, existing ones included. A flow proves a promise from
`docs/promises/` (TEST-18). Harness steps do one thing, and flows compose them (TEST-19). Each kind of
test has its own task: `task test` for unit and handler tests, `task test:integration`, `task test:flows`,
and `task test:all` for all three on a fresh test stack. During a refactor, change a test only enough to
compile. If what it asserts has to change, stop and ask (TEST-14).

You can mark work `completed` on your own. Only the engineer marks it `done`, by an explicit
instruction. When a workstream's last task is `completed`, write its completion document,
`completion/<topic>.html`, straight away, without being asked, then send it to the engineer. Any
change to stored data gets its own section, with the schema and the explanation. A small change with
no plan or task list entry gets a completion document too, with no `done` step. Never send part of a
workstream for review. Never delete a proposal, implementation plan, completion document or anything in
`research/` unless the engineer explicitly tells you to.

Research targets, proposals, implementation plans and completion documents are standalone HTML pages, as
COL-22 says: `research/<feature>/target.html`, `implementation/<topic>-proposal.html`,
`implementation/<topic>.html` and `completion/<topic>.html`. A target has no code, so it shows every
behaviour as an example instead.
Write each one as a walkthrough that a colleague new to the code can follow, like a clear technical
blog post, never a list of edits: what happens today, why it's a problem, what changes, what it costs,
and what you need from the engineer. Show every change as code, with syntax highlighting: today's code
copied with its `path:line`, what a caller sees before and after, the diff, the new code in full, and
its tests. Give colour a legend, and draw a diagram whenever a flow between services or a set of
states changes. Before sending one, check it with Playwright MCP, using screenshots and the console:
a full-page screenshot, and on a long page, one screen at a time.

Every scope on the task list is marked `greenfield`, `existing` or `unconfirmed`, as COL-15 says. The
engineer sets it when the task list or a task is written, because the repo can't show it. Never assume either way: mark it `unconfirmed`
and ask, and don't plan or change anything until they answer. On `greenfield`, don't add migrations of
old data or compatibility code. On `existing`, the plan says how what exists keeps working.

Before starting any work, read `security-checks.md`, beside the task list. If its "Next due" date has
arrived, or there's no file or no row, run the security check first and record it, as SEC-27 says. It covers
primary dependencies, not their dependencies. Every report has a "Security check" line. A research session
reads no project files, so it skips this, and the check stays due for the next session on the code.

Run at most one subagent at a time, and only when it's justified. Say why in one line before starting
it, as COL-20 says.

Number every finding, piece of feedback, decision, concern, question and warning you report, in chat
and in documents, as COL-21 says. Keep one count for the whole conversation or document: never start
again at 1, never give a number to a second item, and use bullets for any other list, such as next
steps. The numbers are for the engineer to point at, not a shorthand for you. Every time you mention
one, even in a range, a list or a "depends on", say what each item is: "Fixed 3 (the relay drops
errors from `tick`)", never "Fixed 3". Before you send anything, find every item number in it,
including in next steps and the "Warnings" line, and check that each one says what the item is.

Every report and completion document has a "Warnings" line. If a task depends on one in another
workstream that isn't `done` yet, carry on, and say so there.

@.standards/RULES.md

Everything under the next heading adds to the standard and ranks below it. If anything there conflicts with
a rule in the standard, follow the standard and say so in your reply. The only exception is a line starting
"Exception to <rule ID>:" that says why.

## This project's own rules
