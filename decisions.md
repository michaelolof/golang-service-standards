# Decisions

This records what was decided while writing the standard, and why it matters. The rule documents have the detail, so each row names its rule.

## Parked

These haven't been decided, and nothing enforces them yet.

| Question | Where it stands |
|---|---|
| How do dashboards receive metrics? (OBS-2) | Telemetry is ignored until a project explicitly needs it, then added where required. |
| Should gofi's OpenAPI mark an optional pointer with a spec, and a `[]byte`, as `nullable`? (DOM-1) | gofi v0.10.4 writes `null` for a nil `*TransferID` or a nil `[]byte`, but the document says the field is never null. Clients have to handle `null` on those fields until gofi changes. |

## Scope and ownership

| Question | Decision |
|---|---|
| Which projects does the standard cover? | Any Go project. It isn't tied to any company, host or product. |
| How do projects consume it, and how is it mandatory for agents? | A pinned `git subtree` copy, an `AGENTS.md` that `task check` protects, hooks and required CI ([10-adoption.md](10-adoption.md)). |
| Can a subfolder have its own `AGENTS.md`? | Yes, if a team wants one. `task check` doesn't look at it, so it's checked in review (ADO-3). |
| Can a `CLAUDE.md` hold its own text? | No. It's only the line `@AGENTS.md`, or a symlink to `AGENTS.md`, so there's one set of instructions (ADO-3). |
| How strict are we on existing projects? | Fix everything first, tests included (ADO-6, TEST-14). |
| Who owns the standard? | Michael Olofinjana (COL-13). |
| What's the difference between `completed` and `done`? | `completed` means fully implemented, tested, verified when possible, and meeting the requirement, and the agent marks it. `done` only comes from the engineer, by an explicit instruction, after reviewing a completion document. Neither depends on merging (COL-8, COL-9, COL-10). |
| How much work goes for review at once? | A whole workstream, implemented end to end, unless the engineer explicitly asks for part of it. A small change with no plan or task list entry gets a completion document for visibility, with no `done` step (COL-5, COL-9, COL-19). |
| Where do completion documents live, and in what format? | `completion/<topic>.html`, beside `implementation/`. Each is a standalone HTML file, because HTML presents and explains work better. Nothing depends on one, so the engineer can delete it at any time (COL-9, COL-18, COL-22). |
| How are research targets, proposals, plans and completion documents written? | As standalone HTML pages that read like a clear technical blog post: a walkthrough of the problem, the change and the reasoning, so the engineer can decide from the page alone, without a round of questions. Every change is shown as code: today's code with its source, what a caller sees before and after, the diff, the new code and its tests. A target has no code, so it shows every behaviour as an example instead (COL-22, RES-6). |
| Where do proposals and plans live? | `implementation/<topic>-proposal.html` and `implementation/<topic>.html`. A proposal small enough for one reply can stay in the chat. A plan written in Markdown before COL-22 stays as it is, unless the engineer asks for it to be converted (COL-16, COL-22). |
| When does a document need a diagram? | When the work changes how a request moves between services or components, or adds or changes states. Elsewhere, only where a diagram is clearer than text (COL-22). |
| What must a completion document show for code and data? | Every code block has syntax highlighting, with the colours inside the page. Any change to stored data gets its own Database section, with the schema, why it changed, values that changed meaning, reads and writes, and what happens to existing data (COL-9, COL-22). |
| Why do agents need Playwright MCP? | To check that a research target, proposal, plan or completion document displays properly before sending it. Playwright MCP blocks `file:` URLs by default, so the agent serves the folder locally first (COL-22). |
| Can a task depend on one further down the list? | No. A task can only depend on tasks above it. A dependency in another workstream that isn't `done` yet is a warning, not a blocker (COL-15). |
| How does an agent know whether work must account for existing users, deployments or data? | Each scope on the task list is marked `greenfield`, `existing` or `unconfirmed`. The engineer sets it when the task list or a task is written. The agent asks instead of assuming, and nothing is planned or changed while it's `unconfirmed` (COL-15). |
| How many subagents can a session use? | At most one at a time, only when it's justified, and the agent says why before starting it. Only the engineer's explicit instruction raises the limit (COL-20). |
| How are reported findings, decisions and concerns referred to? | Each gets a number that means one item for the whole conversation or document, and is never reused. The numbers are for the engineer to point at. The writer never uses one without saying what the item is (COL-21). |
| How often are published attacks and vulnerabilities checked? | At least every 7 days, against the project's primary dependencies and not their dependencies. Nothing runs on a timer, so `security-checks.md` records each run and the next work to start runs a check that's due (SEC-27). |
| Do implementation plans list their sub-tasks? | Yes. Every plan has a table in the task list's format, with temporary IDs that exist only in that plan (COL-17). |
| Who deletes implementation plans? | Only the engineer, on an explicit instruction. A finished plan, its proposal and its completion document stay in the folder, and so does everything in `research/` (COL-18). |

## Research

| Question | Decision |
|---|---|
| What comes before the task list? | Three steps: the north star, the research, and the engineer's approval. Each project has a north star, and each feature gets research that ends with the engineer approving its target. The task list is then the gap between that target and what exists (RES-1, RES-2, RES-12). Before this, the task list was the first place a feature appeared, so what the feature should be was decided from the code. |
| Where do the research rules live? | In a chapter of their own, 11, with their own prefix, `RES`. Not as COL-23 onward, because 09 takes a task from brief to `done`, and research comes before any task exists, with roles, files and a bar of its own. Not renumbered to sit before 09, because the numbers are file names, and renumbering would break every link and every project's `AGENTS.md`. |
| Where does research live? | `research/`, beside `tasklist.md`, `implementation/` and `completion/`: the north star at `research/northstar.md`, and one folder per feature. The north star sits in the folder because research is the layer judged against it (RES-1, RES-2). |
| What may research read? | The north star, the brief, the research folder's files its role reads, this chapter with the writing rules it points to, and sources outside the project. Never the project's code, tests, schemas, API descriptions, docs or plans, because a starting point holds the thinking to it. Not the standard's chapters on code either. A session starts in the folder that holds `research/`, and sets aside what a loaded instruction file says about the project. The world's real limits, such as law, contracts and money, come in through the brief and the north star (RES-3). |
| Does a target say how a feature is built? | No. It says what a user or caller can rely on, never which package, table, database or library. Choosing a technology is a proposal, made after the target and measured against it. Effort never decides a target (RES-3, COL-5). |
| What counts as evidence? | A source with its passage quoted from its own text, its version and the date it was read; a test anyone can run again; or, for what only the engineer knows, the engineer's word in the brief or the north star. Never a model's memory, a summary, or "the other one already checked it". Many fetch tools return a summary, so the page's own text is read with `curl` or a browser (RES-4). |
| Who does the research? | Four roles, each in its own session. The researcher writes the target, the critic checks each claim at its source, the red team tries to break the target, and the blue team, the researcher's side, answers with evidence. They share files, never conversations, and each writes only its own (RES-5). |
| One LLM or two? | Two different LLMs whenever the project can use two: the critic and the final audit on the other model from the researcher, and a red team on each. The brief records which. Fresh sessions of one LLM are the minimum, with one red team. A fresh session of the same model has missed holes a second model found, and a model favours its own writing (RES-5). |
| Why both a critic and a red team? | They answer different questions. The critic asks whether each claim is true, and the red team asks whether the target holds. A target can rest on nothing but true claims and still break (RES-7, RES-8). |
| May the red team propose fixes? | No. Its only job is to break the target. The blue team decides what changes, and proves it (RES-8, RES-9). |
| How are disagreements settled? | By evidence, in at most two rounds. The final audit, not the blue team, says whether each dispute is settled. What's still open is settled by the tie-break: what the engineer has said, this standard, the evidence, then the target's owner, and the other side stays in the target. Only a product or business call goes to the engineer, as one short entry: the recommendation first, then the other side, stated fairly. A matter of taste goes to the tie-break, unlike in the article the method comes from, because a disagreement between roles is the roles' to settle. Votes and confidence settle nothing (RES-10). |
| How do the files avoid a model favouring its own writing? | Files are named by role, never by model, and no file a role reads names a model. `roles.md` records which model and session played each role, for the engineer, and no role reads it. It was in the ledger at first, but every role reads the ledger in round 2 (RES-5, RES-11). |
| How are target items numbered? | The brief's prefix, `T` and a number, such as `PLACE-T2`. Each research has its own prefix, so an item's ID says which target it's in. A promise area's prefix isn't used, because two features in one area would share it (RES-2, RES-6). |
| Who checks the blue team's answers? | The critic and the red teams can dispute any answer in round 2. Then the final audit, on the other model where there are two, checks every fix, every rejection and every dispute. Its own findings get a round 2, which checks the answers to them (RES-9, RES-11). |
| Can a fix widen the target? | Only with the engineer's say. A fix that adds a target item, or anything beyond the brief, also goes to the engineer as a decision. A number the target sets with no source is marked as its own and listed in the Summary. In the trial, the blue team added a whole record service to answer three attacks, and only the final audit caught it (RES-9, RES-11). |
| What about changes after the last check? | The audit's round 2 is the last check, and the tie-break can still change the target after it. Each such change is marked "after the last check" where it's made, with the tie-break step that settled it, and the Summary lists them. A third check would break the limit of two rounds, and its own fixes would need a fourth. Forbidding changes would leave the tie-break's outcome unwritten. Unmarked, the engineer would take them as checked (RES-11). |
| Can a role be a subagent? | Yes, one at a time, started with only the role's prompt. Never a fork, which copies the researcher's conversation. The researcher works from the role's file, never from the report it sends back (RES-5, COL-20). |
| Who approves a target? | Only the engineer, by an explicit instruction, which the researcher then records in the target. Then the code is read, and the gap becomes tasks that each name their target items. An item the code already meets goes on the task list's "Already met" list with the flow that proves it (RES-12, COL-15). |
| Can the code change a target? | No. The code changes the path: the phases, the order and the plans. A target changes only when the north star or the world changes, the standard's owner keeps a rule that stands in its way, or the engineer decides. It changes through a revision the critic and the red team check again. The approved version is kept as `target-<date>.html`, marked `superseded` (RES-12). |
| What if a target item conflicts with a rule of this standard? | The code follows the standard, and the change goes to the standard's owner with the target's evidence (COL-1, COL-13). If the owner keeps the rule, the target is revised. A target can conflict with a rule here, because some rules fix what a caller sees: DATA-8 makes a reused idempotency key the general `conflict` kind, while the IETF draft says 422 (RES-12). |
| Does a research session run the security check? | No. It reads no project files, so the check stays due for the next session on the code (SEC-27, RES-3). |
| Does an existing project research the features it already has? | Yes. Each feature behind a task that isn't `done` is researched, in task-list order, before its next task is written. Work that's `done` isn't redone. Where it differs from the target, the gap becomes tasks (10-adoption). |

## Checks

| Question | Decision |
|---|---|
| Who writes the checks lint's own linters can't express? | The standard. They're analyzers in `lint/analyzers`, compiled into the same golangci-lint, and `tools/archcheck` for what needs the whole module or files that aren't Go. A project keeps no `internal/architecture` and writes no checking code. Before this, the standard asked each project for its own copy: three codebases enforced one rule set three ways, or not at all, and the largest copy broke on every rename, guarded against reading nothing with counts, repeated checks lint already made, and kept its exceptions in maps (TEST-13). |
| What may a check take from a project? | Nothing. The module comes from the package path, the layer from the folder under `internal/`, and each SDK's home from a table in the analyzer, built from ABS-7 and LAY-8. A rename in a project changes nothing in a check (TEST-13, LAY-7). |
| Where does an exception go? | On the line, as `//nolint:<analyzer> // reason`, agreed with the engineer (COL-7). There are no lists of exceptions. archcheck takes none: each finding is fixed, and a wrong one is a bug fixed in the standard (TEST-13). |
| How does a check prove it reads code? | Its fixtures: each analyzer has at least one case it reports and one it doesn't, and archcheck has a module where every check fires and one where none does. No check counts what it read (TEST-13). |
| Do two checks ever cover the same thing? | No. Where depguard, forbidigo or revive checks part of a rule, the analyzer leaves that part alone, and the rule's table names both. |
| Are the new checks warnings first? | No. Everything is on from the release. A project fixes each finding or records the exception at the site, and stays on the old version until its upgrade passes (ADO-6, ADO-7). |
| Are test files checked? | Partly. archcheck loads every kind's tag and checks: each handler file has its test file (TEST-15); each kind's tag and home, the `integration` tag on exactly the `_integration_test.go` files, and the file names in `test/flows` (TEST-1); flow files hold only tests, and no test function is left uncalled (TEST-19); flows and the harness set up only through boundaries (TEST-16); and the promises, the flows and the API description agree (TEST-18). Lint reads test files too, with every kind's tag. TEST-5, TEST-7 and TEST-10's `testdata` rule are for review, because no linter can judge them (TEST-13). |
| Is a finding on a test fixed like any other? | Yes. Lint and archcheck read every test, and each finding is fixed. Bringing a test up to 07 is its own change, never part of a refactor of the code it tests (TEST-14). |
| Who owns gofi's and enumx's conventions? | The libraries. `gofihandlers` checks gofi's GUIDELINES.md and `enums` follows enumx's declaration style; both live in `lint/analyzers` until the libraries publish their own (HTTP-1, DOM-6). |
| Does archcheck report a variable `.env.example` lists that no tag reads? | No. The file also lists variables for docker compose, and for SDKs that read the environment themselves, and a line in it has nowhere to record why. archcheck checks the other direction, every tagged variable listed, and review checks this one (LAY-13). |
| What does "project test" mean in an "Enforced by" column? | A test the project writes, of behaviour only a running test can show, such as the error body or two tenants. The rule says what it asserts. The column used to say "shared test" or "server test", which promised helpers the standard doesn't ship. Shared helpers for some are still to build (10-adoption). |
| Is `deadcode` a check? | For test code, yes: archcheck runs the same analysis over test code, with every kind's tag, and reports each function nothing calls (TEST-19). A test helper has no reason to wait for a caller. For production code, no, review. Some of what it lists is kept on purpose, such as a logger's `Debug` nothing calls yet, and a finding has no line to record why. 03's smells give the command. |
| Is SEC-5's typed scope checked by a machine? | No. Which repositories hold tenant data, and which type is a scope, differ per project, so it's for review (SEC-5). |

## Layout

| Question | Decision |
|---|---|
| Which config library? | `caarlos0/env/v11` (LAY-13). |
| What's the folder for business-agnostic packages called? | `foundation/` (LAY-6). |
| Where do shared helpers go? | In `foundation/`. They don't have to share a package (LAY-9). |
| When do migrations run? | At release only, with a schema-version check at startup (LAY-5). |
| What runs migrations? | A command in `cmd/tools/`. Each project chooses what it's built on (DATA-11). |
| How are binaries named? | Short roles: `api`, `admin-api`, `worker` (LAY-1). |
| Can one binary run several processes? | Yes (LAY-4). |
| Do transports call repositories directly? | Yes, when the capability has no service. A service exists only when it's justified and approved (LAY-6, HTTP-3). |
| What goes in `main.go`? | `main` and `run`, and nothing else. Configuration types go in `config.go`, wiring in `wire.go` (LAY-2, LAY-3). |
| How many adapter packages does one external system get? | One, named for the system. Each role (cache, lock, queue) is a file in it, over one client. A second package is only for a second implementation of the same port, such as a local fake (LAY-8, ABS-7, DATA-10). |

## Style

| Question | Decision |
|---|---|
| Which Go version? | The same across a team's projects, at least 1.26. |
| How do we handle pointers? | `new(v)`, plus one shared `Deref` if needed. |
| Does the integer-overflow check (gosec G115) block merges? | Yes. |
| Which function-shape limits apply? | No length or statement limit. Gates are complexity 20, nesting 4, 6 parameters including `ctx`, and 3 results. Readability is checked by STY-9. |
| How are required struct fields marked? | With a struct tag on the field, never a comment. Fields stay optional unless tagged. The `requiredtag` plugin checks literals (STY-3). |
| Which tags mark a field as required? | Each project configures its own. The standard's config uses `validate:required` and `lint:required`. |
| Which naming conventions? | `Store` and `Repo`, `<Op>Args` and `<Op>Result`, and UPPER_SNAKE enum values. |
| How does a logged error say who it affects? | With `subject_id` and `subject_ref`. The HTTP encoder defaults to the signed-in caller, and decorators name anyone else. Where the code can't know, it stays empty (ERR-13). |
| Are existing enum wire values frozen? | Not on a `greenfield` scope. On an `existing` scope, renaming one is a breaking change (STY-2, DOM-6, COL-15). |
| How are header fields in gofi schemas tagged? | Lowercase kebab-case, as the header is sent, such as `json:"idempotency-key"` (STY-4, gofi TAG-2). The lint config lets any lowercase kebab-case name through, because tagliatelle can't tell a header struct apart. |

## Domain

| Question | Decision |
|---|---|
| How is money stored? | Always in its smallest unit, as an integer. Each project picks an integer type that fits (DOM-2). |
| What underlies typed IDs? | `[16]byte`, the original type of both ULIDs and UUIDs, with text only at the edges (DOM-1). |
| Are domain types the one type used across every boundary? | Yes, between layers. `domain` imports no driver (DOM-4). |
| Are database schema types domain types? | No, whatever the database. A schema type is private to the repository, and its fields may use domain types (DATA-2). |
| Does enumx guarantee an order? | No. `Values()` comes from a map, so code that needs an order sorts (DOM-6). |
| Where may an interface be declared away from its consumer? | In `ports/` when several packages share it, in `foundation/` for the few every layer uses, such as `clock.Clock`, and in `jobs/` for the one producer port, `jobs.Enqueuer`. iface's `unused` check is off in all three, and `tools/archcheck` checks that something outside `ports/` and `jobs/` uses each of theirs (ABS-1, JOB-1). |
| Does gofi's `Deps` follow ABS-1's limit of 7 methods? | No. It has one accessor for each dependency, as gofi DEP-2 requires, and is the one interface with no limit. Its accessors may return interfaces. Its constructor returns a struct (ABS-1, ABS-2). |
| May a function return gofi's interfaces, such as `gofi.Router`? | Yes. ireturn allows them (ABS-2). |

## Errors and logging

| Question | Decision |
|---|---|
| How are stamps created? | By `task stamps`, which reads the clock, as the Unix time in milliseconds, wherever `__STAMP__` is written. Nobody types one, because agents told to read a clock still counted upward. A stamp has no meaning, so it's never ordered, numbered or versioned, and an edit may replace it (ERR-1). |
| Do we build linters for stamps and event names? | No linter. The compiler enforces a literal stamp and a constant event name (ERR-1, LOG-3). `task stamps:check` fails on a new stamp `task stamps` didn't hand out, or a new repeat. It only judges new stamps, so existing ones need no sweep (ERR-1). |
| Where do error kinds live? | All in `foundation/errkinds`, with no per-package kinds and no `<pkg>_` prefix. A kind is added only when code branches on it. A handler that wants its own client message keeps the general kind and adds `.WithMsg(...)` after checking it (ERR-5, ERR-7). |
| Does every error response include `retryable`? | Yes (ERR-7). |
| Are the errors from gofi's `c.Next()` and `c.Send()` wrapped? | No. Their errors go back unchanged, and lint's ignore list grows by those two methods only (ERR-3). |
| How are wrapcheck's gaps closed? | With the standard's own `wrapgaps` plugin, which reports direct returns in closures and generic calls, using wrapcheck's ignore lists. A plugin fails in the same lint run as wrapcheck, and wrapcheck skips closures on purpose (ERR-3). |
| What code does an unknown error get? | `UNHANDLED_SERVER_ERROR`, including a recovered panic. `INTERNAL_SERVER_ERROR` is for a 500 someone chose (ERR-7, ERR-11). |
| What does `httperr.Map` return? | `*httperr`, as `New` and `Wrap` do. There's no `HTTPError` interface (ERR-7). |
| How is a `ValidateAndBind` error returned? | Through `httperr.Map`, which keeps gofi's status and leaves gofi's text out of the error, because it can quote the request body (HTTP-3, ERR-7). |
| Does `httperr` have a `Newf`? | No. `fmt.Sprintf` stays banned in that package. `httperr.Wrap` with `errx.Newf` formats an issue (ERR-7, ERR-11). |
| What log level do 4xx errors get? | Warn (ERR-9). |
| Do log calls keep stamps? | Yes. The stamp is the first argument (where), and a constant event name follows `ctx` (what) (LOG-3). |
| How is the logger obtained? | It isn't. One process-wide logger, called through the `logger` package's functions. Nothing injects a `*slog.Logger`, except into `pkg/` libraries (LOG-1). |

## HTTP and background work

| Question | Decision |
|---|---|
| Which gofi version? | v0.10.4 or later. |
| Which handler style? | gofi's GUIDELINES.md: `<Operation>Handler` variables with `deps.MustGet(c)` (HTTP-1). |
| Is `OperationId` set? | No. The method and path identify the route (HTTP-5). |
| How do servers get limits? | One `r.Configure` call, with the usual `r.Listen` and `r.ShutdownWithContext` (SEC-17). |
| What's the default request timeout? | 30s, with longer limits on streaming and export routes (CTX-3). |
| Are inbound request IDs trusted? | No. The server generates every request ID and ignores `X-Request-ID` from the client. A reference the client chooses, such as an idempotency key, is a field in that endpoint's schema (HTTP-6). |
| What happens when a param can't be stored in its field? | A 500, and the handler doesn't run. |
| Does a failed assertion inside `Decode` that isn't on the input stay a 500? | Yes. |
| What's the background job contract? | One handler shape, `Handle(ctx, jobs.Job) error`, and each queue technology stays (JOB-1). |
| Where do job kinds and args live? | In `internal/jobs`, a flat layer beside `ports` that core, repositories, adapters and workers may import (JOB-1, LAY-6). |
| One producer port, or one per kind? | One: `jobs.Enqueuer`, taking a `jobs.Job` whose body is bytes. A kind's attempts, timeout and stream are registered once with the runtime (JOB-1). |
| Can a job carry its payload? | Only a hot-path job whose design needs it, said in its kind's doc comment. The payload moves as opaque bytes, sealed if sensitive, and is decoded once on the handler's side. The record stays the truth (JOB-1). |
| Can a sorted set index a business retry schedule? | Yes. The row stays the schedule, the sorted set is a hint the sweep repairs, and a schedule that runs out is a terminal state on the row, not a dead letter (JOB-2). |
| Where does the sweep live when the record and the queue are in different stores? | In core. It reads the record store through a repository and enqueues through `jobs.Enqueuer`. The queue adapter never reads the record store (JOB-3). |
| How does the record learn that its job was dead-lettered, or replayed? | Through core. The engine's `Config` takes an optional `DeadLettered` callback, called after the dead letter is written and before the message is acknowledged, and the composition root binds it to a core use case that marks the record, so the sweep skips it. Whatever replays a dead letter, the replay tool or an admin endpoint, calls a core use case that marks the record due again, then re-queues. The adapter only passes the callback on (JOB-3). |
| One stream per job kind? | No. Kinds share a stream when they share its claim idle time, delivery limit and concurrency, and a kind that needs different ones gets its own (JOB-4). |
| What is a dead-letter stream called? | `<service>:dlq:<queue>`, beside `<service>:ready:<queue>` and `<service>:due:<queue>` (JOB-4, DATA-10). |
| What stops a job writing to a tenant deleted while it ran? | A conditional write where one statement can check the tenant, otherwise a permit that deletion waits out. Drop and a cleanup that runs again aren't enough on their own (JOB-5). |

## Persistence

| Question | Decision |
|---|---|
| Can one statement write several tables, for example a transfer and its outbox row? | Yes, and it's the default on every database that can do it. A transaction is allowed only for a database limit, inside the repository, or for boundary writes beside exactly one use-case call (DATA-4). |
| What may stay outside the use-case statement? | Only a database limit, or a write to one of the recognised boundaries: a same-database job enqueue, a shared audit writer, or a shared idempotency store (DATA-4). The outbox event, the use case's own rows, and project repository methods that several use cases call aren't boundaries. |
| Can a project add its own boundary? | Only by recording it under `## This project's own rules` in its `AGENTS.md`, with the three tests answered: shared, owned and atomic. The standard reviews it for its closed list (DATA-4). |
| How is a boundary port marked? | Its interface embeds `txboundary.Port`, an empty interface in `internal/foundation/txboundary`. It's a type, not a comment, as required fields are marked with a tag (STY-3). Implementations and fakes don't change (DATA-4). |
| Why not leave it to review? | Review didn't catch it. One adopting service had a stated reason on 1 of its 63 core-opened transactions. `txshape` checks the shape instead (DATA-4). |
| Where is a transaction recorded? | In the implementation plan before work starts, and in the completion document after (COL-16, COL-9). |
| Where are queries declared? | Inside the method that runs them, unless several methods share them (DATA-5). |
| Can searches with many optional filters build SQL dynamically? | No need. Fixed queries return the same rows (DATA-5). |
| Are cursors signed? | They carry a filter fingerprint, with no signature (DATA-9). |
| How is "no cursor" written? | As the zero `Cursor`, checked with `IsZero()`, never a nil pointer. `Decode("")` returns the zero `Cursor` (DATA-9). |
| Do Redis queue keys have a TTL? | No. Item keys (cache, lock, rate limit, state) have one. A queue key (stream, schedule, dead-letter queue) states a bound instead, and versions its entries rather than its name (DATA-10). |
| Which records get a `Version` column? | Only those edited outside their state transitions. |

## Testing

| Question | Decision |
|---|---|
| Do we restructure existing tests? | Yes. Every test follows 07, existing ones included, through 10-adoption's recipe. A refactor changes a test only enough to compile, so the tests still show the behaviour stayed the same (TEST-14). `t.Parallel()` is optional (TEST-8). |
| Which style do new tests follow? | This chapter, like every test. "The style already in their package" kept old patterns spreading (TEST-14). |
| `require` or `assert`? | `require` only, for every new test. |
| How do table tests name an error kind? | A separate table per kind, for every new test. |
| How is test infrastructure started? | docker compose through `task test:up` (TEST-3). |
| How are database tests kept apart? | One database per package, created, migrated and dropped by the integration `TestMain`. A unique tenant and org per test. Nothing is reset (TEST-3). |
| Do HTTP handler tests use fakes or a real database? | Fakes, through the production route table (TEST-15). The SQL is proven by each repository's conformance suite against the database (TEST-6). |
| Why not test each route through the whole app and the database? | A rule tested twice costs time and points at nothing. One service moved 360 whole-app tests down to unit tests over fakes. Its unit suite went from 900 tests to 2,408, and still runs in 23 seconds (TEST-1). A promise to a caller is the exception (TEST-18). |
| What does a vendor mock enforce? | The vendor's documented contract, from its documentation. Never its business logic, which tests choose with mock headers (TEST-17). |
| When may a test assert an error's text? | When the text is the behaviour: a message a client or operator reads. An error with no kind, such as a config error, asserts its text, because nothing branches on it. Text only a developer reads is never asserted (TEST-4, ERR-5). |
| Where do flow tests live? | `test/flows`, with the `flow` tag (TEST-1). Every black-box suite is under `test/`, as LAY-1's tree shows, and the `layers` analyzer accepts no other folder. |
| Why is a promise tested twice? | Tested only once, at the lowest layer, each test confirms the code beside it, and nothing checks what a caller relies on. One service had about 3,800 passing tests while an approved business couldn't open an account. A promise is the one behaviour tested twice, on purpose (TEST-1, TEST-18). |
| Where does a test's expected value come from? | The promise, the feature's approved target, the API description, the feature document and the design. Never the code under test (TEST-18, COL-4, RES-12). |
| Does a flow check auth and tenancy? | Once per area, as the caller meets them, with keys issued the way callers get them. Each route's scope stays a handler test. A handler test signs in through fakes, so it can't show the production credential path (TEST-16). |
| May a flow seed rows? | No. Only an identity no API can create, in one harness file. Machinery no caller can reach is an integration test beside its code, where seeding is allowed (TEST-16). |
| How big is a test helper, and where does it live? | It does one thing, in the one home for its kind. Flow files hold tests only (TEST-19). |
| Why do flows have their own tag? | So each kind of test runs on its own. With one tag for both, no command could run integration tests without flows (TEST-1). |
| How is a shared fake set up? | The way production is: the capabilities, requirements and limits the real implementation declares, with the settings that ship. A parity test beside the real implementation fails when they differ. A test that needs something else changes the fake in its own body (TEST-6). |
| Is there a pause on restructuring existing tests? | No. TEST-14 used to pause it until the engineer lifted the pause per project. No project is paused, so the pause is gone: every project brings its tests to 07, lint reads test files, and archcheck takes no exception for an existing test (TEST-14). |
| Where is miniredis allowed? | Anywhere. |

## Deliberately not in the standard

| Topic | Why |
|---|---|
| Rejecting unknown JSON fields | gofi only reads fields in the schema, so unknown fields never reach a handler. |
| `default` tags in form bodies | No form needs them. gofi's guide says they're ignored. |
| Treating ID types as strings in gofi | Not needed. One spec per ID type works. |
| Fixing errx's two known bugs | The rules already avoid both ([04](04-errors.md#known-errx-bugs)), so the standard is complete either way. |
| Database settings such as Scylla tablets, and host details such as how to trust a provider's certificate | These belong to each deployment. The rule that TLS checks stay on in production stays (SEC-14). |
