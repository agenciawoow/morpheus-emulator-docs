# Connect your AI agent

You can connect your own AI agent — **Claude Code**, **Gemini CLI** or **Codex** — to your server. The agent reads your configuration files, explains them, finds errors and **proposes** changes. Nothing is written to your server until you approve it in the panel.

## What the agent can and cannot do

| It can | It cannot |
|---|---|
| Read and search your MuServer configuration files | Write, delete or rename any file by itself |
| Check a file with the same validation the panel uses | Start, stop, restart or reload a service |
| Scan a folder and list the files with problems | See IPs, hosts, ports, passwords, accounts or tokens (they show as `«OCULTO»`) |
| Propose a change for you to approve | Change a line that holds one of those hidden values |
| Read the end of a server log, if you allow it | Read `morpheus.dat`, executables, backups or secret files |

Player names and accounts in logs are replaced by labels such as `jogador#1`, so the agent can follow what happened without seeing who it was.

## Who can use it

The **AI and agents** page appears when the AI assistant is enabled for the platform and for your account. Ask support if you would like access.

## Step 1 — Create a connection

1. Open your server and click **AI and agents** in the left menu.
2. Open the **Connections** tab.
3. Type a name for the connection, for example `Claude Code - office`.
4. Choose what this connection may do:
   * **May propose changes** — the agent can create proposals for you to approve.
   * **May read logs** — the agent can read the end of server logs (without IPs, accounts or characters).
5. Click **Create token**.

The panel shows the token **once**. Copy it right away and treat it like a password. A token works for one server only and expires after 90 days.

## Step 2 — Add it to your agent

The panel shows the ready-made command for each agent, with your address and token already filled in. They look like this:

**Claude Code**

```
claude mcp add --transport http morpheus https://YOUR-API-ADDRESS/mcp --header "Authorization: Bearer YOUR-TOKEN"
```

**Gemini CLI** — in `~/.gemini/settings.json`

```json
{
  "mcpServers": {
    "morpheus": {
      "httpUrl": "https://YOUR-API-ADDRESS/mcp",
      "headers": { "Authorization": "Bearer YOUR-TOKEN" }
    }
  }
}
```

**Codex** — in `~/.codex/config.toml`, with the token in the `MORPHEUS_MCP_TOKEN` environment variable

```toml
[mcp_servers.morpheus]
url = "https://YOUR-API-ADDRESS/mcp"
bearer_token_env_var = "MORPHEUS_MCP_TOKEN"
```

## Step 3 — Ask the agent

Talk to your agent as usual. For example:

* "Check the files in `Data/Item` and tell me what is wrong."
* "Where do I change the experience rate? Propose 500."
* "Why did the GameServer close? Look at the last log."

When the agent wants to change something it creates a **proposal**. It tells you the proposal was created and that it is waiting for you.

## Step 4 — Approve or reject

1. Open **AI and agents** › **Proposals**. The menu shows a counter when something is waiting.
2. Read the reason and the before/after of each proposal. Removed lines are red, new lines are green.
3. Click **Approve and write** or **Reject**.

After you approve, the file is saved and the previous version stays in the file history, so you can restore it. Then **reload or restart the service** for the change to take effect.

A proposal shows **Out of date** when the file changed after the agent read it. Ask the agent to propose again.

## Using your own AI key in the dashboard chat

If you prefer to talk to the AI inside the dashboard instead of a terminal agent, add your own API key from **OpenAI**, **Anthropic** or **Google**. The dashboard chat then uses the model you choose and can propose changes, which you approve in **Proposals** like any other.

1. Create an API key in your provider's console.
2. Open **AI and agents** › **AI model**.
3. Choose the provider, paste the key and click **Check**. The panel confirms the key with the provider and lists the models it can use.
4. Choose a model and click **Save**.

What you should know before saving:

* Your questions and the content of the files the AI reads are sent to the provider you chose. IPs, passwords, ports, accounts and `morpheus.dat` are removed first.
* Usage is billed by the provider to the account of your key.
* The key is stored encrypted and is never shown again. Click **Remove the key** to go back to the built-in model, which answers questions and points out errors but does not propose changes.

## Revoking access

In **Connections**, click **Revoke** next to a connection. The agent loses access immediately. Revoke a connection whenever a token may have been exposed.

## Good to know

* The agent never sees hidden values, so it cannot set an IP, a port or a password for you. Change those in the file editor.
* Every call the agent makes is recorded in the audit log with the connection name and the file, never the content.
* ChatGPT and Claude in the browser are not supported yet; use the terminal agents listed above.
