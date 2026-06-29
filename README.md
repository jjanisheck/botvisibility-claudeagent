<p align="center">
  <img src="https://botvisibility.com/botvisibility-logo-white.svg" alt="BotVisibility" width="400">
</p>

<p align="center">
  <strong>Audit any site or repo against the 58-item BotVisibility Checklist — as a Claude Managed Agent.</strong>
</p>

---

**BotVisibility Checker** is a [Claude Managed Agent](https://platform.claude.com/docs/en/managed-agents/overview) that scores websites and source repositories against the [58-item BotVisibility Checklist](https://botvisibility.com). Point it at a URL or a local path, and it returns a scored report with findings, severities, and prioritized fixes — no custom agent loop, sandbox, or tool runtime to build yourself.

This repository contains the agent definition in two interchangeable formats:

- [`botvisibility-agent.yaml`](./botvisibility-agent.yaml) — primary, human-edited source
- [`botvisibility-agent.json`](./botvisibility-agent.json) — JSON mirror of the same spec

Upload either file to Anthropic's Managed Agents API and you have a deployable auditor.

## What It Does

AI agents (ChatGPT, Claude, Copilot, custom GPTs, MCP clients) need machine-readable metadata to discover and interact with your site. Most sites ship with none of it. BotVisibility Checker is the diagnostic that tells you exactly what's missing — and how much it matters.

**Audit** a live URL with a two-round fetch budget. **Evaluate** all 58 checklist items from the data collected. **Score** Discoverable, Usable, Optimized, Indexable, and Agent-Native independently. **Prioritize** fixes by High / Medium / Low severity with realistic effort estimates.

Give it a URL — it audits the live site. Give it a local repo path — it runs the BotVisibility CLI and supplements with manual checks. Paste raw HTML — it audits statically.

## The 58-Item Checklist

BotVisibility tests against 5 levels:

| Level | Name | Checks | What It Means |
|-------|------|--------|---------------|
| 1 | **Discoverable** | 18 | Bots can find you. Metadata, machine-readable files, and structured data are in place. |
| 2 | **Usable** | 11 | Your API works for agents. Auth, errors, and core operations are agent-compatible. |
| 3 | **Optimized** | 7 | Agents work efficiently. Pagination, filtering, and caching reduce token waste. |
| 4 | **Indexable** | 15 | AI search systems can find, index, and ground answers in your site. Crawl access, page experience, structured data, and content quality. |
| 5 | **Agent-Native** | 7 | First-class agent support. Intent endpoints, sessions, scoped tokens, and tool schemas. |

Scoring follows the BotVisibility v2 model: an **Achieved Level** (0–5) computed with a weighted cross-level algorithm — a level is reached at ≥50% of its own checks once the level below is reached, with a shortcut for sites that over-invest higher up — plus a letter **Grade** (`perfect` / `excellent` / `good` / `fair` / `needs-work`) over the applicable (non-N/A) items. Level 5 (Agent-Native, items 5.1–5.7) is scored externally from declarations in the fetched artifacts (agent card, MCP manifest, OpenAPI spec, `oauth-protected-resource`, etc.); the `npx botvisibility` CLI path adds deeper authenticated verification for local-repo audits.

## Features

### Two-Round Fetch Discipline
The agent operates under a strict tool budget to keep audits fast, cheap, and deterministic:

- **Round 1** — four parallel fetches: homepage HTML, HTTP response headers, `robots.txt`, and `sitemap.xml`
- **Round 2** — a single parallel batch: 11 standard well-known probes (`/.well-known/llms.txt`, `/llms.txt`, `agent.json`, `ai.json`, `mcp.json`, `api-catalog`, `oauth-protected-resource`, `openid-configuration`, `skills/index.json`, `/skill.md`, and an `Accept: text/markdown` probe via `curl`), plus up to three follow-up fetches for specific URLs surfaced in Round 1 (e.g. a non-standard OpenAPI path or RSS/Atom feed)
- **No Round 3.** After Round 2 the agent goes silent and writes the full report. A 404 / non-200 on a probed path is treated as `FAIL` for that item — no retry on alternate paths. Items with no probe and no Round-1 evidence are marked `N/A`.

This prevents runaway tool loops and makes every audit cost-predictable.

### Silent Execution
The agent emits **nothing** to the user between the session-start greeting and the final report — no "fetching now", no progress updates, no status chatter. You get one message back: the full report.

### Structured Report Output
Every audit produces a 7-section report with a fixed schema, suitable for piping into dashboards or downstream tooling:

| Section | Content |
|---|---|
| 1. Input & Scope | Interpreted input, resources fetched, access limitations |
| 2. Overall Score | Raw `X / 58` (excludes N/A), Achieved Level (0–5), and Grade |
| 3. Category Scores | Per-level scores in a 5-row table |
| 4. Findings Table | One row per check: `#`, Item, Status, Severity, Finding |
| 5. Agent-Native Detail | Items 5.1–5.7 evidence summary (also scored inline in the Findings Table) |
| 6. Prioritized Recommendations | High → Medium → Low, each with fix / rationale / effort |
| 7. Limitations | Items that couldn't be fully evaluated and what access is needed |

Status values: **PASS**, **FAIL**, **PARTIAL**, **N/A**. Severity (for FAIL/PARTIAL only): **High** (blocks agent discovery/usability), **Medium** (degrades agent UX), **Low** (best-practice gap). Effort estimates: **Quick Win** (< 1 hr), **Moderate** (half-day), **Complex** (multi-day).

### Dual Input Modes

| Input | Behavior |
|---|---|
| Full URL (`https://example.com`) | Fetches the live site; does not run the CLI |
| Partial domain (`example.com`) | Prepends `https://` and notes the assumption |
| Local repo path (`/path/to/project`) | Runs `npx botvisibility <path>` via bash, then supplements with manual checks |
| Raw HTML pasted inline | Audits statically; notes that server-side signals can't be evaluated |
| Unclear input | Asks for clarification before proceeding |

### Graceful Failure Handling
- Any fetch error → affected items marked `N/A`, audit continues.
- Bot block / CAPTCHA → flagged as its own checklist signal, fetch-dependent items marked `N/A`.
- `npx botvisibility` failure → falls back to fully manual evaluation and notes it in the report.

### Built on the Managed Agents Toolset
The agent uses the full [`agent_toolset_20260401`](https://platform.claude.com/docs/en/managed-agents/tools) built-in toolset — `bash`, `read`, `write`, `edit`, `glob`, `grep`, `web_fetch`, `web_search` — with `permission_policy: always_allow` so audits run unattended. `web_fetch` handles homepage/robots/sitemap/Round 2; `bash` + `curl -sI` handles the headers check (since `web_fetch` doesn't expose raw response headers).

## Deployment

This is an agent definition, not a runtime application. To use it, you register it with Anthropic's Managed Agents API and launch sessions against it.

### Requirements

- A [Claude API key](https://platform.claude.com/settings/keys)
- Access to Claude Managed Agents (enabled by default for all API accounts)
- The beta header `anthropic-beta: managed-agents-2026-04-01` on every Managed Agents request

### Register the Agent

```bash
curl -fsSL https://api.anthropic.com/v1/agents \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d @botvisibility-agent.json
```

The response includes an agent ID you'll pass when starting sessions.

### Environment Prerequisites

Your Managed Agents Environment must have:

- **Node.js + npm** on `PATH`. Local-repo audits run `npx botvisibility <path>`, which requires Node.
- **Outbound network access** to arbitrary user-supplied hostnames (for live-site audits) and to the npm registry (so `npx botvisibility` can resolve on first run). If the environment's network policy is deny-by-default, both must be allowlisted.
- **No mounted files required** — local-repo audits assume the repo is present in the container working directory when the session starts.

See the [Managed Agents Environments docs](https://platform.claude.com/docs/en/managed-agents/overview) for Environment configuration.

### Start a Session

Create a Session that references the agent ID and your Environment, then send a user event with either a URL or a local path. The agent replies with its greeting, waits for input, and returns the full report after Round 2. See the [Managed Agents quickstart](https://platform.claude.com/docs/en/managed-agents/quickstart) for session lifecycle details.

## Repository Structure

```
botvisibility-claudeagent/
├── botvisibility-agent.yaml      # Agent definition (primary source)
├── botvisibility-agent.json      # JSON mirror — must stay in sync with YAML
├── CLAUDE.md                     # Guidance for Claude Code when editing this repo
├── README.md                     # You are here
└── LICENSE                       # MIT
```

Both spec files contain the same fields:

| Field | Purpose |
|---|---|
| `name` | Human-readable agent name (`BotVisibility Checker`) |
| `description` | One-line summary shown in agent listings |
| `model` | Model ID and speed preset (`claude-sonnet-4-6`, `standard`) |
| `system` | The full operating contract — greeting, fetch budget, input routing, report schema |
| `tools` | `agent_toolset_20260401` with `always_allow` permissions |
| `skills` | Empty for now — reserved for future skill-based extraction |
| `metadata` | Empty — reserved for deployer use |

## How Scoring Works

**Levels 1-4 (Progressive):**
- Level 1 achieved: 50%+ of L1 checks passing
- Level 2 achieved: (L1 ≥ 50% AND L2 ≥ 50%) OR (L1 ≥ 35% AND L2 ≥ 75%)
- Level 3 achieved: (L2 achieved AND L3 ≥ 50%) OR (L2 ≥ 35% AND L3 ≥ 75%)
- Level 4 achieved: (L3 achieved AND L4 ≥ 50%) OR (L3 ≥ 35% AND L4 ≥ 75%)

**Level 5 (Independent):**
- Scored separately from L1-4
- Achieved when 50%+ of applicable L5 checks pass
- A site can be "Level 2 + Agent-Native Ready"

Checks return **PASS**, **PARTIAL**, **FAIL**, or **N/A**. `N/A` checks are excluded from scoring denominators.

## Customization

Both spec files are intentionally simple and hand-editable. The most common customizations:

- **Change the model.** Swap `claude-sonnet-4-6` for another model ID in the `model.id` field.
- **Tighten the tool surface.** Add a `configs` array to disable tools you don't need (e.g. `web_search`):
  ```yaml
  tools:
    - type: agent_toolset_20260401
      default_config:
        enabled: true
        permission_policy:
          type: always_allow
      configs:
        - name: web_search
          enabled: false
  ```
- **Edit the system prompt.** The `system:` block is the operating contract. When modifying it, preserve the two-round fetch budget, the silent-execution rule, the input-routing logic, the 58-item structure (18/11/7/15/7), and the 7-section report schema unless you intentionally want to change them. See [CLAUDE.md](./CLAUDE.md) for the full list of invariants.
- **Keep YAML and JSON in sync.** The two files must stay semantically identical — edit both in the same commit and diff them after.

## Contributing

This is an open source project. Contributions welcome.

1. Fork the repository
2. Create a feature branch
3. Make your changes (updating both `botvisibility-agent.yaml` and `botvisibility-agent.json` together)
4. Submit a pull request

## License

Released into the public domain under [The Unlicense](./LICENSE).

## Links

- [BotVisibility Checklist](https://botvisibility.com) — The full 58-item checklist
- [BotVisibility for WordPress](https://github.com/jjanisheck/botvisibility-wp) — Sister plugin that implements the checklist inside a WordPress site
- [Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview) — Anthropic's managed agent harness
- [Managed Agents Tools reference](https://platform.claude.com/docs/en/managed-agents/tools) — Built-in toolset documentation
