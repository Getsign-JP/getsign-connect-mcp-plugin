# GetSign Connect

Send documents for e-signature from Google Sheets, monday.com, HubSpot, Notion or Microsoft 365 Excel. Connect the app that lists your signers, add a PDF or Word document, confirm once, and GetSign sends it and writes the signing status and the signed PDF back.

This plugin connects your assistant to GetSign (`https://mcp.getsign.io/mcp`) and adds one skill:

- `/getsign-connect:getsign-first-send`: get a first document signed, from connecting the app that lists your signers to one confirmation before anything is sent.

GetSign for monday.com boards is a different plugin: [Getsign-JP/getsign-monday-mcp-plugin](https://github.com/Getsign-JP/getsign-monday-mcp-plugin).

## Install

Claude Code:

```
/plugin marketplace add Getsign-JP/getsign-connect-mcp-plugin
/plugin install getsign-connect@getsign-connect
```

Codex:

```
codex plugin marketplace add Getsign-JP/getsign-connect-mcp-plugin
codex plugin add getsign-connect@getsign-connect
```

Then sign in to GetSign when your assistant asks, and say "Send this NDA to Ram for signature".

## Source

The skill is written and tested in GetSign's own repository and copied here, so changes made here are overwritten by the next copy. Report a problem to appsupport@jetpackwork.com.
