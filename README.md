# Repo Trust Scan

An [Agent Skill](https://agentskills.io/) for checking an unfamiliar repository for signs of deliberately malicious behavior before you trust it. It inspects the files on disk without running repository code, accessing the network, or changing files. It reports evidence with file and line references and states what it could not inspect.

## Install

From your project directory, run:

```sh
npx skills add jgaines/repo-trust-scan --skill repo-trust-scan
```

Add `-g` to install for all projects.

### Manual installation

Download or clone this repository. From its root, copy [`SKILL.md`](SKILL.md) into a `repo-trust-scan` directory under your agent’s skills directory. For agents that read `~/.agents/skills`:

```sh
mkdir -p "$HOME/.agents/skills/repo-trust-scan"
cp -i SKILL.md "$HOME/.agents/skills/repo-trust-scan/SKILL.md"
```

If your agent uses another skills directory, substitute that path. `SKILL.md` is the entire skill; there are no scripts, dependencies, or build steps.

## Use

Ask your agent:

> Use repo-trust-scan to check `./vendor/example` for malicious behavior.

Omit the path to scan the current workspace. In agents that support `/skill:` commands, use `/skill:repo-trust-scan`.

This is a static triage, not a vulnerability or dependency audit. A clean verdict means the scan found no obvious malicious behavior in the files it inspected; it does not establish that the repository is safe.

## License

[MIT](LICENSE)
