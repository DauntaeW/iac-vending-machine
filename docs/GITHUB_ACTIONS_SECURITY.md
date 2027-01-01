# GitHub Actions Security Baseline

## Purpose

Define the security requirements for GitHub Actions workflows in the IaC Vending Machine repository.

GitHub Actions is part of the platform's trusted execution boundary. Workflows must follow least-privilege principles and prevent untrusted contributions from obtaining privileged AWS access.

## 1. Workflow permissions

- Every workflow must declare explicit top-level permissions.
- Default workflow permissions must be empty (`permissions: {}`).
- Jobs must explicitly request only the permissions they require.
- `id-token: write` is restricted to jobs that require AWS OIDC federation.
- Repository write permissions must not be granted unless explicitly justified.

## 2. AWS authentication

- Static AWS access keys and long-lived credentials are prohibited.
- AWS authentication must use GitHub OIDC and temporary STS credentials.
- AWS role assumption must use the intended GitHub Environment.
- IAM trust policies must restrict the expected repository and environment claims.
- AWS deployment permissions must be isolated from validation and governance jobs.

## 3. Pull request security

- Untrusted pull-request code must never execute in a job with AWS write credentials.
- Pull-request validation workflows must not receive OIDC permissions.
- The `pull_request_target` event must not be used to check out or execute untrusted pull-request code.
- Request YAML must be treated as untrusted input.
- Secrets must not be exposed to untrusted pull-request workflows.

## 4. Third-party actions and dependencies

- Third-party GitHub Actions must be pinned to full immutable commit SHAs.
- Version comments should identify the corresponding release.
- Action upgrades require explicit review.
- Dependencies and downloaded tools must use controlled versions.
- Avoid unnecessary third-party actions.

## 5. Execution controls

- Workflows must use explicit job timeouts.
- Shell scripts must use strict error handling where appropriate.
- Jobs must fail when required security checks or authentication operations fail.
- Deployment jobs must depend on successful validation and governance.
- Production deployments must use the protected GitHub Environment.

## 6. Checkout security

When repository checkout is required:

- Pin `actions/checkout` to a full commit SHA.
- Use `persist-credentials: false` unless authenticated Git operations are explicitly required.
- Do not execute untrusted repository content in privileged jobs.

## 7. Governance and deployment separation

The platform must maintain separate responsibilities:

- Validation: parse and validate developer requests.
- Governance: evaluate security and financial policies.
- Deployment: authenticate to AWS and provision approved infrastructure.
- Operations: detect drift and manage teardown.

Validation and governance jobs must not receive AWS write credentials.

## 8. Review requirements

New or modified workflows must be reviewed for:

- Least-privilege permissions.
- OIDC exposure.
- Untrusted input execution.
- Third-party action pinning.
- Secret exposure.
- Environment protection.
- Failure handling.

Any exception must be documented and justified.

## Enforcement

This document establishes the repository's workflow security standard. Automated checks and workflow-specific tests will be added as the platform implementation progresses.
