# Flowon plugins for Claude Code, Codex and GitHub Copilot

This repository is Flowon's plugin marketplace, `flowon`, for Claude Code, OpenAI Codex and GitHub Copilot (the CLI
and Visual Studio Code). It lists one plugin per Logic Fabric offering, and plugins for the tools that go with them.
Each plugin lives in a repository of its own:

| Plugin | For | What it does |
|---|---|---|
| [Logic Fabric](https://github.com/flowon-official/logic-fabric-plugin) (`logic-fabric`) | Logic Fabric | Builds logic modules like software: request, spec, approved build plan, build with tests, review and acceptance, through your Logic Fabric Server's authoring server. The Server keeps each change, and you approve it in the Console. Also documents a module as built. |
| [Logic Fabric for Dataverse](https://github.com/flowon-official/logic-fabric-dataverse-plugin) (`logic-fabric-dataverse`) | Logic Fabric for Dataverse | Builds solutions like software: request, spec, approved build plan, build with tests, review and acceptance, through your organization's Logic Foundry server. Also documents, governs, analyzes and security-reviews existing projects. |
| [Logic Fabric Dataverse CLI](https://github.com/flowon-official/logic-fabric-dataverse-cli) (`logic-fabric-dataverse-cli`) | Logic Fabric for Dataverse and Logic Fabric for Dynamics 365 On-Premises | Uses the `flowon-dynamics` command-line tool and the Flowon PowerShell module: export and import projects, solutions, security and data, mappings, patches, Logic APIs, tests and deployment pipelines. |

## Install

Add the marketplace once, then install the plugins you need.

Claude Code:

```bash
claude plugin marketplace add flowon-official/ai-plugins
claude plugin install logic-fabric@flowon
claude plugin install logic-fabric-dataverse@flowon
claude plugin install logic-fabric-dataverse-cli@flowon
```

GitHub Copilot CLI (Visual Studio Code uses the plugins the CLI installed):

```bash
copilot plugin marketplace add flowon-official/ai-plugins
copilot plugin install logic-fabric@flowon
copilot plugin install logic-fabric-dataverse@flowon
copilot plugin install logic-fabric-dataverse-cli@flowon
```

Codex:

```bash
codex plugin marketplace add flowon-official/ai-plugins
codex plugin add logic-fabric@flowon
codex plugin add logic-fabric-dataverse@flowon
codex plugin add logic-fabric-dataverse-cli@flowon
```

Then follow each plugin's README. What each one needs:

- **Logic Fabric**: your Logic Fabric Server's authoring endpoint, `https://<your Server>/mcp/authoring`. Claude Code
  asks for it when the plugin is installed; in Codex and Copilot, the plugin's `setup` skill writes it into your
  repository. You sign in to the Server in your browser the first time the client connects, and a logic module to
  work on is created in the Console.
- **Logic Fabric for Dataverse**: the address of your Logic Foundry server. Claude Code asks for it; in Codex and
  Copilot, the plugin's `setup` skill connects it. Your administrator sets up sign-in once for your organization.
- **Logic Fabric Dataverse CLI**: the .NET 10 SDK and the `flowon-dynamics` command-line tool
  (`dotnet tool install --global Flowon.Xrm.Tools.CommandLine`),
  and a connection string for each environment in an environment variable.

To update, refresh the marketplace - `claude plugin marketplace update flowon`, `copilot plugin marketplace update
flowon` or `codex plugin marketplace upgrade` - and each plugin moves to the release the catalog points at.

A marketplace added as `flowon-official/claude-plugins`, this repository's earlier name, keeps working.

## Privacy and license

See the Flowon [privacy policy](https://www.flowon.com/privacy-policy). Use of the plugins is subject to the Flowon
software license in [LICENSE](LICENSE) and requires a Logic Fabric subscription.

## For maintainers

### How the catalog works

`.claude-plugin/marketplace.json` is the catalog, and all three clients read it. Each entry pins one release of a
plugin: its repository, its tag and the tag's commit, as a `url` source (Codex has no `github` source type and skips
such entries). Every change to this file is a release: users get what it points at, so it changes only through pull
requests a release owner approves, and the Verify check confirms each tag is on its commit and has the plugin's name
and version. Reverting a pull request rolls its release back.

Plugins don't release from here. A plugin repository's own release workflow tags a new version and opens the pull
request that moves its entry; [plugin-tools](https://github.com/flowon-official/plugin-tools) has those workflows, the
generator for the Codex and Copilot packages, and the checks. Merge a release's pull request only once what the
plugin needs is live: a Logic Fabric plugin that relies on a newer Logic Fabric Server waits for that Server's
release.

Keep this repository to the catalog and this README: every commit to it makes Codex fetch it again and reinstall
every plugin from it. Don't add `.agents/plugins/marketplace.json` either: Codex reads it instead of the shared
catalog.

### Adding a plugin

A plugin, from Flowon or another vendor, lives in a repository of its own with the plugin at its root, written for
Claude Code with its Codex and Copilot packages built by plugin-tools. Its first release's pull request adds its entry
here, and the table and install commands above get a line for it. Its author goes in its `plugin.json`.

### Naming

- Plain `logic-fabric` is the Logic Fabric flagship's plugin. A plugin for another offering carries its qualifier:
  `logic-fabric-dataverse`, and `logic-fabric-dynamics-onpremises` if Dynamics 365 On-Premises gets one.
- A plugin for an offering's command-line tool is the offering's name and `-cli`: `logic-fabric-dataverse-cli`, which
  uses the `flowon-dynamics` command-line tool.
- Every offering's plugin uses the same commands (`start`, `spec`, `plan`, `build`, `review`, `accept`, ...); the
  plugin name in front of them tells the offering apart.
- Where a plugin keeps a workspace in a customer's repository, it is the shared `logic-fabric/` folder, whose
  `workspace.yaml` names the workspace's `offering`; each plugin works only in a workspace for its own (Logic Fabric
  for Dataverse). The Logic Fabric plugin keeps its changes on the Logic Fabric Server, and in the repository only
  the module it works on (`.logic-fabric.json`).
- A plugin's repository is named `<plugin>-plugin`; the CLI plugin's has the plugin's own name,
  `logic-fabric-dataverse-cli`.

### History

Until 0.10.0 (Logic Fabric for Dataverse) and 1.1.0 (the CLI plugin), the plugins lived in this repository under
`plugins/`, tagged `<plugin>-v<version>`; those tags stay here. Their repositories keep that history, tagged
`v<version>`. The Logic Fabric plugin started in its own repository, at 0.1.0.
