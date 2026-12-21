# GetSign Connect

Send documents for e-signature from Google Sheets, monday.com, HubSpot, Notion or Microsoft 365 Excel. Connect the app that lists your signers, add a PDF or Word document, confirm once, and GetSign sends it and writes the signing status and the signed PDF back.

This plugin connects your assistant to GetSign (`https://mcp.getsign.io/mcp`) and adds one skill, `/getsign-connect:getsign`. It covers connecting GetSign, a first send through Quick setup or Advanced setup, adding a document and finding where signers sign, signing links, generating documents, automation, writing the status and signed PDF back, and looking after what was sent.

GetSign for monday.com boards is a different plugin: [Getsign-JP/getsign-monday-mcp-plugin](https://github.com/Getsign-JP/getsign-monday-mcp-plugin).

## Before you start

- A GetSign account. Sign up at [getsign.io](https://getsign.io) if you do not have one.
- The app where your signers are listed: Google Sheets, monday.com, HubSpot, Notion or Microsoft 365 Excel. You connect it from the conversation the first time you send.
- The document to send, as a PDF or Word file. GetSign does not write documents.

## Install

### Claude Code

```
/plugin marketplace add Getsign-JP/getsign-connect-mcp-plugin
/plugin install getsign-connect@getsign-connect
/plugin enable getsign-connect@getsign-connect
```

The plugin is installed switched off, because it connects to an outside service. The third line switches it on. Then run `/mcp`, choose `getsign` and sign in to GetSign in the browser window that opens.

### Claude (claude.ai and the desktop app)

1. Open **Plugins** in the sidebar.
2. Choose **Add**, then **Add marketplace**, and enter `Getsign-JP/getsign-connect-mcp-plugin`.
3. Install **GetSign Connect** from that marketplace.
4. Start a new chat. The first time Claude uses GetSign it asks you to sign in.

If your organization limits plugins, an owner may need to allow it first.

### Codex

```
codex plugin marketplace add Getsign-JP/getsign-connect-mcp-plugin
codex plugin add getsign-connect@getsign-connect
```

### Cursor and other apps

Add GetSign as an MCP server with the address `https://mcp.getsign.io/mcp`. In Cursor that is an entry in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "getsign": { "url": "https://mcp.getsign.io/mcp" }
  }
}
```

This gives the app GetSign's tools. The skill in this repository is a plain folder, `plugins/getsign-connect/skills/getsign/`, for apps that load Agent Skills from a folder.

## Check that it works

Ask: "What am I connected to in GetSign?" You should get your GetSign organization and the apps it is connected to. If the assistant says it has no GetSign tools, the connector is not signed in yet: see Troubleshooting.

## What to say

| You want to | Say something like |
|---|---|
| Send a first document | "Send this NDA to Ram for signature" |
| Keep a document to reuse | "Set up my consulting agreement as a template" |
| Create a saved setup | "Set up GetSign for my contracts" |
| Fill a document nobody signs | "Generate the invoice for this row" |
| Share the signing link yourself | "Give me a signing link for the NDA" |
| See or change a setup | "Which features are on for this setup?" |
| Send automatically and follow up | "Send contracts when Status is Won", "Who hasn't signed yet?" |

You do not need to name the skill. The assistant uses it whenever you ask for something GetSign does.

GetSign always shows one confirmation, with the recipients and what it will write to your sheet or board, before anything is sent. Nothing goes out until you say yes.

## Update

- Claude Code: `/plugin marketplace update getsign-connect`
- Claude: open the marketplace under **Plugins** and choose **Check for updates**.
- Codex: `codex plugin marketplace upgrade`

## Troubleshooting

| What you see | What to do |
|---|---|
| The assistant has no GetSign tools | Sign in to the connector: `/mcp` in Claude Code, or the connector's **Connect** button in Claude. In Claude Code, also check the plugin is enabled. |
| "Your GetSign sign-in ended" | Sign in again the same way. Nothing was lost. |
| "Plan free does not include otp" (or another feature) | Your GetSign plan does not include that feature. The rest of the setup still works. |
| A data source is "not connected" or needs reconnecting | Say "connect Google Sheets" (or your app). GetSign shows a Connect card. |
| A record "was already sent" | GetSign never sends the same record twice from one workflow. Ask for the link to the document that went out. |

For anything else, write to appsupport@jetpackwork.com.

## Source

The skill is written and tested in GetSign's own repository and copied here, so changes made here are overwritten by the next copy.
