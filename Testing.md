# Testing

> Moved 2026-12-09: test instructions are maintained in the repository now. This page keeps its URL and points there.

- [CONTRIBUTING: Workflow for all contributors](../blob/master/CONTRIBUTING.md#workflow-for-all-contributors) names the minimum local suites before a pull request.
- [CONTRIBUTING: Observability](../blob/master/CONTRIBUTING.md#observability) covers the opt-in measurement surfaces and their suites.
- [`.github/workflows/`](../tree/master/.github/workflows) holds the workflow definitions, and `tests.yml` is the source of truth for what CI runs.
- [README: Observability](../blob/master/README.md#observability) explains the metrics, telemetry and structured log surfaces.
- [Reference: programs](../blob/master/docs/reference/programs.md) covers the soak and balance entry points.

The release gate is summarized on [[Balance]], and live-test failures are on [[Troubleshooting]].
