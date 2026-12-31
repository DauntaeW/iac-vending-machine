# IaC Vending Machine — Engineering Plan

**Document status:** Phase 0 baseline and implementation roadmap  
**Version:** 1.0  
**Last updated:** 2026-12-31  
**Purpose:** Define implementation phases, dependencies, measurable acceptance criteria, and evidence required for completion.

---

## 1. Project objective

Build a self-service infrastructure vending platform where a developer submits a YAML request through a GitHub PR and receives a validated, policy-governed, cost-governed, approved, and auditable AWS infrastructure deployment without writing Terraform or using the AWS console.

The primary product is the vending machine and its lifecycle controls. The infrastructure catalog is the product it dispenses.

## 2. Delivery principles

- Work sequentially: design, implement, test, inspect evidence, fix, then close each phase.
- Do not claim a phase is complete without test output and reviewable evidence.
- LocalStack is the primary local development/regression environment where supported.
- Real AWS is required for claims about OIDC, IAM, permission boundaries, actual pricing, and cloud-specific behavior.
- AWS provisioning tests are opt-in and must be torn down and checked.
- Security and cost gates are independent and mandatory.
- The same immutable plan must be evaluated and applied.
- Production approval is required and tied to the exact revision and plan.
- Existing Policy Engine and Cost Gate logic must be reused, not duplicated.
- Governance engine versions are pinned and upgraded explicitly.
- Every material decision is recorded in `decisions.md`.

## 3. Phase overview

| Phase | Name | Primary output | Dependencies |
|---:|---|---|---|
| 0 | Architecture and design | Architecture, threat model, plan, decision log | Project scope |
| 1 | Repository foundation | Controlled, testable repository baseline | Phase 0 |
| 2 | YAML request system | Request parser, schema, validation, Terraform input generation | Phase 1 |
| 3 | Terraform infrastructure modules | Versioned VPC, ECS Fargate, S3 catalog modules | Phase 2 |
| 4 | State and environment isolation | S3 backend, DynamoDB locking, separate environment state | Phase 3 |
| 5 | AWS identity and authorization | OIDC, environment roles, permission boundaries, isolation tests | Phase 1, Phase 4 design |
| 6 | Policy-as-Code integration | Policy Engine plan evaluation and actionable feedback | Phase 3, Phase 1 |
| 7 | Cost governance integration | Infracost estimate, Cost Gate evaluation, PR feedback | Phase 3, Phase 1 |
| 8 | GitHub Actions orchestration | Complete PR and deployment workflow | Phases 2–7 |
| 9 | AWS provisioning | Controlled real AWS deployment and verification | Phases 4, 5, 8 |
| 10 | Drift detection | Nightly drift checks and notifications | Phases 4, 5, 9 |
| 11 | Teardown and offboarding | Authorized destroy and absence verification | Phases 4, 5, 8, 9 |
| 12 | Testing and adversarial validation | Reproducible end-to-end evidence | Phases 2–11 |
| 13 | Documentation and final release | Portfolio-ready documentation and release | All prior phases |

Phase 0 is the design baseline. Phase 1 begins only after the Phase 0 documents and repository structure are reviewed.

## 4. Phase 0 — Architecture and design

**Status:** Design work completed; document review/acceptance is the closure activity.

| Step | Scope | Completion evidence |
|---|---|---|
| 0.1 | System architecture and component boundaries | Five-layer model, component ownership, logical flow |
| 0.2 | Request lifecycle and trust boundaries | Lifecycle states, trust zones, boundary controls, approval/plan integrity rules |
| 0.3 | Security requirements and threat model | Assets, actors, attack surfaces, STRIDE, THREAT-001–010, SEC-001–015, residual risks |
| 0.4 | Policy Engine and Cost Gate integration contracts | Pinning, input/output contracts, execution model, failure semantics |
| 0.5 | Cost and resource constraints | Service catalog, Fargate profiles, LocalStack/AWS strategy, account limitations |
| 0.6 | Measurable acceptance criteria | Requirements and test evidence defined |

**Phase 0 exit criteria**
- `Architecture.md`, `THREAT_MODEL.md`, `PLAN.md`, and `decisions.md` exist and agree.
- Settled decisions are recorded with status and rationale.
- Open design items are explicitly identified rather than silently assumed.
- No implementation claim is made solely from design documentation.

## 5. Phase 1 — Repository foundation

**Work**
- Inspect existing repository structure before creating directories/files.
- Establish a clear source, module, script, test, workflow, request, and documentation layout.
- Configure branch protection and required PR checks where available.
- Establish Python/Terraform formatting, linting, testing, and version conventions.
- Establish GitHub Actions permission defaults and workflow security baseline.
- Add repository contribution and security guidance.

**Acceptance**
- [ ] Repository structure is documented and has no unnecessary duplicate directories/files.
- [ ] Default branch protection/PR requirements are configured where account/repository settings permit.
- [ ] Automated baseline checks run on PRs.
- [ ] Workflow permissions are least-privilege by default.
- [ ] No AWS static credentials are stored in repository or GitHub secrets.
- [ ] Tool and dependency versions are explicit.
- [ ] A clean checkout can run the documented local checks.

**Evidence:** repository tree, branch protection/settings evidence, workflow runs, test/lint output, dependency/version files.

## 6. Phase 2 — YAML request system

**Work**
- Define one canonical YAML schema.
- Parse YAML safely.
- Validate required fields and types.
- Validate application name, environment, instance profile, tags, and request identity.
- Reject unknown fields, malformed YAML, duplicate request identity, unsupported values, and path traversal/malicious input.
- Generate `terraform.tfvars` only from validated normalized data.
- Ensure user input cannot select AWS roles, permissions, or arbitrary Terraform code.

**Acceptance**
- [ ] Valid request parses and normalizes successfully.
- [ ] Missing required fields are rejected.
- [ ] Invalid YAML is rejected.
- [ ] Unknown fields are rejected.
- [ ] Invalid app name/environment/profile is rejected.
- [ ] Unsupported service/configuration is rejected.
- [ ] Duplicate request identity is rejected or handled by an explicitly documented update model.
- [ ] Missing required tags are rejected before Terraform plan.
- [ ] Path traversal and malicious input tests are rejected safely.
- [ ] Invalid request never reaches Terraform plan.
- [ ] Valid request produces deterministic Terraform inputs.
- [ ] Request input cannot specify AWS role or arbitrary IAM permissions.

**Evidence:** valid/invalid fixtures, unit tests, CLI/workflow output showing invalid request stops before plan, generated tfvars for valid input (with sensitive values excluded).

## 7. Phase 3 — Terraform infrastructure modules

**Work**
- Implement reusable, versioned modules for VPC, ECS Fargate, and S3.
- Map approved request profiles to fixed task CPU/memory.
- Add input validation and required tags.
- Keep the catalog small and prohibit unsupported resources/configurations.
- Evaluate network design and NAT cost before finalizing module topology.
- Make module outputs and dependencies explicit.

**Acceptance**
- [ ] Approved VPC pattern plans successfully.
- [ ] Approved ECS Fargate pattern plans successfully.
- [ ] Approved S3 pattern plans successfully.
- [ ] Unsupported resource types/configurations cannot be requested.
- [ ] Arbitrary CPU/memory values are rejected; profiles map to the agreed defaults.
- [ ] Required tags are applied consistently.
- [ ] Module inputs are validated.
- [ ] Module versions are explicit.
- [ ] Terraform formatting and validation pass.
- [ ] Module tests cover invalid inputs and expected resource configuration.

**Evidence:** module source, `terraform fmt -check`, `terraform validate`, automated tests, representative plan output.

## 8. Phase 4 — Terraform state and environment isolation

**Work**
- Configure S3 remote state.
- Configure DynamoDB state locking.
- Use one state per environment and directory-based separation, not workspaces.
- Define request-to-state mapping.
- Protect backend resources from application teardown.
- Restrict backend access and encrypt state.

**Acceptance**
- [ ] Backend stores state in S3.
- [ ] State encryption is enabled and verified.
- [ ] Backend access is restricted to authorized identities.
- [ ] DynamoDB locking prevents concurrent operations against the same state.
- [ ] Dev, staging, and prod state locations/keys are distinct.
- [ ] Request-to-state mapping is deterministic.
- [ ] One environment cannot read/write another environment's state.
- [ ] Application teardown cannot destroy backend infrastructure.
- [ ] State is not printed in logs or public PR comments.

**Evidence:** backend configuration, state object metadata/configuration, lock contention test, cross-environment access-denial output, state mapping tests.

## 9. Phase 5 — AWS identity and authorization

**Work**
- Configure GitHub OIDC.
- Use environment-specific Dev/Prod roles.
- Restrict trust to exact repository and GitHub Environment claims.
- Apply least-privilege identity policies and permission boundaries.
- Constrain environment-tag actions and prevent tag-based privilege escalation.
- Test allowed and denied actions.
- Do not depend on Organizations/SCP changes unavailable in the account.

**Acceptance**
- [ ] GitHub Actions obtains AWS credentials through OIDC.
- [ ] No static AWS credentials are used.
- [ ] Only intended repository/environment can assume each role.
- [ ] Dev and Prod roles are distinct.
- [ ] Permission boundaries are attached and verified.
- [ ] Identity policy grants only required actions.
- [ ] Boundary caps permissions as intended.
- [ ] Dev cannot access Prod resources/state; Prod cannot access Dev resources/state.
- [ ] Unauthorized tag manipulation is denied.
- [ ] Request YAML cannot select a role.
- [ ] Untrusted PR workflows cannot obtain privileged AWS credentials.
- [ ] IAM/SCP/account restrictions are documented and are not bypassed.

**Evidence:** OIDC workflow output, `sts get-caller-identity`, trust and boundary policy review, positive/negative authorization tests for SSM and actual catalog resources, tag mutation denial tests.

**Phase 0 evidence already obtained (limited):** OIDC federation succeeded for Dev and Prod; SSM probe access was allowed within each environment and denied cross-environment in `us-east-2`. This is not completion of Phase 5.

## 10. Phase 6 — Policy-as-Code integration

**Work**
- Pin Policy Engine repository to an immutable commit SHA.
- Convert the same Terraform plan to the expected plan JSON.
- Run the network, encryption, and governance policy domains using the pinned engine.
- Parse and normalize structured results.
- Surface actionable violations in PR feedback.
- Distinguish violation from execution/format/output error.

**Acceptance**
- [ ] Policy Engine is a separate SHA-pinned checkout.
- [ ] All intended policy domains run against the same plan JSON.
- [ ] A compliant plan passes.
- [ ] An intentionally insecure plan is blocked.
- [ ] Violation output preserves `policy_id`, `title`, `severity`, `category`, `resource`, `message`, and `remediation`.
- [ ] Conftest execution failure is reported as ERROR, not misrepresented as a policy violation.
- [ ] Missing/malformed output fails closed.
- [ ] Policy result is mandatory for deployment.
- [ ] Version upgrade requires reviewed SHA change and integration tests.

**Evidence:** pinned SHA, compliant plan output, intentional violation output, execution-error test, PR feedback capture.

## 11. Phase 7 — Cost governance integration

**Work**
- Pin Cost Gate to a reviewed immutable revision.
- Preserve the existing Infracost normalization, reconciliation, pricing-integrity, and policy pipeline.
- Generate a real monthly Infracost estimate.
- Publish cost visibility in the PR.
- Evaluate the normalized report with Cost Gate.
- Keep actual account spend monitoring separate.

**Acceptance**
- [ ] Infracost runs against the Terraform change.
- [ ] PR displays real monthly estimate output.
- [ ] Cost Gate consumes the normalized report, not raw Infracost or raw Terraform plan.
- [ ] Plan-to-cost reconciliation runs.
- [ ] Pricing integrity validation runs.
- [ ] Cost Gate PASS (0) is accepted.
- [ ] Cost Gate DENY (1) blocks deployment.
- [ ] Cost Gate ERROR (2) blocks deployment and is reported distinctly.
- [ ] Missing/malformed cost output fails closed.
- [ ] Cost Gate version is pinned and reviewed.
- [ ] Actual AWS spend is monitored separately (AWS Budgets/billing).
- [ ] Documentation does not claim estimate equals actual bill or Budget alerts are hard stops.

**Evidence:** Infracost output, normalized report, reconciliation and pricing-integrity results, PASS/DENY/ERROR tests, PR comment, budget configuration/alert evidence where available.

## 12. Phase 8 — GitHub Actions orchestration

**Work**
- Build PR validation and planning workflow.
- Run security and cost checks independently in parallel against one immutable plan.
- Enforce mandatory job dependencies.
- Configure Dev auto-apply after all gates pass.
- Configure Prod GitHub Environment approval.
- Verify plan and source revision before apply.
- Restrict OIDC permission to deployment job.

**Acceptance**
- [ ] Invalid request stops before plan.
- [ ] Plan is generated once for a source revision and preserved.
- [ ] Security and cost evaluate the same plan artifact.
- [ ] Governance jobs run independently and in parallel.
- [ ] Both PASS are required.
- [ ] DENY, ERROR, missing result, or execution failure blocks deployment.
- [ ] Dev auto-apply occurs only after all required gates pass.
- [ ] Prod waits for human approval.
- [ ] A changed request/revision/plan invalidates prior approval.
- [ ] Applied plan identity matches the reviewed plan identity.
- [ ] No parallel apply occurs.
- [ ] Untrusted PR jobs have no privileged AWS credentials.
- [ ] Workflow permissions are least-privilege.

**Evidence:** workflow run captures for successful Dev, blocked security, blocked cost, Prod waiting/approval, plan integrity rejection, and OIDC permission review.

## 13. Phase 9 — AWS provisioning and deployment

**Work**
- Run controlled AWS integration deployments.
- Verify provisioned VPC, ECS Fargate, and S3 resources.
- Verify tags and environment ownership.
- Verify failure behavior and recovery.
- Capture deployment evidence.
- Tear down temporary test resources after each test.

**Acceptance**
- [ ] Valid Dev request provisions approved catalog infrastructure.
- [ ] Resource configuration matches approved request profile.
- [ ] Required tags are present and correct.
- [ ] Dev/Prod isolation is validated against actual catalog resources.
- [ ] Terraform state records the deployed resources in the correct environment.
- [ ] Apply failure is surfaced without false success.
- [ ] AWS verification is opt-in and controlled.
- [ ] Test resources are destroyed and absence is checked.
- [ ] Charges incurred before teardown are acknowledged; no zero-cost guarantee is made.

**Evidence:** AWS resource inventory, Terraform apply output, tags, state mapping, IAM denial tests, destroy output, post-destroy inventory.

## 14. Phase 10 — Drift detection

**Work**
- Schedule nightly drift checks.
- Enumerate all deployed requests and their correct environment/state.
- Run `terraform plan -detailed-exitcode`.
- Distinguish no change, change, and execution error.
- Notify maintainers and preserve evidence.
- Never auto-apply drift remediation.

**Acceptance**
- [ ] Nightly schedule runs.
- [ ] All deployed requests are checked.
- [ ] Exit code 0 is recorded as no changes.
- [ ] Exit code 1 is recorded as execution error.
- [ ] Exit code 2 is recorded as changes present; classified as drift only when comparing deployed state with intended config and no expected config change is pending.
- [ ] Notification is sent for detected drift and errors according to policy.
- [ ] Drift workflow does not apply changes.
- [ ] Controlled manual change is detected.
- [ ] Evidence identifies request, environment, revision, and result.

**Evidence:** scheduled workflow run, no-drift output, controlled drift output, error-path output, notification record.

## 15. Phase 11 — Teardown and offboarding

**Work**
- Implement teardown request mechanism (second YAML flag or separate PR; choose one and record decision).
- Validate request/environment/state identity.
- Authorize destruction.
- Run Terraform destroy.
- Verify resources are absent and report orphaned resources.
- Preserve backend state infrastructure.

**Acceptance**
- [ ] Teardown identifies exactly one request and environment.
- [ ] Wrong request/environment/state is rejected.
- [ ] Destructive operation requires authorized workflow identity.
- [ ] Application resources are destroyed.
- [ ] Backend resources are not destroyed.
- [ ] Destroy failure is surfaced and does not claim success.
- [ ] Post-destroy check verifies expected application resources are absent.
- [ ] Remaining/orphaned billable resources are reported.
- [ ] Teardown evidence is retained.

**Evidence:** teardown PR/request, authorization result, destroy output, post-destroy resource inventory, orphan check.

## 16. Phase 12 — Testing and adversarial validation

**Work**
- Run unit, integration, security, and end-to-end tests.
- Exercise both successful and failure paths.
- Demonstrate all mandatory scenarios.
- Verify evidence does not contain secrets.

**Acceptance**
- [ ] Unit tests cover request parsing, validation, translation, and lifecycle logic.
- [ ] Integration tests cover Terraform and both governance integrations.
- [ ] Invalid instance size rejected before plan.
- [ ] Missing required tag rejected before plan.
- [ ] Security violation blocked by Policy Engine.
- [ ] Cost-policy violation blocked by Cost Gate.
- [ ] Prod approval waits for human approval.
- [ ] OIDC federation and environment isolation are demonstrated.
- [ ] Drift is detected.
- [ ] Full teardown is demonstrated with absence verification.
- [ ] Failure paths preserve distinct errors.
- [ ] No secrets, tokens, credentials, or sensitive state are exposed in evidence.
- [ ] Tests are repeatable from documented commands.

**Evidence:** test report, accepted/rejected request logs, policy violation output, Infracost report, Cost Gate denial, approval capture, OIDC and isolation logs, drift log, teardown/absence proof.

## 17. Phase 13 — Documentation and final release

**Work**
- Finalize root README and `PLATFORM_README.md`.
- Finalize architecture, threat model, and operations documentation.
- Publish architecture diagram.
- Publish safe sample requests and sanitized evidence.
- Document limitations, setup, testing, operations, teardown, and recovery.
- Review public repository for secrets and personal data.
- Tag/release a version.

**Acceptance**
- [ ] README explains project purpose and quick start.
- [ ] PLATFORM_README explains developer request workflow and catalog.
- [ ] Architecture and threat model match implementation.
- [ ] OPERATIONS documents drift, teardown, failure, and recovery.
- [ ] Architecture diagram matches implemented flow.
- [ ] Approved and rejected request examples are included.
- [ ] Required evidence is included and sanitized.
- [ ] Setup and test instructions work from a clean checkout.
- [ ] No secrets, tokens, credentials, or unintended personal data are committed.
- [ ] Version/release notes identify known limitations.

**Evidence:** documentation review, clean-checkout validation, repository scan, release tag.

## 18. Mandatory end-to-end demonstrations

| Demonstration | Expected result |
|---|---|
| Valid request | Accepted, planned, governed, and deployed under the correct environment rules |
| Invalid instance size | Rejected before Terraform plan |
| Missing required tag | Rejected before Terraform plan |
| Security violation | Policy Engine blocks deployment with actionable violation |
| Financial-policy violation | Cost Gate blocks deployment |
| Production request | Waits for human approval |
| Approved production request | Applies only the exact reviewed plan |
| Cost visibility | Real Infracost monthly estimate appears in PR |
| Environment isolation | Cross-environment access is denied |
| Drift simulation | Nightly detection identifies change and notifies maintainers |
| Teardown | Resources destroyed and no orphaned billable application resources remain |

## 19. Definition of project completion

The project is complete only when:
1. A developer can submit a valid request without writing Terraform.
2. Invalid requests are rejected before Terraform plan.
3. Approved patterns provision successfully.
4. Security and financial governance are both mandatory.
5. AWS provisioning uses OIDC with no static credentials.
6. Dev and Prod have distinct authorization and state boundaries.
7. Production requires human approval.
8. The exact approved plan is the plan applied.
9. Drift is detected and reported automatically.
10. Infrastructure can be safely destroyed through the request workflow.
11. Required demonstrations have actual execution evidence.
12. Documentation accurately describes the implementation and limitations.

## 20. Acceptance-criteria status

At the Phase 0 baseline, criteria are **defined, not implemented**. The limited OIDC/SSM probe evidence is recorded in `Architecture.md` and `THREAT_MODEL.md`; it does not close Phase 5.

Use the following status values during implementation:
- `NOT STARTED`
- `IN PROGRESS`
- `BLOCKED`
- `PASS`
- `FAIL`
- `WAIVED` (requires documented rationale and approval)

Do not mark a criterion PASS without linking or identifying its evidence.
