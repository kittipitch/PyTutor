# HANDOFF — self-hosted Python Tutor (k3s)

State 2026-11-25 (agent survey, read-only; no live pod list — cluster config needs the owner's sudo):
- Runs as a k3s Deployment `pytutor-deployment` (2 replicas, image `pytutor:latest`, `imagePullPolicy: Never`)
  behind Service `pytutor-service`, NodePort **30003** -> 8003. Manifests: `deployment.yaml`, `service.yaml`.
- Image: `Dockerfile` (python:3.10-alpine + bottle + `v5-unity/`). Built on the server with docker, saved and
  imported into k3s containerd (`k3s ctr images import`), then `kubectl rollout restart` (owner, sudo).
- Since commit 17451c4 (2026-11-25) git matches the deployed tree: the long-uncommitted local edits (Python 3.6 ->
  3.10 labels, Python 2.7/Anaconda/Ruby menu options commented out, bundled non-Python example files removed,
  rebuilt bundles, Dockerfile base python:3.10-alpine) were committed then (swept in by an agent's `commit -a`;
  owner reviewed: nothing sensitive, keep). The local-only sync script (holds the host address) stays gitignored.
- Legacy `build_docker*.sh` (plain docker containers on 8003/8004) appear retired: no docker containers run on
  the server now.
- EXAMS USE THIS: never restart/redeploy it during an exam window; anything new goes in its own namespace and
  NodePort. Full runbook: see RUNBOOK.md.
- LIVE state 2026-11-25: 4 replicas (the committed deployment.yaml says 2: live differs). Host OS patched + rebooted
  the same day; Python Tutor verified unchanged before/after.
- Haskelite (204115 stepper) now runs ALONGSIDE in its own namespace `haskelite`, NodePort 30004 (deployed from the
  private haskelite repo; it never touches the pytutor objects).

## 2026-12-26: shipped mono font (live on :30003)
- `v5-unity/css/shipped-font.css` redefines the "Andale mono" family with IBM Plex Mono; every page that loads a
  bundle links it. No bundle rebuild.
- Built on the server as an overlay (`FROM pytutor:latest`, `COPY v5-unity`), imported into k3s, `rollout restart`.
  4/4 pods, font verified loaded in `visualize.html`. Server copy of the source tree (`~/PyTutor`) NOT synced;
  run `rsync_changes.sh` before any full rebuild there, or the change is lost.
- Rollback: on the server, tag `pytutor:pre-font` back to `pytutor:latest` in k3s containerd
  (`k3s ctr images tag --force`) and in docker, then `kubectl rollout restart deployment/pytutor-deployment`.

## 2026-12-27: Python 3.11, Python-only UI (live on :30003)
- Base is now 3.11; `pg_logger.py` no longer imports `imp`. All labels say 3.11; footer and heap option no longer
  mention other languages. Built bundles were edited in place (and their `?hash` updated) to match `js/*.ts`.
- Chosen over 3.12: 3.12 drops the `<listcomp>` frame (PEP 709), so students cannot step through a comprehension.
- Checked: 80 lab solutions (218 runs) print the same on 3.10, 3.11 and 3.12.
- Built on the server as an overlay on the previous image with `python:3.11-alpine` (loaded by hand; the host has
  no internet). The repo `Dockerfile` runs `pip install`, so a from-scratch build there needs network access.
- Server copy `~/PyTutor` is NOT synced; run `rsync_changes.sh` before any full rebuild there.
- Rollback: tag `pytutor:pre-py311` back to `pytutor:latest` (k3s containerd `ctr images tag --force`, and docker),
  then `kubectl rollout restart deployment/pytutor-deployment`.
