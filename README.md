# NeevCloud Agent Skills

Official agent skills for NeevCloud. They teach a coding agent — Claude Code, Cursor, Codex, and others — how to drive NeevCloud sandboxes with the CLI, the SDKs and the sandbox MCP server, including the parts that are easy to get wrong.

## Install

You need Node.js 22.20 or later for `npx skills`.

```bash
npx -y skills add NeevCloudAI/agent-skills -g --all
```

To connect an agent to a sandbox over MCP only, install just that skill:

```bash
npx -y skills add NeevCloudAI/agent-skills -g -s neev-sandbox-mcp -y
```

Check what is installed:

```bash
npx -y skills list -g --json
```

Re-run the add command to update to the latest version.

### As a plugin

If your agent supports plugin marketplaces, you can install these skills without `npx`. In Claude Code, add the marketplace and then install the plugin from it:

```
/plugin marketplace add NeevCloudAI/agent-skills
/plugin install neevcloud@neevcloud
```

Manifests are provided for Claude Code, Codex, and Cursor, plus a generic one for agents that read `.agents/plugins`. Both install paths deliver the same skills.

## Skills

| Skill | Use it for |
|---|---|
| `neev-sandbox-quickstart` | **Start here.** Connects your coding agent to a sandbox over MCP in a few minutes, with only an API key (no SDK, CLI or sign-in), and runs a first command in it |
| `neev-sandbox-integrate` | Adds sandboxes to your app's or agent's code: installs the SDK, sets up credentials, picks the adapter for your agent framework, writes the code, and tests it |
| `neev-cli` | Installing and signing in, choosing an organization and project, sandbox lifecycle, and running files, commands, and processes from a shell or CI |
| `neev-sdk` | Building against NeevCloud from TypeScript or Python — sandboxes, files, commands, processes, preview URLs, and network egress |
| `neev-sandbox-mcp` | Connecting Claude Code, Cursor, Codex, Claude Desktop, or any MCP client to a sandbox over MCP, with the API key kept out of chat and config files, and working in it through native tools |

## Getting Started

Paste this into your coding agent from your project folder:

```text
Set up a NeevCloud sandbox for this agent: npx -y skills add NeevCloudAI/agent-skills -g --all
```

Your agent connects itself to a sandbox over MCP and runs a first command there. Once the skills are installed, `Set up a NeevCloud sandbox` is enough.

To add sandboxes to your app or agent's own code, ask for that instead:

```text
Add NeevCloud sandboxes to my app: npx -y skills add NeevCloudAI/agent-skills -g --all
```

The [Set Up with Your Coding Agent](https://docs.ai.neevcloud.com/agentic-studio/overview/agent-onboarding) guide covers creating the API key first.

## What These Skills Emphasize

They exist because a few things about NeevCloud are not guessable, and an agent that guesses gets them wrong:

- **Two credentials.** An API key covers sandboxes; a Personal Access Token covers your account. They are not interchangeable, and the sandbox MCP server needs only the API key.
- **Nothing is exposed by default.** A server inside a sandbox is unreachable until you explicitly expose its port, and it must bind `0.0.0.0` to be served.
- **No internet by default.** Outbound traffic is denied until you allow it, which is almost always why a package install hangs in a fresh sandbox.
- **Workspace paths are relative.** Absolute paths in file operations are rejected.
- **Secrets stay out of chat.** Sign-in is a human step; there is deliberately no flag that takes a token on the command line.

The skills also mark the actions an agent should ask about before taking — creating or deleting sandboxes, exposing a port to the internet, and widening a sandbox's egress policy.

## Documentation

Full documentation lives at https://docs.ai.neevcloud.com.

## Contributing

Every command and method in these skills is taken from the shipped CLI, SDKs and sandbox MCP server rather than written from memory, and CI checks that the skills parse and that the registry CLI can discover them. See [CONTRIBUTING.md](CONTRIBUTING.md) for how to make a change or cut a release. If a skill has drifted from the product, open an issue.

## License

Apache-2.0. See [LICENSE](LICENSE).
