# How I build with agents

This is a write-up of the agent setup I use every day for backend and production-support work on a B2B ordering and payments platform (Python, Django/FastAPI, PostgreSQL, Snowflake, AWS). Company-specific names, code and data are left out on purpose. What is here is the shape of the setup and the lessons from running it on real work.

## The main loop

Most of my work starts with an issue: a failed order export, a wrong price, an invoice that does not match a payment, an alert. My loop looks like this:

1. **Investigate** with an agent that has read-only access to the code, the logs and the data.
2. **Decide** myself what the root cause is, based on the evidence the agent collected.
3. **Fix** with an agent writing the change and the tests, then I review it like a PR from a teammate.
4. **Close out** with an agent drafting the customer reply and the investigation note, which I edit before sending.

The agent does the reading, searching and drafting. I own the conclusion and anything that leaves my machine.

## Tools

- **Claude Code** as the main environment.
- **MCP connectors** to the places context lives: ticketing (Intercom), logs (AWS CloudWatch, Sentry), data (Snowflake), incidents (Rootly), chat (Slack), code (GitHub).
- **Skills** for repeatable jobs, each one a written playbook the agent follows.
- **Hooks** for guardrails that should not depend on the model remembering a rule.
- **Subagents** for parallel work.

## Skills I wrote and use

| Skill | What it does |
|---|---|
| Ticket investigation | Step-by-step playbook: read the ticket, resolve the customer in the data warehouse, pull relevant logs, find the code path, reach one root cause with evidence. Forbids guessing: every claim needs a query result, log line or code reference. |
| Knowledge base of failure patterns | A growing reference of root causes from past tickets: recurring patterns, where the data actually lives, which mirrors are stale, verification steps. The investigation skill checks it first. |
| Log analyzer | Takes a job ID, a log URL or a plain-language question and figures out which log streams to search. |
| Closeout note | Turns findings into a mandatory "investigation and resolution" note for every ticket. |
| Reply drafter | Drafts a customer-facing reply in my voice from my short instruction and the ticket history. |
| Queue triage | Runs the investigation skill over every open ticket assigned to me and produces one report grouped by state: solved, needs data fix, needs engineering, waiting on customer. |
| Shift handoff | Builds the end-of-shift handoff from alerts, tickets touched and customer emails sent. |

## Running several agents at once

Queue triage is where parallel agents pay off. One subagent per ticket investigates independently. The main agent collects the results, removes duplicates and flags conflicts. I then review the report top to bottom, not each agent's raw transcript.

## Guardrails

- **Read-only by default.** Investigation agents get read access to data and logs. Writes go through me.
- **Hooks block destructive commands** (dropping or updating production data, force pushes) regardless of what the prompt says.
- **Evidence or it did not happen.** The investigation skill requires a query, log line or code reference for every claim. "Probably" is not a root cause.
- **Draft PRs only.** Agents can open a draft PR. A human reviews and merges.
- **Nothing customer-facing goes out unread.** Replies and notes are drafts until I edit them.

## Where agents failed and what I changed

- **Confident wrong root causes.** Early on the agent would find a plausible explanation and stop. Fix: the skill now asks for an alternative hypothesis and how it was ruled out, and checks the failure-pattern reference before concluding.
- **Missing context.** The agent did not know which tables were stale copies, so it queried the wrong place and got wrong answers. Fix: a short "where data lives" section in the knowledge base, loaded before any query.
- **Weak checks on fixes.** Generated code passed the existing tests but did not cover the case from the ticket. Fix: the fix step must first write a test that reproduces the ticket, see it fail, then make it pass.
- **Instructions too long to follow.** One giant prompt worked worse than several small skills with clear triggers. I split them and wrote precise descriptions of when each one applies.

## How I review agent output

I review it the way I would review a junior teammate: Is the evidence real? Does the fix address the cause or the symptom? Would this code still make sense to someone in six months? Is there a simpler deterministic solution where the model is not needed at all? A lot of good agent work ends with replacing a model call by ten lines of plain code.
