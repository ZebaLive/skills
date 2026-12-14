---
name: jira-ticket-writing
description: Write or review the text of Jira epics, stories, tasks and bugs as plain-language, outcome-based tickets - problem first, observable acceptance criteria, parent epic, Definition of Ready, blocked comments, cross-team dependencies. Use when drafting, reviewing or refining a ticket, or deciding whether it is ready. Decides content only; a Jira tool performs the operations.
---

# Jira Ticket Writing

This skill decides what a ticket says and whether it is ready. It never talks to Jira itself. Every Jira operation (search, duplicate detection, field metadata, create, update, transition, comment, link, JQL) goes through whichever Jira tool is available (an Atlassian MCP server, a Jira CLI, or a Jira skill) and follows that tool's safety rules. Draft here, then hand the text over.

If the team or project documents its own Jira conventions, those win over this skill.

## Which layer it belongs in

| Layer | Lives in | Holds |
| --- | --- | --- |
| Priorities | Roadmap or initiative doc (Notion, Confluence, ...) | Why it matters, rank, timing, decisions, teams we depend on |
| Scope | Jira epic | Goal, scope, out of scope, done-when, links to the initiative and designs |
| Delivery | Jira story/task/bug | Problem, outcome, acceptance criteria, assignee, status |

- Link between layers; never copy content across them. Rationale for *why it is a priority* belongs in the initiative, not the ticket.
- An epic links to exactly one initiative; an initiative may link to several epics.

## Before drafting

1. Ground every claim in evidence (code, logs, chat threads, docs, existing tickets). Mark anything unverified as an assumption or open question; do not invent.
2. Check for an existing ticket or epic covering the same thing. Prefer updating or merging over a duplicate.
3. Identify the parent epic. **Every non-epic item should have one.** Bugs with no natural epic go under a standing support epic, if the team has one. If no epic fits, say so and ask rather than leaving it orphaned.

## Write for the business, not the code

Write so a PM or stakeholder outside engineering understands every line. Describe the result someone sees, not the work that produces it.

Prefer a concise, human-readable title that says what changes for whom and why it matters:

BAD

> ❌ Refactor PaymentValidator to use new exchange-rate cache

GOOD

> ✅ Payments no longer fail when exchange rates are briefly unavailable

Open the description with a simple explanation of the problem, in the words the person who raised it would use, then briefly state the outcome. Do not lead with an implementation plan:

BAD

> ❌ Replace direct calls to /rates in validate() with RateCacheService, add a 5-minute TTL, and fall back to the last cached rate on 503s.

GOOD

> ✅ Customers see a "rate unavailable" error and cannot pay whenever exchange rates blip for a few seconds. Payments should go through during these short outages.

- **Outcome and acceptance criteria** describe observable behaviour from a user's or the business's point of view. No class, function, table, endpoint, file, service or flag names. No jargon ("refactor", "migrate", "idempotent") unless the reader would use it too.
- **How** is the implementer's call. Leave it out. If a constraint truly must be known up front, put one line under "Notes for engineering" at the bottom.
- **Bugs** lead with impact: who is affected, what they cannot do, how often. Technical evidence goes in Links.
- Keep it short. Read it back as a non-engineer; if a line only makes sense to someone who has read the code, rewrite or cut it.
- Before creating or editing, check the title, description and links for secrets and private details (credentials, customer names, account numbers, personal data).

## Pick the type

- **Epic:** a deliverable outcome spanning several stories, with one owner. Not a bucket, not a single small feature. Never name it after a quarter or sprint.
- **Story:** a slice of user or business value deliverable and testable on its own. Written as an outcome.
- **Task:** needed work that is not a user-facing slice (set-up, backfill, investigation).
- **Bug:** something broken. Linked to the epic it affects.
- **Sub-task:** a step inside a story or task. Use sparingly; if parts could be picked up by different people independently, make them stories.

Size: finishable in days, not weeks. If not, split it.

## Epic template

```
**Goal:** <one plain sentence: what changes for users or the business>

**Scope:** <what is in>

**Out of scope:** <what is not, and which epic covers it>

**Done when:** <testable condition>

**Initiative:** <link to the priority/roadmap doc>

**Designs:** <link, if there is UI>

**Teams involved:** <team: what we need / what they need from us>
```

Plus a single named owner. Overlapping epics get merged, not duplicated.

- Standing bucket epics (e.g. "Operational support") exist only when deliberate and documented, and are reviewed regularly.
- Epic status follows its children: not started until something is committed, in progress while any child is active, done when the done-when condition is met.
- Before closing an epic, close or move its open children. A done epic has no open work under it.
- If scope changes, update the epic description; record the decision itself with the initiative.

## Story / task / bug template

```
**Problem:** <what is wrong or missing today, in plain words, one or two sentences>

**Outcome:** <what a user or the business can do or see when this is done>

**Acceptance criteria:**
- <observable behaviour a non-engineer could check>
- <...>

**Dependencies:** <team/person + linked issue, or "None">

**Links:** <designs (if UI), related tickets, PRs, logs>

**Notes for engineering:** <optional; only a constraint that must be known up front>
```

Bugs also include: who is affected and how, steps to reproduce, expected vs actual, environment, and evidence (log/trace/screenshot link).

Keep it short. No restating the epic, no implementation narration.

## Definition of Ready

Only propose moving an item from the backlog to ready when all hold:

- Has a parent epic.
- Clear problem, outcome and acceptance criteria.
- Design link, if there is UI.
- Any dependency on another team is named, with an owner.
- Someone on the team agrees it is next in line.

Otherwise it stays in the backlog. Keep uncommitted work off the active board.

## Blocked

Blocked means waiting on something outside the team. When a ticket goes to Blocked, its comment has all four:

```
Blocked on: <what>
Unblocker: <team or person>
Tracking issue: <link, if any>
Blocked since: <YYYY-MM-DD>
```

If nobody on the other side owns the block, escalate it through the initiative's list of teams we depend on.

## Cross-team dependencies

Anything needed from another team is a tracked Jira issue (or a linked issue in their project) with an owner and a date, so it is visible on both sides. Mention it in the epic's "Teams involved".

## Backlog hygiene

When asked to tidy a board, check: blocked items still have a correct owner and next step; nothing open lacks a parent epic; every epic has a description and initiative link; no done epic has open children; nothing has sat in ready for weeks (promote it or send it back to the backlog).

```
Open issues with no parent epic:
project = <KEY> AND statusCategory != Done AND issuetype != Epic AND parent is EMPTY

Epics with no description:
project = <KEY> AND issuetype = Epic AND statusCategory != Done AND description is EMPTY

Done epics with open children (two steps; Jira cannot do it in one query):
project = <KEY> AND issuetype = Epic AND statusCategory = Done
project = <KEY> AND statusCategory != Done AND parent in (<keys from the first query>)
```

## Self-check before handing over

- [ ] Parent epic set (or epic has an initiative link + owner)
- [ ] Type matches the definitions above
- [ ] Title and outcome readable by a non-engineer; no code names or jargon
- [ ] Description opens with the problem, not the implementation
- [ ] No secrets or private customer details
- [ ] Acceptance criteria / done-when are testable by observing behaviour
- [ ] Designs linked if UI
- [ ] Dependencies named with owner
- [ ] No priority rationale copied from the initiative
- [ ] Assumptions and open questions called out
