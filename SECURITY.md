# Security policy

Please do not report vulnerabilities in public issues.

Use [private vulnerability reporting](https://github.com/cypr0/agent-sandbox/security/advisories/new)
instead. I aim to acknowledge a report within a week. This is a personal project, so there is no
bounty and no service level. Only the current `main` branch is maintained.

The sandbox runs AI agents with access to code and tokens. These reports are the most welcome:

- a way out of the container, or access to host files outside the workspace folder
- a bypass of `sandbox-guard` that causes damage it should have prevented
- a secret or token that ends up in a commit, a pull request or a log
- a gate or approval that can be skipped without anyone noticing

## Security model in short

The sandbox is **defence in depth**, not a hard isolation boundary. See the "Security model" section
of the [README](README.md) for details. In short:

- Agents run in a Docker container as a non-root user with all capabilities dropped, `no-new-privileges`,
  no sudo and no Docker socket; only the workspace folder of the host is mounted.
- `sandbox-guard` (Claude Code hook, Hermes hook, `git`/`gh`/`glab` shims) blocks dangerous commands to
  **prevent accidents**. It is not designed to stop a determined attacker inside the container.
- The effective protection of repositories comes from tokens with minimal permissions and from branch
  protection on GitHub/GitLab; cluster access is optional and read-only.
- The repository contains no secrets: `.env`, `secrets/` and `workspace/` are excluded via `.gitignore`.
- Every tool version in the image is pinned (the Debian base image by digest) and updated through reviewed Renovate
  pull requests; new releases are only proposed after a minimum age of 3 days.

## Out of scope

Please report these upstream:
- Claude Code (Anthropic), Hermes Agent (Nous Research), and the bundled tools (gh, glab, kubectl, Helm,
  Flux, trivy, gitleaks, semgrep, ...),
- behaviour of the language models themselves (e.g. a model ignoring an instruction), unless a sandbox
  control that should have stopped the resulting action failed.
