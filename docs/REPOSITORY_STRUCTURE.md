# Repository Structure and Directory Responsibilities

## 1. Purpose

This document defines the organizational structure, directory responsibilities, and file-placement conventions for the IaC Vending Machine repository.

The objective is to maintain clear separation between:

- Developer-submitted infrastructure requests.
- Request-processing application code.
- Reusable Terraform infrastructure modules.
- Environment-specific Terraform configurations.
- Infrastructure catalog definitions.
- CI/CD orchestration.
- Security and identity configuration.
- Automated testing.
- Technical and operational documentation.

The repository structure supports the platform's security boundaries and lifecycle while allowing individual components to evolve without unnecessary coupling.

This document governs repository organization. It does not replace the platform architecture, threat model, or implementation plan.

## 2. Repository Overview

```text
iac-vending-machine/
│
├── .github/
│   ├── workflows/
│   ├── ISSUE_TEMPLATE/
│   └── PULL_REQUEST_TEMPLATE.md
│
├── iam/
│
├── requests/
│   ├── dev/
│   ├── staging/
│   └── prod/
│
├── modules/
│   ├── networking/
│   ├── ecs/
│   └── storage/
│
├── environments/
│   ├── dev/
│   ├── staging/
│   └── prod/
│
├── scripts/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
│
├── docs/
│
├── terraform/
│   └── catalog/
│
├── .gitignore
├── .pre-commit-config.yaml
├── .terraform-version
├── .python-version
├── pyproject.toml
├── Architecture.md
├── PLAN.md
├── THREAT_MODEL.md
├── decisions.md
├── PLATFORM_README.md
├── CONTRIBUTING.md
├── SECURITY.md
└── README.md
```

The structure represents the intended repository organization. Some directories and configuration files will remain empty or absent until their corresponding implementation phases.

## 3. Directory Responsibilities

### 3.1 `.github/`

**Purpose:** GitHub-specific automation, repository templates, and CI/CD configuration.

#### `workflows/`

Contains GitHub Actions workflow definitions.

Responsibilities include:

- YAML request validation.
- Terraform formatting, validation, and planning.
- Security policy evaluation.
- Infrastructure cost estimation and financial policy evaluation.
- Controlled Terraform deployment and destruction.
- AWS OIDC authentication.
- Scheduled drift detection.
- Automated testing and repository quality checks.

Security requirements:

- Workflows must use explicit, minimal GitHub token permissions.
- AWS credentials must be obtained through OIDC.
- Untrusted pull-request code must not receive privileged deployment credentials.
- Security and financial governance checks must be mandatory.
- Deployment jobs must depend on successful governance checks.
- Third-party actions must be pinned to immutable commit SHAs where practical.

Existing IAM and OIDC diagnostic workflows are retained in this directory.

#### `ISSUE_TEMPLATE/`

Contains standardized GitHub issue templates for reporting defects, proposing enhancements, and documenting platform issues.

#### `PULL_REQUEST_TEMPLATE.md`

Defines the information contributors must provide when submitting changes.

Expected information includes:

- Change summary.
- Affected components.
- Testing evidence.
- Security implications.
- Cost implications.
- Documentation updates.

### 3.2 `iam/`

**Purpose:** Repository-managed AWS identity and authorization policy definitions.

Contains IAM configuration artifacts such as:

- OIDC trust policies.
- Environment-specific role trust policies.
- IAM identity policies.
- IAM permissions boundaries.

Responsibilities:

- Define the intended authorization model.
- Maintain environment-specific IAM separation.
- Support least-privilege deployment identities.
- Provide reviewable and version-controlled IAM configuration.

Security requirements:

- IAM policies must not grant permissions beyond their intended environment.
- Permission boundaries must constrain the maximum permissions available to deployment roles.
- Resource tags must not be treated as the sole environment-isolation mechanism.
- Trust policies must restrict federation to the intended GitHub repository and deployment context.

This directory contains policy definitions, not runtime credentials or AWS secrets.

### 3.3 `requests/`

**Purpose:** Developer-facing infrastructure request definitions.

Developers submit YAML files describing the infrastructure they want provisioned.

Environment-specific organization:

- `dev/` — Development infrastructure requests.
- `staging/` — Staging infrastructure requests.
- `prod/` — Production infrastructure requests.

Responsibilities:

- Store declarative infrastructure requests.
- Provide a controlled interface for infrastructure consumption.
- Support request creation, modification, and teardown workflows.

Requests describe desired infrastructure. They do not define their own AWS permissions, Terraform execution commands, or arbitrary infrastructure resources.

Request validation must enforce:

- Supported fields.
- Required fields.
- Valid application names.
- Approved environments.
- Approved instance sizes.
- Supported lifecycle operations.

Unknown fields and unsupported values must be rejected.

Developer requests are untrusted input until successfully validated.

### 3.4 `modules/`

**Purpose:** Reusable Terraform infrastructure modules.

Modules encapsulate approved infrastructure patterns and expose controlled input variables and outputs.

#### `networking/`

Contains reusable networking infrastructure components.

Expected responsibilities:

- VPC configuration.
- Subnet configuration.
- Routing.
- Internet and NAT connectivity where required.
- Network security configuration.

#### `ecs/`

Contains reusable Amazon ECS infrastructure components.

Expected responsibilities:

- ECS cluster and service configuration.
- AWS Fargate task definitions.
- Task execution and task IAM roles.
- Service networking.
- Approved compute profiles.

#### `storage/`

Contains reusable storage infrastructure components.

Expected responsibilities:

- S3 bucket configuration.
- Encryption.
- Public-access restrictions.
- Versioning where required.
- Lifecycle configuration where appropriate.

Module design requirements:

- Modules must expose documented inputs and outputs.
- Inputs must include appropriate Terraform validation.
- Resource naming and tagging must follow platform conventions.
- Security defaults must be enforced within the modules.
- Modules must not contain environment-specific deployment credentials.
- Modules must not independently manage remote state.

Modules provide reusable infrastructure building blocks. They do not decide which developer request is authorized to use them.

### 3.5 `environments/`

**Purpose:** Environment-specific Terraform root configurations and state boundaries.

Each environment has its own directory:

- `dev/`
- `staging/`
- `prod/`

Each environment acts as an independently initialized Terraform root configuration and references approved reusable modules.

Responsibilities:

- Define environment-specific Terraform inputs.
- Configure the environment's remote state backend.
- Reference approved infrastructure modules.
- Maintain environment-specific resource configuration.
- Establish separate Terraform state boundaries.

State-management requirements:

- Each environment must have separate state.
- State must use the approved S3 remote backend.
- DynamoDB locking must be configured as defined by the platform's backend design.
- Environment-specific deployment identities must be used.
- Terraform operations must target the correct environment and request.

Terraform workspaces are not the intended environment-isolation mechanism.

The directory-based approach provides an explicit separation of Terraform execution contexts and state boundaries.

### 3.6 `scripts/`

**Purpose:** Platform application logic and automation utilities.

Contains Python scripts and supporting utilities responsible for processing developer requests and coordinating platform operations.

Expected responsibilities include:

- YAML parsing.
- Request schema validation.
- Business-rule validation.
- Terraform variable generation.
- Request lifecycle handling.
- Validation and governance result processing.
- Supporting teardown and operational workflows.

Design requirements:

- Scripts must reject malformed or unsupported requests.
- User-controlled input must not be executed as code.
- Errors must be explicit and distinguishable.
- Scripts must return predictable exit codes.
- Sensitive information must not be exposed in logs.
- Business logic should remain testable independently of GitHub Actions.

GitHub Actions should orchestrate platform operations rather than contain large amounts of duplicated application logic.

### 3.7 `tests/`

**Purpose:** Automated verification of platform behavior.

#### `unit/`

Contains isolated tests for individual components.

Examples:

- YAML parsing.
- Request schema validation.
- Instance-size validation.
- Environment validation.
- Terraform variable generation.
- Error handling.

Unit tests should not require AWS resources.

#### `integration/`

Contains tests validating interactions between multiple platform components.

Examples:

- Request processing and Terraform input generation.
- Terraform configuration validation.
- Governance integration.
- Environment-specific execution behavior.
- AWS identity and authorization integration.

AWS integration tests must be explicitly controlled because they can create billable resources.

Where AWS resources are provisioned, tests must include cleanup and verification that resources have been removed.

#### `fixtures/`

Contains controlled test inputs and expected outputs.

Examples:

- Valid YAML requests.
- Invalid YAML requests.
- Unsupported instance sizes.
- Missing required fields.
- Malicious or unexpected input.
- Representative Terraform plan data.
- Expected governance evaluation results.

Fixtures must not contain real credentials, secrets, or sensitive production data.

### 3.8 `docs/`

**Purpose:** Supporting technical documentation and engineering guidance.

Contains documentation that explains repository conventions, implementation details, integration procedures, and operational processes.

Examples:

- `REPOSITORY_STRUCTURE.md`
- Component implementation guides.
- Integration documentation.
- Testing procedures.
- Troubleshooting references.
- Engineering conventions.

The principal architecture and governance documents remain at the repository root to provide immediate visibility.

### 3.9 `terraform/catalog/`

**Purpose:** Approved infrastructure catalog composition.

The catalog represents the infrastructure products developers are allowed to request.

It provides the controlled composition layer between developer requests and reusable Terraform modules.

Responsibilities:

- Define approved infrastructure compositions.
- Reference reusable modules from `modules/`.
- Establish supported infrastructure configurations.
- Prevent arbitrary infrastructure definitions from becoming developer-accessible products.
- Provide a controlled interface between request processing and Terraform execution.

The catalog must not duplicate the implementation of reusable modules.

The distinction is:

- `modules/` defines how infrastructure components are implemented.
- `terraform/catalog/` defines which approved combinations of those components the platform exposes.

### 3.10 Root-level configuration and documentation

| File | Responsibility |
|---|---|
| `.gitignore` | Excludes generated, sensitive, and unnecessary local files. |
| `.pre-commit-config.yaml` | Defines automated pre-commit quality checks. |
| `.terraform-version` | Establishes the Terraform version convention. |
| `.python-version` | Establishes the Python version convention. |
| `pyproject.toml` | Central Python project, tooling, and test configuration. |
| `README.md` | Repository overview, project purpose, and navigation. |
| `Architecture.md` | Platform architecture and component interactions. |
| `PLAN.md` | Implementation phases and acceptance criteria. |
| `THREAT_MODEL.md` | Threats, trust boundaries, and security mitigations. |
| `decisions.md` | Living architectural decision register. |
| `PLATFORM_README.md` | Developer-facing guide to requesting and managing infrastructure. |
| `CONTRIBUTING.md` | Contribution and development procedures. |
| `SECURITY.md` | Security reporting and security-related project guidance. |

## 4. Architectural and Security Boundaries

Repository organization must reinforce the platform's trust boundaries.

### 4.1 Untrusted developer input

`requests/` contains developer-controlled input.

Request files must never be treated as trusted executable configuration.

The request-processing layer must validate input before generating Terraform variables or initiating downstream operations.

### 4.2 Platform-controlled implementation

The following directories contain platform-managed implementation:

- `.github/workflows/`
- `iam/`
- `modules/`
- `scripts/`
- `terraform/catalog/`
- `environments/`

Changes to these areas can affect infrastructure security, authorization, or deployment behavior and therefore require appropriate review.

### 4.3 Privileged deployment execution

Only authorized deployment workflows may obtain AWS credentials through OIDC.

A request file must never determine:

- Which AWS IAM role is assumed.
- Which permissions are granted.
- Which Terraform state is targeted without independent validation.
- Whether security or financial governance can be skipped.

The platform determines those controls.

### 4.4 Sensitive artifacts

Terraform state, saved plans, credentials, and other sensitive execution artifacts must not be committed to the repository.

They must be protected through appropriate access controls, encryption, and artifact-handling procedures.

## 5. File Placement Conventions

The following conventions apply to future development:

1. Keep reusable infrastructure implementations inside `modules/`.
2. Keep environment-specific Terraform root configurations inside `environments/`.
3. Keep developer-submitted YAML inside the appropriate `requests/` environment directory.
4. Keep request-processing and platform application logic inside `scripts/`.
5. Keep automated tests inside `tests/`, organized by test type.
6. Keep test data and fixtures separate from production configuration.
7. Keep GitHub Actions automation inside `.github/workflows/`.
8. Keep AWS IAM policy definitions inside `iam/`.
9. Keep approved infrastructure compositions inside `terraform/catalog/`.
10. Keep supporting technical documentation inside `docs/`.
11. Avoid duplicating logic across workflows, scripts, and Terraform modules.
12. Do not commit generated Terraform files, state files, credentials, or local execution artifacts.

## 6. Relationship to the Platform Lifecycle

The repository structure supports the following lifecycle:

| Platform operation | Primary repository location |
|---|---|
| Developer submits infrastructure request | `requests/` |
| Request validation and processing | `scripts/` |
| Approved infrastructure selection | `terraform/catalog/` |
| Infrastructure implementation | `modules/` |
| Environment-specific Terraform execution | `environments/` |
| AWS identity and authorization | `iam/` |
| CI/CD orchestration | `.github/workflows/` |
| Automated verification | `tests/` |
| Technical documentation | `docs/` and root-level Markdown files |

This separation keeps developer-facing configuration independent of privileged infrastructure implementation.

## 7. Evolution and Maintenance

The repository structure is expected to evolve as the platform gains functionality.

However, structural changes must preserve:

- Clear ownership of application logic.
- Reusable Terraform module boundaries.
- Environment-specific state isolation.
- Separation between untrusted requests and trusted platform code.
- Independent security and financial governance.
- Traceability between infrastructure requests and deployment operations.

New directories should be introduced only when they represent a meaningful responsibility or separation boundary.

Changes to this document should accompany significant repository restructuring.

## 8. Document Ownership

**Document:** `docs/REPOSITORY_STRUCTURE.md`

**Project:** IaC Vending Machine

**Status:** Initial repository foundation

**Related documentation:**

- `Architecture.md`
- `THREAT_MODEL.md`
- `PLAN.md`
- `decisions.md`
- `CONTRIBUTING.md`
- `SECURITY.md`

This document is maintained alongside the repository and must remain consistent with the implemented architecture.
