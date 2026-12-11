# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.8.0] - 2026-12-11

### Added

- Ten CI Jobs v1 tools for the ARM CI job management APIs:
  - `arm_create_ci_job` (`POST /api/cijobs/v1/create`);
  - `arm_clone_ci_job` (`POST /api/cijobs/v1/clone`);
  - `arm_update_ci_job` (`PATCH /api/cijobs/v1/update`);
  - `arm_batch_update_ci_jobs` (`POST /api/cijobs/v1/batch/update`) and `arm_get_ci_job_batch_update_status` (`GET /api/cijobs/v1/batch/update/{requestId}`);
  - `arm_activate_ci_job`, `arm_deactivate_ci_job` and `arm_delete_ci_job`;
  - `arm_get_ci_job_deployment_report` and `arm_get_ci_job_sca_report`.
- The create, update and batch update tools refuse unknown or misspelt fields before calling ARM, so a typo is never dropped from a change.

## [0.7.0] - 2026-11-17

### Added

- `arm_deploy_release_label` tool for the ARM release label deploy API (`POST /api/deployments/v1/deploy`), with validation of the test level and selected tests before the request is sent.

## [0.6.0] - 2026-10-21

### Added

- `arm_create_branch_pr_from_manifest` and `arm_get_branch_pr_status` tools for the asynchronous ARM branch and pull request API (`/api/vc/v1/branch-pr`), including the `useExistingBranch` and `sfdxFolderName` options.

## [0.5.0] - 2026-08-10

### Added

- Seven dedicated nCino CI Jobs tools, two guided nCino prompts, and an nCino API resource.
- Six deployment reporting tools and deployment workflow guidance.
- Structured tool results, complete MCP tool annotations, and output schemas.
- Contract tests for public MCP discovery and HTTP behavior.
- Public package metadata, contribution guidance, support policy, and private security reporting.

### Changed

- Deployment tools use the published `/api/deployments/v1` request paths.
- Read-only requests retry rate limits and transient gateway failures; mutations do not retry automatically.
- Audit ZIP downloads are size-bounded, written with owner-only permissions, and returned as local MCP resource links.
- Remote ARM base URLs require HTTPS unless explicitly allowed for controlled development.
- Node.js 22 is the minimum supported runtime; CI and containers use Node.js 24.

### Security

- The generic API tool is disabled by default and restricted to same-origin `/api/` paths.
- Custom headers cannot override authentication, host, or content-length headers.
