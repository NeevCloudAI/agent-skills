---
name: neev-sandbox-quickstart
description: The fastest start with NeevCloud sandboxes. Connects the coding agent you are running in (Claude Code, Cursor, Codex) to a sandbox over MCP in a few minutes, so it can run commands and edit files there right away. Use when asked to "set up a NeevCloud sandbox", get started with or try NeevCloud sandboxes, or give this agent a sandbox. To add sandboxes to the code of an app or agent, use neev-sandbox-integrate instead.
metadata:
  author: neevcloud
  version: "1.2.0"
---

# neev-sandbox-quickstart

Connect the agent you are running in to one NeevCloud sandbox over MCP, and prove it works. This needs one project API key and nothing else: no SDK, no CLI, no Personal Access Token and no sign-in. Don't install or ask for any of them.

The user does one thing: set the key. Decide everything else yourself.

The user restarts the agent once, partway through, and pastes the prompt again. The restarted agent starts with no memory of this run, so begin every run here: if the `neev-sandbox` tools are already available to you, skip to step 3.

If the user wants sandboxes in their app's or agent's own code, stop and use `neev-sandbox-integrate`. For Claude Desktop, other MCP clients, or troubleshooting, use `neev-sandbox-mcp`.

## 1. Check the Key

Check that `NEEV_API_KEY` is set, without printing it:

- macOS and Linux: `[ -n "$NEEV_API_KEY" ] && echo "NEEV_API_KEY is set" || echo "NEEV_API_KEY is not set"`
- Windows PowerShell: `if ($env:NEEV_API_KEY) { "NEEV_API_KEY is set" } else { "NEEV_API_KEY is not set" }`

If it is set, go on. Otherwise **stop** and tell the user to:

1. Create a project API key in the NeevCloud console with **Resource Type: Sandboxes**. See https://docs.ai.neevcloud.com/getting-started/create-api-key.
2. Set `NEEV_API_KEY` in their shell profile, or as a user environment variable on Windows. A `.env` file is not enough: the agent reads the environment it was launched from.
3. Restart this agent from a new terminal, and paste the same prompt again.

Never ask for the key in chat, and never write its value into a file. A Personal Access Token (`pat-nc-…`) does not work here.

## 2. Write the Config

Name the sandbox after the project directory: lowercase letters, digits and hyphens, starting with a letter, at most 63 characters.

Write the config for the agent you are running in. The key stays an environment reference in every one of them. If `neev-sandbox` is already configured with this URL and sandbox name, leave it. If it differs, show the user the difference and ask before replacing it.

**Claude Code:** `.mcp.json` in the project root. It holds no secret, so it is safe to commit.

```json
{
  "mcpServers": {
    "neev-sandbox": {
      "type": "http",
      "url": "https://mcp.sandboxes.as-south-1.ai.neevcloud.com/mcp",
      "headers": {
        "Authorization": "Bearer ${NEEV_API_KEY}",
        "x-sandbox-name": "my-agent"
      }
    }
  }
}
```

**Cursor:** `.cursor/mcp.json` in the project.

```json
{
  "mcpServers": {
    "neev-sandbox": {
      "url": "https://mcp.sandboxes.as-south-1.ai.neevcloud.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:NEEV_API_KEY}",
        "x-sandbox-name": "my-agent"
      }
    }
  }
}
```

**Codex:** `~/.codex/config.toml`.

```toml
[mcp_servers.neev-sandbox]
url = "https://mcp.sandboxes.as-south-1.ai.neevcloud.com/mcp"
bearer_token_env_var = "NEEV_API_KEY"
http_headers = { "x-sandbox-name" = "my-agent" }
```

Any other agent: use `neev-sandbox-mcp`.

## 3. Restart and Verify

An agent loads a new MCP server only after a restart. Tell the user exactly what to do:

| Agent | Restart |
|---|---|
| Claude Code | Restart it, approve `neev-sandbox` when asked, and check it in `/mcp` |
| Cursor | Turn `neev-sandbox` on under **Customize** in the sidebar |
| Codex | Restart it, and check it in `/mcp` |

After the restart they paste the same prompt again, and that run continues here:

1. List the `neev-sandbox` tools. If there are none, the restart or approval didn't happen: repeat the table above.
2. Call `get_sandbox`:
   - "No sandbox is bound to this connection": the connection works. Go to step 4.
   - It returns a sandbox: that name is already taken in this project. Ask whether it is the user's. If it is, skip creating and go to step 4's `exec`. If not, pick another name, update the config, and restart again.

| If it fails with | Do this |
|---|---|
| `401`, "API key is invalid or has been revoked" | The key is unset, wrong, revoked or a PAT. Check `NEEV_API_KEY` in the terminal the agent was started from |
| `401`, "API key has expired" | Create a new key |
| `403`, "API key is not allowed for sandboxes" | The key is for another resource type. Create one with **Resource Type: Sandboxes** |

## 4. First Run

**Ask once:** "Create the sandbox `<name>` now? It holds quota until you delete it, and pauses after 15 idle minutes, which stops compute billing."

On yes:

1. Call `create_sandbox` once, with no arguments. It takes the configured name and returns once the sandbox is ready. Never call it again for this sandbox: a second call creates another sandbox, which holds quota too.
2. Call `exec` with `program: "echo"` and `args: ["neev-ok"]`, and show the output.

The sandbox has no internet access by default. If an install hangs, the host isn't allowed yet. The MCP tools can't change that; the user allows hosts through the console, CLI or SDK.

## 5. Report

End with:

- **Sandbox:** its name, and whether it was created.
- **Config:** the file you wrote.
- **Result:** the `echo neev-ok` output, or where it stopped.
- **Next:** the agent can now work in the sandbox; `neev-sandbox-mcp` has the rules for doing it safely. To add sandboxes to an app or agent's own code, say "Add NeevCloud sandboxes to my app".
