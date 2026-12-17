# AGENTS.md

Guidance for AI coding agents working in this repository.

## Requirement specs

Requirements for every Cleanverse repo live in one place: `docs/specs/` in the GitHub repo [`cleanverseorg/AI-workspase`](https://github.com/cleanverseorg/AI-workspase/tree/main/docs/specs). Each spec lists the repos it touches (`涉及仓库`); this repo is `clevrpay`.

- Cross-repo facts and rules (repo map, Nacos service names, call graph, branch/env flow, engineering rules every repo follows) are in [`docs/projects.md`](https://github.com/cleanverseorg/AI-workspase/blob/main/docs/projects.md) of the same repo; those rules apply here too.
- Before changing code for a feature, read its spec: from a local clone next to this repo (`../AI-workspase`, `git pull` first), or list with `gh api repos/cleanverseorg/AI-workspase/contents/docs/specs` and read a file with `gh api repos/cleanverseorg/AI-workspase/contents/docs/specs/<file> -H "Accept: application/vnd.github.raw"`.
- For specs with status 开发中, every rule and every impact-list item must still hold after your change.
- If the code needs something the spec does not say, or contradicts it, stop and ask; do not decide requirements in code.
- Never edit generated spec snapshots and never read Lark directly while coding; requirement changes go through the Lark doc or a PR to AI-workspase.
