---
name: run-workflows
description: Build, change and run the user's JamFrame workflows (automations that render a template for each row of a Google Sheet, a CSV or XLSX file, an Airtable table or a webhook payload, and deliver the files) and report each row's result. Use when the user asks to set up, change, turn on or off, delete, run, stop, test or check a JamFrame workflow, asks why one failed, or wants a file made for every row of a list on a schedule.
license: MIT
compatibility: Needs the JamFrame MCP server (https://app.jamframe.com/mcp) connected to the agent.
metadata:
  openclaw:
    homepage: https://jamframe.com
---

# Run workflows with JamFrame

A workflow reads rows from its source, renders its template once per row and sends each result to its deliveries (a link, a webhook, Slack, social posts, the source sheet or Google Drive). These tools create workflows, change them, run them and report the results. Connecting a Google or Notion account and typing in a token or key are done in the JamFrame app.

## Run a workflow

1. `list_workflows` lists the workflows with their `id`, name, draft or active status, trigger, source, deliveries, and whether each is `ready`. If one isn't ready, tell the user what is missing (`problems`) instead of running it.
2. Before running, tell the user what the run does: each row uses render credits (1 per image or PDF page), and the deliveries may post to social accounts or call webhooks. Get their OK.
3. Call `run_workflow` with the `workflowId`. Use `maxRows: 1` for a test. A workflow whose source is a webhook payload takes its rows in `payload` (an array of objects, or one object).
4. The run is asynchronous. Call `get_workflow_run` with the `workflowId` and `runId` every 15–30 seconds until its status is `succeeded`, `partial`, `failed` or `canceled`.
5. Report the rows: their image URLs, any failed deliveries and why, and the credits used. One row failing never stops the others.
6. To stop a run that is going on, use `cancel_workflow_run` after the user's OK: rows that haven't started are skipped and cost nothing. An active workflow still starts again on its trigger.

## Find out what went wrong

- `list_workflow_runs` lists past and current runs, of one workflow (`workflowId`) or all, newest first, with the result and why it failed. `status: "failed"` shows only those. `get_workflow_run` has the rows and their errors.
- `check_workflow` tries a workflow without running it: what is missing, whether the source can be read, its columns and first rows, how many rows would render, and what the first row fills in. It uses no credits. `unknownColumns` are names in the mapping that match no column. They would be printed on the image as typed, so suggest the right one before a run.

## Build a workflow

1. Ask for what is missing: where the rows are, which template, which column fills which value, when it runs, and what happens with each file. `get_template` lists the template's parameters.
2. Call `create_workflow` with a `name` and a `definition` (`trigger`, `source`, `transforms`, `action`, `deliver`). In `action.mapping`, each template parameter gets a text with column names in double braces. It is saved as a draft: nothing runs or is posted yet.
3. Read `problems` in the answer. Some things only the user can add, in the app at `editorUrl`: a private Google Sheet, Notion or Drive connection, an Airtable token, Slack's webhook URL, S3 keys. Never ask for a token or password in the chat; the tools refuse them.
4. Try it with `check_workflow` (it also takes a `definition` that isn't saved yet) and fix what it finds. Then test it with `run_workflow` and `maxRows: 1`, after the user's OK, and show the result.
5. Turn it on with `update_workflow` and `status: "active"` only when the user agrees. From then on it runs by itself on its trigger, uses render credits, and can post or call webhooks.

## Change or delete a workflow

- `get_workflow` shows all the steps. `update_workflow` changes only what you send, but `definition` replaces all the steps: start from the one `get_workflow` gave, keep the step ids, and send the whole of it back.
- Confirm before changing an active workflow. `status: "draft"` turns it off; a run that has already started goes on.
- `delete_workflow` deletes it for good, with its run history. Get the user's OK first. Rendered files and posts stay.
