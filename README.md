# Agent Swiftly for Microsoft 365 Copilot

An "Agent Swiftly" agent that people pick inside Microsoft 365 Copilot. It is configuration only: it points Copilot at `https://portal.agentswiftly.com/mcp`, and each person signs in with their own Agent Swiftly account.

**Status: not yet deployed by us.** It is based on an agent that Jim Aguiar at Absolute Title built and ran in his company's Microsoft 365. This version has our names, instructions and icons, and still needs a test run.

## What you need

- A Microsoft 365 work account with a Microsoft 365 Copilot license, allowed to upload custom apps
- VS Code with the Microsoft 365 Agents Toolkit extension
- An Agent Swiftly login

## Install it for yourself

1. Copy `env/.env.dev.template` to `env/.env.dev`.
2. Open this folder in VS Code and open the Microsoft 365 Agents Toolkit.
3. Under **Accounts**, sign in to Microsoft 365.
4. Select **Provision**. This creates the app, registers it with Agent Swiftly automatically (no client ID or secret), and installs it for you only.
5. In Copilot, choose **Agent Swiftly** and ask: *What Agent Swiftly services are available and what does each one cost? Do not order anything.*
6. Sign in to Agent Swiftly when asked, and approve.

To offer it to the whole company, use **Publish** in the toolkit. A Microsoft 365 admin may have to approve it.

Each company provisions its own copy. The sign-in registration is limited to the company that created it (`targetAudience: HomeTenant` in `m365agents.yml`), so a package built in one company won't work in another.

## Files

| File | What it holds |
| --- | --- |
| `appPackage/declarativeAgent.json` | Name, instructions and suggested questions |
| `appPackage/ai-plugin.json` | The Agent Swiftly address, sign-in, and which tools are allowed (all of them, including paid orders) |
| `appPackage/manifest.json` | How the app appears in Microsoft 365 |
| `m365agents.yml` | The provision and publish steps |
| `evals/prompts.json` | A test question |

Never commit `env/.env.*`. Git ignores them, except the template.
