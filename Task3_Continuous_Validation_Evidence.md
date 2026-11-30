# Task 3: Continuous Validation Evidence

Validation evidence artifacts automatically generated, recorded, and preserved during every CI pipeline execution:

| Evidence required | Information to be recorded |
| :--- | :--- |
| Validation test results | Total number of automated test cases executed; exact count of passed, failed, and skipped tests; execution duration and per-suite timestamps; machine-readable raw test reports (JUnit XML, JSON, HTML). |
| Quality check outcomes | Individual Pass/Fail status for each quality attribute (Functional Correctness, Security, Performance, Reliability, Maintainability, Usability); measured values vs. defined thresholds (e.g., p95 latency = 640 ms vs. <= 500 ms; code coverage = 86.4% vs. >= 80%; private records leaked = 0); overall Quality Gate decision (APPROVED or BLOCKED). |
| Failed validation conditions | Exact test name and file/module path for every failed check; assertion failure details (expected threshold vs. actual measured value); sanitized input payloads, API endpoint, HTTP status code, stack traces, and diagnostic error logs. |
| Software version | Full 40-character Git commit SHA and short commit hash; source branch name and target branch (e.g., feature/search-filter -> main); Pull Request ID, commit author, commit timestamp, and build/release tag. |
| Pipeline execution status | Overall CI pipeline outcome (SUCCESS, FAILED, or ABORTED); stage-by-stage execution status (Build, Static Analysis, Unit & Security Tests, Performance Benchmark, Evidence Archival); CI workflow run ID, runner metadata, start/end timestamps, and pipeline execution URL. |
| Validation report | Consolidated human- and machine-readable summary report (validation-summary.json and validation-report.md / PDF) combining build metadata, test counts, quality gate outcomes, and failure diagnostics; cryptographic checksum (SHA-256) and retention timestamp stored in CI artifact storage for audit traceability. |
