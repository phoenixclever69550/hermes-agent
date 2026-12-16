---
name: ado-work-item-update
description: Prepare and, only after explicit approval, apply a revision-guarded Azure DevOps work-item update.
agent: azure-devops
---

For the Azure DevOps work-item change I describe:

1. Retrieve the exact work item and its current revision, relevant fields, and comments if needed. If its project or ID is ambiguous, ask me to identify it.
2. Draft the proposed change as a field-by-field preview. Explain any assumptions and do not write yet.
3. Wait for my explicit approval of that exact preview in this conversation. If I request a revision, show the revised preview and wait again.
4. After approval, apply only the approved update using a revision test/guard if supported. Do not silently add assignments, comments, links, or other edits.
5. Report the resulting state and ID, or surface the precise error without claiming the update succeeded.
