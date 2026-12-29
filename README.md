# omni, the OmniHarness CLI

One Python file, standard library only, Python 3.9 or newer. It links a repository to a harness
hosted at [OmniHarness](https://omniharness.tools) and keeps the files of each coding agent up to
date: instructions, guardrails, skills, subagents, hooks and the MCP server entry.

**You do not need it to use OmniHarness.** Agents connect over MCP: add the address of your harness
and sign in with your account. The CLI adds three things on top of that: commands blocked inside the
agent before they run, the harness written to files that stay up to date, and rules that keep
working when the service is unreachable.

This repository mirrors the file the service serves at `https://app.omniharness.tools/cli/omni`, so
you can read what runs in your hooks before installing it. The CLI is MIT licensed. The hosted
service is not open source.

## Install

```sh
curl -fsSL https://app.omniharness.tools/install.sh | sh
```

The installer downloads `omni` into `~/.local/bin` (set `OMNI_INSTALL_DIR` to change it). You can
also copy the `omni` file from this repository to any directory in your `PATH`.

## Use

Create a harness and an agent key in the dashboard (Connect), then, inside your repository:

```sh
omni init --key omni_sk_...   # links the repository and writes the files of the agents it finds
omni status                   # shows the link and whether the files match the service
omni pull                     # brings the harness from the service to the files
omni push                     # sends the harness/ folder to the service (admin key)
omni mcp                      # local MCP server (stdio) that forwards to the service
omni hook <agent>             # called by the agent hooks: guardrails and session context
```

Supported agents and what each one reads are listed in the dashboard and come from the service, not
from this file: the CLI only writes the files the service plans and forwards the hooks.

## What it does on your machine

- **Your files are yours.** A file that already existed is only replaced with `--force`. In shared
  files (`AGENTS.md`, `CLAUDE.md` and similar) it only edits the block between the `omniharness`
  markers.
- **It says what it could not link.** `omni push` sends the memory graph too, and lists each item the
  ontology did not accept, with the reason. A push is all or nothing: a file above the size limit stops
  it and is named, and files that are not text are listed as left out.
- **The key never goes into the repository.** It is stored in
  `~/.config/omniharness/credentials.json` (it honors `XDG_CONFIG_HOME`) or read from
  `OMNIHARNESS_API_KEY`. Agent files point to `omni mcp` instead of carrying the key.
- **Guardrails keep working offline.** Hooks check a local copy of the rules. If the service is
  unreachable, a call that a cached rule would deny or ask about stays blocked.
- **No telemetry.** The only network calls go to the OmniHarness address the repository is linked
  to.

Command output is in Brazilian Portuguese for now. English output is planned.

## License

[MIT](LICENSE)
