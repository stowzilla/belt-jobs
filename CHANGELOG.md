# Changelog

## 0.0.2 - 2026-11-28

### Changed

- Dependencies are ranges instead of exact pins, so apps on current Belt can install the gem: `belt >= 0.6, < 1`, `activejob ~> 8.1`, `aws-sdk-sqs ~> 1.119`, `aws-sdk-scheduler ~> 1.51` (was `belt = 0.4.7`, `activejob = 8.1.4`, and exact AWS SDK versions).
- The README now states the requirements: belt 0.6 or later, and conveyor-belt provider 0.0.24 or later for SQS partial-batch failures and bounded worker concurrency.

### Fixed

- `belt g jobs` now wires the jobs refs into an app module whose `lambda_env_refs` already uses `merge(var.lambda_env_refs, { ... })`. Before, it skipped that step without saying so. `belt d jobs` removes only the lines it added.
- `belt g jobs` prints a warning for each part of the app module it could not wire, instead of skipping it silently.
- `belt d jobs` now restores the app module and `lambda/config/environment.rb` exactly, with no leftover or missing blank lines.

## 0.0.1 - 2026-09-30

### Added

- Active Job queue adapter backed by SQS for immediate and <=15-minute delayed jobs.
- One-time EventBridge Scheduler delivery for longer `wait` / `wait_until` jobs.
- Lambda worker with loaded-class allowlisting and per-record `batchItemFailures`.
- Belt Lambda Loadout logging and `JobEnqueued`, `JobSucceeded`, and `JobFailed` metrics.
- `belt g jobs` installer for SQS, execution and Scheduler DLQs, IAM, alarms, Lambda config, and reversible host wiring.
- `belt g job NAME` generator with queue, friendly/native schedule, and timezone options.
- Validated `config/recurring.yml` definitions compiled to EventBridge Scheduler resources.
- 256 KiB payload limit and documented at-least-once/idempotency contract.
