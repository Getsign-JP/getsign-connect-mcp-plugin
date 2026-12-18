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
