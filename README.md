# GetSign Connect

Send documents for e-signature from Google Sheets, monday.com, HubSpot, Notion or Microsoft 365 Excel. Connect the app that lists your signers, add a PDF or Word document, confirm once, and GetSign sends it and writes the signing status and the signed PDF back.

This plugin connects your assistant to GetSign (`https://mcp.getsign.io/mcp`) and adds seven skills:

- `/getsign-connect:getsign-first-send`: get a first document signed, from connecting the app that lists your signers to one confirmation before anything is sent.
- `/getsign-connect:getsign-template-setup`: add a PDF or Word document as a reusable template, find where signers sign, and set the signing order.
- `/getsign-connect:getsign-create-workflow`: create a workflow step by step: name and type, data source, document, then the optional features.
- `/getsign-connect:getsign-generate-document`: fill a document from your records with nobody signing.
- `/getsign-connect:getsign-signing-link`: get a signing link to share yourself, with the security warning for documents that have two or more signers.
- `/getsign-connect:getsign-workflow-details`: see which features are on or off, change a setting, and check what a workflow sent.
- `/getsign-connect:getsign-automation-and-collection`: send automatically when a column changes, write the status and signed PDF back, and follow who has signed.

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

### ChatGPT

ChatGPT takes the skills as uploads, one zip per skill, and the GetSign tools come from a connector. You need both.

1. Add GetSign as a connector with the address `https://mcp.getsign.io/mcp`, and sign in to GetSign when ChatGPT asks. If your workspace limits connectors, an admin may need to allow it first.
2. Download the skill zips you want from the [latest release](https://github.com/Getsign-JP/getsign-connect-mcp-plugin/releases/latest), for example `getsign-first-send.zip`. Leave them zipped.
3. In ChatGPT, open **Plugins** in the sidebar, choose the **Skills** tab, then **Add** > **Upload from your computer**, and pick one zip. Repeat for each skill.

ChatGPT scans each skill before you can use it. Skills are for ChatGPT Business, Enterprise and Edu workspaces, and an admin may need to turn on skill uploads. Skills added on the web do not appear in the desktop app: add them there too.

### Cursor and other apps

Add GetSign as an MCP server with the address `https://mcp.getsign.io/mcp`. In Cursor that is an entry in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "getsign": { "url": "https://mcp.getsign.io/mcp" }
  }
}
```

This gives the app GetSign's tools. The skills in this repository are plain folders under `plugins/getsign-connect/skills/`, for apps that load Agent Skills from a folder.

## Check that it works

Ask: "What am I connected to in GetSign?" You should get your GetSign organization and the apps it is connected to. If the assistant says it has no GetSign tools, the connector is not signed in yet: see Troubleshooting.

## What to say

| You want to | Say something like | Skill |
|---|---|---|
| Send a first document | "Send this NDA to Ram for signature" | `getsign-first-send` |
| Keep a document to reuse | "Set up my consulting agreement as a template" | `getsign-template-setup` |
| Create a saved setup | "Create a GetSign workflow" | `getsign-create-workflow` |
| Fill a document nobody signs | "Generate the invoice for this row" | `getsign-generate-document` |
| Share the signing link yourself | "Give me a signing link for the NDA" | `getsign-signing-link` |
| See or change a setup | "Which features are on for this workflow?" | `getsign-workflow-details` |
| Send automatically and follow up | "Send contracts when Status is Won", "Who hasn't signed yet?" | `getsign-automation-and-collection` |

You do not need to name a skill. The assistant picks the one that fits.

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

The skills are written and tested in GetSign's own repository and copied here, so changes made here are overwritten by the next copy.
