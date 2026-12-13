# AgentiveX community

This repository contains the public organization profile and community health files for AgentiveX.

AgentiveX is building a digital workforce of specialist AI employees for business workflows. Learn about the product and early access at [agentivex.online](https://www.agentivex.online/).

## Community

- [Support and product inquiries](SUPPORT.md)
- [Security reporting](SECURITY.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Contributing guidance](CONTRIBUTING.md)

Public code repositories, when available, will describe their own scope and contribution requirements. Product source code is not published here.

## Reusable workflows

Repositories in this organisation can call these shared CI workflows instead of keeping their own copy:

| Workflow | What it runs |
|---|---|
| [`node-ci.yml`](.github/workflows/node-ci.yml) | Detects pnpm, Yarn or npm, installs, then runs `lint`, `typecheck`, `test` and `build` if they exist |
| [`python-ci.yml`](.github/workflows/python-ci.yml) | Installs from `pyproject.toml` or `requirements.txt`, then runs Ruff and pytest |

```yaml
jobs:
  ci:
    uses: Agentive-X/.github/.github/workflows/node-ci.yml@main
```
