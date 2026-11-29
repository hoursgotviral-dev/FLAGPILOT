# Architecture

## Overview

FlagPilot is a deterministic terminal controller for staged feature flag rollouts on self-hosted Flagsmith. It separates offline planning and decision logic from all Flagsmith network I/O so every component can be unit-tested with fake clients and no Flagsmith write can occur without human approval.

> **Note:** HTTP and Python SDK integrations in `src/flagpilot/fsapi.py`, `src/flagpilot/bootstrap.py`, and `src/flagpilot/simulator.py` are verified live against self-hosted Flagsmith `2.295.2` (`tests/test_live_flagsmith.py`), while offline unit CI runs against Protocol-backed fakes and mocks.

## Components

- **`types.py`**: Immutable frozen dataclasses (`Plan`, `Step`, `Decision`, `FlagEvaluation`, `StageMetrics`, `RolloutChange`, `StageOutcome`, `RolloutRunResult`) plus the `FlagsmithClient`, `RolloutBackend`, `FlagEvaluator`, and `HealthNotifier` `Protocol` interfaces.
- **`planner.py`**: Offline rule-based parser (`parse_plain_english_request`) and artifact writer (`plan.json`, `plan.md`). Imports neither `requests` nor `flagsmith`.
- **`apply.py`**: Mandatory human-in-the-loop approval gate (`require_approval`, `ApprovedFlagsmithWriter`). Refuses non-interactive runs (`NonInteractiveError`), rejects any input other than exact `APPROVE`, and exposes no bypass flag.
- **`fsapi.py`**: The sole home for Flagsmith Management REST API HTTP calls and fail-safe Grafana Feature Health Alertmanager webhook dispatch (`FlagsmithManagementClient`). Scrubs all keys and webhook URLs from errors and warnings before raising `FlagsmithAPIError`.
- **`simulator.py`**: The sole home for Flagsmith Python SDK calls (`FlagsmithSDKEvaluator`), plus `OfflineFakeEvaluator`, persistent identity management (`user_000..`), and seeded `SYNTHETIC DATA` traffic simulation (`TrafficSimulator`).
- **`controller.py`**: Executes stages (`[1, 10, 50, 100]` by default), waits the configured interval, evaluates observed error rate against `max_error_rate` (default `2%`), rolls back (or pauses when `on_breach="pause"` without `--rollback-to-zero`) on breach, dispatches fail-safe Feature Health webhooks (`UNHEALTHY` / `HEALTHY`), and appends UTC JSON lines to `audit.log` without secrets.
- **`report.py`**: Combines `audit.log` and `reports/last_run.json` into a single static `reports/rollout.html` with inline CSS (light/dark mode), zero `<script>` tags, an inline SVG chart, `SYNTHETIC DATA` banner, Feature Health summary/timeline, and rollback reason banner.

## Rollout Data Flow

1. `flagpilot plan "<request>"` parses the request offline into `plan.json` and `plan.md`.
2. `flagpilot apply plan.json` prints the plan, prompts for exact `APPROVE`, and writes the target percentage through `FlagsmithManagementClient`.
3. `flagpilot run` prompts for exact `APPROVE` upfront on the full rollout schedule and error-rate safety policy (unless `--step-approve` is passed for per-stage prompts), then loops over `plan.steps`:
   - Writes the stage percentage through `ApprovedFlagsmithWriter` (requiring `--step-approve` confirmation only when opted in).
   - Waits `interval_seconds`.
   - Runs `TrafficSimulator` over persistent `user_000..` identities and records `retained_from_previous_stage` monotonicity checks.
   - Logs the decision (`advance`, `hold`, `pause`, `rollback`, or `complete`) to `audit.log`.
   - On threshold breach, a plan created with `"pause if errors exceed ..."` has `on_breach="pause"` and pauses at the failing stage without rolling back, while passing `--rollback-to-zero` overrides it and rolls back directly to `0%`. Otherwise, `RolloutController` automatically rolls back to the previous safe percentage without mid-incident approval prompts, runs a post-rollback verification tick confirming `0/200` exposure (when rolling back to `0%`), and fires the Feature Health webhook.
4. `flagpilot report` reads `audit.log` and `reports/last_run.json` and writes `reports/rollout.html`.

## Approval Gate

Every Flagsmith mutation (`apply`, `run` stage advancement, automatic rollback, and manual `rollback`) enters `ApprovedFlagsmithWriter` in `src/flagpilot/apply.py`:

- Non-TTY `stdin` raises `NonInteractiveError` immediately before any Flagsmith request is issued.
- Any response other than exact `APPROVE` cancels the write (`ApprovalDeniedError`).
- CLI argument parsers intentionally omit `--auto-approve`, `--yes`, and `-y`.

## Identity Stability

Flagsmith's `% Split` (`PERCENTAGE_SPLIT`) operator hashes the identity identifier rather than user traits. Anonymous or rotating identifiers produce inconsistent bucketing across stages. `load_or_create_identities()` generates deterministic ordered IDs (`user_000`..`user_199` by default) and persists them to `scratch/synthetic_identities.json` so every stage evaluates the exact same cohort.
