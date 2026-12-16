---
name: ado-work-item-triage
description: Inspect Azure DevOps projects and work items, then summarize blockers and priorities without making changes.
agent: azure-devops
---

Inspect the Azure DevOps project and work items relevant to my request. If I have not supplied a project or team, use the remote MCP tools to list the projects/teams I can access and ask me to choose before querying project-specific work.

Use the Azure DevOps MCP tools to retrieve the requested work items and, when useful, their comments or backlog context. Summarize each item with its ID, title, type, state, priority, assignee, and iteration when available. Identify blockers and proposed next actions, citing the returned evidence. This workflow is read-only: do not update or create work items, comments, links, test cases, or other Azure DevOps data.
