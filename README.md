# GitHub issues to documents and draft PRs (n8n)

An [n8n](https://n8n.io) workflow for **personal** projects. It reads your open issues, writes a document for each and opens a draft PR when code is needed.

```mermaid
flowchart TD
  T1[Every 30 minutes] --> L[List my open issues]
  T2[Run by hand] --> L
  L --> R[Read existing documents] --> N[Choose next issue] --> C

  subgraph steps [Work on one issue]
    C[Check out repository] --> D{Needs a document?}
    D -- yes --> E[Explore the issue] --> B[Build document] --> S[Save document] --> I{Discovery issue?}
    I -- yes --> P[Create discovery document using LaTeX]
    I -- no --> K{Code needed?}
    D -- "no, PR still pending" --> W[Write the code change]
    K -- yes --> W --> PR[Commit, push and open draft PR]
    P --> X[Remove checkout]
    K -- no --> X
  end

  steps -. any step fails .-> F[Mark issue as failed] --> Z[Stop with error]
```

## What it handles
- Only issues **you opened**, in repositories **your own account owns**. Organisation repositories and other people's issues are ignored.
- One issue per run.
- An issue is a discovery issue if it has the `discovery` label or its title starts with `Discovery`.

Documents go to `<vault>/projects/<repo>/`:
- `exploration/<number>-<title>.md`
- `discovery/<number>-<title>.tex` and `.pdf`

The vault is `$VAULT_DIR`, by default `~/Documents/personal-vault`.

## Requirements
- n8n installed on the host (not in Docker), `git`, `latexmk`
- [`gh`](https://cli.github.com), logged in, with `gh auth setup-git` done
- The agent CLI called in the two agent steps, installed and logged in

## The agent step
**Explore the issue** and **Write the code change** run the agent CLI directly, so no extra script is needed. The working directory is a fresh clone.

| Mode | The agent may | Spending cap (USD) |
|------|---------------|--------------------|
| `read` | read files in the clone | 2 |
| `research` | read files and search the web | 5 |
| `write` | read and edit files in the clone | 3 |

To change the tools, limits or CLI, edit the `agent` function in the **Explore the issue** and **Write the code change** nodes. Each node has its own copy, so change both.

## Install
```bash
NODES_EXCLUDE="[]" N8N_LISTEN_ADDRESS=127.0.0.1 n8n   # enables Execute Command
n8n import:workflow --input=workflow.json
```
Open http://localhost:5678, run the workflow by hand once, then activate it.

## State and retries
- An issue with a document is not explored again.
- To ask for a PR later, set `require_code: true` in its exploration document and leave `pr:` empty.
- A failed issue is skipped until you delete `~/.cache/issue-flow/failed/<repo>-<number>`. If its branch `issue-<number>` was already pushed, delete that too.

## Safety
- Issue text reaches the shell only as base64.
- The git directory is kept outside the clone, so file edits cannot change git config or hooks.
- Changes to dot-directories (such as CI workflows) or `.gitmodules` are not pushed.
- Optional: list words that must never reach GitHub in `~/.config/issue-flow/blocked-words`, one regex per line.
- LaTeX is built without shell escape.
- PRs are always drafts. Review them before merging.
