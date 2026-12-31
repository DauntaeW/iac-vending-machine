# IaC Vending Machine — Threat Model

**Document status:** Phase 0 design baseline  
**Version:** 1.0  
**Last updated:** 2026-12-31  
**Method:** STRIDE  
**Related documents:** [`Architecture.md`](Architecture.md), [`PLAN.md`](PLAN.md), [`decisions.md`](decisions.md)

---

## 1. Purpose and scope

This threat model identifies the assets, threat actors, attack surfaces, trust boundaries, threats, mitigations, security requirements, and residual risks for the IaC Vending Machine.

The platform accepts developer-controlled YAML through GitHub pull requests, generates Terraform plans, evaluates those plans through independent security and financial governance systems, and provisions approved infrastructure in a single AWS account using GitHub Actions OIDC.

The initial service catalog is VPC, ECS Fargate, and S3. The platform also manages Terraform state, production approvals, drift detection, teardown, and audit evidence.

This is a design threat model. The presence of a mitigation here is a requirement, not proof that the control has already been implemented.

## 2. Security objectives

1. Only valid, supported requests reach Terraform planning.
2. Untrusted request or PR content cannot obtain privileged AWS credentials.
3. Only the intended GitHub repository/environment can assume the corresponding AWS role.
4. Environment roles cannot access or modify another environment's resources or state.
5. Security and financial governance cannot be bypassed or fail open.
6. The deployed plan is exactly the plan that was evaluated and approved.
7. State, plans, credentials, and evidence remain protected.
8. Production changes require human approval.
9. Teardown cannot destroy the wrong request, environment, or state.
10. Drift is detected and reported without unauthorized automatic remediation.
11. Deployment, approval, governance, drift, and teardown actions are auditable.

## 3. Assets

| Asset | Security value | Primary concerns |
|---|---|---|
| AWS account and resources | Hosts provisioned infrastructure | Unauthorized access, modification, destruction |
| IAM roles, trust policies, identity policies, boundaries | Define CI/CD authority | Spoofing, privilege escalation, cross-environment access |
| GitHub OIDC provider and claims | Establish workload identity | Trust-policy misconfiguration, unintended federation |
| Terraform state | Records managed infrastructure; may contain sensitive values | Disclosure, tampering, deletion |
| Terraform plan artifacts | Represent intended infrastructure changes and deployment authorization | Replacement, tampering, disclosure |
| GitHub workflows and repository settings | Control execution and approval | Workflow abuse, unauthorized changes |
| Request YAML | Defines requested infrastructure | Malicious input, schema abuse, resource exhaustion |
| Python request processor | Converts untrusted YAML to constrained inputs | Parser vulnerabilities, injection, validation bypass |
| Policy Engine | Enforces security policy | Bypass, incorrect policy, compromised dependency |
| Cost Gate | Enforces financial policy | Bypass, incorrect input, evaluator failure |
| Infracost results | Estimate proposed infrastructure cost | Incomplete/misleading estimate, tampering |
| Third-party actions, packages, providers, tools | Execute in CI and provisioning | Supply-chain compromise |
| CI runner and job environment | Holds execution context and temporary credentials | Credential theft, artifact tampering, cross-job leakage |
| Audit evidence | Establishes who requested, approved, and deployed | Loss, tampering, disclosure |
| Deployed infrastructure and environment tags | Represent the service catalog and environment ownership | Cross-environment access, tag manipulation |
| Notifications | Alert maintainers to drift and lifecycle events | Spoofing, missed alerts, information disclosure |

## 4. Threat actors

- **Malicious or compromised developer:** submits a request intended to create insecure or unauthorized infrastructure.
- **Compromised GitHub account:** uses an authorized account to modify requests, workflow files, or approvals.
- **Malicious pull-request contributor:** attempts to exploit workflow execution through attacker-controlled content.
- **Compromised third-party action or dependency:** introduces malicious code into CI/CD.
- **Compromised CI runner:** attempts to steal credentials, alter artifacts, or access other execution data.
- **Accidental operator error:** selects the wrong environment, request, backend key, or teardown target.
- **AWS-side misconfiguration or compromised identity:** creates excessive authority or exposes state/resources.
- **External attacker:** attempts to exploit public repository, dependency, or cloud-facing attack surfaces.

## 5. Attack surfaces

1. Request submission: YAML syntax, schema, unknown fields, malformed values, path names, duplicate requests, and unsupported configuration.
2. Pull-request execution: workflow modifications, checkout behavior, scripts, fork PRs, event context, and permissions.
3. Request processor: parser behavior, data conversion, generated Terraform variables, and filesystem paths.
4. Terraform: providers, modules, plan generation, apply, destroy, and state selection.
5. Governance integration: plan input, engine versions, invocation, exit codes, structured output, and missing results.
6. Third-party dependencies: GitHub Actions, Python packages, Terraform providers, downloaded binaries, and repositories.
7. AWS authentication: OIDC issuer/audience/subject claims and IAM trust policies.
8. AWS authorization: role policies, permission boundaries, resource policies, SCPs, tags, and session context.
9. State and artifacts: S3 backend, DynamoDB lock, artifact upload/download, PR comments, and logs.
10. Production approval: GitHub Environment protection, reviewers, branch/revision identity, and approval timing.
11. Drift operations: scheduled workflow identity, state enumeration, plan exit-code handling, and notifications.
12. Teardown: request-to-state mapping, environment selection, destructive permissions, and post-destroy verification.

## 6. Trust zones and boundaries

### Zone 1 — Untrusted developer input

Contains developer submissions, YAML files, PR content, and user-provided values. Input remains untrusted until strict validation and repository controls succeed.

### Zone 2 — Controlled CI/CD execution

Contains GitHub Actions workflows, approved scripts, Terraform planning, security evaluation, and cost evaluation. This zone processes untrusted input and must not be treated as automatically privileged.

### Zone 3 — Privileged deployment identity

Contains GitHub OIDC federation, environment-specific AWS IAM roles, and deployment authorization. This zone is privileged and tightly restricted. Only the job that needs AWS access receives the required OIDC permission.

### Zone 4 — Protected AWS resources

Contains VPC, ECS Fargate, S3 application resources, Terraform state, and associated AWS resources. AWS IAM authorization and state protections enforce access.

### Boundary controls

| Boundary | Threat | Required controls |
|---|---|---|
| Developer → GitHub | Malicious or malformed request | Strict YAML schema, required fields, allowlisted values, PR review, branch protection |
| GitHub → Actions | Untrusted PR code runs in privileged context | Separate validation and deployment; no privileged OIDC for untrusted PR code; avoid `pull_request_target` with untrusted checkout/execution |
| Request processor → Terraform | Injection or arbitrary configuration | Typed/validated inputs, no arbitrary code, reject unknown fields, controlled catalog |
| Plan → governance | Tampered or inconsistent plan | One immutable plan artifact, both gates consume same artifact, verify integrity |
| Governance → deployment | Skipped check or stale approval | Mandatory job dependencies, fail-closed behavior, approval tied to exact revision and plan |
| Actions → AWS | Spoofed or overprivileged identity | Restrict OIDC issuer/audience/subject, environment roles, least privilege, permission boundaries |
| Terraform → state/AWS | Cross-environment access or state disclosure | Separate state, encryption, access controls, locking, verified mapping |
| Operations → destroy | Wrong-state destruction | Explicit target identity, authorization, pre-destroy validation, post-destroy absence check |

`id-token: write` allows a job to request an OIDC token; it is not itself an AWS permission grant. AWS IAM trust and permission policies determine whether federation and AWS actions are authorized.

## 7. STRIDE analysis

| STRIDE | Platform-specific scenario | Primary controls |
|---|---|---|
| Spoofing | An unauthorized workflow attempts to assume a trusted AWS role | Restrict OIDC issuer, audience, and exact repository/environment subject; use separate environment roles |
| Tampering | A Terraform plan or request is replaced after review | Protect artifacts; bind approval to exact source revision and plan identity/digest; revalidate before apply |
| Repudiation | A requester or approver denies initiating/approving a deployment | GitHub PR history, protected environment review records, workflow logs, retained evidence |
| Information disclosure | Terraform state, plan values, credentials, or tokens appear in logs/artifacts | Encrypt and restrict state; redact sensitive output; never publish credentials/tokens; restrict artifact access |
| Denial of service | Repeated or oversized requests consume runners, quotas, or account credits | Strict schema and limits, concurrency controls, approved catalog, bounded test runs, controlled AWS enablement |
| Elevation of privilege | PR-controlled code obtains AWS credentials or changes tags to escape environment controls | No privileged credentials for untrusted PRs; restricted OIDC trust; least privilege; permission boundaries; controlled tag permissions |

## 8. Threat register

| ID | Threat | Potential impact | Required mitigation |
|---|---|---|---|
| THREAT-001 | Malicious YAML requests unsupported resources or settings | Unauthorized or costly infrastructure | Strict schema, allowlisted values, reject unknown fields and arbitrary configuration |
| THREAT-002 | PR code executes in a privileged workflow | AWS compromise or credential theft | Isolate untrusted PR execution; no privileged OIDC credentials; safe workflow event/checkout design |
| THREAT-003 | Workflow assumes an overly permissive AWS role | Unauthorized AWS operations or privilege escalation | Restricted OIDC trust, least-privilege policies, environment roles, permission boundaries |
| THREAT-004 | Terraform plan is altered after review | Unapproved infrastructure is deployed | Protect plan integrity; bind approval to exact revision and plan; verify before apply |
| THREAT-005 | Security or cost checks are skipped or fail open | Policy-violating or over-budget deployment | Independent mandatory checks; fail closed on DENY, ERROR, missing/invalid output, or execution failure |
| THREAT-006 | Terraform state is exposed or modified | Sensitive-data disclosure or infrastructure corruption | Encrypted S3 backend, restricted access, DynamoDB locking, protected artifacts |
| THREAT-007 | Dependency or GitHub Action is compromised | Malicious code execution in CI/CD | Pin actions/dependencies/providers to immutable versions or SHAs; review upgrades; test integrations |
| THREAT-008 | Teardown targets the wrong state | Destruction of unrelated infrastructure | Verify request, environment, and state identity before destroy; separate state; record evidence |
| THREAT-009 | Audit evidence is missing or altered | Inability to investigate or establish accountability | Retain protected request, approval, governance, deployment, drift, and teardown evidence |
| THREAT-010 | Drift goes undetected | Unauthorized or unintended infrastructure changes persist | Scheduled drift detection, correct exit-code interpretation, alerting, retained evidence |

These are design threats, not claims that the implemented platform currently has these vulnerabilities.

## 9. Security requirements

| ID | Requirement | Control intent |
|---|---|---|
| SEC-001 | All infrastructure requests must pass strict schema and business-rule validation. | Preventive |
| SEC-002 | Unknown YAML fields must be rejected. | Preventive |
| SEC-003 | Developer-controlled input must never determine AWS role selection or permissions. | Preventive |
| SEC-004 | Untrusted pull-request code must not receive privileged AWS credentials. | Preventive |
| SEC-005 | AWS authentication from GitHub Actions must use restricted OIDC trust. | Preventive |
| SEC-006 | AWS roles must follow least privilege and be separated by environment and job purpose where appropriate. | Preventive |
| SEC-007 | Security and financial governance checks must be mandatory and fail closed. | Preventive |
| SEC-008 | Production deployments must require protected human approval. | Preventive |
| SEC-009 | Approval must be bound to the exact revision and Terraform plan being applied. | Preventive |
| SEC-010 | Terraform state must be encrypted and accessible only to authorized identities. | Preventive |
| SEC-011 | Terraform state and plan artifacts must not be exposed through ordinary logs or public PR comments. | Preventive |
| SEC-012 | Third-party actions, providers, and dependencies must be version-controlled and reviewed. | Preventive |
| SEC-013 | Teardown must verify the intended request, environment, and state before destruction. | Preventive |
| SEC-014 | Deployment, approval, governance, drift, and teardown events must be auditable. | Detective |
| SEC-015 | Scheduled drift detection must identify and report unexpected infrastructure changes. | Detective |

### 9.1 Preventive, detective, and corrective controls

- **Preventive:** stop unsafe actions before they occur (schema validation, IAM restrictions, mandatory gates, approval).
- **Detective:** identify unexpected conditions (drift detection, audit review, failure alerts).
- **Corrective:** respond to an identified problem through controlled remediation, rollback where appropriate, or verified teardown.

Passing a preventive check does not remove the need for monitoring and evidence.

## 10. Important design risks

### 10.1 Tags are not an authorization boundary by themselves

If a Dev role can freely modify the tag used to determine authorization, it may be able to manipulate the condition. IAM permissions must independently constrain the role. Tags are additional conditions and governance attributes, not the sole isolation mechanism.

The implementation must control tag mutation and resource creation, and must test cross-environment denial. The initial SSM probe test is limited evidence; it does not establish full VPC/ECS/S3 isolation.

### 10.2 Estimated cost is not actual expenditure

Infracost estimates proposed infrastructure cost. Cost Gate evaluates the estimate. Actual account spend requires billing/cost data and separate monitoring, such as AWS Budgets. Budget alerts are not hard spending stops.

### 10.3 Plan integrity is part of deployment authorization

A plan is not just a build artifact. If a different plan is applied from the one reviewed, approval is no longer meaningful. The workflow must preserve and verify the exact plan and source revision.

### 10.4 OIDC authentication is not authorization

OIDC establishes the GitHub Actions workload identity. AWS IAM determines which role it may assume and what the role can do. `id-token: write` does not bypass trust policies, permission boundaries, or SCPs.

## 11. Residual risks and limitations

| Residual risk | Why it remains | Architectural response |
|---|---|---|
| Compromised authorized developer | A legitimate account can submit harmful requests or approve changes within its authority | Branch protection, review, constrained catalog, audit logs |
| AWS account-level compromise | Compromised privileged identities or account-level controls can undermine application-level controls | Least privilege, protected admin access, monitoring, recovery procedures |
| Third-party supply-chain compromise | A pinned dependency can still contain malicious code | Dependency review, vulnerability scanning, controlled upgrades, integration tests |
| Incorrect policy logic | The engine can enforce an incorrectly written policy | Policy tests, negative cases, version review, consumer tests |
| Cost estimation inaccuracies | Estimates do not guarantee actual AWS spend | Separate estimate policy from billing monitoring; AWS Budgets |
| Single-account isolation weaknesses | IAM/tag/state configuration may be incomplete | Environment roles, boundaries, controlled tagging, separate state, adversarial tests |
| Emulator fidelity gaps | LocalStack behavior can differ from AWS | Real AWS verification for IAM, OIDC, pricing, and cloud-specific behavior |
| Region/account restrictions | SCPs and account controls may deny actions regardless of role policy | Document constraints; do not bypass managed controls; validate supported regions |

## 12. Initial AWS identity validation evidence

The following is evidence observed during Phase 0 compatibility testing, not a completed Phase 5 authorization implementation.

- GitHub OIDC federation succeeded for the repository's `dev` and `prod` GitHub Environments.
- Environment-specific AWS roles were assumed successfully.
- The observed repository subject format was:
  `repo:DauntaeW@152010719/iac-vending-machine@1515784874:environment:dev`
  and the corresponding `environment:prod`.
- A shared identity policy and separate Dev/Prod permission boundaries were created for SSM probe access.
- Dev successfully read the Dev SSM probe and was denied access to the Prod probe.
- Prod successfully read the Prod SSM probe and was denied access to the Dev probe.
- The probe parameters were in `us-east-2`.
- Region-specific SCP restrictions affected SSM actions in `us-east-1`.

**Evidence limitation:** this proves OIDC and permission-boundary compatibility for the tested roles, SSM actions, and probe resources only. It does not prove complete least-privilege permissions or cross-environment isolation for VPC, ECS, S3, state, tagging, or all future operations.

AWS permission boundaries define the maximum permissions a role can exercise; they do not grant permissions. Effective permissions are constrained by identity policies, boundaries, applicable SCPs, session policies, and resource policies.

## 13. Threat-model validation plan

The following tests are required later:

1. Submit malformed YAML and confirm rejection before Terraform plan.
2. Submit an unknown field and confirm rejection.
3. Submit an unsupported instance profile/service and confirm rejection.
4. Attempt to cause privileged OIDC execution from untrusted PR content; confirm no AWS write credentials are available.
5. Attempt unauthorized repository/environment federation; confirm AWS denies role assumption.
6. Attempt Dev-to-Prod and Prod-to-Dev resource/state access; confirm denial.
7. Attempt unauthorized environment-tag modification; confirm denial.
8. Produce a security policy violation; confirm deployment is blocked and violation details are surfaced.
9. Force a policy execution error or missing result; confirm fail-closed behavior.
10. Produce a cost-policy denial and evaluator error; confirm both block apply with distinct reporting.
11. Replace or alter a plan after approval; confirm the workflow refuses to apply it and requires fresh approval.
12. Attempt teardown against a mismatched request/environment/state; confirm refusal.
13. Simulate drift; confirm detection and alert without automatic apply.
14. Complete teardown and verify no expected billable application resources remain.

## 14. Review and maintenance

Review this threat model when:
- a new service or permission is added to the catalog;
- request schema or workflow trust boundaries change;
- OIDC claims or IAM roles change;
- state or artifact handling changes;
- either governance engine changes its contract;
- new attack paths or incidents are identified.

Any accepted design change must be recorded in `decisions.md`, and affected acceptance criteria in `PLAN.md` must be updated.
