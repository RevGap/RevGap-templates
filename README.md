# RevGap Templates

Free AI sales workflows, importable n8n templates, and prompt vaults from [@RevGap](https://x.com/RevGap).

## Prompt vault

- [Starter Prompt Vault](prompt-vault/starter-prompt-vault.md): 10 copy-paste prompts for sales reps, sales managers, and voice AI teams.

## n8n workflows

| Workflow | What it does | Files |
| --- | --- | --- |
| Closed-Lost Win-Back | Pulls deals lost more than 60 days ago from your CRM, sends them to Clay to watch for a new VP / sales or RevOps leader or a tech-stack swap, then posts the AE a Slack brief with the loss reason and a 2-line opener when a signal fires. | [workflow.json](n8n-workflows/closed-lost-winback/workflow.json) · [setup guide](n8n-workflows/closed-lost-winback/README.md) |

## How to import a workflow into n8n

1. Open the `workflow.json` file and download it (Raw, then save), or copy its full contents.
2. In n8n, create a new workflow.
3. Either drag the `.json` file onto the canvas, or open the top-right menu and choose **Import from File**. If you copied the text, paste it onto the canvas with Ctrl+V (Cmd+V on Mac).
4. Add your credentials where the nodes ask for them, then test with a manual run before you turn the workflow on.

Every workflow here ships inactive. Nothing runs until you add credentials and activate it.

## License

Free to use and adapt for your own team.
