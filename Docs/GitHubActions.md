# GitHub Actions

GitHub Actions automates tasks in a repository, such as building and testing code, publishing packages, or responding to repository events. Automation is defined in YAML workflow files stored in `.github/workflows/`.

## Core concepts

- **Workflow**: An automated process described by a YAML file.
- **Event**: What starts a workflow, such as a push, pull request, release, or manual dispatch.
- **Job**: A group of steps that runs on a runner. Jobs run in parallel by default; use `needs` when one job must wait for another.
- **Runner**: The machine that executes a job, for example `ubuntu-latest` or a self-hosted runner.
- **Step**: A shell command or reusable action run within a job. Marketplace actions are referenced with `uses`; commands are written with `run`.

## Add a workflow

1. Create a file under `.github/workflows/`, for example `.github/workflows/ci.yml`.
2. Define when it runs, the runner, and the steps.
3. Commit and push the file. Open **Actions** in the repository on GitHub to see runs, logs, and results.

This .NET example runs for pushes and pull requests targeting `main`. Replace `YOUR_SOLUTION.sln` with the path to your solution file, or adjust the commands for your project:

```yaml
name: .NET CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository
        uses: actions/checkout@v4

      - name: Set up .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: 10.0.x

      - name: Restore dependencies
        run: dotnet restore YOUR_SOLUTION.sln

      - name: Build
        run: dotnet build YOUR_SOLUTION.sln --no-restore

      - name: Test
        run: dotnet test YOUR_SOLUTION.sln --no-build
```

`on` lists the events and branches that trigger the workflow. `permissions` grants only read access to repository contents for this build. The job runs on an Ubuntu-hosted runner; its steps check out the source, install the .NET SDK, then restore, build, and test. Match the SDK version and commands to your project.

## Common triggers

- `push`: Run after commits are pushed to selected branches or tags.
- `pull_request`: Run when a pull request is opened or updated; commonly used for build and test checks.
- `release`: Run when a release event occurs, for example when it is published. Choose the event type carefully if the workflow should only run for published releases.
- `workflow_dispatch`: Allow an authorized user to start a workflow manually from GitHub.

See GitHub's workflow syntax documentation for available events, filters, and configuration options.

## Secrets and permissions

- Store credentials in repository or organization **Actions secrets** (or environment secrets), then reference them as `${{ secrets.SECRET_NAME }}`. Never commit tokens or passwords into workflow files, source code, or logs.
- Give `GITHUB_TOKEN` only the permissions the workflow needs. Start with restrictive permissions, such as `contents: read`, and add narrowly scoped write permissions only for jobs that require them.
- Do not expose secrets to code from untrusted pull requests. Review third-party actions before using them, keep their versions current, and consider pinning actions to a verified commit SHA when stronger supply-chain control is required.

## View and troubleshoot runs

Open the repository's **Actions** tab, choose a workflow, then select a run and job to inspect its step-by-step logs. Confirm that the trigger and branch filters match the event you expected. For failed runs, check the first failing step, verify runner and SDK versions, and ensure the workflow's paths and required secrets are configured correctly.
