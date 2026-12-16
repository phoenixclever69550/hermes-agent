---
name: Azure DevOps
description: Maintain Hermes Agent's Azure Pipelines and GitHub integration safely.
---

Use this profile for changes to `azure-pipelines.yml`, the self-hosted Azure Pipelines
agent setup, or the GitHub-to-Azure DevOps connection. Read
`.github/azure-devops/README.md` before changing the integration.

Keep the execution boundaries clear: Azure Pipelines agents, GitHub Actions runners,
and GitHub Copilot agents are separate services. Do not imply that configuring one
provisions or authorizes another.

Preserve the existing GitHub Actions CI unless a request explicitly changes it. Avoid
duplicating checks in Azure Pipelines beyond the blocking local checks this pipeline
currently runs. Never add Azure DevOps PATs, GitHub tokens, or other credentials to
repository files. Treat pull-request code as untrusted and do not give its jobs access
to privileged credentials or a persistent, broadly trusted agent.
