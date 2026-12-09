# AGENTS.md — PyTutor

Agent notes for this repo. Deployment state lives in `HANDOFF.md`; runbook in `RUNBOOK.md`.

## agy (Antigravity) session log search — 2026-12-09

Question: did an agy session work in this folder? Searched `~/.gemini/antigravity-cli/brain/*/.system_generated/logs/transcript_full.jsonl`
(plus `history.jsonl`, `implicit/`, `annotations/`, `knowledge/`).

Result: **no agy session ran with this folder (`~/git_projects/PyTutor`) as its workspace.** No transcript
contains that path, and none mention the leftover scripts (`build_docker8004.sh`, `change_display_py3_version.sh`,
`empty_example_files.sh`, `stop_docker.sh`). The k3s deploy work was not done through agy; it was a Claude Code
session (see the next section).

Sessions that mention "pytutor" (all incidental or about a different repo):

| session | date (UTC) | what it is |
|---|---|---|
| `0e82c964`, `1603c79b`, `c2be7f91`, `d8a0d44f`, `86d57a97`, `2954f8ac` | 2026-10-27 .. 2026-12-05 | unrelated tasks; "PyTutor" appears only in `ls ~/git_projects` or `gh repo list` output |
| `f30c9cf6`, `f88d16f2` | 2026-11-26 | recon: document the Python Tutor v5-unity trace JSON format and frontend rendering contract (read `/tmp/pt-recon/work/v5-unity`, not this folder) — input for the Haskelite visualizer |
| `839aedc3` | 2026-11-26 | implement `src/PtTrace.elm` (Elm 0.19) in the Haskelite clone, test-first |
| `d453fcf9`, `4d3adc1b` | 2026-11-26 | fresh-eyes code review of the Haskelite "PT-style visualization" feature branch |

The 2026-11-26 sessions belong to the **Haskelite** repo (`pytutor-haskell`, deployed beside this app in namespace
`haskelite`, NodePort 30004), which vendors a Python Tutor bundle. They are the closest agy work to this project but
did not edit this tree.

## Claude Code history: where the k3s work happened — 2026-12-09

The k3s documentation and deploy-alongside work was done in Claude Code session **`5c0feed5-bd72-4850-b028-92bafe385fb7`**
(project dir = the 204115 course tree `204115_SHARED/204115_2026_S2`, NOT this repo, so `~/.claude/projects/` has no
PyTutor entry for it; transcript is `~/.claude/projects/<204115-project-dir>/5c0feed5-*.jsonl`). The session ran
2026-11-19 .. 2026-11-30 and was mostly W02–W04 slide work; the Python Tutor part is 2026-11-24 18:44Z .. 22:50Z
(= 2026-11-25 01:44 .. 05:50 +07).

Timeline (UTC):
- 18:44 owner: "ssh to pythontutor and see if we can deploy it alongside the python tutor pods (dont break the python
  tutor pod we are using it for exams)". Read-only recon of the server: k3s, 4 CPU / 7.7 GB, no change made.
- 19:12 owner: document how PythonTutor is set up. Found the setup as untracked local files in this repo; wrote the runbook
  `~/Dropbox/ubuntu_home/howtos/pythontutor_k3s/AGENTS.md` (no IPs), registered it in `howtos/AGENTS.md`, and extended
  `.gitignore` (server-specific sync script, saved image tar, `*.bak_*`). Also drafted the Haskelite k3s image in the
  private haskelite repo (`deploy/k3s/`).
- 19:14 (= 02:14 +07): commit **d62bfa4** `docs: document the k3s deployment and keep server details out of git`.
- 19:22 owner enabled passwordless sudo/ssh on the server; live read-only survey (pods, deployments, images).
- 22:36–22:43 (exam-free window, owner OK): snapshot before change (4 pods Ready, HTTP 200), apt upgrade of 77 packages
  through a reverse tunnel, new kernel, **reboot**, wait until all Python Tutor pods Running and port 30003 answered 200,
  then deployed Haskelite beside it (own namespace `haskelite`, NodePort 30004) with `deploy/k3s/deploy.sh`.
- 22:46/22:48 (= 05:46/05:48 +07): commits **17451c4** (live replica count 4 vs committed 2, app running alongside) and
  **506a0b9** (git now matches the deployed tree: the long-uncommitted `v5-unity/` edits, Python 3.10 labels, etc., were
  committed and pushed). Owner reviewed: nothing sensitive.
- 22:48–22:50 handoff written (semester `HANDOFF.md` "2026-11-25 end of day"); end-of-day Telegram ping.

Still open from that day: committed `deployment.yaml` says 2 replicas but live is 4; the untracked `build_docker*.sh`,
`change_display_py3_version.sh`, `empty_example_files.sh`, `stop_docker.sh` are legacy and were never committed.

Related sessions: `04c422aa` and `39b6799f` (2026-11-24 22:48Z / 22:50Z) are autoharness reflector subagent runs derived
from `5c0feed5` (skill extraction), not separate work. Haskelite follow-up deploys live in the `haskelite` project dir
(`5843e027`, `48e0d610`, `c5020101`, `e3186d0c`, 2026-11-26/27).
Latest Haskelite redeploy: 2026-12-09, image `haskelite:2066b3e` (Claude Code session in this project dir; runbook in the haskelite repo `deploy/k3s/README.md`).

## How to search agy logs again

```bash
cd ~/.gemini/antigravity-cli/brain
grep -rliE "pytutor" --include=*.jsonl . | sed 's#/\.system_generated.*##' | sort | uniq -c | sort -rn
head -1 <session>/.system_generated/logs/transcript_full.jsonl   # first user prompt + created_at (UTC)
```
