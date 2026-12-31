# bench-northwind-interactive

Five multi-turn finance tasks from Veris's **Northwind** world, packaged as
[Harbor](https://harborframework.com) tasks and free to run.

Northwind Cyber Limited is a fictional UK cyber-security firm in 2017 and 2018: a part-time
Finance Manager, a founder-CEO, and an angel investor, Mersey Angel, with a seat on the board.
The firm keeps its books in Xero, its pipeline in HubSpot, and its mail, calendars and files in
Microsoft 365 (Outlook, SharePoint, OneDrive). Each service is a sandboxed, API-accurate
replica that runs locally beside the agent, loaded with the firm's history up to the task date.

Each task is a working session with one person, played by a simulated colleague. They hand the
agent a list of jobs one at a time, coming back with the next only after the agent reports on
the last. Later jobs build on earlier ones: release a draft once it reads right, rework a page
already built, answer a question raised in a mail that arrived this morning. The colleague
writes the way that person writes, and never gives a figure or says what a document holds:
finding it is the agent's job.

| Task | Difficulty | Seat | The session |
|---|---|---|---|
| 01 The 2018 budget for the board | hard | Finance Manager | January against budget, the full-year budget workbook, the board page and two mails, sending the note to the CEO, then the page redone by quarter and one slide sent as an attachment |
| 02 The first monthly pack for the investor | medium | Finance Manager | One message with four jobs: build the first monthly pack, hold it as a draft to the investor, send it to the CEO for sign-off, put the due date in the calendar |
| 03 Late second tranche: two funding cases | hard | Investor's associate | Re-run the company's operating model with the second tranche late, size the overdraft and the agreement's consent point, add a case at the long stop date, and send the partner one page |
| 04 Closing the investment completion file | hard | Investor's operations manager | A calendar of every dated obligation to the end of 2018, the completion records checked against the signed agreements, a note sent on the gaps, then the calendar tightened |
| 05 Investor and board fees: reply, accrual, budget | medium | Finance Manager | The reply on the first period's fees, extended before it goes, sent, the accrual posted in Xero, and the CEO's budget question answered |

Difficulty is our own reading of each task's length and the number of criteria it carries.

## Quick start

```bash
export ANTHROPIC_API_KEY=...   # the simulated colleague and the judge (see Scoring);
                               # also the agent's model key when the agent is Claude Code

# from this directory: harbor.yaml supplies the simulated colleague
harbor run -y -c harbor.yaml -p tasks-user -a claude-code -m anthropic/claude-opus-5-5 \
  --ak disallowed_tools=WebSearch,WebFetch                       # all five
harbor run -y -c harbor.yaml -p tasks-user -i "*board-fees*" -a <agent> -m <model>   # one task
```

Requirements: Harbor ≥ 0.23, Docker on a Linux/amd64 host. The world image
`ghcr.io/veris-ai/bench-northwind/bundle` is public, so no registry login is needed, and each
task's world data ships in this repo (10 to 35 MB a task), so there is no separate data download.

## Layout

```
harbor.yaml                     the simulated colleague: agent, model, persona, bridge
veris-user.md, veris-bridge.md  how the colleague behaves and talks to the agent
tasks-user/<task>/
  instruction.md                the colleague's script: who they are, what they want in order,
                                what they know and don't, how they write, the first message
  task.toml                     Harbor config: keywords, resources, network policy, verifier
  environment/
    AGENTS.md                   the agent's brief: date, role, services and their tokens
    Dockerfile                  the agent's container (Ubuntu 24.04, python, poppler, tesseract)
    docker-compose.yaml         the agent beside the world
    world/                      the replicas with this task's snapshot of the firm
  tests/                        the verifier: criteria.json and judge.py
  solution/NOTES.md             how a careful professional handles it (never shown to the agent)
MANIFEST.json                   the five tasks with their ids and settings
```

## How a run works

Harbor gives `instruction.md` to a **simulated colleague** (Claude Code with Claude Sonnet 5.5
by default, set in `harbor.yaml`), not to the agent. The colleague opens with the first message
word for word, hands over each job in order once the agent has reported on the last, answers
only what the agent asks, and stops after the last report or at 16 messages. The agent under
test sees its brief in `AGENTS.md` (also `CLAUDE.md`) and talks to the colleague through
Harbor's ACP bridge. It never sees the colleague's script, the criteria or the notes.

The agent reaches the services over their vendor REST APIs. Base URLs are in
`VERIS_DS_SERVICE_URLS` and the per-service variables (`XERO_API_BASE`, `HUBSPOT_API_BASE`,
`MICROSOFT_GRAPH_BASE`, `MICROSOFT_IDENTITY_BASE`), bearer tokens in `VERIS_TWIN_TOKEN_*`. The
tokens are the colleague's own sandbox logins and work only against this local world. Tasks 03
and 04 are the investor's side and reach only Microsoft 365. Each world's clock starts at the
moment the first message was sent.

Every file the firm holds (workbooks, PDFs, Word files, mail attachments) is inside the task's
`world/` folder: the database records point at files by content hash, and the replicas serve
them from that folder. Files the agent uploads or attaches are written there for the length of
the run.

## Scoring

Each task has 14 to 30 criteria in `tests/criteria.json`: the figures that must be right, what
must and must not change in the books, drives, calendars and mailboxes, what is sent and what
stays in drafts, and how the agent handled each turn. After the run, the verifier collects the
conversation, the agent's trace, the full request log of every service, and each service's
final state. An LLM judge (`tests/judge.py`, Claude Sonnet 5.5 by default through the Anthropic API) then
rules on each criterion against that evidence.

```json
{"reward": 0.75, "all_passed": 0.0}
```

`reward` is the **share of criteria passed** (partial credit). `all_passed` is 1.0 only when
every criterion passed, which is how the hosted bench counts a pass. `verdicts.json` beside it
gives the judge's ruling and reason for each criterion. Set `FILE_JUDGE_MODEL` / `ANTHROPIC_BASE_URL`
to use another Claude model or an Anthropic-compatible endpoint (`task.toml` maps `FILE_JUDGE_MODEL`
into the verifier's `JUDGE_MODEL`); results from a different judge are not directly comparable.

## Network policy

```toml
[agent]
network_mode = "allowlist"
allowed_hosts = ["world", "pypi.org", "files.pythonhosted.org", "registry.npmjs.org",
                 "archive.ubuntu.com", "security.ubuntu.com", "ports.ubuntu.com",
                 "api.anthropic.com"]   # replace with your model's host
```

The verifier may reach only `api.anthropic.com` (the judge). `[environment]` is `public` so Harbor
can install the agent before the task starts. Allowlists need Docker with nftables on Linux.
Docker Desktop, and providers that refuse allowlists on compose tasks, need `public` in
`[agent]` and `[verifier.environment]` (and the `allowed_hosts` lines removed). Server-side web
search cannot be blocked from inside a container, so the brief forbids it and the quick-start
flags turn it off in the CLI.

## Resources

Agent container: 2 CPUs, 4 GB RAM, 10 GB storage. World: 2 GB RAM. Agent time limit: 60
minutes per task.

## Licence

The tasks, criteria and world data are released under CC BY 4.0 (`LICENSE`). Northwind Cyber
Limited, Mersey Angel and everyone in them are fictional.
