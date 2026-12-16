# Azure DevOps setup

`azure-pipelines.yml` runs `scripts/check` for pushes and pull requests targeting
`main`. It uses a dedicated Linux self-hosted agent pool named `hermes-linux`;
existing GitHub Actions workflows are unchanged.

1. In Azure DevOps, create the `hermes-linux` pool and register an agent by
   following [Microsoft's Linux agent guide](https://learn.microsoft.com/azure/devops/pipelines/agents/linux-agent).
2. Connect this GitHub repository through an Azure DevOps GitHub service connection,
   then create a pipeline using `azure-pipelines.yml`.
3. If required, grant the pipeline permission to use the pool and add its status as a
   `main` branch protection check after the first successful run.

Use an isolated, preferably ephemeral agent for pull requests; do not expose
credentials to untrusted code. Never commit service-connection secrets. Azure pool
and connection setup must be completed in Azure DevOps; this repository cannot
provision them.

For Copilot, select the **Azure DevOps** profile in the agent picker. It guides
repository changes but does not configure Azure DevOps or run Copilot on its agent.
