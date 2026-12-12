# CLAUDE.md

**Name:** casehub-workers

## CaseHub Platform Context

This repo is one of 31 in the CaseHub platform — a multi-repo Quarkus/Java
infrastructure stack for accountable multi-agent AI systems. You are working
in ONE repo. Other repos own adjacent capabilities. Before designing anything,
check what already exists and where boundaries are.

**Pre-release discipline:**
- Best design is paramount — APIs can change across repos. No backward compatibility constraints.
- Right work in the right repo. Check platform docs first: does this already exist? Is this the right owner?
- Check decisions against the platform for coherence. Don't reinvent what another repo provides.

**Documentation — read via parent, write locally:**

Read all docs — including this repo's — through parent:
- `../parent/docs/INDEX.md` — start here, links to every repo and topic
- `../parent/docs/brief/PLATFORM-BRIEF.md` — full capability catalog
- `../parent/docs/repos/<name>/` — any repo's guides via submodule
- GitHub fallback: `https://raw.githubusercontent.com/casehubio/parent/main/docs/`

Parent aggregates all 31 repos as submodules under `docs/repos/<name>/`.
That includes this repo — don't follow links back into your own repo
through parent; you're already here.

Parent is READ-ONLY. Never commit or write to parent.

Write guide updates to this repo's local copies:
- `docs/guides/consumer-guide.md`
- `docs/guides/contributor-guide.md`

CI syncs local guides into parent's copies automatically.

---

## Project Type

**Type:** java

**Tier:** Integration — worker implementations for 7 transport backends.

---

## Work Tracking

**Issue tracking:** enabled
**Repository:** casehubio/workers

All commits reference an issue — `Refs #N` or `Closes #N`.

---

## Routing

| Artifact   | Destination | Notes |
|------------|-------------|-------|
| adr        | project     | `docs/adr/` |
| specs      | project     | `docs/specs/` |
| blog       | project     | `docs/blog/` — promoted at work end |
| plans      | workspace   | |
| design     | project     | `ARC42STORIES.MD` at project root |
| handover   | workspace   | |

---

## Documentation Index

| Topic | Document | Section |
|-------|----------|---------|
| Module architecture pattern | `docs/guides/contributor-guide.md` | §Module Architecture Pattern |
| Fault pipeline architecture | `docs/guides/contributor-guide.md` | §Fault Pipeline Architecture |
| Completion path | `docs/guides/contributor-guide.md` | §Completion Path |
| EndpointRegistry resolution | `docs/guides/contributor-guide.md` | §EndpointRegistry Resolution |
| Per-module details (HTTP, Camel, MCP, K8s, Script, Scenario) | `docs/guides/contributor-guide.md` | §Module Details |
| Key invariants | `docs/guides/contributor-guide.md` | §Key Invariants |
| Consumer APIs (WorkerRuntime, dispatch, capability tags) | `docs/guides/consumer-guide.md` | §Key Consumer APIs |
| Per-backend configuration | `docs/guides/consumer-guide.md` | §Dispatch Mechanisms |
| Fault handling consumer guide | `docs/guides/consumer-guide.md` | §Fault Handling |

---

## Build & Test

```bash
mvn --batch-mode install
mvn --batch-mode deploy -DskipTests   # CI only
```

**Use `mvn` not `./mvnw`** — wrapper not configured.

---

## Design Philosophy

Thin wrappers — each worker module translates a CaseHub case step dispatch into the
target runtime's protocol. No domain logic here. Workers are stateless — all state
in the case instance or external system.

---

## Critical Gotchas

- **`workers-testing` is never compile or runtime scope** — test only. Putting it at compile scope silently adds mock workers to production.
- **Worker faults fire on worker-specific addresses, NOT `WORKFLOW_EXECUTION_FAILED`.** Quartz listens on the latter and would double-process.
- **Completion uses `eventBus.publish()`, never `request()`.** Two consumers exist — `publish()` delivers to both.
- **MCP 404 with active session ID is retryable** (session expired). 404 without session is permanent.
- **Script timeout is permanent** (not retryable) — subprocess that burned full timeout will timeout again.
- **K8s `backoffLimit` defaults to 0** — CaseHub's fault pipeline owns retry logic. Setting `backoffLimit > 0` duplicates retries.
- **All `WorkerExecutionManager` implementations must be `@WorkerBackend @Priority(10)`** — missing qualifier means the composite manager silently skips the backend.

---

## IntelliJ MCP Tools

Two servers available: `mcp__intellij__*` and `mcp__intellij-index__*`. Prefer
IntelliJ over Bash for all code navigation. Check availability at session start.

---

## Writing Style Guide

Blog and diary entries: load `~/claude-workspace/writing-styles/blog-technical.md` before drafting.
