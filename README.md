# ARM MCP Server

[![CI](https://github.com/AutoRABIT-AI/ARM-MCP-Server/actions/workflows/ci.yml/badge.svg)](https://github.com/AutoRABIT-AI/ARM-MCP-Server/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/@autorabit-ai/arm-mcp-server?logo=npm)](https://www.npmjs.com/package/@autorabit-ai/arm-mcp-server)
[![Node.js 22+](https://img.shields.io/badge/Node.js-22%2B-339933)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Model Context Protocol (MCP) server for AutoRABIT ARM Developer APIs. It provides 40 dedicated tools for CI Jobs, nCino CI Jobs, deployment reporting and release label deployment, version control branch and pull request automation, and SIEM audit logs, plus resources and guided prompts for common workflows.

## Requirements

- Node.js 22 or newer
- An AutoRABIT ARM API token
- A separate audit API token only when using SIEM audit tools

## Quick Start

```bash
git clone https://github.com/AutoRABIT-AI/ARM-MCP-Server.git
cd ARM-MCP-Server
npm ci
npm run build
```

Set the required environment variables:

```bash
export ARM_BASE_URL="https://pilot.autorabit.com"
export ARM_API_TOKEN="YOUR_ARM_API_TOKEN"
```

Run the stdio server:

```bash
npm start
```

After the package is published to npm, it can also be run with:

```bash
npx -y @autorabit-ai/arm-mcp-server
```

## Quick Start Cookbooks

Connect the server to Codex or Claude Code, then run copy-paste-ready workflows for PR readiness, daily deployment reporting, CI failure triage, nCino build health, audit review, and controlled build/deploy actions:

- [ARM MCP Quick Start Cookbooks](docs/cookbooks/README.md)

## MCP Client Configuration

Use the built server from a source checkout:

```json
{
  "mcpServers": {
    "autorabit-arm": {
      "command": "node",
      "args": ["/absolute/path/to/ARM-MCP-Server/dist/index.js"],
      "env": {
        "ARM_BASE_URL": "https://pilot.autorabit.com",
        "ARM_API_TOKEN": "YOUR_ARM_API_TOKEN"
      }
    }
  }
}
```

For npm-based execution, use `npx` as the command and `["-y", "@autorabit-ai/arm-mcp-server"]` as the arguments.

## Configuration

| Variable | Required | Default | Purpose |
| --- | --- | --- | --- |
| `ARM_BASE_URL` | For ARM tools | None | ARM tenant URL. HTTPS is required for non-loopback hosts. |
| `ARM_API_TOKEN` | For ARM tools | None | Token sent in the ARM `token` header. |
| `ARM_TIMEOUT_MS` | No | `30000` | ARM request timeout from 1,000 to 300,000 ms. |
| `ARM_MAX_RETRIES` | No | `2` | Read-request retry count from 0 to 10. |
| `ARM_ENABLE_GENERIC_TOOL` | No | `false` | Exposes the generic `arm_call_api` tool when set to `true`. |
| `ARM_ALLOW_INSECURE_HTTP` | No | `false` | Allows HTTP for non-loopback ARM hosts. Intended only for controlled development. |
| `ARM_AUDIT_BASE_URL` | For audit tools | None | Audit API host. |
| `ARM_AUDIT_API_TOKEN` | For audit tools | None | Bearer token for the audit API. |
| `ARM_AUDIT_TIMEOUT_MS` | No | `30000` | Audit request timeout from 1,000 to 300,000 ms. |
| `ARM_AUDIT_MAX_RETRIES` | No | `2` | Audit read-request retry count from 0 to 10. |
| `ARM_AUDIT_DOWNLOAD_DIR` | No | OS temp directory | Local destination for audit ZIP downloads. |
| `ARM_AUDIT_MAX_DOWNLOAD_BYTES` | No | `52428800` | Maximum accepted audit ZIP size. |

Credentials are read from the process environment and are never accepted as tool arguments. Custom request headers cannot override `token`, `authorization`, `host`, or `content-length`.

## Tools

### CI Jobs v1

| Tool | ARM endpoint |
| --- | --- |
| `arm_list_ci_jobs` | `GET /api/cijobs/v1/listcijobs` |
| `arm_ci_job_history` | `GET /api/cijobs/v1/history/{ciJobName}` |
| `arm_latest_results` | `GET /api/cijobs/v1/latestresults/{ciJobName}` |
| `arm_poll_job_status` | `GET /api/cijobs/v1/pollstatus/{ciJobName}/{buildNumber?}` |
| `arm_rollback_history` | `GET /api/cijobs/v1/rollback/history/{ciJobName}/{buildNumber?}` |
| `arm_rollback_details` | `GET /api/cijobs/v1/rollback/{ciJobName}` |
| `arm_trigger_build` | `POST /api/cijobs/v1/trigger` |
| `arm_update_baseline_revision` | `POST /api/cijobs/v1/update/baselinerevision` |
| `arm_quick_deploy` | `POST /api/cijobs/v1/triggerquickdeploy/{ciJobName}/{buildNumber?}` |
| `arm_start_rollback` | `POST /api/cijobs/v1/rollback` |
| `arm_abort_ci_job` | `PUT /api/cijobs/v1/abort/{ciJobName}/{buildNumber?}` |
| `arm_get_ci_job_deployment_report` | `GET /api/cijobs/v1/deploymentreport/{ciJobName}/{buildNumber}` |
| `arm_get_ci_job_sca_report` | `GET /api/cijobs/v1/scareport/{ciJobName}/{buildNumber}` |
| `arm_create_ci_job` | `POST /api/cijobs/v1/create` |
| `arm_clone_ci_job` | `POST /api/cijobs/v1/clone` |
| `arm_update_ci_job` | `PATCH /api/cijobs/v1/update` |
| `arm_batch_update_ci_jobs` | `POST /api/cijobs/v1/batch/update` |
| `arm_get_ci_job_batch_update_status` | `GET /api/cijobs/v1/batch/update/{requestId}` |
| `arm_activate_ci_job` | `POST /api/cijobs/v1/activate` |
| `arm_deactivate_ci_job` | `POST /api/cijobs/v1/deactivate` |
| `arm_delete_ci_job` | `DELETE /api/cijobs/v1/delete/{ciJobName}` |

CI read tools send path and query parameters without GET request bodies. Mutation tools do not retry automatically.

#### Reports

`arm_get_ci_job_deployment_report` returns a build's deployment result: the build and deployment status, the destination org, component and Apex test counts, the failed and successful components, test failures and coverage warnings. `arm_get_ci_job_sca_report` returns a build's static code analysis result: the scanner, quality gate status, dashboard URL, violation counts by priority and the violations per file. It applies only to jobs with static code analysis configured.

#### Managing CI jobs

- `arm_create_ci_job` creates a job of the given `jobType`: `SF`, `SFWithAC`, `VC`, `SF2SF`, `SF2SFWithAC`, `VC2SF`, `SFDXVC2SF`, `UPVC2SF`, `CUPVC2SF` or `TESTEXECONSF`. Which other fields apply depends on the type. ARM refuses a missing required field or one that does not apply, and names each one. The job is created inactive unless `active` is `true`. `triggerOn` accepts `Commit` or `Manual`; a schedule can only be set in the CI job wizard.
- `arm_clone_ci_job` copies the job named in `projectName` to `newProjectName`. Optionally it sets the copy's `branchName`, `deployedSFOrg` and `baseLineRevision`. Send `active: false` to create the copy deactivated.
- `arm_update_ci_job` changes only the settings sent on one job: `branchName`, `sourceFolder`, `baselineRevision`, `incrementalBuild`, `triggerOn`, `groupName`, `deployedSFOrg`, `testLevel`, `validate`, `rollbackEnabled`, `notificationEmails` and `mergeOnSuccess` (`enabled`, `fromBranch`, `toBranch`). The response lists each change (setting, old value, new value), the job's settings after the change, and any warnings. Send only `projectName` to read the job's current settings.
  - It needs an org admin token (Super Admin or Standard Admin).
  - One invalid value means nothing is saved (`ARM-CI-API-021`).
  - A job with a build running or queued is refused (`ARM-CI-API-031`, `ARM-CI-API-032`).
  - A deactivated job stays deactivated.
- `arm_batch_update_ci_jobs` applies the same `changes` (the settings of `arm_update_ci_job`) to up to 10 jobs in `projectNames`. It returns a `requestId` at once. Poll `arm_get_ci_job_batch_update_status` for the batch status (`IN_PROGRESS`, `COMPLETED` or `INTERRUPTED`), the counts, and each job's result (`UPDATED`, `NO_CHANGE` or `FAILED` with a code and reason).
  - Each job is checked and saved on its own: a failed job does not stop the others, and jobs already updated are not rolled back.
  - A busy job fails at once and is not retried.
  - Results are kept for 1 day.
- `arm_activate_ci_job` and `arm_deactivate_ci_job` take the job's `projectName`. `arm_delete_ci_job` deletes the job named in the path. All three are refused while a build of the job is running or queued.

The tools check argument names and types before calling ARM: an unknown or misspelt field is refused rather than dropped, so a typo never sends a partial change. ARM still checks every value. These endpoints are newer than the rest of CI Jobs v1. An ARM instance that does not have them yet answers 404.

### nCino CI Jobs v1

| Tool | ARM endpoint |
| --- | --- |
| `arm_ncino_list_ci_jobs` | `GET /api/cijobs/v1/ncino/getalljobs` |
| `arm_ncino_list_job_history` | `GET /api/cijobs/v1/ncino/gethistory` |
| `arm_ncino_trigger_build` | `POST /api/cijobs/v1/ncino/trigger` |
| `arm_ncino_get_build_summary` | `POST /api/cijobs/v1/ncino/getcijobsummary` |
| `arm_ncino_get_latest_build` | `POST /api/cijobs/v1/ncino/getcijobinfo` |
| `arm_ncino_get_build_history` | `POST /api/cijobs/v1/ncino/getcijobbuildhistory` |
| `arm_ncino_poll_build_status` | `POST /api/cijobs/v1/ncino/pollstatus` |

Trigger and monitor an nCino build:

```json
{
  "name": "arm_ncino_trigger_build",
  "arguments": {
    "jobName": "nCino Feature Migration",
    "title": "Release 26.3",
    "deploy": true,
    "commitFeature": false,
    "note": "Triggered from MCP",
    "rollbackEnabled": true,
    "deployedSFOrg": "Production",
    "projectType": "SalesForceFeature"
  }
}
```

```json
{
  "name": "arm_ncino_poll_build_status",
  "arguments": {
    "jobName": "nCino Feature Migration",
    "buildNumber": 42
  }
}
```

### Version Control Branch and Pull Request

| Tool | ARM endpoint |
| --- | --- |
| `arm_create_branch_pr_from_manifest` | `POST /api/vc/v1/branch-pr` |
| `arm_get_branch_pr_status` | `GET /api/vc/v1/branch-pr/{requestId}` |

`arm_create_branch_pr_from_manifest` starts an asynchronous request and returns a `requestId`. ARM creates a branch from `baseBranch`, retrieves the metadata listed in `packageManifest` from the target org, commits it to the new branch, updates the Jira story when `jiraKey` is sent, and creates a pull request. Poll `arm_get_branch_pr_status` for per-step progress, the branch, the commit, the Jira update, the pull request URL, and any error with partial results. If a step fails after ARM created the branch, ARM deletes that branch and reports it in the status response. To commit onto a branch that already exists in the repository, set `useExistingBranch` to `true` and send its `branchName`: the branch need not be registered in ARM (ARM registers it if needed), and it is never deleted, even on failure. Existing-branch commits and new-branch commits both appear in ARM Commit History. For DX (source format) repositories, send `sfdxFolderName` to choose the package directory when the repository has more than one. The create tool does not retry automatically.

```json
{
  "name": "arm_create_branch_pr_from_manifest",
  "arguments": {
    "packageManifest": "<?xml version=\"1.0\" encoding=\"UTF-8\"?><Package xmlns=\"http://soap.sforce.com/2006/04/metadata\"><types><members>*</members><name>ApexClass</name></types><version>66.0</version></Package>",
    "orgName": "Dev Sandbox",
    "repoName": "salesforce-repo",
    "baseBranch": "main",
    "jiraKey": "AR-12345"
  }
}
```

### Deployments v1

| Tool | ARM endpoint |
| --- | --- |
| `arm_list_deployments` | `GET /api/deployments/v1/list` |
| `arm_get_deployment` | `GET /api/deployments/v1/{label}` |
| `arm_get_deployment_components` | `GET /api/deployments/v1/{label}/components` |
| `arm_get_deployment_stories` | `GET /api/deployments/v1/{label}/stories` |
| `arm_get_deployment_promotion_log` | `GET /api/deployments/v1/{label}/logs/{iterationNumber}` |
| `arm_get_deployment_test_coverage` | `GET /api/deployments/v1/{label}/coverage/{iterationNumber}` |
| `arm_deploy_release_label` | `POST /api/deployments/v1/deploy` |

```json
{
  "name": "arm_list_deployments",
  "arguments": {
    "status": "Successful",
    "fromDate": "2026-07-01",
    "toDate": "2026-07-31",
    "destSfOrg": "production@example.com",
    "limit": 25
  }
}
```

`arm_deploy_release_label` deploys an existing release label's artifact to a registered destination org and returns 202 with status `INITIATED`, the deployment label and the iteration number. Follow progress with `arm_get_deployment`. Reusing a deployment label adds a new iteration. Unless `validateOnly` is `true`, the destination org is changed. The tool does not retry automatically. Optional fields: `validateOnly`, `testLevel` (`UseSalesforceDefaults`, `NoTestRun`, `RunSpecifiedTests`, `RunLocalTests`, `RunAllTestsInOrg`, `RunTestsBasedOnChanges`, `RunRelevantTests`), `selectedTests` (required with `RunSpecifiedTests`), `skipWarnings`, `takeBackup`, `ignoreMissingVisibilitySettings`, `removeLoginIpRanges`, `removeSystemAndUserPermissions`, `skipMembers`, `skipDestructiveChanges`, `ignoreInstalledComponents` and `note`. Errors use codes `ARM-DEP-API-001` to `ARM-DEP-API-017`.

```json
{
  "name": "arm_deploy_release_label",
  "arguments": {
    "releaseLabelName": "Release 26.3",
    "destinationOrgName": "UAT",
    "deploymentLabel": "Release 26.3 to UAT",
    "validateOnly": true,
    "testLevel": "RunLocalTests"
  }
}
```

### SIEM Audit Logs

| Tool | Audit endpoint |
| --- | --- |
| `arm_audit_get_logs` | `GET /logs/audit_logs` |
| `arm_audit_download_logs` | `GET /logs/audit_logs/download` |
| `arm_audit_list_event_types` | Local reference, no API call |

Audit downloads enforce a configurable byte limit, write files with owner-only permissions, and return an MCP `resource_link` to the local ZIP. Download ranges cannot exceed 90 days.

### Optional Generic Tool

`arm_call_api` supports additional same-origin `/api/` endpoints. It is hidden and blocked by default because it expands the server's action surface. Set `ARM_ENABLE_GENERIC_TOOL=true` only when the MCP client needs unmodeled endpoints.

## Resources

- `arm://docs/overview`
- `arm://docs/cijobs-v1`
- `arm://docs/ncino-cijobs-v1`
- `arm://docs/deployments-v1`
- `arm://docs/auth`
- `arm://docs/audit-logs`

## Prompts

- `arm_quick_deploy_guide`
- `arm_rollback_guide`
- `arm_trigger_build_guide`
- `arm_poll_status_guide`
- `arm_deployment_report_guide`
- `arm_ncino_build_and_monitor_guide`
- `arm_ncino_build_report_guide`
- `arm_audit_logs_guide`

## Docker

```bash
docker build -t arm-mcp-server .
docker run -i --rm \
  -e ARM_BASE_URL \
  -e ARM_API_TOKEN \
  arm-mcp-server
```

For Docker Compose:

```bash
cp .env.example .env
docker compose run --rm arm-mcp-server
```

## Development

```bash
npm ci
npm run typecheck
npm test
npm audit
npm pack --dry-run
```

Contract tests launch the compiled MCP server over stdio and verify tool discovery, resources, prompts, authentication headers, HTTP methods, paths, payloads, error signaling, and security controls against a local mock server.

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution requirements, [SECURITY.md](SECURITY.md) for private vulnerability reporting, and [SUPPORT.md](SUPPORT.md) for support channels.

## API Sources

- [AutoRABIT ARM Developer API references](https://knowledgebase.autorabit.com/product-guides/arm/introduction-to-arm-developer-apis/api-references)
- [AutoRABIT CI Jobs Postman documentation](https://documenter.getpostman.com/view/7212585/UVkvHBtD)
- [AutoRABIT nCino API references](https://knowledgebase.autorabit.com/product-guides/arm/arm-features/ncino/developer-apis/api-references)
- [AutoRABIT nCino Postman documentation](https://documenter.getpostman.com/view/35959276/2sA3QwdAaS)
- [AutoRABIT Deployment Postman documentation](https://documenter.getpostman.com/view/46841090/2sBY4HSNpN)

## License

[MIT](LICENSE)
