# Azure DevOps agent and GitHub integration

This repository includes an Azure Pipelines definition at [`/azure-pipelines.yml`](../../azure-pipelines.yml).
It targets a Linux self-hosted Azure Pipelines agent pool named `hermes-linux` and
runs the repository's blocking checks with `scripts/run-in-hermes-env`. The existing
GitHub Actions workflows remain in place; Azure Pipelines is an additional status
check, not a replacement or a GitHub Actions runner.

## Configure Azure DevOps

1. In your Azure DevOps organization, create a dedicated agent pool named
   `hermes-linux` and register a Linux self-hosted agent in it. Follow Microsoft's
   [Linux agent setup guide](https://learn.microsoft.com/azure/devops/pipelines/agents/linux-agent).
   Give the agent only the permissions it needs. It must have network access to
   fetch repository dependencies because `scripts/run-in-hermes-env` synchronizes
   the Hermes-managed development environment.
2. Use an isolated, preferably ephemeral agent for pull-request validation. Pull
   request code is untrusted; do not run it on a persistent host with production
   credentials or access to unrelated workloads.
3. In Azure DevOps, create a pipeline connected to this GitHub repository and select
   `azure-pipelines.yml`. Authorize the GitHub connection through Azure DevOps's
   supported GitHub service connection flow; do not place a PAT or service
   connection secret in this repository.
4. If you want Azure Pipelines to gate merges, add its reported status check to the
   repository's branch protection/ruleset after the first successful run.

The pipeline triggers for pull requests targeting `main` and pushes to `main`.
`fetchDepth: 0` is intentional: `scripts/check` compares changes against the
repository's mainline history.

## Use with GitHub Copilot

The custom Copilot agent profile in
[`../agents/azure-devops.agent.md`](../agents/azure-devops.agent.md) provides
repository-specific guidance when working on this integration. Select **Azure
DevOps** in Copilot's agent picker. This profile guides code changes; it does not
configure Azure DevOps, grant credentials, or cause Copilot coding-agent jobs to run
on the Azure Pipelines agent.
