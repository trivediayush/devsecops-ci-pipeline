# DevSecOps CI Pipeline

A Python-focused continuous integration pipeline using GitHub Actions, with automated testing and security-oriented checks integrated into the development workflow.

## Overview

The repository demonstrates how code quality, secret detection, dependency vulnerability checks, and unit tests can be incorporated into CI rather than being left until release time.

## Technology stack

| Area | Tool |
|---|---|
| CI orchestration | GitHub Actions |
| Application language | Python |
| Unit testing | Pytest |
| Static analysis / code quality | SonarCloud |
| Secret scanning | Gitleaks |
| Dependency vulnerability scanning | Snyk |

## Pipeline stages

The documented workflow covers:

1. Check out the repository.
2. Set up the Python environment and install dependencies.
3. Run unit tests with Pytest.
4. Run the SonarCloud analysis.
5. Scan for exposed secrets with Gitleaks.
6. Check dependencies with Snyk.

## Run checks locally

Install the project dependencies, then run the tests:

```bash
pip install -r requirements.txt
pytest tests/
```

Optional security checks documented by the project:

```bash
gitleaks detect --source . --config .gitleaks.toml
snyk test
```

These commands may require the corresponding tools and credentials to be installed and configured.

## Visual evidence

The repository includes pipeline and output images under the `images/` directory. See those assets for the visual representation of the workflow.

## What this project demonstrates

- Integrating automated tests into CI.
- Adding code-quality checks to pull-request or build workflows.
- Detecting accidentally committed secrets.
- Checking dependencies for known vulnerabilities.
- Treating security checks as part of the delivery pipeline.

> Tool presence in a workflow is not, by itself, a guarantee that an application is secure. Review current scan results, tool configuration, and CI run history when evaluating the pipeline.
