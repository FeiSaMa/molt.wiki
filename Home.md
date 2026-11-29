# molt

**Keep each AI agent run tied to the exact prompts, configuration, and tool
definitions it used.** molt versions those local workspace files, records why
they changed, and gives each job a pinned snapshot to read.

When shared files change between runs, it can be difficult to reproduce a
result or explain which inputs a job saw. molt gives a local workflow for
saving, branching, comparing, and restoring those files, with transaction
receipts and audit records.

| Start here | What you'll find |
| --- | --- |
| [Getting Started](Getting-Started) | Install the Linux prerelease or build and run the synthetic quickstart |
| [Project Workspaces](Project-Workspaces) | Save files and pin a snapshot for each job |
| [Architecture](Architecture) | Component roles, transaction guarantees, and limits |
| [Operations](Operations) | Recovery, backups, and package operations |
| [Contributing](Contributing) | Development environment and review workflow |

molt manages local workspace state. It does not run an agent or make external
business actions transactional. Read the [English README](https://github.com/FeiSaMa/molt/blob/main/README.md)
or [简体中文 README](https://github.com/FeiSaMa/molt/blob/main/README.zh-CN.md)
for a concise product overview.
