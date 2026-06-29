# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This repo contains the **definition** of a Claude agent called "BotVisibility Checker" — not a runnable application. The deliverable is the agent spec itself, expressed in two equivalent files:

- `botvisibility-agent.yaml` — primary, human-edited source
- `botvisibility-agent.json` — JSON mirror of the same spec

Both files describe one agent (model, system prompt, tools, skills, metadata) that audits websites or local repos against a 58-point "BotVisibility" checklist (Discoverable / Usable / Optimized / Indexable / Agent-Native).

There is no build system, no test suite, no package manager, no source code beyond these two spec files.

## Keeping YAML and JSON in Sync

The two files must stay semantically identical. When editing one, mirror the change in the other in the same commit. The `system` prompt in particular is long and easy to drift — diff both files after edits.

## Editing the System Prompt

The `system:` block in the YAML is the agent's operating contract and is deliberately strict. When modifying it, preserve these invariants unless the user explicitly asks to change them:

- **Two-round fetch budget.** The agent performs Round 1 (homepage HTML, headers, robots.txt, sitemap) and Round 2 (a single parallel batch: 11 standard well-known probes — `/.well-known/llms.txt`, `/llms.txt`, `agent.json`, `ai.json`, `mcp.json`, `api-catalog`, `oauth-protected-resource`, `openid-configuration`, `skills/index.json`, `/skill.md`, and a `curl -sI -H 'Accept: text/markdown'` probe — plus up to 3 follow-up fetches for non-standard URLs surfaced in Round 1), then writes the report. No Round 3. 404 / non-200 on a probed path → FAIL for that item, no retry on alternate paths.
- **Silence until the report.** The agent must not emit progress messages, status updates, or "fetching now" chatter between rounds.
- **Session-start greeting.** The exact welcome message is part of the contract — don't paraphrase it casually.
- **Input routing rules.** Full URL → live fetch (no `npx botvisibility`). Local path → `npx botvisibility <path>` then manual supplement. Partial domain → prepend `https://` and note assumption. Raw HTML → static audit only.
- **Report structure.** Sections 1–7 and the findings table schema (#, Item, Status ∈ {PASS, FAIL, PARTIAL, N/A}, Severity ∈ {High, Medium, Low, —}, Finding) are load-bearing for downstream consumers. Section 2 reports three roll-ups — raw `X / 58`, Achieved Level (0–5), and Grade — per the Scoring Model. Section 5 is the Agent-Native detail summary.
- **Scoring model (BotVisibility scoring v2).** Achieved Level uses the weighted cross-level algorithm (a level is reached at ≥50% of its own checks once the level below is reached, or via the ≥35%-below / ≥75%-self shortcut); Grade is `perfect` / `excellent` (≥0.90) / `good` (≥0.70) / `fair` (≥0.50) / `needs-work`, computed over applicable (non-N/A) items. Keep these thresholds in sync with botvisibility.com.
- **Checklist shape.** 58 items split 18 / 11 / 7 / 15 / 7 across the five categories (Discoverable / Usable / Optimized / Indexable / Agent-Native). Items 5.1–5.7 (Agent-Native) are scored externally from declarations in the fetched artifacts — not CLI-only — and also summarized in Section 5; the `npx botvisibility` CLI path does deeper authenticated verification for local-repo audits.

If a change to the prompt alters any of the above (e.g. adds a Round 3, changes item counts, renames categories), call that out explicitly in the commit message.

## Tool Configuration

The agent uses `agent_toolset_20260401` with `permission_policy: always_allow`. This is the full Claude Managed Agents built-in toolset (`bash`, `read`, `write`, `edit`, `glob`, `grep`, `web_fetch`, `web_search`), and `always_allow` is intentional — the agent is expected to fetch web resources and shell out to `curl` / `npx botvisibility` without prompting. Don't tighten this without reason.

Note: `web_fetch` returns fetched content but **not raw HTTP response headers**. The Round 1 headers check therefore uses `bash` + `curl -sI` on purpose — don't "simplify" it to `web_fetch`.

## Deploying this Agent (Claude Managed Agents)

These spec files are uploaded as a Claude Managed Agents **Agent** definition. The runtime has three concepts the spec interacts with:

| Concept | Where defined | What it controls |
|---|---|---|
| **Agent** | this repo (`botvisibility-agent.{yaml,json}`) | model, system prompt, tools, skills, MCP servers |
| **Environment** | created separately by the deployer | container image, pre-installed packages, network policy, mounted files |
| **Session** | created per audit run | a running instance of (Agent × Environment) that handles one user task |

**API basics** (for whoever deploys this):

- Endpoint: `POST https://api.anthropic.com/v1/agents` to register the agent from one of these spec files.
- Required beta header on every Managed Agents request: `anthropic-beta: managed-agents-2026-04-01` (hyphens, not underscores — easy to mistype given the toolset ID uses underscores).
- Current API state: **beta**. Behaviors may shift between releases.

**Environment prerequisites for this specific agent:**

- **Node.js + npm** available on `PATH`. The system prompt runs `npx botvisibility <path>` for local-repo audits, which will fail in a Node-less container.
- **Outbound network** to (a) arbitrary user-supplied hostnames (for live-site audits via `web_fetch` / `curl`) and (b) the npm registry (so `npx botvisibility` can resolve the CLI on first run). If the environment's network policy is deny-by-default, both need to be allowlisted.
- No mounted files are required by the spec itself; local-repo audits assume the repo is already present in the container working directory when the session starts.

When reviewing an Environment config for this agent, those three items are the things worth checking.
