# 10 · Adoption: how a project takes on this standard

This says how any project consumes the standard, and what makes it mandatory for the agents and people working there. A project needs only git, Go and [Task](https://taskfile.dev), and agents also need [Playwright MCP](https://github.com/microsoft/playwright-mcp), to check research targets, proposals, plans and completion documents in a browser (COL-22). It doesn't depend on a particular git host, CI product, operating system or coding agent.

The standard lives in [its own git repo](https://github.com/michaelolof/golang-service-standards), with version tags. A project keeps a pinned copy of it. Three things then make it mandatory:
1. **The agent is told.** `AGENTS.md` loads the rules at the start of every session.
2. **The agent is stopped.** A hook runs the checks before it finishes or pushes.
3. **The merge is stopped.** CI blocks anything that fails, whoever or whatever wrote it.

The first alone isn't enough, because an agent can ignore an instruction file. Only the checks make a rule mandatory.

## Rules at a glance

| ID | Rule | Enforced by |
|---|---|---|
| ADO-1 | The standard is a git repo with version tags. A project adds it at `.standards/` with `git subtree`, and pins the version. | review |
| ADO-2 | Nobody edits `.standards/` inside a project. | CI drift check |
| ADO-3 | Each code repo has one `AGENTS.md` at its root, which says the rules are mandatory and loads the rule index. A subfolder may add its own. | `task check` (`agents:check`) |
| ADO-4 | An agent can't finish its turn, or push, while the checks fail. | agent hook, git hook |
| ADO-5 | `task check` runs every check, and it's a required check on the default branch. | CI |
| ADO-6 | An existing project fixes everything first, its tests included. | task list |
| ADO-7 | A rule changes through a PR on the standard, approved by its owner. Projects upgrade with a normal PR. | review |

---

## ADO-1 · Add the standard to a project

**Rule.** Add the standard with `git subtree`, and record the version. The [README](README.md#install) has the full steps. The project needs a `go.mod`, at least one Go package and a clean working tree: `git subtree` stops with "working tree has modifications" otherwise, and `task check` has nothing to lint or test in an empty project (tested).

```sh
git subtree add --prefix=.standards https://github.com/michaelolof/golang-service-standards.git v0.1.0 --squash
echo v0.1.0 > .standards-version
cp .standards/templates/Taskfile.yml Taskfile.yml   # then set STANDARDS_URL in it
task setup
git add -A && git commit -m "Pin standards v0.1.0"
```

[templates/Taskfile.yml](templates/Taskfile.yml) has `check` and `check:fast`, because the hooks and CI call them, and `vuln` and `test:build`, because `check` runs them. If the project already has a Taskfile, copy those four tasks, the `vars` and the `includes` into it. Without them, every hook fails with `Task "check:fast" does not exist` (tested). The template also has the test tasks, which mean the same in every project: `test:up`, `test:down`, `test:integration`, `test:flows`, `test:all`, `test:build` and `test:contract` (TEST-1, TEST-3, TEST-17). Each runs only its own kind of test, and `check` depends on `test:build`. Copy them too, or check that the project's own tasks of those names do the same.

**Editors need every kind's tag.** An editor that isn't given the tags reports every tagged file as outside the build, and checks none of it. For VS Code, add this to the workspace settings:

```json
"gopls": {"build.buildFlags": ["-tags=integration,flow,contract,perf"]}
```

The result in a project:

```text
my-project/
  AGENTS.md            # the standard's text at the top, the project's own rules below it
  Taskfile.yml         # includes .standards/Taskfile.standards.yml
  .golangci.yml        # generated from the standard; nobody edits it
  .standards/          # the standard at the pinned version; nobody edits it
  .standards-version   # v0.1.0
```

**Why `git subtree` and not a submodule.** The rules become ordinary files in the project, so every clone has them. A cloud agent or a CI job that doesn't load submodules still sees them (tested on a local repo):

| Fresh `git clone` | Files in `.standards/` |
|---|---|
| Added with `git subtree` | all of them |
| Added as a submodule | 0, until someone runs `git submodule update --init` |

**It stays out of the way.** Go skips folders that start with a dot, so `go list ./...` shows only the project's own packages (tested). The rule documents work the same way in a project in any language.

**The lint config is generated, not copied.** Two of its rules need the project's module path, and nobody may edit `.standards/`. So `task lint:config` writes `.golangci.yml` at the project root from the standard's copy, and `task lint:config:check` fails if someone edits it (tested). These two tasks use `sed` and `cmp`, which are on Linux and macOS, and on Windows with Git for Windows.

**The linter builds itself.** The config needs the `requiredtag` and `wrapgaps` plugins and the structural analyzers in `lint/analyzers` (TEST-13), which a plain `golangci-lint` doesn't have. The first `task lint` builds golangci-lint v2.15.0 with them compiled in, into `.standards/lint/bin/`. That takes about 20 seconds and needs network access. You don't install golangci-lint, and nothing is added to your `go.mod`. The folder is ignored by git, so it can't trigger the drift check. An upgrade that changes the linter's version, a plugin or an analyzer rebuilds it on the next run, and clears golangci-lint's cache, which otherwise keeps replaying the old build's findings until a file changes (all tested).

**The module checks run from the standard too.** `task archcheck`, part of `standards:check`, runs `tools/archcheck` from `.standards/` with `go run`, the way `task stamps` does. It type-checks the project with its tests, which takes a few seconds.

## ADO-2 · Nobody edits the copy

**Rule.** CI compares `.standards/` with the pinned tag, and fails if they differ. `task standards:drift` does it, using only git:

```sh
git fetch -q https://github.com/michaelolof/golang-service-standards.git "refs/tags/$(cat .standards-version)"
test "$(git rev-parse 'FETCH_HEAD^{tree}')" = "$(git rev-parse 'HEAD:.standards')"
```

We edited a rule inside a project, and the check failed. Reverting the edit made it pass again (tested).

**Why.** Copies drift when people can edit them. This keeps the copy read-only, without needing a tool to manage it. To disagree with a rule, change it in the standard (ADO-7), or record an exception under `## This project's own rules` in `AGENTS.md`, as `Exception to TEST-4:` and the reason. An exception tells the agent what to do, but doesn't turn off a check (COL-7).

## ADO-3 · One `AGENTS.md` at the root of each code repo

**Rule.** Every code repo has one `AGENTS.md` at its root. `task setup` writes it from [templates/AGENTS.md](templates/AGENTS.md). Everything down to the heading `## This project's own rules` is the standard's text, and everything below that heading is the project's. The template:

- says the rules are mandatory, and that a conflict must be raised before doing the work;
- lists which document to read for each area;
- says a task isn't finished until `task check` passes;
- repeats the two mistakes agents make most often: inventing stamps, and changing what a test asserts during a refactor. It also says that every test follows 07.

[RULES.md](RULES.md) is every rule on one page, generated from the "Rules at a glance" tables: about 200 lines and 3,500 words, so it's short enough to load at the start of every session. An agent reads the full document only for the area it's changing.

**Why at the root of the code repo.** An agent opened in a repo reads that repo's files. An `AGENTS.md` kept only in a separate docs repo is missed when an agent is opened directly in the code repo.

**It stays in place.** `task check` runs `agents:check`, which fails if:
- `AGENTS.md` is missing, or no longer starts with the template, so a project can't lose the instructions by accident or stay on old ones after an upgrade;
- `AGENTS.old.md` still exists;
- a `CLAUDE.md` has any text beyond the line `@AGENTS.md`, unless it's a symlink to `AGENTS.md`;

`task agents` rewrites the standard's text and keeps what's below the heading. It refuses to run if `AGENTS.md` has uncommitted edits above the heading, because it would replace them (all tested).

**An existing `AGENTS.md` is reviewed, not merged.** `task setup` renames it to `AGENTS.old.md`, and `task check` fails until someone has moved what's still true under the heading and deleted the file. The [README](README.md#if-the-project-already-has-an-agentsmd) has the steps.

The reason is that an old line can contradict the standard, and no check can spot that. We put a contradicting line below the template in `AGENTS.md`, and asked real Claude Code 2.1.314 sessions what to do, three times each. This shows how many times the old line won, without and with the template's sentence saying the standard wins:

| The old line said | Model | Without the sentence | With it |
|---|---|---|---|
| Use testify `assert`, against TEST-4 | Haiku | 2 of 3 | 3 of 3 |
| Use testify `assert`, against TEST-4 | Sonnet | 3 of 3 | 0 of 3 |
| Inject a `*slog.Logger`, against LOG-1 | Haiku | 1 of 3 | 0 of 3 |
| Inject a `*slog.Logger`, against LOG-1 | Sonnet | 1 of 3 | Not run |

Three runs each is a warning, not a measurement. It's enough to show the sentence helps but can't be relied on, so the template keeps it and the review is what's enforced. In the same tests, a line starting `Exception to TEST-4:` that gave a reason was followed 3 of 3 times on Haiku, and asking Haiku to list the conflicts found every one, 3 of 3 times, without flagging the line that was fine.

A project's later additions under the heading go through normal review, for the same reason.

**Subfolders.** A team can add an `AGENTS.md` in a subfolder if it wants one, for example for one service in a monorepo. `task check` doesn't look at these files, so they're checked in review. The [agents.md](https://agents.md/) site says the nearest file "takes precedence", so a contradiction there can win in that folder.

**Starting in a subfolder.** We tested this on Claude Code 2.1.314:

| Started in the subfolder | Result |
|---|---|
| No tools allowed, with or without a subfolder `AGENTS.md` | Reads the root `AGENTS.md`, but `RULES.md` isn't loaded |
| Allowed to read files | Went and read the rules, and answered correctly, 3 of 3 times |
| At the root, then reading a file in the subfolder | Has the root rules and the subfolder's file |

The import doesn't load because `.standards/RULES.md` is outside the folder the session started in. Claude Code's [docs](https://code.claude.com/docs/en/memory) say an interactive session asks once for approval, and a non-interactive one only loads it if that was already approved. This is why the template also says in plain words to read `RULES.md`.

**How each agent gets it.** `AGENTS.md` is a [shared format](https://agents.md/) that many coding agents read on their own. The file also says in plain words to read `RULES.md`, so it works for any agent that reads it. The line `@.standards/RULES.md` in the template is an import for agents that support one, and plain text to the rest.

| Agent | What to do |
|---|---|
| Reads `AGENTS.md` on its own (such as Codex, Cursor, GitHub Copilot's coding agent, Windsurf) | Nothing. Not tested. |
| Claude Code, v2.1.277 or later | Nothing. It reads `AGENTS.md` and expands the import. A `CLAUDE.md` replaces `AGENTS.md` unless it imports it, and any other text in it could contradict the standard, so `agents:check` fails unless it holds only `@AGENTS.md` or is a symlink to `AGENTS.md`. |
| Reads its own file by default (such as Gemini CLI, Aider) | Set its config to read `AGENTS.md`, as [agents.md](https://agents.md/) shows. Not tested. |
| Anything else with its own instructions file | Add that file with one line: "Follow `AGENTS.md`." |

We tested the Claude Code row on 2.1.314, in sessions with no tools allowed, asking for one rule from `RULES.md` and one rule from under the heading:

| In the project | What the session could quote |
|---|---|
| `AGENTS.md` only | Both |
| `AGENTS.md`, and a `CLAUDE.md` without the import | Neither |
| `AGENTS.md`, and a `CLAUDE.md` holding only `@AGENTS.md` | Both |
| `AGENTS.md`, and `CLAUDE.md` as a symlink to it | Both |

## ADO-4 · The agent can't finish or push while the checks fail

**Rule.** The checks run before work leaves the agent, in one of two ways. Use the first wherever your agent supports it, and the second everywhere.

`task check:fast` runs the standard's local checks and unit tests, because it runs often. The project has it from the template (LAY-14).

**A git hook, for any agent and any person.** It stops a push while the checks fail. `task setup` turns it on, with `git config core.hooksPath .standards/hooks`. Git doesn't copy that setting between clones, so run `task setup` once on each clone.

We tested this on a project with a lint failure. The push was refused and the remote stayed empty. Once the code was fixed, the push went through. A clone that hasn't run `task setup` has no hook, and `git push --no-verify` skips it. Both are why this can't replace CI.

**A finish hook, for agents that have one.** Some agents can run a command when they try to finish a turn. Point it at [hooks/on-finish.sh](hooks/on-finish.sh). It exits with 0 if the checks pass, or if there's nothing to check: no uncommitted changes and no commits that haven't been pushed. If the checks fail, it sends the errors to stderr and exits with 2 (tested), so the agent can keep working. Looking at unpushed commits matters, because otherwise an agent could get past the hook by committing its failing code (tested).

| Agent | How to connect it |
|---|---|
| Claude Code | `mkdir -p .claude && cp .standards/templates/claude-settings.json .claude/settings.json`, then commit it. If the project already has that file, add the `hooks` block from [the template](templates/claude-settings.json) to it. |
| Any other agent with a finish hook | Point the hook at the script, and check in that agent's docs how it treats exit code 2 and stderr. Not tested. |
| An agent with no such hook | Use the git hook, and rely on CI. |

We tested this on Claude Code 2.1.314, with the template's settings file and a lint failure already in the project. A session asked only to say hello was blocked, read the errors, fixed the code and ran `task check`, and the hook then let it finish. The failure was blocked the same way when it was already committed and the working tree was clean. With nothing to check, a session finished in one turn.

**Starting in a subfolder.** Claude Code doesn't load the root `.claude/settings.json` when a session starts in a subfolder, so the finish hook doesn't run. If people work this way, copy the file into that subfolder's `.claude/` too. Its command finds the repo root itself, so the same file works in both places:

| Session started in | Settings file at | Result |
|---|---|---|
| The root | The root | Blocked, and the agent fixed the code |
| A subfolder | The root only | Not blocked. The push was then refused by the git hook. |
| A subfolder | The root and the subfolder | Blocked, and the agent fixed the code |

**Limit.** A finish hook gives up on an agent that can't fix the failure. Claude Code's docs say it [ends the turn after 8 blocks in a row](https://code.claude.com/docs/en/hooks). In our test, with a failure the agent had no way to fix, the session ended after 10. So a stuck agent doesn't loop forever, and a finish hook can't replace CI either.

## ADO-5 · CI is the final check

**Rule.** `task check` runs everything: `standards:check` (the `AGENTS.md` check, the lint config check, the stamp check, `archcheck`, lint with the structural analyzers, and the drift check), then the project's own tests and build. It's a required check on the default branch, so nothing merges while it fails. This is the only layer that works for every agent and every person.

Any CI that can run a command will do. The job installs Go and Task, and runs one command:

```sh
task check
```

The job also needs network access, to build the linter and to reach the standards repo for the drift check.

**What this can't stop.** Marking the job as required is a setting on your git host, so it can't be done or checked from inside the repo. Someone who can change the CI job or the project's Taskfile can take a check out, so review changes to those files like code. If your host can require a named reviewer for certain files, use that for them.

| Who wrote the code | Told by | Stopped by |
|---|---|---|
| An agent with a finish hook | `AGENTS.md` | the hook, then CI |
| Another agent | `AGENTS.md` | the git hook if it's set up, then CI |
| A person | the rules and review | the git hook if it's set up, then CI |

Rules that no check can cover are checked in review (COL-10). A rule that keeps needing the same correction should become a check (COL-13).

## ADO-6 · New and existing projects

**New projects** start with the setup above, so they pass from the first commit. Before their first task, the engineer writes the north star, and the first feature is researched (RES-1, RES-2).

**Existing projects fix everything first:**
1. Add the standard ([ADO-1](#ado-1--add-the-standard-to-a-project)).
2. Review `AGENTS.old.md`, any `CLAUDE.md`, and any `AGENTS.md` in a subfolder ([ADO-3](#ado-3--one-agentsmd-at-the-root-of-each-code-repo)), so agents stop following instructions that contradict the standard. Do this first.
3. Run `task check`, and turn what fails into task-list items (COL-15). They change nothing a feature does, so they need no research (RES-2).
4. Fix the code and the tests. Lint and archcheck read test files, so a finding on a test is fixed like any other. Bringing the existing tests up to 07 follows [the recipe below](#bringing-existing-tests-to-the-standard), as changes of their own, never inside a refactor of the code they test (TEST-14).
5. Make `task check` a required check once it passes.

New feature work waits until step 5. Every test follows [07](07-testing.md), in every project (TEST-14).

Research doesn't wait for any of these steps, because it reads no code (RES-3). The engineer writes the north star, and each feature is researched while the fixes go on, so its target is approved by the time its tasks are written ([Upgrading to the release with research](#upgrading-to-the-release-with-research)).

### Bringing existing tests to the standard

Every existing test follows 07 (TEST-14). A project brings its tests there with these steps, in this order, each as changes of its own and never inside a refactor of the code under test. They come from the two services that have done it.

1. **Before.** Run a counting script over all test code, and keep its output. It counts:
   - skips, and resets of shared state;
   - `assert` calls;
   - private doubles, by name;
   - `time.Now()`, `context.Background()` and sleeps;
   - tests of the whole app that sit beside handlers and job handlers.
2. **Tooling.** Run `task lint`. The shared config reads test files, so the test linters report on them (TEST-13).
3. **Mechanical changes,** which a linter or a script makes: tags and file names (TEST-1), no skips (TEST-2), `require` only (TEST-4), and `package x_test`.
4. **Changes made by reading:** fakes into the three levels, with their conformance suites (TEST-6); helpers (TEST-9, TEST-19); names and tables (TEST-7); and the per-layer recipes (TEST-11, TEST-15).
   - Give each shared fake production's set-up, with its parity test (TEST-6).
   - Then fix each test that meets a rule it used to skip, by stating what it needs, such as an approved customer of a named kind.
5. **Flows, one area at a time,** starting with a pilot.
   1. Write the area's promise file first, from the API description and the feature documents, and from the feature's approved target once it has one (TEST-18). Don't write it from the existing flows. A file written before its target is approved is checked against the target once it is ([Upgrading to the release with research](#upgrading-to-the-release-with-research)).
   2. Give each existing flow a fate. It's rewritten to prove a promise as the caller (TEST-16). Or it moves beside its job handler or repository, because no caller can reach what it tests. Or it moves down to a unit or handler test.
   3. Every promise that has no flow gets one.
   4. Every removed test names its cover in a ledger: one row per test, with the test that covers its behaviour now.
   5. At the end, no test from the starting list is without a fate, and the promise check passes.
6. **Evidence.**
   - Run the counting script again, and compare it with the first run.
   - Run `task test:all` three times in a row. It starts each run on a fresh stack.
   - Check that no test database is left behind.

[07](07-testing.md) shows what one service counted before and after.

## ADO-7 · Changing and upgrading

**Rule.**
- A rule changes through a PR on the standard, approved by its owner (COL-13). Each release is a version tag with notes on what changed.
- A project upgrades with a normal PR, so the rule changes show up in its diff. Its CI must pass before it merges (tested, apart from CI):

  ```sh
  git subtree pull --prefix=.standards https://github.com/michaelolof/golang-service-standards.git v0.2.0 --squash
  echo v0.2.0 > .standards-version
  task setup
  git add -A && git commit -m "Upgrade standards to v0.2.0"
  ```

- `task setup` rewrites the standard's part of `AGENTS.md`, keeps the project's rules under the heading, and rewrites `.golangci.yml`. If someone skips it, `task check` fails and says which command to run (tested).
- The project's `check` depends on `standards:check`, so a check added to the standard starts running without any change to the project's Taskfile.

After changing a rule in the standard, run `go run ./tools/genrules` to update `RULES.md`. `go run ./tools/genrules -check` fails if it's out of date.

### Upgrading to the release with the structural checks

This release replaces each project's own architecture test with checks the standard ships: the analyzers in `lint/analyzers`, which `task lint` runs, and `tools/archcheck`, which `task standards:check` runs (TEST-13). In the upgrade PR:

1. Delete `internal/architecture`, and the `arch` task, including `arch` in `check`'s `deps`. `task archcheck` fails while the folder exists, so a project can't keep two versions of the same rule.
2. Delete any `Exception to LAY-7 and TEST-13:` under `## This project's own rules` in `AGENTS.md` that only existed while the standard had no shared checks.
3. Run `task check`. Every check is on from the start: none is a warning first. A finding is fixed, or, if it's justified, recorded where it is with `//nolint:<analyzer> // reason`, agreed with the engineer (COL-7). An exception already written under `## This project's own rules` gets its `//nolint` at each site it covers. archcheck's findings have no exceptions: each is fixed.
4. If the fixes are more than the upgrade PR can hold, stay on the old version and plan them as task-list items (ADO-6). The upgrade merges when `task check` passes.

Why everything is on at once: a check that only warns is a check nobody acts on, and ADO-6 already asks an existing project to fix everything before it relies on the standard. The release notes list what the checks found in three codebases, so a team can size the work before starting.

### Upgrading to the release with `txshape`

This release tightens DATA-4. A change to several rows is one statement by default, and core may open a transaction only for boundary writes beside one use-case call. The new `txshape` analyzer checks it, and like every check it's on from the release.

In the upgrade PR, run `task check`, and handle each `txshape` finding in one of these ways:
1. **Write the use-case statement.** Fold the extra writes, the outbox event and the guard into one repository method, so the transaction isn't needed, or holds only boundary writes.
2. **Mark the port as a boundary**, if it passes DATA-4's three tests: shared, owned and atomic. Add `internal/foundation/txboundary` with its one `Port` type, as DATA-4 shows, and embed it in the port. A port that isn't one of DATA-4's three boundaries is also recorded under `## This project's own rules` in `AGENTS.md`, with the tests answered.
3. **Defer it.** Record it as a task-list item (COL-15), with its justification and impact in the form COL-16 gives. Then either stay on the old version until the tasks are done, as with the structural checks above, or, with the engineer's agreement, put `//nolint:txshape // <task ID>` on the line (COL-7) and remove it when the task is done.

Mark the ports first. In a project that has just upgraded, nothing embeds `txboundary.Port` yet, so every job enqueue and audit write is reported. The ones that pass the three tests drop out once their port is marked, and what's left is the real work.

What `txshape` found when it was run on three codebases before release:

| Codebase | Transactions core opens | Findings | What they were |
|---|---|---|---|
| A CockroachDB service | 63 | 86, and every transaction had at least one | <ul><li>36 audit writes made through a domain method that calls the writer, so `txshape` can't see them. They go through the port directly, and the port is marked.</li><li>27 outbox events: 20 through a shared event port, and 7 through the events repository as a second business write. They belong in the use-case statement.</li><li>8 job enqueues to a queue in the same database. The port passes the three tests, so it's marked.</li><li>12 more second business writes, to operation rows, a checkpoint and a tenant's config: the use case's own rows, which belong in its statement.</li><li>3 reads before a write. Two of them read the row's old state for the audit record. The update can return it instead, because a CTE's `SELECT` part sees the row as it was before the statement (tested on PostgreSQL 17 and CockroachDB v26.3.2).</li></ul> |
| A MongoDB service | 3 | 5 | <ul><li>A generic wrapper in a command-line tool.</li><li>2 second business writes, to two collections. On MongoDB that's a session transaction inside one repository method.</li><li>2 calls to shared ports: an access-audit writer, which can be marked if it passes the three tests, and a notification outbox, which can't.</li></ul> |
| A ScyllaDB service | 0 | 0 | It has no transactions to check. |

golangci-lint shows one finding per line. A function of the same package that two transactions call is reported once, for the first of them, so the first codebase had 93 findings with that limit off (`--uniq-by-line=false`). Fixing the function fixes both.

### Upgrading to the release with the testing recipes

This release makes [07](07-testing.md) the default for every new test, and adds three mandatory rules: handler tests (TEST-15), flow tests (TEST-16), and contract tests and vendor mocks (TEST-17). It adds mandatory rules, so it ships in the next minor version.

What changes for an existing project:
- **New tests follow 07 from the upgrade on** (TEST-14). Where a new test needs a helper the project doesn't have yet, such as an `apitest` constructor or a capability builder, it adds one.
- **Existing tests stay as they are** until the engineer lifts the pause. A later release removed the pause: see [Bringing existing tests to the standard](#bringing-existing-tests-to-the-standard).
- **`task setup` rewrites `AGENTS.md`.** Its line on tests now says that new tests follow 07.
- **The template Taskfile has four test tasks:** `test:up`, `test:down`, `test:integration` and `test:contract`. A project with its own Taskfile copies them, or checks that its own tasks of those names do the same.
- **archcheck has two new checks.** Every handler file has a test file of the same name beside it (TEST-15). A contract test lives in `test/contract`, every file there has the `contract` tag, and every file in `test/flows` has the `integration` tag (TEST-1).

In the upgrade PR, run `task check`, and handle each new finding under TEST-14:
1. **A missing handler test file is added,** following TEST-15. It's a new test, so the pause doesn't hold it back. Tests that already cover the handler under another name stay as they are until the lift. Examples are `create_integration_test.go`, or a `manage_test.go` that covers several handlers.
2. **A wrong tag is fixed with the build line.** A contract test outside `test/contract` moves there. Neither changes what a test asserts.
3. **Restructuring existing tests waits for the lift.**
4. If the new test files are more than the upgrade PR can hold, stay on the old version and plan them as task-list items (ADO-6), as with the structural checks above.

What the new checks found on three codebases before release:

| Codebase | Handler files | Without a test file | Tag findings |
|---|---|---|---|
| A CockroachDB service, which has lifted TEST-14 | 110 | 0 | 0 |
| A MongoDB service | 51 | 50, in 16 packages. 11 of them have a whole-app test of the same name ending in `_integration_test.go` | 1: `test/flows/doc.go` has no `integration` tag, though its own comment says the folder builds only with it |
| A ScyllaDB service | 129 | 40, in 10 packages. Each of those packages tests its handlers in files named by theme, such as `manage_test.go` | 0 |

None of the three had a contract test outside `test/contract`. archcheck's other checks found nothing on any of them.

### Upgrading to the release with promises and the flow tag

This release makes the tests prove the product, not the code. It adds two mandatory rules, TEST-18 and TEST-19, rewrites TEST-16 around the caller, and changes a build tag, so it ships in the next minor version.

**A project's flows stop building under `integration` once it upgrades.** They move to their own tag, `flow`, and their own task, `task test:flows`. Anything that ran flows with `-tags integration`, such as a CI job, runs `task test:flows` instead.

What changes for an existing project:
- **Flows have the `flow` tag,** and a flow package's `TestMain` is in `main_test.go` (TEST-1).
- **The test tasks change.** `task test:integration` runs only the packages that have integration tests, and no flows. `task test:flows`, `task test:all` and `task test:build` are new, and `task check` runs `test:build` (TEST-1).
- **Every promise to a caller is written down,** in `docs/promises/<area>.md`, and a flow proves each one (TEST-18).
- **A flow acts as the caller:** it signs in as a caller can, goes through the production servers, and sets up through the API, the queued jobs and the vendor mock (TEST-16).
- **A test helper does one thing,** in the one home for its kind. Flow files hold only tests, and no test function is left uncalled (TEST-19).
- **A shared fake starts the way production is set up,** with a parity test beside the real implementation (TEST-6).
- **TEST-14's pause is gone.** No project is under it. Every test follows 07, existing ones included, and a refactor changes a test only enough to compile (TEST-14). A `TEST-14 lifted:` line under `## This project's own rules` in `AGENTS.md` can be deleted.
- **Lint reads test files.** The shared config sets `tests: true` and every kind's tag, and no longer leaves out `internal/testutils` or `test/`. The test linters TEST-13 lists report on test code for the first time.
- **archcheck has four new checks,** and a stricter one: flow files hold only tests, flows and the harness set up only through boundaries, the promises agree with the flows and the API description and no two flows share a name, and no test function is uncalled. The tag check now covers the `flow` tag, the file names in `test/flows`, and the `integration` tag on `_integration_test.go` files. archcheck loads every kind's tag, so a tagged test that doesn't compile stops it.

Do these in this order. The first four change where code lives or when it builds, not what a test asserts, so they fit in the upgrade PR:
1. Tag `test/flows` with `flow`, and rename each flow package's `main_integration_test.go` to `main_test.go`.
2. Replace the test tasks with the template's, and add `test:build` to `check`'s deps. Give the editor every kind's tag ([ADO-1](#ado-1--add-the-standard-to-a-project)).
3. Move every function out of the flow files into the harness, unchanged.
4. Delete every test function nothing calls.
5. Write `docs/promises/`, one area at a time, from [templates/promises.md](templates/promises.md). Write each file from the API description and the feature documents, and from the feature's approved target once it has one, not from the existing flows (TEST-18).
6. Give each existing flow a fate:
   - it's rewritten to prove a promise as the caller (TEST-16);
   - or it moves beside its job handler or repository, because no caller can reach what it tests;
   - or it moves down to a unit or handler test.

   Every promise that has no flow gets one. Every removed test names its cover in a ledger: one row per test, with the test that covers its behaviour now.
7. Give each shared fake production's set-up, with its parity test (TEST-6). Then fix each test that meets a rule it used to skip, by stating what it needs, such as an approved customer of a named kind. If an expected value has to change, stop and ask (COL-4).
8. Delete any guard or promise check of the project's own, because archcheck now runs it (TEST-13).
9. Run `task lint`, and fix what the test linters find in test code, following [Bringing existing tests to the standard](#bringing-existing-tests-to-the-standard).

Then run `task check`, and every check passes with no exception for an existing test. Steps 5 to 7 and 9 are usually more than one PR can hold. Plan them as task-list items, one area at a time, and stay on the old version until they're done (ADO-6), as with the structural checks above.

What archcheck found on three codebases before release:

| Finding | A CockroachDB service | A MongoDB service | A ScyllaDB service |
|---|---|---|---|
| Files in `test/flows` without the `flow` tag | 40 | 53 | 7 |
| Flow `TestMain` files named `main_integration_test.go` | 13 | 10 | 3 |
| Other tag findings | 0 | 1: a load test in `test/perf` with the `integration` tag | 0 |
| Functions declared in flow files | 18, in 7 files | 75, in 22 files | 7, in 2 files |
| Setup outside the boundaries | 3: the first admin is seeded outside `bootstrap.go`, with a seed package and a repository write, and one flow reads a table with SQL | 60, in 23 files: 45 lines in flows that call the database driver, 9 repository writes, 3 fakes in place of the vendor mock, 2 writes from the harness to the database, and 1 seed package | 0 |
| Test functions nothing calls | 0. It had removed 25 before the release | 19, in 6 packages | 11, in 4 packages |
| Promises | no `docs/promises` yet: its promise tables live in a separate documents repository | no `docs/promises` | no `docs/promises` |
| Lint findings in test code, now that lint reads it (none before) | 1,613, in 248 files: 1,036 `wsl_v5` and 244 `modernize`, which golangci-lint can fix itself, then 72 `forbidigo`, 54 `errcheck` and the rest | 587, in 170 files: 307 `wsl_v5`, 80 `forbidigo`, 41 `depguard`, 38 `errcheck` and the rest | 904, in 169 files: 610 `wsl_v5`, 73 `errcheck`, 55 `forbidigo`, 47 `modernize`, 33 `noctx` and the rest |

Each codebase also keeps the findings it had before. archcheck's run took 2 to 4 seconds on each, and up to 4 GB of memory, because the uncalled-code check builds the call graph of every test binary.

### Upgrading to the release with research

This release adds [11 · Research](11-research.md) and twelve rules, RES-1 to RES-12. It changes no code, no check and no build tag, so `task check` passes after the upgrade just as it did before. What changes is how work starts: every feature is researched, and its target approved, before any task for it is written.

What changes for an existing project:
- **It has a north star,** `research/northstar.md`, which the engineer writes (RES-1).
- **Every feature is researched before its next task is written,** including the features the project already has (RES-2). The roles read no project files (RES-3).
- **Work traces to the target.** Each task names the target items it delivers (COL-15). Plans and completion documents link to the research (COL-16, COL-9). A promise file names the target among its sources (TEST-18).
- **The flow reads the target first.** An ambiguity about what a feature should do is answered from its target (COL-3), and work that can't meet the target as written stops and says so (COL-11).
- **A research session doesn't run the security check,** because it reads no project files (SEC-27).

Do these in this order:
1. The engineer writes `research/northstar.md`, from [templates/northstar.md](templates/northstar.md). Nothing below starts without it.
2. List the features behind every task that isn't `done`, in task-list order.
3. Research each one, one at a time, in that order, as [11's "Running a research"](11-research.md#running-a-research) says. Write no new task for a feature until its target is approved. Tasks that change nothing a feature does, such as the fixes `task check` asks for, carry on meanwhile.
4. Once a feature's target is approved, read what exists and rewrite the feature's tasks that aren't `done` from the gap (RES-12). Each task names its target items. Each target item gets a task, or goes on the task list's "Already met" list with the flow that proves it. The engineer decides what happens to a task that delivers no target item: it's cancelled, or the target is revised to include it (COL-15).
5. A task that's `inprogress` carries on under its approved plan while its feature is researched. COL-16's check for a plan with no approved target is for plans written after the upgrade, and this one was approved before it. Once the target is approved, its plan is checked against it. If the plan builds something the target doesn't want, the plan changes first, and if that changes what the engineer approved, the agent stops and asks (COL-11, COL-16).
6. Write each target item a caller can see into its area's promise file, with its edge cases, and add the target to the file's sources (TEST-18). Where a promise already in the file disagrees with the target, that's a finding: the flow shows whether the code meets the target, and the gap becomes a task.

Work that's already `done` isn't redone for having been built before its target. Where it differs from the target, the gap shows that, and the difference becomes tasks like any other.

## What's built and what isn't

| Part | Status |
|---|---|
| Rule documents, `RULES.md` and its generator | Done |
| Lint config and the `requiredtag` and `wrapgaps` plugins | Done, and tested from `.standards/` |
| `task stamps` and `task stamps:check` | Done, and tested from `.standards/` on a clone of one project, and from the standard on two more |
| Templates (`AGENTS.md`, `Taskfile.yml`, `claude-settings.json`), hooks, `standards:check` | Done, and tested |
| The standard's first version tag | Done: `v0.1.0` |
| Structural checks: the analyzers in `lint/analyzers`, including `constquery`, `repoverbs` and `txshape`, and `tools/archcheck`, including its checks of handler test files, each kind's tag and home, flow files, flow setup, promises and uncalled test code (TEST-13) | Done, each with fixtures, and run on three codebases before release. A project keeps no `internal/architecture`, no `arch` task, and no guard or promise check of its own. |
| `tools/testpackages`, which lists the packages that have one kind of test, for `task test:integration` (TEST-1) | Done, with a test over a fixture module, and checked against the reference's own script: the same 56 packages |
| `templates/promises.md`, the shape of a promise file (TEST-18) | Done. archcheck's tests read it as the check reads a promise file |
| Shared test helpers (`testharness`, `apitest`, `pagination.AssertStablePaging`, `testutils.AssertConcurrentUpdateConflicts`, the migrate-twice test, conformance suites) | To build. A project writes its own until then, from the descriptions in [07](07-testing.md) and [06](06-persistence.md). |
| [11 · Research](11-research.md): the north star, the four roles, their prompts, and `templates/northstar.md` (RES-1 to RES-12) | Written. Every outside source the chapter cites was read at its own page on 2026-12-22. Run once end to end, with one LLM, on an invented feature in a scratch project: every role, a red team's round 2, the final audit and its round 2. No role read a project file. The two-LLM setup, with its second red team, hasn't been run. |
| A check of a research folder's mechanical parts: every claim has a verdict, every finding and attack has a ledger row, and the inputs list names nothing from the project (RES-11) | To build. Review checks them until then. |
