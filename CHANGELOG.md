# Changelog

## Unreleased — 2026-09-29

Refresh frontend, backend, image and workflow dependencies; group Dependabot updates while retaining Node 24 LTS and PostgreSQL 17 storage compatibility. Add metadata-only Cursor hooks, opt-in local Claude Code/Codex configuration with private backups, bilingual en-US/pt-BR UI, localized USD/UTC formatting, integration setup prompts, and responsive card/toolbar fixes. Native telemetry validation remains separate from synthetic tests.

2026-11-23: Move the API image, CI and documented host setup to Python 3.15. Refresh certifi for PYSEC-2026-4320 and move Pydantic, MarkupSafe and PyYAML to releases that publish CPython 3.15 wheels. Update Vite and Vitest to releases without the advisories reported by `npm audit`.

2026-11-30: Rename the backend lock file to `apps/api/requirements.lock.txt` so the weekly Dependabot pip job can read the pins that `apps/api/requirements.txt` includes.

## 0.2.0 — 2026-09-28

Private publication readiness: Apache-2.0 copyright/NOTICE and image attribution, en-US/UTC formatting, complete Quickstart/configuration/development documentation, publication hygiene and secret scanning, corrected default API runtime target, writable test caches, and measured container acceptance. See [release readiness](docs/release-readiness.md).

Additive multi-client sessions/agents/call dimensions, safe raw/normalized metadata, mixed-provider task quotas, nullable usage semantics, versioned JSON pricing catalogs with Decimal components and immutable history, idempotent sync CLI/API/Settings, client/provider analytics and filters, 11 additional Grafana panels, multi-client synthetic demo and pricing/migration verification. Native client integrations remain separately marked untested or planned. See docs/multi-client-report.md.

## 0.1.0 — 2026-09-28

Initial implementation: local Compose stack, metadata-only OTLP ingestion, PostgreSQL ledger/migrations, request deduplication, token and agent accounting, versioned cost estimates, manual/estimated/official-payload quota evidence, reset-aware comparisons, React UI, provisioned Grafana, Phoenix integration, deterministic demo, portable tests, CI and onboarding. Docker Desktop and live Claude validation are tracked separately from implemented support; see docs/implementation-report.md.
