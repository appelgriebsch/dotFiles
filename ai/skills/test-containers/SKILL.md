---
name: test-containers
description: Start or stop project containers for integration tests using docker, podman, or macOS container CLI.
argument-hint: "Action (start or stop) and optionally the project or compose file."
---

Discover how this project starts IT containers, pick an available runtime, translate commands if needed, then start or stop.

## Workflow

### Step 1 — Detect the tool

Run `scripts/detect_tool.sh`. It checks `docker` → `podman` → `container` and prints the first whose binary **and** daemon are available. Exit 1: relay stderr and stop.

**Done when:** the tool name is known, or the run stopped with the script’s error.

### Step 2 — Discover the project setup

In order:

1. Grep `AGENTS.md`, `*.instructions.md`, and `README.md` for container startup instructions.
2. If none, detect `docker-compose.yml`/`compose.yaml`, Maven `docker-maven-plugin`/fabric8, Testcontainers, or Gradle equivalents.

Exact patterns: [`references/config-discovery.md`](references/config-discovery.md).

**Done when:** start (and optional stop) commands or plugin flow are identified.

### Step 3 — Reconcile with the detected tool

If instructions name a different tool than detected, translate:

- Plain CLI (`ps`, `kill`, `rm`, `run`, `logs`) — table in [`references/command-mapping.md`](references/command-mapping.md).
- Maven/Testcontainers (`mvn -Pit docker:start`) — prefer `DOCKER_HOST` pointed at podman’s Docker-API socket rather than rewriting Maven goals.
- macOS `container` CLI with compose or Docker API (Testcontainers, docker-maven-plugin) — tell the user this combination isn’t natively supported and ask how to proceed. If they want direct `container run`, extract image/alias/env/port per **Manual extraction fallback** in that mapping file; run the rest of Maven with `-Ddocker.skip=true`.

**Done when:** the final command list (or user-approved fallback) is ready to run.

### Step 4 — Execute start

Prefer any documented cleanup first (kill/remove stale containers), translated per Step 3, then run the start command(s).

**Done when:** start commands finished without unhandled failure.

### Step 5 — Verify

List containers (`docker ps` / `podman ps` / `container list`) and confirm expected services/ports before saying IT tests are ready.

**Done when:** expected services/ports appear in the list (or gaps are reported).

### Step 6 — Stop / cleanup

When asked to tear down, run the project’s documented stop command (translated the same way), or kill/remove containers started by this session if no stop command is documented. Confirm before removing containers not obviously related to this project.

**Done when:** stop/cleanup completed (or the user declined unsafe removals).
