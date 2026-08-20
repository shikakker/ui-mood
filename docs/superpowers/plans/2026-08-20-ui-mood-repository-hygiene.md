# UI Mood Repository Hygiene Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Make the historical `ui-mood` repository understandable and portfolio-safe without inventing product capabilities that are not present in the source.

**Architecture:** Preserve the existing single-file HTML/CSS scrollbar experiment as-is. Add documentation that describes exactly what the repository contains, how to preview it, browser limitations, and its correct portfolio classification.

**Tech Stack:** HTML, CSS

**Spec:** User-approved Git repository improvement workflow from `Git проекты улучшения.txt`.

## Global Constraints

- Do not add unsupported product, AI, dashboard, admin, backend, or SaaS claims.
- Do not rewrite the historical demo unless there is a concrete functional defect to fix.
- Treat this repository as a historical UI/CSS experiment.
- Keep changes isolated from `master` until reviewed.

---

### Task 1: Document the repository accurately

**Files:**
- Create: `README.md`

**Interfaces:**
- Consumes: `scroll UI.html`
- Produces: repository documentation for GitHub and portfolio review

- [ ] Describe the repository as a single-file custom scrollbar / overflow experiment.
- [ ] Document the exact source file and the CSS behavior it demonstrates.
- [ ] Add local preview instructions using a browser or simple static HTTP server.
- [ ] Document the WebKit-specific scrollbar limitation.
- [ ] Add a portfolio/authorship boundary so the repository is not presented as a complete product.
- [ ] State the current status and licensing caveat.

### Task 2: Verify documentation against source

**Files:**
- Read: `scroll UI.html`
- Review: `README.md`

**Interfaces:**
- Consumes: documented claims and source markup/CSS
- Produces: verified documentation with no unsupported claims

- [ ] Confirm every behavior named in the README exists in `scroll UI.html`.
- [ ] Confirm the README does not claim JavaScript, frameworks, backend, build tooling, or application functionality.
- [ ] Confirm preview instructions require no dependency installation.
- [ ] Commit on an isolated branch and open a PR for review.
