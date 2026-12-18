# SonarQube Scanner GitHub Action

This repository provides a reusable GitHub Action for running SonarQube scans in GitHub Workflows.
It wraps the official [SonarQube Scanner Action](https://github.com/SonarSource/sonarqube-scan-action) to standardize
details such as providing the branch name to SonarQube and checking if the pull request is made from a fork or by
Dependabot.

## Installation

### Requirements

- The repository must be checked out in a previous step, for example with `actions/checkout`.
- A SonarQube token, stored as a secret (for example `SONAR_TOKEN`) in your repository's configuration. See
  [Using secrets in GitHub Actions](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets).

### Install

No installation is needed. Reference the action in a workflow step:

```yml
uses: minvws/action-sonarqube@v1
```

## Configuration

The action has the following inputs:

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `sonar-token` | Yes | | The SonarQube token. |
| `project-base-dir` | No | `.` | Set the `sonar.projectBaseDir` analysis property. |
| `allow-run-on-fork` | No | `false` | Allow SonarQube scan to run on pull requests from forks. |
| `allow-run-on-dependabot` | No | `false` | Allow SonarQube scan to run on pull requests created by Dependabot. |

When the workflow does not run for a pull request, the action passes the branch name to the scanner with
`-Dsonar.branch.name`. Scans for pull requests from forks or by Dependabot are skipped unless they are explicitly
allowed with the inputs above.

## Usage

To use the action, add it to a workflow in your repository:

```yml
name: Run SonarQube scanner

on:
  workflow_dispatch:
  pull_request:
  push:
    branches:
      - main

jobs:
  sonarqube-scanner:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Run SonarQube scan
        uses: minvws/action-sonarqube@v1
        with:
          sonar-token: ${{ secrets.SONAR_TOKEN }}
```

Make sure to add the `SONAR_TOKEN` secret to your repository's configuration.

In this basic example, the workflow is executed automatically on push to the `main` branch and on any pull request.
And thanks to the `workflow_dispatch` trigger it can also be executed manually from the repository's Actions tab.

## Contributing

If you encounter any issues or have suggestions for improvements, please open an issue or submit a pull
request on the [GitHub repository](https://github.com/minvws/action-sonarqube). For non-trivial changes, we recommend
opening an issue first so we can discuss your planned changes. This increases the chance that your pull
request will be accepted.

Git commits must be signed. Please check the
[Signing commits documentation on GitHub](https://docs.github.com/en/github/authenticating-to-github/signing-commits).

## License

This repository is released under the EUPL-1.2 license. See [LICENSE](./LICENSE) for details.

This repository follows the [REUSE Specification](https://reuse.software/spec-3.3/).
See [REUSE.toml](./REUSE.toml) for details.

## Part of iCore

This package is part of the iCore project.
