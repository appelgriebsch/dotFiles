# 0001. Standardize integration testing guidance on Testcontainers across domain experts

- **Status**: Accepted
- **Date**: 2025-06-27
- **Deciders**: User, solution-engineer
- **Supersedes**: none
- **Related issues**: #3

## Context

The `ask-the-expert` skill dispatches domain-specific children to consult on code. Each domain file (`ai/skills/ask-the-expert/references/domains/*.md`) provides idiomatic guidance and judgment lenses for its technology area. A review identified that testing guidance was inconsistent across domains — some mentioned testing, others did not, and no common pattern existed for integration testing recommendations.

The domain files need to give consistent, opinionated guidance on how to test code in each technology area. The key decision is what to recommend for integration tests that need real dependencies (databases, message brokers, etc.).

Options considered:
- **Testcontainers**: Library that starts real dependency containers from test code. Supports Postgres, Kafka, Redis, and many others. Works with docker, podman, and compatible runtimes.
- **Docker Compose**: External file defines services. Tests assume services are already running. Requires manual orchestration.
- **Mocks only**: No real dependencies in tests. Fast but does not catch integration issues.
- **Cloud-based testing**: Use real cloud services (RDS, ElastiCache, etc.). Slow, expensive, requires cloud credentials.

## Decision

All domain files that include testing guidance recommend **Testcontainers** for integration tests that need real dependencies. Unit tests remain mock-based and fast. The `test-containers` skill handles container lifecycle for projects that need manual control.

## Options Considered

| Option | Pros | Cons |
| --- | --- | --- |
| **Testcontainers** (chosen) | Real dependencies; programmatic lifecycle; wide ecosystem support; works with CI out of the box; matches the existing `test-containers` skill | Requires container runtime; slower than mocks; adds a dependency |
| Docker Compose | No test-code changes; familiar to ops teams | Manual orchestration; tests depend on external state; harder to run in CI |
| Mocks only | Fast; no infrastructure needed | Does not catch integration issues; false confidence |
| Cloud-based testing | Most realistic environment | Slow; expensive; requires cloud credentials; not suitable for CI |

## Consequences

What becomes easier:
- Domain experts give consistent testing advice across all technology areas
- Developers know what to reach for when writing integration tests
- The `test-containers` skill and domain file recommendations align

What becomes harder:
- Changing this recommendation later requires updating 9+ domain files
- Projects without a container runtime cannot follow the integration testing guidance

Risk accepted: Teams without docker/podman will need to adapt the guidance or use an alternative. The domain files should acknowledge this.

Revisit when: A superior tool emerges that matches Testcontainers' ecosystem breadth and CI compatibility, or when the container runtime landscape shifts significantly.
