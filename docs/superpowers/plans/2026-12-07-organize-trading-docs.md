# Trading Project Documentation Organization Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Place the recovered trading conversation inside the project and reduce root-folder clutter only where moving files is demonstrably safe.

**Architecture:** Preserve the existing application layout and all operating paths. Add a recovery subfolder under `docs/`, copy (never move) the recovered Markdown there, and verify the copy. Audit root-level documentation and loose artifacts; do not relocate duplicated or referenced files without preserving their references.

**Tech Stack:** Markdown, Git, shell read-only reference searches, SHA-256 verification.

**Spec:** Approved in conversation on 2026-12-07: minimal organization for `~/trading-scanner`, recovered conversation at `docs/recovery/`, keep original on Desktop, avoid code/config/operations data/venvs/trader-* folders, and do not sync or push the stale branch.

## Global Constraints

- Keep the Desktop original unchanged.
- Never read, display, move, or upload `.env` contents.
- Do not move code, position state, logs, virtual environments, or external `trader-*` folders.
- Do not overwrite existing files; stop if the destination already exists.
- Do not push or sync branches during this cleanup.
- Do not delete files; uncertain or referenced files remain in place.

## Review Focus

- Missing or changed source Markdown → fail before copying; verify SHA-256 equality after copy.
- Destination already exists → abort rather than overwrite.
- Duplicate task documents with existing references → retain both until references and intended source of truth are resolved.
- Patch artifact referenced by docs/changelog → do not move it without a safe replacement or explicit decision.
- Operational or secret-bearing root artifacts → leave untouched.

---

## File Structure

- Create: `docs/recovery/` — isolated location for recovered conversation exports.
- Create: `docs/recovery/proyecto-trading-algoritmico-2026-11-03.md` — copy of the validated recovered conversation.
- Modify only if required for path continuity: `README.md` — update a reference only if a file is safely moved; otherwise no change.
- No application code or configuration files are modified.

## Task 1: Copy the recovered conversation into the project

**Files:**
- Create: `docs/recovery/proyecto-trading-algoritmico-2026-11-03.md`
- Source (read-only): `/home/jage/Escritorio/Proyecto-trading-algoritmico-recuperado-2026-11-03.md`

**Interfaces:**
- Consumes: the validated Desktop Markdown export.
- Produces: an identical project-local copy; source remains in place.

- [ ] Verify the source exists, is non-empty, and the destination does not exist.
- [ ] Create `docs/recovery/` and copy the source without modifying it.
- [ ] Compare source and destination SHA-256 hashes; require exact equality.
- [ ] Confirm the copy contains the expected trading-project opening and `RePec Ideas` reference, without printing sensitive contents.

## Task 2: Safely classify root-level loose files

**Files:**
- Inspect: root-level `TAREAS_CLAUDE_CODE.md`, `todo-junto.patch`, `mt5setup.exe`, `python-3.9.0-amd64.exe`
- Inspect references: `README.md`, `CHANGELOG.md`, `docs/TAREAS_CLAUDE_CODE.md`, `.gitignore`

**Interfaces:**
- Consumes: current tracked/untracked state and repository references.
- Produces: a classification report; only unreferenced, non-operational, non-secret files may be moved under an appropriate existing project folder, preserving history/path references. If no candidate meets all criteria, move none.

- [ ] Check `git status --short` for user changes; preserve all pre-existing changes.
- [ ] Search tracked files for references to each candidate and inspect Git tracking status without reading `.env`.
- [ ] Keep both task-document copies in place because `README.md` references the docs copy and other materials refer to both locations; propose deduplication separately if desired.
- [ ] Keep `todo-junto.patch` in place because changelog and task documents refer to it.
- [ ] Keep installer executables in place unless the user explicitly chooses to archive or remove them; current plan authorizes no deletion.
- [ ] Report any remaining clutter and recommend the smallest follow-up, without expanding this task's scope.

## Final Verification

- `sha256sum` on source and destination must match.
- `git status --short` must show only the new recovery Markdown (and any expressly necessary reference update).
- No tracked runtime, secret, position-state, or code files are changed.
- No tests are needed for a documentation copy; verify Markdown is readable and key phrases remain present.
