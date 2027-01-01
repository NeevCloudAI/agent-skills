---
name: neev-sandbox-integrate
description: Adds NeevCloud sandboxes to the code of the user's app or agent. Detects the stack and agent framework, installs the SDK, sets up the sandbox credentials without them passing through chat, picks the right integration pattern, writes the integration code, and proves it works with a smoke test. Use when asked to add sandboxes or sandbox tools to an app or agent, give an app's agent a place to run code, or integrate NeevCloud sandboxes with the SDK. Not for connecting the coding agent itself to a sandbox (use neev-sandbox-quickstart), and not for GPUs, VMs or other platform resources.
metadata:
  author: neevcloud
  version: "1.2.0"
---

# neev-sandbox-integrate

Take the user from "add sandboxes to my app" to working, tested integration code in one pass. Decide everything you can from the project. Stop only for the two things only the user can do:

1. **Put the credentials** in `.env`.
2. **Approve the smoke test,** which creates a billed sandbox.

For API details, use the `neev-sdk` skill. For connecting the coding agent itself to a sandbox, use `neev-sandbox-quickstart`. This skill covers sandboxes only. GPUs, VMs and other platform resources go through NeevCloud's separate platform MCP server, not this setup. Docs index: https://docs.ai.neevcloud.com/llms.txt. Fetch only the pages you need.

## 1. Inspect the Project

Without changing anything, find:

| Look for | In | Decides |
|---|---|---|
| Language | `package.json`, `pyproject.toml`, `requirements.txt` | TypeScript or Python SDK |
| Agent framework | Dependencies: `ai`, `@openai/agents`, `openai-agents`, `@anthropic-ai/claude-agent-sdk`, `claude-agent-sdk`, `langgraph`, `langchain` | The adapter in step 4 |
| Server runtime | Next.js route handlers or server actions, Express, FastAPI, a CLI script | Where the sandbox code lives. **Never in browser code** |
| Existing sandbox use | `@neevcloud/sdk`, `neevai`, `NEEV_` variables | Extend it rather than adding a second setup |

If the directory has no project, don't ask: scaffold a one-file TypeScript demo (`sandbox-demo.ts`), or Python if the user said so.

## 2. Install the SDK

```bash
npm install "@neevcloud/sdk@^0.9.0"      # TypeScript / JavaScript (Node 18+, server-side only)
pip install "neevai>=0.9.0"              # Python 3.10+
```

With a Python framework, install its extra: `neevai[openai-agents]`, `neevai[claude]` or `neevai[langchain]`. JavaScript frameworks are installed as usual (`ai`, `@openai/agents`, `@anthropic-ai/claude-agent-sdk`). Use the project's package manager (pnpm, yarn, bun, uv, poetry) if it has one.

## 3. Credentials: The User Does This, Not You

The SDK reads three variables:

| Variable | Where the user gets it |
|---|---|
| `NEEV_API_KEY` | Console → API keys, **Resource Type: Sandboxes**. See https://docs.ai.neevcloud.com/getting-started/create-api-key |
| `NEEV_ORG_ID`, `NEEV_PROJECT_ID` | https://docs.ai.neevcloud.com/getting-started/org-and-project. If `neev-cli` is signed in, `neev-cli context current` shows them |

1. Add the three names, with empty values, to `.env.example`, and to `.env` if they're missing there.
2. Make sure `.gitignore` covers `.env`.
3. Make sure the code actually loads `.env`:
   - Next.js and Vite load it themselves.
   - A plain Node script needs `node --env-file=.env` (Node 20.6+), or `dotenv`.
   - Python needs `python-dotenv` and a `load_dotenv()` call.
4. If the values are already set in the environment or `.env`, continue.
5. Otherwise **stop** and ask the user to paste them into `.env` themselves. Never ask for them in chat, never print them, never write a real key into a file.

This is a project API key, not a Personal Access Token (`pat-nc-…`). The two are not interchangeable.

## 4. Pick the Pattern

Choose from the project, state your choice in one line, and go on. Don't ask.

| The project is... | Use | Docs |
|---|---|---|
| An agent on the Vercel AI SDK | `toAiSdk` from `@neevcloud/sdk/agent-tools/ai-sdk` | `/build-your-own-agent/vercel-ai-sdk` |
| An agent on the OpenAI Agents SDK | `toOpenAIAgents` from `@neevcloud/sdk/agent-tools/openai-agents`, or `to_openai_agents` from `neevai.agent_tools.openai_agents` | `/build-your-own-agent/openai-agents-sdk` |
| An agent on the Claude Agent SDK | `toClaude` from `@neevcloud/sdk/agent-tools/claude`, or `to_claude` from `neevai.agent_tools.claude` | `/build-your-own-agent/claude-agent-sdk` |
| An agent on LangChain or LangGraph (Python) | `to_langchain` from `neevai.agent_tools.langchain` | `/build-your-own-agent/langgraph` |
| An agent on another framework or a raw model API | `SandboxTools` with `specs()` and `call(name, args)` | `/build-your-own-agent/tool-contract` |
| An app that runs code it didn't write (AI-generated code, user code) | The SDK directly: create, `exec`, delete | The `neev-sdk` skill |
| Not code: the user wants their own coding agent to work in a sandbox | Stop here and use the `neev-sandbox-quickstart` skill | `/agentic-studio/overview/integrations-and-support/sandbox-mcp-server` |

All doc paths are under https://docs.ai.neevcloud.com. Copy the framework example from its page; don't write it from memory.

### Lifecycle Default

| The project is... | Sandbox lifetime |
|---|---|
| A chat app | **One per conversation:** create on the first tool call, named after the thread. Reuse it with `get(name)`, let it pause when idle, delete it when the thread ends |
| A script, CI job or one-shot task | **One per run:** create it, then delete it in `finally` |

### Defaults to Apply

- **Agent tools:** start with `run_command`, `write_file`, `read_file`, `stat_path`, `move_path` and `delete_path`, which are always on. Turn on `allowProcesses` / `allow_processes` if the agent runs servers, builds or tests. Leave `allowPreview` and `allowRollback` off unless the product needs them.
- **Internet:** off by default. Allow only the hosts the task needs, with `egress: { mode: "allow_list", allow: [{ host: "registry.npmjs.org" }] }`. pip needs both `pypi.org` and `files.pythonhosted.org`. A hanging `pip install` or `npm install` means a missing host.
- **Fatal errors:** wire the adapter's fatal-error path, so an auth error stops the run instead of looping. With `toAiSdk`, pass `abortSignal: guard.signal` and call `guard.raiseIfFailed()` in a `finally`.
- **Claude Agent SDK:** pass the adapter's `options()` into the SDK's options as they are. They switch Claude Code's built-in tools off, which would act on the user's machine rather than the sandbox; never add them back.
- **The key stays server-side.** Sandbox code runs only in server code. The model sees tool results, never `NEEV_API_KEY`.

## 5. Write the Code

- **Keep it small:** add one module for the integration, for example `lib/sandbox.ts` or `sandbox_tools.py`, that creates or gets the sandbox and returns the adapted tools. Wire it into the existing agent or route in as few lines as possible. Change nothing unrelated.
- **Per-conversation reuse** looks like this:

```typescript
import { ConflictError, Neev, NotFoundError } from "@neevcloud/sdk";

const neev = new Neev();

// Names allow lowercase letters, digits and hyphens, at most 63 characters.
const nameFor = (threadId: string) =>
  `chat-${threadId.toLowerCase().replace(/[^a-z0-9-]+/g, "-")}`.slice(0, 63).replace(/-+$/, "");

export async function sandboxFor(threadId: string) {
  const name = nameFor(threadId);
  let sandbox;
  try {
    sandbox = await neev.sandboxes.get(name);
  } catch (err) {
    if (!(err instanceof NotFoundError)) throw err;
    try {
      sandbox = await neev.sandboxes.create({ name });
    } catch (err) {
      // Two first calls in one thread race to create it; the loser uses the winner's.
      if (!(err instanceof ConflictError)) throw err;
      sandbox = await neev.sandboxes.get(name);
    }
  }
  // A paused sandbox wakes on its next call; waiting on it would throw.
  if (sandbox.phase !== "Paused") await sandbox.waitUntilReady();
  return sandbox;
}
```

```python
import re

from neevai import ConflictError, NeevAI, NotFoundError

neev = NeevAI()

def name_for(thread_id: str) -> str:
    # Names allow lowercase letters, digits and hyphens, at most 63 characters.
    return re.sub(r"[^a-z0-9-]+", "-", f"chat-{thread_id}".lower())[:63].rstrip("-")

def sandbox_for(thread_id: str):
    name = name_for(thread_id)
    try:
        sandbox = neev.sandboxes.get(name)
    except NotFoundError:
        try:
            sandbox = neev.sandboxes.create({"name": name})
        except ConflictError:
            # Two first calls in one thread race to create it; the loser uses the winner's.
            sandbox = neev.sandboxes.get(name)
    # A paused sandbox wakes on its next call; waiting on it would throw.
    if sandbox.phase != "Paused":
        sandbox.wait_until_ready()
    return sandbox
```

Two threads whose ids differ only in characters the name drops share a sandbox. If that matters, hash the id instead.

## 6. Prove It Works

1. Run the project's typecheck or lint.
2. **Ask once:** "Create one test sandbox to check the setup? It's billed while it runs, and I delete it right after."
3. On yes, run a script that does the following, and show its output:
   1. Creates a sandbox.
   2. Waits until it's ready.
   3. Runs `echo neev-ok`.
   4. Deletes the sandbox in `finally`.

| If it fails with | Do this |
|---|---|
| An error naming a missing `NEEV_API_KEY`, `NEEV_ORG_ID` or `NEEV_PROJECT_ID` | `.env` isn't loaded or isn't filled in: see step 3 |
| 401 or 403 | Wrong key type or project: the key must be a **Sandboxes** key in this project. Ask the user to fix `.env` |
| `sandbox_quota_exceeded` | Report the quota; don't retry |
| A timeout on install inside the sandbox | Egress: add the missing host |

## 7. Report

End with:
- **What you chose:** the pattern, the lifecycle, and any tools you turned on, one line each.
- **Files changed.**
- **The smoke-test result.**
- **One next step:** the line to run the user's app.
