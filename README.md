# SVV-Continuous-Validation-Oral-History

Course: Software Verification & Validation (SVV)  
Lab Title: Continuous Validation Evidence in CI Pipelines  
Scenario: Digital Oral History Archive  
Prepared by: Hina

## 1. Project Overview
The Digital Oral History Archive is a digital preservation platform designed to store recorded interviews of retired professionals, historians, and community members. Administrators use this system to upload interview recordings, manage publication permissions, and make approved interviews available to the public.

Recently, the organization identified five critical software quality problems:
1. Unauthorized Publication: Interviews can sometimes be published without the interviewee's permission.
2. Privacy Leakage: Private interviews may appear in public search results.
3. Incomplete Metadata: The system sometimes accepts incomplete interview information.
4. Slow Search Performance: Searching a large number of interviews takes too much time.
5. Code Regressions: Some code changes introduce unexpected software failures.

To prevent these issues, this repository defines a Continuous Software Quality Validation framework that runs automated quality checks in the CI pipeline on every code commit and preserves auditable validation evidence.

## 2. Repository Structure

SVV-Continuous-Validation-Oral-History/
├── README.md
├── Task1_Validation_Criteria.md
├── Task2_Automated_Validation_Checks.md
└── Task3_Continuous_Validation_Evidence.md

## 3. Mapping Scenario Problems to Quality Attributes

| Identified System Problem | Quality Attribute Addressed | Validation Objective |
| :--- | :--- | :--- |
| Interviews published without interviewee permission | Functional Correctness | Enforce explicit consent verification before allowing status change to PUBLISHED. |
| Private interviews appearing in public search | Security | Guarantee strict access control and visibility filtering on all public endpoints. |
| System accepting incomplete interview records | Functional Correctness & Usability | Reject incomplete submissions with clear field-level validation error messages. |
| Searching large interview datasets is too slow | Performance | Enforce query response-time thresholds (<= 500 ms p95) under high record volume. |
| Code changes causing unexpected software failures | Reliability & Maintainability | Execute automated regression test suites and static code checks on every commit. |

## 4. CI Pipeline Validation Workflow
Whenever developers submit code changes:
1. Build & Static Analysis: Code is linted, scanned for security/quality issues, and checked for test coverage.
2. Automated Validation Execution: Functional, security, data completeness, and performance checks execute automatically.
3. Quality Gate Check: If any validation criterion fails, the pipeline marks the build as FAILED and blocks release.
4. Evidence Preservation: Test counts, commit SHA, pass/fail outcomes, failure logs, and a summary validation report are archived as CI artifacts.
