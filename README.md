# PrizePilot Demo Target

This public repository is an intentionally incomplete test fixture for demonstrating
PrizePilot AI's approval-gated remediation workflow.

It is not presented as a production application or a naturally occurring incomplete
project. Its README deliberately starts with an introduction only so PrizePilot can detect
missing reproducible spin-up instructions, propose a fix, wait for approval, and revalidate
the resulting draft PR branch.

## Requirements

- Git 2.40 or newer
- Read access to this public repository
- PrizePilot AI only when reproducing the compliance scan

## Local Setup

```bash
git clone https://github.com/lsh2546/prizepilot-demo-target.git
cd prizepilot-demo-target
git checkout prizepilot/add-readme-spin-up-instructions
```

This repository is a documentation-only test fixture, so no application dependencies need
to be installed.

## Environment Variables

No environment variables, API keys, or secrets are required by this test fixture. PrizePilot
credentials belong to the PrizePilot service and must never be committed here.

## Run Tests

Verify that the five reproducibility headings are present:

```bash
git grep -E "^## (Requirements|Local Setup|Environment Variables|Run Tests|Cloud Deployment)$" README.md
```

PrizePilot's repository inspector provides the authoritative Evidence Graph revalidation.

## Cloud Deployment

This test fixture is not deployed and does not impersonate a production application.
Google Cloud deployment proof belongs to the PrizePilot AI service that performs the scan,
not to this transparent target repository.
