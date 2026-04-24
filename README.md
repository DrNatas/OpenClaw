# OpenClaw

Notes on how to use OpenClaw

## Index

- [Quick Start](#quick-start)
- [Adding an Agent](#adding-an-agent)
- [Listing Agents](#listing-agents)
- [Running an Agent](#running-an-agent)
- [Removing an Agent](#removing-an-agent)
- [Subagents](#subagents)
- [Configuration](#configuration)
- [More Information](#more-information)

## Quick Start

Add your first agent:

```bash
openclaw agents add my-agent \
  --workspace ~/.openclaw/workspace-my-agent \
  --model openai/gpt-4.1 \
  --non-interactive
```

## Usage

### Adding an Agent

Create a new agent in two ways:

**Interactive wizard** — Answer prompts to configure your agent:

```bash
openclaw agents add my-agent
```

**Non-interactive mode** — Specify all options upfront:

```bash
openclaw agents add my-agent \
  --workspace ~/.openclaw/workspace-my-agent \
  --model openai/gpt-5.4 \
  --non-interactive
```

**Parameters:**
- `agent-name` — Unique name for your agent
- `--workspace` — Path to the agent's workspace directory
- `--model` — Model to use (e.g., `openai/gpt-4.1`, `anthropic/claude-3.5-sonnet`)
- `--non-interactive` — Run without prompts

### Listing Agents

View all configured agents:

```bash
openclaw agents list
```

### Running an Agent

Start an agent session:

```bash
openclaw agents run <agent-name>
```

### Removing an Agent

Delete an agent:

```bash
openclaw agents remove <agent-name>
```

## Subagents

Subagents are background agents spawned from an existing agent run. They get their own session like `agent:<agentId>:subagent:<uuid>`.

```mermaid
graph TD
    A[Main Agent<br/>agent:&lt;agentId&gt;] -->|spawn| B[Subagent 1<br/>agent:&lt;agentId&gt;:subagent:&lt;uuid1&gt;]
    A -->|spawn| C[Subagent 2<br/>agent:&lt;agentId&gt;:subagent:&lt;uuid2&gt;]
    B -->|maxSpawnDepth=1| D[Cannot spawn children<br/>by default]
    C -->|maxSpawnDepth=1| E[Cannot spawn children<br/>by default]
    
    style A fill:#4CAF50,stroke:#2E7D32,color:#fff
    style B fill:#2196F3,stroke:#1565C0,color:#fff
    style C fill:#2196F3,stroke:#1565C0,color:#fff
    style D fill:#FF9800,stroke:#E65100,color:#fff
    style E fill:#FF9800,stroke:#E65100,color:#fff
```

### Spawning a Subagent

From your main agent session, run:

```bash
/subagents spawn main "Research this topic and summarize the findings"
```

That starts a background subagent under the `main` agent, returns a run id immediately, and when it finishes it announces the result back into the requester chat.

**Examples:**

```bash
/subagents spawn main "Summarize the last 3 error logs"
```

```bash
/subagents spawn main "Review this assignment rubric and suggest fixes" --model anthropic/claude-sonnet-4-6
```

```bash
/subagents spawn main "Do a deeper analysis of this repo" --thinking high
```

### Controlling Subagents

Useful follow-up commands from the same main-agent chat:

```bash
/subagents list
/subagents info <id>
/subagents log <id>
/subagents steer <id> "Focus only on authentication issues"
/subagents kill <id>
```

### Programmatic Usage

For skills or internal workflows, use `sessions_spawn`. It creates an isolated background subagent session, is always non-blocking, and supports options like `model`, `thinking`, `thread: true`, `sandbox: "require"`, and `context: "fork"` when you want the child to inherit the current transcript.

### Important Notes

- **Main can always spawn subagents**, but **subagents cannot spawn their own children by default** because `maxSpawnDepth` defaults to `1`.
- Only change `maxSpawnDepth` if you want nested orchestration like main -> subagent -> sub-subagent.

## Configuration

OpenClaw stores configuration in `~/.openclaw/config.json`. You can also set environment variables:

- `OPENCLAW_HOME` — Default workspace directory
- `OPENCLAW_MODEL` — Default model to use

## More Information

For additional commands and options, run:

```bash
openclaw --help
openclaw agents --help
```
