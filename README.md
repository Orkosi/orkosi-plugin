# Orkosi

[Orkosi](https://orkosi.com) works on a website's search, social posts, blog, ads and e-mail, and builds, deploys and hosts web apps from plain-language tasks. This plugin connects an AI agent to it.

The folder follows the [Agent Plugins](https://agent-plugins.org) format, version 1.0.0. The same folder is a GitHub Copilot CLI plugin, a Hermes Agent plugin and a Kiro power.

## What it adds

- [`mcp.json`](mcp.json): the Orkosi MCP server, a remote server over Streamable HTTP at `https://orkosi.com/api/v1/public/mcp`. You sign in with OAuth in your browser.
- [`skills/orkosi/SKILL.md`](skills/orkosi/SKILL.md): a skill that tells the agent when to use Orkosi, the steps (plan, create the product, create tasks, follow, approve or answer, fetch the report), every tool of the server, and the rules for a change that publishes or spends.

That is the whole plugin: two manifests and a text. It starts no program on your machine, carries no script and no key, and reads none of your files. What leaves your machine is what the agent sends to the Orkosi server when it calls a tool, after you signed in and approved the connection.

The skill names a script, `orkosi.sh`, for a setup without the MCP server. This plugin always brings the server, so it does not carry the script. It is in [Orkosi/orkosi-skill](https://github.com/Orkosi/orkosi-skill).

## Install

You need an Orkosi account; create one at [orkosi.com](https://orkosi.com).

### GitHub Copilot CLI

```sh
copilot plugin install Orkosi/orkosi-plugin
```

### Hermes Agent

```sh
hermes plugins install Orkosi/orkosi-plugin --no-enable
hermes plugins enable orkosi
hermes mcp add orkosi --url https://orkosi.com/api/v1/public/mcp --auth oauth
hermes mcp login orkosi
```

The last two commands are the sign-in: a plugin of this format cannot start an OAuth sign-in in Hermes by itself, so they add the same server with one. The plugin asks Hermes to treat the server as untrusted, so Hermes asks you before each Orkosi tool call. The entry you add keeps that.

### Kiro

Open the Powers panel, choose **Add Custom Power**, then **Import power from a repository URL** (named **Import power from GitHub** in older versions), and enter `https://github.com/Orkosi/orkosi-plugin`.

### Any other client that reads Agent Plugins

Point it at this repository. The manifest is `plugin.json` at the root.

## Sign in

The first time the agent connects, your client opens the Orkosi sign-in in your browser. Choose **Approve**. The sign-in is OAuth 2.1 with PKCE, and the client registers itself; there is nothing to copy.

For a script or a CI job, create an API key in the Orkosi app under **Integrations, API** and give it to your client as the `Authorization` header of the server (`Bearer`, then the key). Keep the key out of chats, and revoke it in the same place if it was ever pasted.

## What the agent can then do

Ask in plain words:

- "Audit my website for search and tell me the three fixes that matter most."
- "Draft a post for my social accounts about our new opening hours."
- "List my Orkosi products."
- "Create a task on my notes app to add a contact page."
- "Approve the task that is waiting, then give me its report."
- "How many credits do I have left?"

The agent can create and follow products and tasks, answer or approve what a task waits on, read reports, costs and credits, and run the free tools. A connection approved with workspace access can also read deployments, logs and analytics, and work on social posts, the blog, ads and e-mail.

Some tools change nothing by themselves: a change to a task, a deployment, a domain, the hosting, the brand kit or a subscription, and a tool that publishes a post, an ad campaign or an e-mail campaign. Such a tool answers with a proposal. The agent shows you what it says and acts only after you say yes.

Other tools act at once. A product or a task is created when the agent asks for it, and a task uses the credits of your workspace when it runs. Generating an image or a video and searching the web charge credits when they are called. A blog draft is saved at once and nothing is published. The skill lists every tool and the group it is in.

Sign-in, API keys and secrets are changed by you in the Orkosi app, never through a tool.

## Other packages

- The MCP server on its own, for any MCP client: [Orkosi/orkosi-mcp](https://github.com/Orkosi/orkosi-mcp)
- The skill on its own: [Orkosi/orkosi-skill](https://github.com/Orkosi/orkosi-skill)
- Claude Code plugin: [Orkosi/orkosi-claude-plugin](https://github.com/Orkosi/orkosi-claude-plugin)
- Cursor plugin: [Orkosi/orkosi-cursor-plugin](https://github.com/Orkosi/orkosi-cursor-plugin)
- Gemini CLI extension: [Orkosi/orkosi-gemini-extension](https://github.com/Orkosi/orkosi-gemini-extension)

## Links

- Documentation: https://orkosi.com/docs/ai-agents and https://orkosi.com/docs/public-api
- All assistants and packages: https://orkosi.com/build-with
- Support: https://orkosi.com/support
- Privacy: https://orkosi.com/privacy

## License

MIT. See [LICENSE](LICENSE).
