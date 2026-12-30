# GitHub Actions runner test

[![Hosted runner diagnostics](https://github.com/jrlin1001/github-actions-test/actions/workflows/diagnostics.yml/badge.svg)](https://github.com/jrlin1001/github-actions-test/actions/workflows/diagnostics.yml)

Two independent jobs request standard GitHub-hosted runners. Each checks its operating system and writes the UTC time, architecture and OS version to the run summary.

| Job | Runner | Shell |
| --- | --- | --- |
| Linux | `ubuntu-latest` | Bash |
| Windows | `windows-latest` | PowerShell |

## Run the test

Open [Hosted runner diagnostics](https://github.com/jrlin1001/github-actions-test/actions/workflows/diagnostics.yml), select **Run workflow**, and choose **main**. A push to main that changes the workflow file also runs both jobs.

## Read the result

- **Queued with no runner or steps** means the test has not started. Compare the wait against another repository at the same time.
- **One job starts** means that platform can accept work. Check the other job separately.
- **Both pass** confirms that both platforms ran shell commands for this repository at the times shown.
- **A step fails** means a runner picked up the job. Open that step for the error.

The three-minute timeout covers job execution. Queue time is separate. A queued job alone cannot identify the cause.

The workflow uses no checkout, external actions, secrets, packages, artifacts or deployments. It requests no token permissions and makes no changes to other repositories.
