# 11 · Research: what a feature should be, before it's built

The other documents say how code is written, and [09](09-collaboration.md) says how a task gets from a brief to `done`. This one comes before both. It settles what a feature should be before any task for it exists. It asks how the best in the world do it and what the project is for, not what its code does today. The code comes in afterwards, to measure how far it is from that target.

**Why it comes first.** Everything in 09 starts from the code. COL-3 reads it before anything else, and a plan opens with the code today. That's right for deciding how to change the code, and wrong for deciding what it should become. A target written after reading the code describes the code, the same way a test written from the code checks what the code does (TEST-18).

**The layers.** Research adds three steps in front of 09's flow: the north star, the research, and the engineer's approval. Nobody reads the code until the target is approved:

```text
Layer        File                              Settles                                         Rules
North star   research/northstar.md             why the product exists, and what great means    RES-1
Research     research/<feature>/               what the feature should be                      RES-2 to RES-11
Approval     research/<feature>/target.html    the engineer approves the target                RES-12
─────────────────────────────── the code is read from here on ───────────────────────────────
Task setup   tasklist.md                       the gap between the target and what exists      COL-15
Plan         implementation/<topic>.html       how a task closes part of the gap               COL-16
The work     tests, code, completion           09's flow, to `done`                            COL-2 to COL-22
```

`research/` sits beside `tasklist.md`, `implementation/` and `completion/`: at the root of the docs repo, or of the code repo if the project has no separate docs repo.

**Roles.**
- **The engineer** is 09's engineer. They set the north star, write each research brief, make the product and business calls that evidence can't, and approve the target. Nobody else can do any of these.
- **The researcher** finds how the world does the feature, and writes the target.
- **The critic** checks that every claim in the target is true, at its source.
- **The red team** tries to break the target.
- **The blue team** defends the target. It answers every finding and every attack, with evidence. It's the researcher's side: the researcher's own session, or a fresh session on the same model.

Each role is its own session: one conversation with one LLM, from its start. The roles share files in the research folder, never conversations.

## Rules at a glance

| ID | Rule |
|---|---|
| RES-1 | Every project has a north star, `research/northstar.md`: who the product serves, the one outcome that shows it works for them, the goals with their measures and the order they win in, and what it will never do. The engineer sets it, and every target is judged against it. |
| RES-2 | Every feature is researched, and its target approved, before any task for it is written. The engineer starts the research with a brief, and everything it produces lives in `research/<feature>/`. |
| RES-3 | Research isn't anchored on what exists. Its roles read the north star, the brief and sources outside the project, never the project's code, docs or plans. A target says what a feature does, never how it's built, and effort never decides it. |
| RES-4 | The bar is "show me". Every claim carries evidence: a source's own text with its passage and date, or a test anyone can run again. A claim without it is unverified, and nothing rests on it. |
| RES-5 | Four roles, each in its own session: the researcher, the critic, the red team and the blue team. They share files, never conversations, and each writes only its own. Two different LLMs whenever the project can use two. No file a role reads says which model wrote what. |
| RES-6 | The researcher writes the target, `research/<feature>/target.html`: how the world does it, and each target item with the goal it serves, the claims it rests on and its edge cases. |
| RES-7 | The critic checks every claim at its source and marks it true, partly true, false or unverified. It gives its strongest objection even when it agrees, lists what it checked, and never edits the target. |
| RES-8 | The red team's only job is to break the target, with concrete attacks. It fixes nothing. With two LLMs there are two red teams, and neither ever reads the other's file. |
| RES-9 | The blue team answers every finding and every attack: fixed, with the change proved, or rejected with evidence. A defence nobody needs is dropped. |
| RES-10 | Evidence settles a disagreement, in at most two rounds. What's still open is settled by the tie-break, and the other side stays in the target. Only a product or business call goes to the engineer, as one short entry: the recommendation first, then the other side, stated fairly. |
| RES-11 | The ledger records every round. Before the target goes to the engineer, the critic audits it for anything dropped, softened, unsupported or left open. Which model played each role is in `roles.md`, which no role reads. |
| RES-12 | Only the engineer approves a target. Then the code is read, and the gap between the target and what exists becomes the task list. The code changes the path to the target, never the target. Where a rule of this standard stands in a target item's way, the code follows the standard, and the rule goes to the standard's owner. |

---

## RES-1 · The north star

**Rule.** Every project has one north star: `research/northstar.md`. It's short, one page, and it says:

| Section | What it says |
|---|---|
| Header | Who owns it (the engineer), and the date it last changed. |
| Who it serves | Each kind of user or caller, and what they come to the product to get done. |
| The one outcome | The single outcome that shows the product works for them, and how it's measured. |
| Goals | A few goals, each with how it's measured, in the order they win when two conflict. |
| What great looks like | For each goal, who sets the bar in the world today, so research knows what it's measured against. Research isn't limited to them. |
| Never | What the product will never do, even if a user asks for it. |
| Fixed by the world | What no feature can change: law and regulation, contracts and commitments, money. Each line has its source, or says "from the engineer" for what only they know. |

**The engineer sets it, and changes it.** Its goals are product and business decisions, which belong to the engineer (09's roles). An agent can draft it when asked, but nothing in it stands until the engineer says so, and no agent changes it on its own.

**Every target names the north star's date.** That's the version it was judged against. When the north star changes, the engineer says which targets to revise (RES-12).

Here's one. It's invented, for the orders API in [templates/promises.md](templates/promises.md). [templates/northstar.md](templates/northstar.md) is the shape to copy.

```markdown
# North star: Orders

**Owner:** the engineer. **Last changed:** 2026-12-14.

## Who it serves
- **Apps that sell to their own customers.** They call the API to place, pay for and cancel orders, and want
  a checkout that works the first time.
- **Buyers,** who order through those apps. They never see us. They want to be charged once, for what they chose.
- **Operators,** who answer an app's questions about an order.

## The one outcome
Every order a buyer means to place is placed exactly once, and paid exactly once.
**Measured by:** orders placed or paid twice, and orders a buyer placed that were lost, per million. Both 0.

## Goals, in the order they win
1. **A buyer is never charged twice, and never loses an order they meant to place.** Measured by the outcome.
2. **An app builds a working checkout in a day, from the docs alone.** Measured by the time from an app's
   first key to its first paid order.
3. **An operator can explain every order:** who placed it, when, and each change since. Measured by the
   questions operators couldn't answer, per month.

## What great looks like
- Goal 1: the payment providers apps already trust, and the IETF's work on retrying requests safely.
- Goal 2: the APIs apps already build on in a day.

## Never
- We never hold a buyer's card details. A payment provider does.
- We never change an order's price after it's placed.

## Fixed by the world
- Our first app's contract says a retry never places a second order. (from the engineer)
- Each order is kept for 6 years after it's paid. (from the engineer: the finance team's rule)
```

**Why.** Research measures a feature against something. Without a north star, "best practice" means whatever the best-known provider does, and a target copies it whether or not it serves this product. Two of Marty Cagan's four product risks can't be judged without one: *value risk*, "whether customers will buy it or users will choose to use it", and *business viability risk*, "whether this solution also works for the various aspects of our business" ([SVPG, "The Four Big Risks", 4 December 2017](https://www.svpg.com/four-big-risks/)). The order the goals win in does for the whole project what a brief's "Priority" line does for one task (COL-2).

**How it's checked.** The engineer checks it, because only they know whether it's true. These go back:
- a goal with no measure, or goals with no order;
- a "Fixed by the world" line with no source and no "from the engineer";
- a north star an agent changed without the engineer's instruction;
- a target that doesn't name the north star's date.

## RES-2 · Research comes first

**Rule.** Every feature is researched, and its target approved by the engineer (RES-12), before any task for it is written on the task list. That includes a feature the project already has, when it's about to change. The research says what it should be, and the gap says what to change. A small change that isn't on the task list (COL-5) follows the same rule: if it changes what a feature does, it waits for the feature's target.

A feature is something a user or caller can do, named the way they'd say it: "placing an order", "cancelling a transfer", "a daily spending limit". A layer or a component isn't a feature, for the same reason it isn't a phase (COL-15). "The order repository" can't be researched, because no user does anything with it.

Work that doesn't change what a feature does needs no research. That covers a fix to the build, a fix that `task check` asks for, an upgrade of a library, a refactor with the tests green, bringing existing tests up to the standard, and a bug fix that brings the code back to what the feature already promises. If fixing a bug changes what the feature should do, the feature is researched first.

**The brief.** The engineer starts each research with a brief: `research/<feature>/brief.md`. A short one is fine; a missing one is not (as COL-2 says for a task).

```text
Feature:   Placing an order
Prefix:    PLACE
Serves:    goals 1 and 2 in the north star of 2026-12-14
Question:  What should placing an order promise an app whose request fails, or whose answer never
           arrives, and which sends it again?
Fixed:     Our first app's contract says a retry never places a second order. (north star)
Not this:  cancelling and refunding an order. Each gets its own research.
Setup:     two LLMs
```

| Field | What it says |
|---|---|
| Feature | What a user or caller can do, in their words. |
| Prefix | The letters for the target items' IDs, such as `PLACE` for `PLACE-T1`. No other research in the project uses them, so an item's ID says which target it's in. A promise area's prefix, such as `ORD`, isn't used, because two features in one area would share it. |
| Serves | The north star's goals, and its date. |
| Question | What the research must settle. Several are fine. |
| Fixed | The north star's "Fixed by the world" lines that apply to this feature, and anything more it must respect, each with its source. |
| Not this | What the research leaves out, and where it goes instead. |
| Setup | One LLM or two (RES-5): two whenever the project can use two. It never names them. |

**The folder.** Everything a research produces lives in its own folder:

```text
research/
├── northstar.md                the north star (RES-1)
└── placing-an-order/
    ├── brief.md                the engineer's brief (RES-2)
    ├── target.html             the target (RES-6)
    ├── critique.md             the critic's verdicts, its round 2 and the final audit (RES-7, RES-11)
    ├── red-a.md                red team A's attacks, and its round 2 (RES-8)
    ├── red-b.md                red team B's, when there are two LLMs
    ├── ledger.md               the blue team's answers, round by round (RES-9, RES-11)
    ├── roles.md                which model and session played each role; no role reads it (RES-5)
    └── tests/                  each script that's evidence (RES-4)
```

The target is HTML, because the engineer decides from it, like a proposal or a plan (COL-22). The rest are Markdown: they're working records the roles write and read, like `tasklist.md`.

**Why.** Deciding what to build and deciding how to build it are different questions, and the second can't be answered well before the first. Without this layer, the first place a feature appears is the task list, so the task list decides what the feature is, from the code. One project's first task list did exactly that. It put the runtime, provider routing and a broad provider adapter ahead of the first feature anyone could use, and correcting it cancelled four tasks (COL-15). Cagan again: "Assessing the product risks is the first thing we do when we're trying to discover a solution worth building" ([SVPG, "Product Risk Taxonomy", 10 July 2023](https://www.svpg.com/product-risk-taxonomies/)).

A MongoDB service shows research done without this shape. Its docs have a `research/` folder with four documents, 9,570 lines in all. Each asks which database to use, which is a question about how. Each lists the project's own specification and proposal among its inputs. None records anyone checking its claims. All of this comes from reading the four documents.

**How it's checked.** A person checks it in review. These go back:
- a task on the task list, or a small change, that changes what a feature does with no approved target;
- a research with no brief, or a brief with no question;
- a prefix another research already uses;
- a "feature" that's a layer or a component.

## RES-3 · Research isn't anchored on what exists

**Rule.** The target says what the feature should be. What the project has today stays out of it, until the target is approved (RES-12).
- **What the roles read:** the north star, the brief, the research folder's files their role reads (RES-5), and sources outside the project (RES-4). From this standard, they read this chapter and the writing rules it points to: COL-14, COL-21 and COL-22 in 09. Nothing else.
- **What they never read:** the project's code, tests, schemas, migrations, API descriptions, promise files, feature docs, task list, proposals, plans, completion documents, or another feature's research. That holds even to check a fact. A fact about the project is a fact about what exists.
- **Who can't be a role:** a session that has read anything this rule says the roles never read. Start a fresh one.
- **Where a session starts:** in the folder that holds `research/`, and in the docs repo if the project has one, because it holds no code. Agent tools load an instruction file such as `AGENTS.md` by themselves. A role sets aside what such a file says about the project or the organisation behind it: its code, features, tasks, plans and the products it uses. That's what exists. Its prompt says so, and so does `AGENTS.md` (10).
- **The world comes in through the brief and the north star.** Law, regulation, a contract and a budget are real limits, and the engineer states them. A business commitment, such as a provider the project has signed with, is one of them if the engineer puts it there.
- **A target says what, never how.** It says what a user or caller can do and rely on, in their words: what they send, what they see, and what happens when something fails. It names no package, table, database, queue, library or framework. Choosing those is a design choice, made after the target in a proposal that measures each option against it (COL-5, COL-22).
- **Effort never decides it.** "That's hard with our database" is a fact about what exists, and so is how long something would take. Cost to the business, such as keeping a key for 7 days instead of 1, is a viability question, and it belongs in the target with its evidence.
- **The target lists its inputs:** every file and source the researcher read. The critic checks the list (RES-7).

Research also leaves the security check alone. SEC-27's check protects the code, and a research session reads no project files, so the check stays due for the next session that works on the code.

**Don't.** A target item written after reading the code. Its reason is what exists:

> **PLACE-T4 · Keys are kept for 24 hours.** The `idempotency_keys` table already expires rows after 24 hours, and changing it would need a migration.

**Do.** Start from the goal and the world:

> **PLACE-T4 · An app can send an order again for 7 days, and it's still never placed twice.** The north star's first goal is that a buyer never loses or doubles an order, and a phone that was offline for two days still retries (A-2). Stripe removes keys "after they're at least 24 hours old" (C-2); Adyen keeps them "for a period of 7 to 14 days after first submission" (C-4). How long to keep them is decision 1.

**Why.**
- **A starting point holds thinking to it.** The UK Ministry of Defence's *Red Teaming Handbook* calls this anchoring: "the prompt acts like an anchor and the individual typically fails to adequately adjust their thinking away from this starting point". It warns that "a well-established approach or set of procedures" can lead a team to "misapply a wrong solution to a problem or not make sufficient adjustments to a previously used solution" (3rd edition, June 2021, paragraphs 5.7 and 5.8, page 35). Today's code is that kind of starting point.
- **This standard has already paid for the same mistake once.** Tests written from the code checked what the code did. One service had about 3,800 passing tests while an approved business couldn't open an account (TEST-18). A target written from the code makes that mistake one step earlier: it approves what exists.
- **Whether it can be built is the next layer's question.** Cagan's *feasibility risk* is "whether our engineers can build what we need with the time, skills and technology we have" ([SVPG, 2017](https://www.svpg.com/four-big-risks/)). That's the question the gap answers once the target is set, by reading the code (RES-12). Asked during research, it turns the target into a description of the code.
- **The source of the rule.** The article this chapter's method comes from keeps a standing rule: "one version of everything, and effort never decides a design" (Nosa Obaseki, ["Two models, one bar"](https://oteseki.substack.com/p/two-models-one-bar), 21 December 2026).

**How it's checked.** The critic checks the target's inputs and its reasons (RES-7). A person checks it in review. These go back:
- an input from the project in the target's list, or a claim whose source is the project;
- a target item that names a package, table, database, queue, library or framework;
- a reason that's about effort, or about what the code has today.

## RES-4 · The bar: show me

**Rule.** Every claim carries evidence. A claim without it is unverified, and nothing in the target can rest on it. Every role is held to the same bar, for its own work and for everyone else's.

A claim is any statement about the world that the target relies on: what a standard says, what a provider does, what a law requires, what works and what fails. Each has an ID, `C-1`, `C-2` and so on, and the target lists every one in its Claims section.

**What counts as evidence.**

| Evidence | What it gives |
|---|---|
| A source | Who published it, its title, its version or date, the section, the passage quoted from its own text, the link, and the date it was read. |
| A test | A worked example, a calculation or a simulation. The script is in `research/<feature>/tests/`, with the command and its output, so anyone can run it again. |
| The engineer's word | Only for what only the engineer knows, such as a contract, a commitment or a budget. It's in the brief or the north star, marked "from the engineer". |

**Which source.**
- A claim about what someone does cites their own document: a provider's docs, a standard's text, a regulator's rules. It never cites someone else's account of them.
- A claim that something works, or fails, cites a standard, a peer-reviewed paper, a published postmortem or a test.
- "Best practice" needs a standard that says so, or at least two independent leaders who do it. One provider doing something is that provider's practice.
- A draft is cited as a draft. An Internet-Draft isn't a standard yet, and the claim says so.
- A blog, a forum answer or a vendor's marketing can lead to a source, but it isn't one on its own.
- Cite the current version. If practice has moved on since, say so.
- Say why each provider used as an example was chosen: the north star names it under "What great looks like", it leads its field, or it's the one that does the thing being shown. A provider chosen because the session already knew the organisation uses it is anchoring (RES-3).

**Read the page's own text.** Many tools that fetch a web page give back a model's summary of it, not the page. Read the text itself, with a tool that returns it as it is, such as `curl` or a browser, and quote from that. A PDF's text comes out with a PDF reader. A claim backed only by a summary is `unverified`.

**What isn't evidence.**
- What a model remembers, however sure it is: "it's well known that…".
- A summary, from a search tool, a fetch tool or another agent.
- "The other one already checked it."
- How many agree, or how confident anyone sounds.
- Anything in the project (RES-3).

**Quote the passage.** A bare link makes the critic read the whole page to find the claim, and pages change. The quote, the section and the date read pin down what the claim rests on.

```text
C-3  A server refuses a known key sent with a different payload, with a 422.
     Source:  IETF, "The Idempotency-Key HTTP Header Field", draft-ietf-httpapi-idempotency-key-header-09
              (Internet-Draft, standards track, published 21 November 2026), section 2.7: "If there is an
              attempt to reuse an idempotency key with a different request payload, the resource SHOULD reply
              with an HTTP 422 status code".
     Link:    https://www.ietf.org/archive/id/draft-ietf-httpapi-idempotency-key-header-09.html
     Read:    2026-12-22
```

In COL-14's terms, a claim is **reported** until the critic has checked it, and then it carries the critic's verdict.

**Why.**
- **Half-truths are the danger.** The article this method comes from counted its own reviews: "Across more than 20 checks and over 400 claims, only about 1 in 20 was flat-out false. About 1 in 3 was partly true: right about the code, but overstated or missing a condition" (Obaseki, 2026). Its rule for both models is the one this chapter uses: "One bar for both of them: show me."
- **A summary changes the facts.** It happened while this chapter was being written (tested). A web search asked about Adyen's idempotency keys and a "minimum period 7 days". It came back saying Adyen's page gives keys "a minimum period of 7 days". The page says keys "are valid for a period of 7 to 14 days after first submission", and the word "minimum" isn't on it ([Adyen, "API idempotency"](https://docs.adyen.com/development-resources/api-idempotency), read 2026-12-22). The summary gave back the question's words as the source's. A critic reading that summary would have marked the claim true.
- **Most of the sources are grey.** Provider docs and engineering posts aren't peer-reviewed. Software engineering's guidelines for reviewing them treat that as a reason to judge each source's quality, not to leave such sources out (Garousi, Felderer and Mäntylä, "Guidelines for including grey literature and conducting multivocal literature reviews in software engineering", *Information and Software Technology* 106, 2019, pages 101–121).

**How it's checked.** The critic checks every claim (RES-7). A person checks it in review. These go back:
- a claim with no ID, no passage, no version or no date read;
- a passage that came from a summary, not the source's own text;
- "best practice" resting on one provider;
- a target item resting on a claim that isn't `true`, or on the part of a `partly true` claim that doesn't hold.

## RES-5 · Four roles, each in its own session

**Rule.**
- **Four roles do the research:** the researcher, the critic, the red team and the blue team, as described at the top of this chapter.
- **Each is its own session,** started fresh, with nothing in it but the role's prompt ([Running a research](#running-a-research)). The roles share files in the research folder, never conversations. The critic never sees how the researcher reasoned, only what it wrote. The blue team is the one exception: it's the researcher's side, so it can be the researcher's own session.
- **Each role writes only its own files.** Nobody edits another role's file. A role can keep scratch copies outside the project, such as a page it downloaded to read. Nothing rests on them: a claim quotes its passage, and a test lives in `tests/`.

  | Role | Writes | Reads |
  |---|---|---|
  | Researcher, and the blue team | `target.html`, `ledger.md`, `tests/` | the north star, the brief, the critique, the red team files, and sources outside the project |
  | Critic | `critique.md` | the north star, the brief, the target, the ledger, and the sources and tests the target cites. For the final audit, everything in the folder but `roles.md` |
  | Red team A | `red-a.md` | the north star, the brief, the target, the critique and the ledger |
  | Red team B | `red-b.md` | the same as red team A, but never `red-a.md` |
  | Whoever starts a role | its row in `roles.md` | nothing it needs for this |

- **Two different LLMs, whenever the project can use two.** The critic runs on the other model from the researcher, and so does the final audit. There are two red teams, one on each model. With one LLM, every role is a fresh session of it, and there's one red team. A second model helps because it's different: it was trained differently, so it misses different things. It still has to be strong.
- **No file a role reads says which model wrote what.** Files are named by role, never by model, and the target, the critique, the red team files and the ledger never name a model. Whoever starts a role, the engineer or the researcher's session, writes the model, its version and the session in `roles.md`. No role reads it.
- **One role at a time** (COL-20), in the order [Running a research](#running-a-research) gives.

The engineer can start a role in a new session, or the researcher's session can start it through a tool that starts another agent or another LLM. Either way, the new session gets the role's prompt and the folder's path, and nothing from the researcher's conversation. So a fork, which starts with a copy of the conversation, never plays a role. A role started by a tool sends a report back into the researcher's conversation when it finishes. Its prompt asks it to report only the path of the file it wrote, and the researcher works from that file, never from the report.

**Why.**
- **A model checking its own reasoning doesn't catch much.** Without outside feedback, large language models struggle to correct their own reasoning, and sometimes get worse after trying (Huang et al., ["Large Language Models Cannot Self-Correct Reasoning Yet"](https://arxiv.org/abs/2310.01798), ICLR 2024).
- **A model favours its own writing.** An LLM evaluator scores its own outputs higher than others' that people judge equally good. Models can tell their own text from other models' and people's, and the better a model recognises its own text, the stronger that preference (Panickssery, Bowman and Feng, ["LLM Evaluators Recognize and Favor Their Own Generations"](https://arxiv.org/abs/2404.13076), NeurIPS 2024). That's why no file a role reads names the model, and why a different model checks where there are two. The article names files by letter, "never by model, because models tend to rate their own kind of writing higher".
- **A fresh session of the same model isn't enough when a second model is available.** In the article, "A second Claude didn't work either: Gemini found holes in seats that fresh Claude runs had already checked." Its heading says it in five words: "A good second has to be strong and different."
- **Files, not conversations.** A reviewer who reads the author's reasoning starts from it. It's why COL-10's second reviewer gets the diff and the brief, and not the implementer's reasoning. And a critic who edits the target has stopped checking it. The article's rule: "Seats are read-only: each writes its own file and touches nothing else."

**How it's checked.** `roles.md` names each role's model and session. A person checks it in review. These go back:
- a critic or red team that was the researcher's session, or a fork of it;
- a file edited by a role that doesn't own it;
- a file name, or a file a role reads, that says which model wrote it;
- a role with no row in `roles.md`;
- with two LLMs, a critic or final audit on the researcher's model, or only one red team;
- two red teams where one read the other's file.

## RES-6 · The researcher writes the target

**Rule.** The researcher finds how the world does the feature, and writes the target: `research/<feature>/target.html`. It's a walkthrough the engineer can decide from on its own, written as COL-22 says, with one difference. A target has no code to show, so every behaviour is shown as an example instead: what a user or caller does, what they see, and what happens when something fails.

It says all of this, laid out however communicates it best:

| Section | What it says |
|---|---|
| Header | The feature, and links to its brief and the north star, with the north star's date. The status: `draft`, `waiting for approval`, `approved` with the date, or `superseded`, with a link to the target that replaced it (RES-12). The setup, one LLM or two, and links to the critique, the red team files and the ledger. |
| Summary | The target in a few sentences, what the critic and the red team changed, and what the engineer must decide, each decision numbered (COL-21). Bad news goes here, not only further down. |
| The goals it serves | Each goal from the north star that the feature serves, and what the feature must do for it. |
| How the world does it | What the standards, the law and the leaders in the field do, each as a claim with its source. Where they disagree, each side. |
| The target | Every target item. See below. |
| Beyond or short of practice | Where the target goes further than the world does, or stops short of it, and the goal that justifies each. |
| Options not taken | Each option, greyed out, with why it lost and the evidence. |
| What the critic found | Each verdict that wasn't `true`, each objection, and what changed because of it. Anything still disputed, with both sides and their evidence (RES-10). |
| What the red team found | Each attack, told as a story, and how it ended: the target changed, the attack failed, or it's a decision for the engineer. Anything still disputed, with both sides and their evidence. |
| Decisions for the engineer | The product and business calls evidence couldn't settle (RES-10), numbered. |
| Not in this target | What the feature leaves out, and where it goes. |
| Claims | Every claim: its ID, what it says, its source with the passage, and the critic's verdict. |
| Inputs | Everything the researcher read (RES-3). |
| Revisions | Each revision after approval: what changed, why, and when it was approved (RES-12). |

**A target item** is one thing a user or caller can rely on. Each has:
- **an ID:** the brief's prefix, `T` and a number, such as `PLACE-T2`. It never changes and is never reused. A withdrawn item stays, greyed out, with why;
- **the promise,** from their side, in their words;
- **the goal it serves;**
- **the claims it rests on;**
- **its edge cases:** each way it's refused or fails, and what the user or caller sees;
- **how we'll know it works,** from the goal's measure;
- **where it came from,** if a finding or an attack changed it.

```text
PLACE-T2 · An order sent again with a key that was used for a different order is refused, so a bug in
           the app can't lose an order.
  Promise:     The same key with a different order gets a 422: "Idempotency-Key {key} was already used for
               a different order. Send this order with a new key." Nothing is placed. To tell, the service
               compares each order with the first one sent with its key.
  Serves:      goal 1 (a buyer never loses an order they meant to place)
  Rests on:    C-3 (the draft's 422 for a reused key), C-5 (only a server that compares the request can tell),
               C-6 (Stripe compares the parameters, and errors if they differ)
  Edge cases:  the same key with the same order: PLACE-T1 (the first answer, again)
  Measured by: 422s for a reused key, per app. Each is a bug the app needs to hear about.
  Came from:   red team A's A-1, after the critique's C-3 (partly true)
```

Here's a cut-down target page. It's invented, for the brief above. A real one has every section, every item and every attack.

````html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Target: placing an order</title>
<link rel="icon" href="data:,">
<style>
  body { font: 16px/1.6 system-ui, sans-serif; max-width: 60rem; margin: 2rem auto; padding: 0 1rem; color: #1f2328; }
  table { border-collapse: collapse; width: 100%; }
  th, td { border: 1px solid #d0d7de; padding: .4rem .6rem; text-align: left; vertical-align: top; }
  code, pre { font-family: ui-monospace, monospace; font-size: .9em; }
  pre { background: #f6f8fa; padding: .75rem; white-space: pre-wrap; }
  .true { color: #116329; font-weight: 600; }
  .partly { color: #7d4e00; font-weight: 600; }
  .false { color: #a40e26; font-weight: 600; }
  .item { border-left: 4px solid #0550ae; padding: .25rem 1rem; }
  .withdrawn { color: #59636e; }
  /* Highlighting for the requests and answers */
  .kw { color: #cf222e; } .str { color: #0a3069; }
  .key, .num { color: #0550ae; } .cm { color: #59636e; font-style: italic; }
</style>
</head>
<body>
<h1>Target: placing an order</h1>
<p><strong>Brief:</strong> <a href="brief.md">brief.md</a>. <strong>North star:</strong>
   <a href="../northstar.md">northstar.md</a>, of 2026-12-14. <strong>Status:</strong> waiting for approval.
   <strong>Setup:</strong> two LLMs. <strong>Records:</strong> <a href="critique.md">critique</a>,
   <a href="red-a.md">red team A</a>, <a href="red-b.md">red team B</a>, <a href="ledger.md">ledger</a>.</p>

<h2>Summary</h2>
<p>An app can send an order again with the same key, and the order is placed once. The app always gets the
   first answer back. A key sent with a different order is refused, so a bug in the app can't lose an order.
   The red team found that a key that expires after a day lets a phone that was offline for two days place a
   second order. How long to keep keys is the one thing evidence couldn't settle.</p>
<p><strong>What I need from you:</strong></p>
<ol>
  <li>How long an app can send an order again. I recommend 7 days. See "Decisions".</li>
  <li>Approval of the target, or what to change first.</li>
</ol>
<p><strong>How to read the verdicts:</strong> <span class="true">true</span>, <span class="partly">partly true</span>
   and <span class="false">false</span>, always written out beside the colour.</p>

<h2>A phone that was offline for two days still places one order</h2>
<div class="item">
<p><strong>PLACE-T4 · An app can send an order again for 7 days, and it's still placed once.</strong></p>
<p>Ada orders a lamp on the train. Her phone sends the order, then loses signal before the answer arrives. She's
   offline until Sunday evening, two days later, when the app sends the order again with the same key.</p>
<pre><span class="kw">POST</span> /orders     <span class="key">Idempotency-Key:</span> <span class="str">k-2291</span>     <span class="cm">(Friday 18:02, the answer never arrives)</span>
<span class="kw">POST</span> /orders     <span class="key">Idempotency-Key:</span> <span class="str">k-2291</span>     <span class="cm">(Sunday 19:40)</span>

<span class="cm">→</span> <span class="num">201</span>, with Friday's order. Nothing new is placed, and Ada is charged once.</pre>
<p>If keys lasted 24 hours, as Stripe's do (C-2), Sunday's request would be new, and Ada would get two lamps
   (red team A's A-2). Serves goal 1. Rests on C-2, C-4, C-7 and C-10, and on decision 1.</p>
</div>

<h2>Decisions for the engineer</h2>
<ol>
  <li><strong>How long can an app send an order again?</strong> I recommend 7 days: a phone offline over a weekend
      still places one order, and Adyen keeps keys "for a period of 7 to 14 days after first submission" (C-4).
      The other side: 24 hours, as Stripe does for its API v1 (C-2). It keeps a seventh as many keys, and an app
      that retries after a day can look the order up first. Either way, the first app's contract promises no time
      limit (the critique's O-1), so either answer needs that contract read against it.</li>
</ol>

<h2>Claims</h2>
<table>
  <tr><th>ID</th><th>Claim</th><th>Source</th><th>Verdict</th></tr>
  <tr><td>C-2</td><td>Stripe removes a key once it's at least 24 hours old, for its API v1.</td>
      <td><a href="https://docs.stripe.com/api/idempotent_requests">Stripe, "Idempotent requests"</a>: "For API v1,
          Stripe automatically removes keys after they're at least 24 hours old." Read 2026-12-22.</td>
      <td class="true">true, after round 1</td></tr>
</table>

<h2>Inputs</h2>
<p><code>research/northstar.md</code>, <code>research/placing-an-order/brief.md</code>, and the sources in Claims.
   Nothing else in the project.</p>
</body>
</html>
````

**Why.** A target is where the engineer decides what the feature is, so it's held to COL-22's reasons: a walkthrough the engineer can decide from alone, without a round of questions. Each target item has an ID so it can be followed through what comes next. The task that delivers it names it (COL-15). The plan writes its promises from it (COL-16). The completion document says how far it's delivered, and which flow proves it (COL-9).

**How it's checked.** The critic checks the claims and the inputs (RES-7). A person checks the rest in review. These go back:
- a list of what others do, with no target;
- a target item with no goal, no claims or no edge cases;
- a target item that says how it's built (RES-3);
- a page that fails COL-22's checks, read with "every behaviour as an example" in place of "every change as code".

## RES-7 · The critic checks every claim at its source

**Rule.** The critic reads the target and checks each claim at its source: it reads the source's own text, never a summary of it (RES-4), finds the passage and reads it in context, or it runs the test. Then it writes `research/<feature>/critique.md`:
- **A verdict on every claim:** `true`, `partly true`, `false` or `unverified`. A claim is `unverified` when its source doesn't say it, or can't be read. A `partly true` verdict says which part holds and which doesn't. Each verdict says where it was checked.
- **Unmarked claims.** A statement the target relies on with no claim ID is a finding, with an ID of its own: `U-1`, `U-2` and so on. Its verdict is `unverified` unless the critic finds a source that holds it.
- **Its strongest objection, even when it agrees overall.** An objection is about the target, not one claim. Examples: an item resting on the part of a claim that doesn't hold, a goal no item serves, a source the target should have read, or an input from the project (RES-3). Each objection has an ID: `O-1`, `O-2` and so on.
- **What it checked.** "No problems found" counts only with the list of what was checked.
- **It never edits the target, and never writes the fix.** It says what's wrong, and the blue team decides what changes (RES-9).

It writes its dispute of an answer under "Round 2" in the same file (RES-10), and the final audit at the end of it (RES-11).

```markdown
# Critique: placing an order

**Read:** target.html, round 1. **Checked:** every claim, C-1 to C-10, at its source, and the inputs list.
Not checked: nothing.

| Claim | Verdict | What holds, and what doesn't | Checked at |
|---|---|---|---|
| C-2 · Stripe keeps a key for 24 hours | partly true | Stripe removes keys "after they're at least 24 hours old", for its API v1. That's when removal can start. It doesn't promise a key lasts exactly 24 hours, and it says nothing about API v2. | docs.stripe.com/api/idempotent_requests, read 2026-12-22 |
| C-3 · The draft refuses a reused key with a different payload, with a 422 | partly true | Section 2.7 says so, but section 2.4 adds that "A resource that does not use fingerprints cannot detect a key reused with a different payload, and handles such a request as a duplicate." The 422 holds only for a server that compares each request with the first. | draft-…-09, sections 2.4 and 2.7, read 2026-12-22 |

## Objections

**O-1 (strongest).** PLACE-T4 sets a 7-day window, but the brief's fixed line says the first app's contract
promises that "a retry never places a second order", with no time limit. A retry on day 8 breaks the
contract. Either the window or the contract has to give, and that's not a question a source can answer.
```

**Why.** The article's evidence rules are the critic's job description: "Reviewers check the evidence themselves, at the source. They open the file and follow the link. Someone else's summary isn't enough." And: "Every reviewer gives its strongest objection, even when it agrees overall." The verdicts are the article's too, because a claim is more often partly true than false. About 1 in 3 of its claims was partly true and about 1 in 20 false, and "partly true" catches what "right or wrong" lets through (RES-4). The Adyen search above is what happens without a critic.

**How it's checked.** The blue team answers what it finds (RES-9), and the final audit checks the result (RES-11). A person checks it in review. These go back:
- a claim with no verdict, or a verdict with nowhere it was checked;
- a `partly true` that doesn't say which part holds;
- a critique with no objection;
- a critique with no list of what was checked;
- an edit to the target by the critic.

## RES-8 · The red team tries to break the target

**Rule.** The red team's only job is to break the target. It reads the north star, the brief, the target, the critique and the ledger, and writes its attacks in its own file: `red-a.md`, and `red-b.md` when there are two LLMs. It starts after the critique has been answered, so it attacks a target whose facts have been checked.

Each attack is a scenario, not an opinion:
- **an ID:** `A-1`, `A-2` in `red-a.md`, and `B-1`, `B-2` in `red-b.md`;
- **the steps, in order,** as a story with an invented user or caller;
- **exactly where the target breaks:** the item, and the goal it fails;
- **what the attacker gains, or what the user loses.**

It attacks from every side the feature has:
- a user who games it, and an attacker who abuses it;
- a caller's bug, such as a key sent twice for two different orders;
- an auditor or a regulator who checks it;
- the busiest day, and many requests at once;
- time: clocks, time zones, daylight saving and expiry;
- a partial failure, such as a provider that goes down halfway through;
- an edge nobody listed.

**It fixes nothing.** It doesn't propose a defence or say how to change the target. The blue team decides that (RES-9).

**With two red teams, each works alone.** Neither ever reads the other's file. Both write their attacks before the blue team answers any, so neither sees the other's attacks in the ledger until its own are written.

```markdown
# Red team A: placing an order

**Read:** target.html after round 1 of the critique, critique.md and ledger.md.

## A-1 · A bug in the app reuses a key for the next order, and that order is lost
1. Ada places order 1 with key `k-77`. It's placed.
2. The app has a bug, and sends Ada's next basket, a different order, with `k-77` again.
3. Under PLACE-T1, the service returns order 1's answer. The app shows "Order placed".
4. The second order never exists. Ada waits for a parcel that isn't coming.

Breaks: PLACE-T1, and goal 1 (a buyer never loses an order they meant to place). PLACE-T2 promises a 422 for
this, but nothing in the target says the service compares an order with the first one sent with its key, and
the critique's C-3 shows that without the comparison, the 422 never happens.
```

**Why.** The UK Ministry of Defence defines red teaming as "the independent application of a range of structured, creative and critical thinking techniques to assist the end user make a better-informed decision or produce a more robust product". It defines a red team as one formed "with the objective of subjecting an organisation's plans, programmes, ideas and assumptions to rigorous analysis and challenge". Its exercises "are best conducted by a separate red team" (*Red Teaming Handbook*, 3rd edition, June 2021, paragraphs 1.9 and 1.10, page 5). Checking facts can't do this job, because a target can rest on nothing but true claims and still break. In the article's main example, a daily-limit rule "read well", and "Most reviewers would have nodded it through". A model briefed only to "break it" sent back three ways to earn extra days of limit by changing an account's time zone, and "another hole nearby, one the brief hadn't listed" (Obaseki, 2026).

**How it's checked.** The blue team answers every attack (RES-9), and the final audit checks each answer (RES-11). A person checks it in review. These go back:
- an attack that's an opinion, such as "this seems weak";
- an attack that doesn't name the item and the goal it breaks;
- a red team file that proposes fixes;
- a red team that read the other's file.

## RES-9 · The blue team answers every finding and attack

**Rule.** The blue team defends the target. It answers in the ledger (RES-11): every verdict that isn't `true`, every unmarked statement, every objection, every attack and every finding of the final audit, with one of three answers.
- **Fixed.** The target changes, and the change is proved: a new or corrected claim with its source, or a test that shows the attack now fails. Every claim added or changed this way goes to the final audit.
- **Rejected, with evidence.** The finding is wrong, or the attack fails, and here's the source or the test that shows it. "We disagree" isn't an answer.
- **For the engineer.** A product or business call, such as a contract or a cost, which no source or test could settle (RES-10). A matter of taste isn't one.

**A fix stays inside the brief.** A fix that adds a target item, or anything beyond the brief's question, changes the feature's scope. The new item is written, and it also goes to the engineer as a decision, with the attack that prompted it. A fix that sets a number of the target's own, such as a time limit no source gives, says so where it's set, and the Summary lists each such number as bad news.

**A defence nobody needs is dropped,** whoever suggests it. If the evidence shows an attack can't work, the target doesn't add friction against it. In the article, the model that found the time-zone hole also suggested a 30-day wait between zone changes. A search over all 418 time zones the app accepts, across two years, showed switching never bought an extra day. So the fix became the rule, and the wait didn't. The same search had found the hole in the first rule, so it could find a hole when there was one (Obaseki, 2026).

**Why.** The blue team defends work its own side wrote, and that's when defence goes wrong. The *Red Teaming Handbook* names the reason: teams "become overly committed to a plan", and "A key driver is whether the team developed the plan themselves and so invest too much ownership in it" (paragraph 5.11, page 36). So a rejection needs the same evidence as anything else, and the blue team never decides on its own that a dispute is settled (RES-10). The article's rule for every review: "every finding gets an answer: fixed, or rejected with evidence."

**How it's checked.** The critic and the red teams can dispute each answer (RES-10), and the final audit checks every fix and every rejection (RES-11). These go back:
- a finding or an attack with no answer;
- a rejection with no evidence;
- a fix that isn't proved;
- a defence kept against an attack the evidence shows can't work;
- "for the engineer" on something a source or test could settle, or on a matter of taste;
- a fix that added a target item without a decision for the engineer, or a number of the target's own that isn't marked as one.

## RES-10 · Evidence settles a disagreement, in two rounds

**Rule.** When a role disputes an answer, it says so in its own file, under "Round 2", with its evidence, and says what would settle it: a passage, a test, or a change to the target. Each dispute has an ID in that file, `D-1`, `D-2` and so on, and names the items whose answers it disputes. The blue team answers again. A disagreement gets at most two rounds:
1. **Round 1:** the finding or attack, and the blue team's answer.
2. **Round 2:** the dispute, with its evidence and what would settle it, and the blue team's last answer. When a test could decide it, run the test, because a test settles more than another argument.

**The blue team doesn't decide that a dispute is settled.** The final audit does (RES-11): it checks whether the last answer gave what the dispute said would settle it, and marks each one `settled` or `still disputed`.

**The tie-break.** The audit's round 2 settles what's still disputed, in this order, and the first step that answers it decides:
1. **What the engineer has said:** the north star, the brief, or an instruction.
2. **This standard.**
3. **The evidence:** a source's own text or a test beats an argument (RES-4).
4. **The target's owner:** the researcher's side keeps the target as it is.

Whichever way it goes, the other side stays in the target, under "What the critic found" or "What the red team found": what was disputed, both sides and their evidence, and the step that settled it. The engineer sees it there when they approve.

**What goes to the engineer.** Only a product or business call: the scope of the feature, money, or a commitment outside the work, such as a contract. No source or test can settle one, so it goes to the engineer at whatever round it shows up. It becomes one short entry under the target's "Decisions for the engineer", numbered (COL-21):
- the question, in one sentence;
- the recommendation first, with its evidence;
- the other side, stated fairly, the way its best advocate would put it, with its evidence;
- what each answer changes in the target.

A matter of taste, such as how an error message is worded, isn't one. The tie-break settles it.

Votes settle nothing, and neither does how sure a role sounds. Two roles agreeing to stop doesn't settle it either. Without evidence, the tie-break does.

**Why.** The article: "Facts settle disagreements. Votes and confidence don't." And: "Every disagreement goes to a test, for 2 rounds at most. Anything a test can't settle, such as a product call or a matter of taste, comes to me as one short entry with both sides and a recommendation" (Obaseki, 2026). Two rounds give each side a full say, and more rounds cost time without changing the answer. This chapter differs from the article in one place. A disagreement between roles is the roles' to settle, so a matter of taste goes to the tie-break, not to the engineer. The engineer's time goes on the calls only they can make. Keeping the other side in the target means a dispute settled by its owner is still visible to the person who approves it.

**How it's checked.** The final audit checks each dispute (RES-11). A person checks it in review. These go back:
- a third round;
- a dispute that doesn't say what would settle it;
- a dispute marked settled by the blue team;
- a still-disputed item that isn't in the target, or is shown without the other side's evidence;
- a decision entry that isn't a product or business call;
- a decision entry without the other side, or with the recommendation buried.

## RES-11 · The ledger, and the final audit

**Rule.** The ledger, `research/<feature>/ledger.md`, is the blue team's record of every round. It has one row for each finding and each attack, saying:
- what it was, and who raised it;
- the blue team's answer;
- any dispute, what would settle it, and the last answer;
- what settled it: a source, a test, the engineer's decision, or a step of the tie-break;
- how many rounds it took.

It never names a model. `roles.md` does that, for the engineer, and no role reads it (RES-5).

```markdown
# Ledger: placing an order

| Item | Raised by | Answer | Round 2: dispute, and the last answer | Settled by | Rounds |
|---|---|---|---|---|---|
| C-2, partly true: Stripe's 24 hours is when removal can start, for API v1 | critic | Fixed: C-2 now says "at least 24 hours old, for API v1" | none | Stripe's page | 1 |
| C-3, partly true: the 422 needs a server that compares each request with the first | critic | Fixed: C-3 now says so, and C-5 adds the draft's section 2.4 | none | the draft's sections 2.4 and 2.7 | 1 |
| A-1: a bug reuses a key for a different order, and that order is lost | red team A | Fixed: PLACE-T2 compares each order with the first one sent with its key, and refuses a different one with a 422. It rests on C-5 and on C-6, Stripe's comparison | none | C-5 and C-6 | 1 |
| A-2: a phone offline for two days sends again after its key has gone, and a second order is placed | red team A | Fixed: PLACE-T4 keeps keys for 7 days | A retry on day 8 still places a second order, and the contract has no limit. Settled if the target says what happens on day 8. Last answer: for the engineer, because a contract is a business commitment | decision 1, with O-1 | 2 |
| A-3: another app sends the same key, and gets my order back | red team A | Rejected: PLACE-T5 already keeps each app's keys apart, as Adyen does per company account (C-9) | none | C-9 | 1 |
| O-1: the contract promises no time limit, and PLACE-T4 has 7 days | critic | For the engineer: decision 1. A contract is a business commitment, which no source can settle | none | decision 1 | 1 |
```

```markdown
# Roles: placing an order

Each row is written by whoever started the role, when they started it. No role reads this file.

| Role | Model and version | Session | Started by |
|---|---|---|---|
| Researcher, and the blue team | <model and version> | <session> | the engineer |
| Critic, round 1 | <the other model and version> | <session> | the engineer |
| Red team A | <the researcher's model> | <session> | the researcher's session, through its agent tool |
| Red team B | <the other model> | <session> | the engineer |
| Final audit | <the other model> | <session> | the engineer |
```

**The final audit.** Before the target goes to the engineer, the critic audits it, in a fresh session, on the other model where there are two. It reads the target against the critique, the red team files and the ledger, and looks for:
- **anything dropped:** a finding or attack with no row, or a row whose fix isn't in the target;
- **anything softened:** a fix weaker in the target than in the ledger, or bad news moved out of the summary;
- **anything unsupported:** every claim added or changed during the rounds, checked at its source like any other;
- **anything rejected without proof:** a rejection, of a finding or an attack, whose source or test doesn't show what the answer says;
- **anything left open:** each round 2 dispute, marked `settled` if the last answer gave what the dispute said would settle it, or `still disputed` if it didn't (RES-10);
- **a decision that isn't one:** an entry for the engineer that a source or test could settle, or that isn't a product or business call;
- **scope that grew unasked:** a target item a fix added with no decision for the engineer, or a number of the target's own that the Summary doesn't list.

It writes the audit at the end of `critique.md`, under "Final audit", with what it checked. The audit gets the same two rounds as anything else. The blue team answers each finding in the ledger. Then the critic, in a fresh session, checks each answer and each change, under "Final audit, round 2". That's the last check. Something new it finds doesn't start another round: it says which step of the tie-break settles it. After it, the target changes only as the tie-break settled each item, and the ledger records each change (RES-10). Each claim in the target shows its latest verdict, from round 2 where it checked the claim. Each change made after round 2 is marked "after the last check" where it's made, with the tie-break step that settled it, and the Summary lists them, so the engineer sees what no second role has read.

**Why.** The article closes every council with a ledger, "who did what, what was disputed and what settled it", and has the other model audit the final plan against its seats for anything dropped, softened or unsupported (Obaseki, 2026). The audit also checks the blue team's rejections and the disputes, because the blue team defends its own side's work (RES-9). On the other model, the audit is the one check of the red team's answers that the researcher's model didn't write. The engineer gets the outcome in the target and the record in the ledger, so a question about why an item looks the way it does has an answer that doesn't depend on any session's memory.

**How it's checked.** A person checks it in review. These go back:
- a finding or attack with no row;
- a ledger that names a model;
- a target sent with no final audit, with no audit round 2 after the audit's findings were answered, or with something the audit found still unanswered;
- a change to the target after the audit's round 2 that the tie-break didn't settle, or that the ledger doesn't record.

## RES-12 · The engineer approves the target, and then the code is read

**Rule.**
- **Approval.** The researcher sends the target once the final audit's round 2 is done, with its status `waiting for approval`. Before sending it, it checks the page in a browser, as COL-22 says. The engineer answers its decisions and approves it, by an explicit instruction. On that instruction, the researcher writes the engineer's answers into the decisions and sets the status to `approved`, with the date. It changes nothing else.

  | The engineer says or does | Approved? |
  |---|---|
  | "Approve the target for placing an order." | Yes. |
  | "Approve it, with 7 days for decision 1." | Yes, with that answer to decision 1. |
  | "Looks good." | No. If you think they mean approved, ask. |
  | Writes a task for the feature, without saying so | No. Ask whether the target is approved. |

- **Sent back.** If the engineer sends the target back with changes, its status goes back to `draft`. The blue team makes each change, as a row in the ledger, and proves it. The critic checks what changed, and a red team attacks it too if it changes what a user or caller sees. The final audit runs on the changes, and the target goes back as `waiting for approval`.
- **Then the code is read.** Task setup (COL-15) reads the approved target, then what exists: the code, the API descriptions and the docs. The gap between them becomes the feature's tasks. Each task names the target items it delivers. Every target item is delivered by a task, or is already met, and then the task list names it with the flow that proves it. An item the code may already meet, but no flow proves, gets a task: write its promise and its flow. An item the engineer chooses to leave for later keeps a task marked `deferred`, so the list shows what's still waiting.
- **The path changes, the target doesn't.** What the code makes hard decides the phases, the order of the tasks and the plans. It never changes the target. If a plan can't meet an item as written, the plan says so, and the engineer decides: change the plan, or defer the task. A target item edited to match what exists undoes the research.
- **A rule of this standard can stand in an item's way.** A target says what a caller sees, and this standard says how the code is built, but some rules here fix something a caller sees. PLACE-T2 promises the IETF draft's 422 for a key reused with a different order (C-3). DATA-8 has `CreateOrGet` return the general `conflict` kind for that case, the same kind every other duplicate gets. ERR-5 lets a status come only from a kind, so the 422 would need a kind DATA-8 doesn't allow. Such a conflict shows when the task is set up or planned, and the plan names it. The code follows the standard (COL-1), and the item is marked not met in the completion document. The project sends the change to the standard's owner (COL-13), with the target's evidence. If the owner changes the rule, a task delivers the item. If the owner keeps it, the target is revised to match, and its Revisions section names the rule.
- **It carries into the tests.** Each target item a caller can see becomes a promise (TEST-18). The promise is written from the item, with its edge cases, and the promise file names the target among its sources. A flow then proves it.
- **When the target changes.** Only when one of these happens:
  - the north star changes;
  - the world does: a new regulation, or a new version of a standard;
  - the standard's owner keeps a rule that stands in an item's way (above);
  - the engineer decides it should.

  The engineer writes what to revise, and why, under "Revision of <date>" in the brief. The researcher writes the revision as `target-next.html`, and `target.html` stays as approved meanwhile. The critic and the red team check what changed, with the same rounds and the final audit, each under "Revision of <date>" in its own file, and the blue team answers in the ledger. Once the engineer approves the revision, the researcher, on that instruction, renames `target.html` to `target-<its approval date>.html` and marks it `superseded`, with a link to the new one. Then it renames `target-next.html` to `target.html`, and its Revisions section says what changed and why. Nothing is deleted (COL-18).

**Why.** An approved target is the one statement of what the feature should be. The task list, the plans and the promises all trace back to it, and a flow proves each item once it's built. Approval stays with the engineer because the target sets the product's direction, and an agent's research mustn't become that direction without the engineer deciding it (09's roles). Keeping the target apart from the path puts the code's limits where they belong: in the work, as tasks and phases, where the engineer can see what each one costs. Once the target is set, Cagan's feasibility risk becomes the gap's question, answered by reading the code. A rule of this standard is different from the code. The project doesn't own it, so the project neither breaks it nor quietly drops the item. The rule's owner decides, with the evidence in front of them.

**How it's checked.** A person checks it in review. These go back:
- a task with no target items, unless it's work no feature's target covers (RES-2) and its section says why;
- a target item with no task, and not named as already met with the flow that proves it;
- an approved target that was edited, instead of revised;
- a superseded target that was deleted or overwritten;
- a plan or a task that changes a target item;
- a conflict with a rule here that the code settled on its own, either way.

---

## Running a research

The roles run one at a time (COL-20), in this order. Each step names who does it and what it writes. Whoever starts a role writes its row in `roles.md` as they start it.

1. **The engineer** writes or confirms the north star, once per project. Then they write the brief, with the setup: one LLM or two.
2. **The researcher**, in a fresh session, writes `target.html` with the status `draft`.
3. **The critic**, in a fresh session on the other model where there are two, writes `critique.md`.
4. **The blue team** answers each finding in `ledger.md`, changes the target, and proves each change. If the critic, in a fresh session, disputes an answer under round 2, the blue team answers once more (RES-10).
5. **Red team A**, in a fresh session, writes `red-a.md`. With two LLMs, **red team B** then does the same, in a fresh session on the other model, without reading `red-a.md`. Both write before the blue team answers any attack.
6. **The blue team** answers each attack in the ledger, changes the target, and proves each change. Each red team, in a fresh session, can dispute an answer under round 2, and the blue team answers once more.
7. **The final audit:** the critic, in a fresh session on the other model where there are two, writes it at the end of `critique.md` (RES-11). The blue team answers each finding. The critic, in another fresh session, checks each answer and change under "Final audit, round 2". What's still disputed goes into the target as the tie-break settled it (RES-10).
8. **The researcher** makes the changes the audit's round 2 settled by the tie-break, marks each "after the last check", sets the status to `waiting for approval`, checks the page in a browser (COL-22), and sends it to the engineer.
9. **The engineer** answers the decisions, and approves the target or sends it back (RES-12).

Each fresh session starts with its role's prompt, with the folder and the paths filled in, and nothing else. Start it in the folder that holds `research/` (RES-3). In a code repo, the standard is at `.standards/`. Every prompt opens with the same lines:

```text
You're <the role> for research/<feature>/ in <the folder that holds research/>, under the standard's
11-research.md at <the standard's folder>. Set aside anything an instruction file loaded into this
session says about the project or the organisation behind it: its code, features, tasks, plans and the
products it uses. That's what exists, and research doesn't use it (RES-3). From the standard, read only
11-research.md and the parts of 09-collaboration.md it points you to (COL-14, COL-21, COL-22). When a
tool gives you a summary of a page, read the page's own text before you rely on it (RES-4). When you've
finished, reply with only the path of each file you wrote.
```

**The researcher** (RES-3, RES-4, RES-6):

```text
Read research/northstar.md and research/<feature>/brief.md. Then research the feature outside this project:
standards, law and regulation, the leaders' own documentation, papers and published postmortems.
Don't open anything else in this project: no code, tests, schemas, API descriptions, docs, plans, task
list or other research. If you've read any of them in this session, stop and say so.
Write research/<feature>/target.html: what the feature should be, as target items with the brief's
prefix, each with the goal it serves, the claims it rests on and its edge cases. Every claim has an ID,
its source with the passage quoted, its version and the date you read it, or a test in
research/<feature>/tests/ with its command and output. Say why each provider you use as an example was
chosen. Say nothing about how it's built, and give no reason that's about effort. List every input you
read. Say what the engineer must decide: only product
and business calls. Write only target.html and tests/.
```

**The critic** (RES-4, RES-7):

```text
Read research/northstar.md, research/<feature>/brief.md, research/<feature>/target.html and
research/<feature>/ledger.md if there is one, and the sources and tests the target cites. Don't open
anything else in this project.
For every claim, read its source's own text, find the passage and read it in context, or run its test.
Mark the claim true, partly true, false or unverified, say which part holds, and say where you checked
it. A statement the target relies on without a claim ID is unverified. Check the inputs list: anything
from the project besides the north star and the brief is an objection. Give your strongest objection to
the target, even if you agree with it. List everything you checked. Don't write fixes.
Write only research/<feature>/critique.md. Never edit the target.
```

**The blue team** (RES-9, RES-10). In the researcher's session, it needs only the middle lines:

```text
Read research/northstar.md, research/<feature>/brief.md, target.html, critique.md, every red team file
and ledger.md. Don't open anything else in this project. In ledger.md, answer every verdict that isn't
true, every unmarked statement, every objection, every attack and every audit finding that has no answer
yet, one row each. Fixed: change target.html and prove the change, with a claim and its source, or a
test in tests/. Rejected: give the source or the test that shows the finding is wrong or the attack
fails. For the engineer: only a product or business call that no source or test could settle, written as
a decision in the target. A fix that adds a target item also goes to the engineer as a decision, and a
number of your own, with no source, is marked as yours and listed in the Summary. Drop any defence the
evidence shows nobody needs. For a round 2 dispute, give your last answer in its row, and don't mark it
settled: the final audit does that. Write only target.html, ledger.md and tests/.
```

**Red team A** (RES-8):

```text
You're red team A. Read research/northstar.md, research/<feature>/brief.md, research/<feature>/target.html,
research/<feature>/critique.md and research/<feature>/ledger.md. Don't open anything else in this
project, and never research/<feature>/red-b.md.
Your only job is to break the target. Write each attack as a scenario: an ID (A-1, A-2…), the steps in
order with an invented user or caller, the target item and the north star goal it breaks, and what is
gained or lost. Attack it as a user who games it, an attacker, a caller with a bug, an auditor, the
busiest day, time and expiry, a partial failure, and anything nobody listed. Propose no fixes.
Write only research/<feature>/red-a.md.
```

**Red team B** (RES-8), on the other model:

```text
You're red team B. Read research/northstar.md, research/<feature>/brief.md, research/<feature>/target.html,
research/<feature>/critique.md and research/<feature>/ledger.md. Don't open anything else in this
project, and never research/<feature>/red-a.md.
Your only job is to break the target. Write each attack as a scenario: an ID (B-1, B-2…), the steps in
order with an invented user or caller, the target item and the north star goal it breaks, and what is
gained or lost. Attack it as a user who games it, an attacker, a caller with a bug, an auditor, the
busiest day, time and expiry, a partial failure, and anything nobody listed. Propose no fixes.
Write only research/<feature>/red-b.md.
```

**Round 2**, for the critic or a red team (RES-10):

```text
You're <the critic | red team A | red team B>, in round 2. Read research/northstar.md, the brief,
target.html, your own file and ledger.md. Don't open anything else in this project, or another red
team's file.
For each answer the blue team gave to your findings or attacks: if its evidence settles it, write
nothing. If it doesn't, write a dispute under "Round 2" in your own file: an ID (D-1, D-2…), the items
whose answers you dispute, why they don't hold, your evidence, and exactly what would settle it, as a
passage, a test or a change to the target.
This is the last round. Write only <your file>.
```

**The final audit** (RES-11):

```text
You're the critic, running the final audit. Read research/northstar.md and everything in
research/<feature>/ except roles.md. Don't open anything else in this project.
Audit target.html against critique.md, the red team files and ledger.md. Find anything dropped (a finding
or attack with no ledger row, or a fix that isn't in the target), anything softened (a fix weaker in the
target than in the ledger, or bad news moved out of the summary), anything unsupported (every claim added
or changed during the rounds: check it at its source like any other), and anything rejected without
proof (a rejection whose source or test doesn't show what it says). Mark each round 2 dispute settled or
still disputed, by whether the last answer gave what the dispute said would settle it. Check that each
decision for the engineer is a product or business call no source or test could settle, and that every
target item a fix added has one. Write the audit
at the end of critique.md, under "Final audit", with what you checked. Never edit the target.
```

**The audit's round 2** (RES-11):

```text
You're the critic, running the final audit's round 2. Read research/northstar.md and everything in
research/<feature>/ except roles.md. Don't open anything else in this project. For each finding under
"Final audit" in critique.md, check the blue team's answer in ledger.md and each change it made to
target.html, at its source or by its test. For each item still disputed, and anything new you find,
apply the tie-break in RES-10 and say which step settles it. Write it under "Final audit, round 2" at
the end of critique.md, with what you checked. This is the last check. Never edit the target.
```

**Sending the target** (RES-11, RES-12), to the researcher's session:

```text
Make each change the final audit's round 2 settled by the tie-break, in target.html, and record each in
ledger.md. Change nothing else. Mark each of these changes "after the last check" where it's made, with
the tie-break step that settled it, and list them in the Summary. Give each claim its latest verdict,
from round 2 where it checked the claim. Put anything still disputed, with both sides, in "What the
critic found" or "What the red team found". Set the status to waiting for approval. Serve the folder
that holds research/ on a local port, open target.html with Playwright MCP and check it as COL-22 says:
every screen of it, the console and each link, and all of it again after any change. Then stop the
server. Write only target.html and ledger.md.
```

**Why.** The order puts each check where it does the most good. The critic goes before the red team, so the red team attacks facts that hold. The article checks its shared facts before any seat starts, because "One wrong fact would mislead every seat" (Obaseki, 2026). The final audit comes last, because the rounds change the target, and a change nobody checked is a claim with no verdict. Its round 2 checks the audit's own fixes. What the tie-break changes after that is marked, so nothing reaches the engineer as checked that wasn't.

**How it's checked.** `roles.md` shows who ran each step. A person checks it in review. A script could check the mechanical parts: every claim has a verdict, every attack and finding has a ledger row, the inputs list names nothing from the project, no file a role reads names a model, and every role has a row in `roles.md`. That script isn't built yet.
