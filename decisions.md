# IaC Vending Machine — Decision Log

**Document status:** Living project record  
**Version:** 1.0  
**Last updated:** 2026-12-31  
**Maintenance rule:** Add a new entry or update an existing entry whenever a project decision is made, changed, or superseded. Do not silently overwrite the history.

---

## 1. Purpose

This document records architectural, security, integration, operational, and cost decisions for the IaC Vending Machine. It is the authoritative decision register; implementation status and acceptance evidence remain in `PLAN.md`.

### Decision status

- **ACCEPTED** — explicitly agreed as the design baseline.
- **VALIDATED-LIMITED** — tested in a constrained scope; not proof of full implementation.
- **OPEN** — not yet decided.
- **DEFERRED** — intentionally postponed to a later implementation phase.
- **SUPERSEDED** — replaced by a later decision; retained for history.

## 2. Architecture decisions

| ID | Decision | Status | Rationale / notes |
|---|---|---|---|
| ARCH-001 | GitHub PRs and YAML are the developer interface. | ACCEPTED | Developers request infrastructure through a reviewable, auditable interface. |
| ARCH-002 | Python handles request parsing and validation. | ACCEPTED | Keeps request schema/business rules separate from Terraform and governance. |
| ARCH-003 | Terraform handles infrastructure provisioning. | ACCEPTED | Terraform is the provisioning and state-management engine. |
| ARCH-004 | Policy Engine owns security-policy evaluation. | ACCEPTED | Vending machine consumes results and does not duplicate policy logic. |
| ARCH-005 | Infracost estimates cost; Cost Gate enforces financial policy. | ACCEPTED | Estimation and policy evaluation are separate responsibilities. |
| ARCH-006 | GitHub OIDC provides AWS authentication. | ACCEPTED | Avoids static AWS credentials and supports workload-specific trust. |
| ARCH-007 | Initial AWS catalog is VPC, ECS Fargate, and S3. | ACCEPTED | Small, controlled service catalog; additional patterns require reviewed expansion. |
| ARCH-008 | Operations handles drift detection and teardown. | ACCEPTED | Lifecycle management remains distinct from request validation and provisioning. |
| ARCH-009 | Security and financial governance are independent mandatory gates. | ACCEPTED | Both must pass; one cannot compensate for failure of the other. |
| ARCH-010 | The vending machine is the primary product; infrastructure is what it dispenses. | ACCEPTED | Success is measured by request lifecycle, governance, deployment, operations, and evidence—not resource count. |
| ARCH-011 | Request processing must remain independent of infrastructure implementation. | ACCEPTED | New catalog patterns should not require redesigning the request lifecycle. |
| ARCH-012 | One state per environment, using directory-based separation rather than workspaces. | ACCEPTED | Makes environment mapping and access controls explicit. |
| ARCH-013 | S3 remote state and DynamoDB state locking are the intended backend. | ACCEPTED | Protects shared state and prevents concurrent operations; exact backend implementation is Phase 4. |
| ARCH-014 | Tags supplement, but do not replace, IAM authorization. | ACCEPTED | A role able to manipulate its authorization tag could undermine tag-only controls. |
| ARCH-015 | Drift detection must report, not silently apply remediation. | ACCEPTED | Unexpected changes require review and controlled action. |
| ARCH-016 | Teardown must target a verified request, environment, and state. | ACCEPTED | Prevents wrong-state or cross-environment destruction. |
| ARCH-017 | Terraform apply success is not proof of application health. | ACCEPTED | Infrastructure provisioning and workload health are separate validation concerns. |

## 3. Lifecycle and trust decisions

| ID | Decision | Status | Rationale / notes |
|---|---|---|---|
| LIFE-001 | Invalid requests stop before Terraform planning. | ACCEPTED | Invalid YAML/schema/business-rule data must not reach planning. |
| LIFE-002 | Security and cost checks are mandatory before deployment. | ACCEPTED | Both independent governance outcomes are required. |
| LIFE-003 | Dev may auto-apply after all mandatory gates pass. | ACCEPTED | No automatic deployment before validation and governance. |
| LIFE-004 | Prod requires human approval through GitHub Environments protection. | ACCEPTED | Human authorization is an explicit production control. |
| LIFE-005 | Approval is bound to the exact source revision and Terraform plan. | ACCEPTED | Approval cannot authorize a materially different plan. |
| LIFE-006 | Any request/revision/plan change after approval requires a new plan, governance checks, and approval. | ACCEPTED | Stale approval must not authorize changed infrastructure. |
| LIFE-007 | Drift detection does not auto-apply changes. | ACCEPTED | Detection and remediation are separate operations. |
| TRUST-001 | Untrusted PR code must not receive privileged AWS credentials. | ACCEPTED | Prevents attacker-controlled code from obtaining cloud write access. |
| TRUST-002 | `id-token: write` is limited to the job that needs OIDC. | ACCEPTED | Token request capability is restricted to deployment identity jobs. |
| TRUST-003 | Validation and governance jobs do not receive AWS write credentials. | ACCEPTED | These jobs do not need provisioning authority. |
| TRUST-004 | Request YAML cannot select the AWS role or permissions. | ACCEPTED | Role selection is controlled by workflow/repository configuration and IAM trust. |
| TRUST-005 | Avoid `pull_request_target` workflows that check out and execute untrusted PR code with privileged context. | ACCEPTED | Prevents a common workflow privilege boundary failure. |
| TRUST-006 | Protect the exact plan artifact and verify it before apply. | ACCEPTED | The plan is part of the deployment authorization chain. |

## 4. Security and threat decisions

| ID | Decision | Status | Rationale / notes |
|---|---|---|---|
| SEC-D-001 | Use strict YAML schema and business-rule validation. | ACCEPTED | Reject malformed, unsupported, or unknown input. |
| SEC-D-002 | Reject unknown YAML fields. | ACCEPTED | Avoid silently ignoring potentially dangerous or misspelled settings. |
| SEC-D-003 | Use restricted OIDC trust and least-privilege environment roles. | ACCEPTED | Authentication and authorization must be scoped to intended repository/environment. |
| SEC-D-004 | Use environment-specific IAM permission boundaries. | ACCEPTED | Bound each environment role's maximum authority. |
| SEC-D-005 | IAM authorization is authoritative; tags are additional controls. | ACCEPTED | Tag-only isolation is insufficient. |
| SEC-D-006 | Encrypt and restrict Terraform state; protect plan artifacts and logs. | ACCEPTED | State and plans can contain sensitive information. |
| SEC-D-007 | Pin third-party actions, providers, dependencies, and governance engines where appropriate. | ACCEPTED | Reduce supply-chain drift and make upgrades reviewable. |
| SEC-D-008 | Keep deployment, approval, governance, drift, and teardown evidence. | ACCEPTED | Supports accountability and incident investigation. |
| SEC-D-009 | Treat cost-estimate accuracy as a residual risk and monitor actual spend separately. | ACCEPTED | Infracost is not actual billing data. |
| SEC-D-010 | Do not attempt to bypass or modify AWS-managed SCP restrictions. | ACCEPTED | Work within account-authorized capabilities and document constraints. |

## 5. Integration decisions

| ID | Decision | Status | Rationale / notes |
|---|---|---|---|
| INT-001 | Consume Policy Engine through a separate, SHA-pinned checkout. | ACCEPTED | Preserves independent repository ownership and versioning. |
| INT-002 | Consume Cost Gate through its existing evaluation pipeline and configuration. | ACCEPTED | Avoids duplicating financial evaluation logic. |
| INT-003 | Execute security and cost governance independently in parallel. | ACCEPTED | Both evaluate the same proposed plan without coupling their outcomes. |
| INT-004 | Require both evaluations to succeed before deployment. | ACCEPTED | Independent mandatory gates. |
| INT-005 | Fail closed on DENY, ERROR, missing results, malformed results, or execution failures. | ACCEPTED | No unknown state may authorize deployment. |
| INT-006 | Require explicit reviewed version upgrades for both engines. | ACCEPTED | Upstream changes must not silently affect the vending machine. |
| INT-007 | Preserve the exact Terraform plan and source revision evaluated by both engines. | ACCEPTED | Prevents applying a different plan from the one approved. |
| INT-008 | Policy Engine violation output must preserve the seven-field violation contract. | ACCEPTED | `policy_id`, `title`, `severity`, `category`, `resource`, `message`, `remediation`. |
| INT-009 | Cost Gate evaluator consumes normalized Infracost report, not raw Infracost or Terraform plan JSON. | ACCEPTED | Preserves Cost Gate's established pipeline contract. |
| INT-010 | Cost Gate exit codes remain distinct: 0 PASS, 1 DENY, 2 ERROR. | ACCEPTED | Error must not be mislabeled as a policy denial. |

## 6. Cost and resource decisions

| ID | Decision | Status | Rationale / notes |
|---|---|---|---|
| COST-001 | Initial catalog is VPC, ECS Fargate, and S3. | ACCEPTED | Deliberately constrained initial footprint. |
| COST-002 | Exclude RDS, EKS, arbitrary EC2, arbitrary IAM roles, arbitrary VPC configuration, and unapproved services initially. | ACCEPTED | Limits cost, policy surface, IAM complexity, and test burden. |
| COST-003 | Initial Fargate profiles are small 256 CPU/512 MiB, medium 512 CPU/1 GiB, large 1024 CPU/2 GiB. | ACCEPTED | Profiles are approved defaults, not permanent platform limits. |
| COST-004 | Vending-machine-led, not infrastructure-led. | ACCEPTED | Infrastructure is a catalog output; platform lifecycle is the main engineering objective. |
| COST-005 | LocalStack Hobby is the primary local development/regression environment where supported. | ACCEPTED | Reduces routine AWS test costs. |
| COST-006 | Real AWS is required for OIDC, IAM/boundaries, actual pricing, and cloud-specific verification. | ACCEPTED | Emulator behavior cannot prove real AWS behavior. |
| COST-007 | Ordinary development AWS infrastructure spending target is $0; AWS tests are opt-in. | ACCEPTED | Avoids routine charges during local development. |
| COST-008 | Use controlled, short-lived AWS integration tests and destroy resources after each test. | ACCEPTED | Limits exposure to charges and resource residue. |
| COST-009 | Verify resource absence after teardown; do not claim teardown success without checking. | ACCEPTED | Terraform destroy output alone may not prove no orphaned billable resources remain. |
| COST-010 | AWS Budgets alerts provide spend visibility but are not hard spending stops. | ACCEPTED | Alerts may not prevent all charges. |
| COST-011 | Do not assume a paid-plan upgrade. | ACCEPTED | Design should work within available account capabilities. |
| COST-012 | Do not depend on AWS Organizations administration. | ACCEPTED | Current test account experience does not provide user-managed Organizations control. |
| COST-013 | Private ECS + NAT was considered for a production-style topology, but NAT should not be incurred for local development/short-lived tests. | DEFERRED | Final network topology and NAT strategy must be decided during module/provisioning design. |
| COST-014 | The approximately $120 promotional credit is a test allowance, not a guaranteed free deployment. | ACCEPTED | Charges can accrue before teardown and credit availability/terms may change. |

## 7. AWS identity validation record

| ID | Decision / observed result | Status | Scope limitation |
|---|---|---|---|
| IAM-VAL-001 | GitHub OIDC provider was created for `token.actions.githubusercontent.com`. | VALIDATED-LIMITED | Provider existence and federation were validated in the current test account. |
| IAM-VAL-002 | Observed GitHub subject format includes repository/owner IDs and GitHub Environment (`dev` or `prod`). | VALIDATED-LIMITED | Trust policies must match exact observed claims. |
| IAM-VAL-003 | Separate Dev and Prod roles successfully federated from GitHub Actions. | VALIDATED-LIMITED | Does not prove full least-privilege service permissions. |
| IAM-VAL-004 | Dev and Prod permission boundaries were tested with SSM probe resources in `us-east-2`. | VALIDATED-LIMITED | Only tested SSM actions/resources. |
| IAM-VAL-005 | Dev could read Dev probe and was denied Prod probe; Prod could read Prod probe and was denied Dev probe. | VALIDATED-LIMITED | Not proof of VPC/ECS/S3/state/tag isolation. |
| IAM-VAL-006 | Region-specific SCP restrictions affected SSM operations in `us-east-1`; tests used `us-east-2`. | VALIDATED-LIMITED | Must work within account restrictions; do not attempt SCP bypass. |
| IAM-VAL-007 | Permission boundaries cap maximum permissions but do not grant permissions. | ACCEPTED | Effective permissions also depend on identity policies, SCPs, session/resource policies. |

Observed identifiers for traceability:
- AWS account used for validation: `630013976794`.
- OIDC provider ARN: `arn:aws:iam::630013976794:oidc-provider/token.actions.githubusercontent.com`.
- Repository: `DauntaeW/iac-vending-machine`.
- Repository ID: `1515784874`.
- Owner ID: `152010719`.
- Observed Dev subject:
  `repo:DauntaeW@152010719/iac-vending-machine@1515784874:environment:dev`
- Observed Prod subject:
  `repo:DauntaeW@152010719/iac-vending-machine@1515784874:environment:prod`

These identifiers are included as architecture evidence. Do not place credentials, tokens, secret values, or sensitive personal data in this log.

## 8. Open and deferred decisions

| ID | Decision required | Status | Target phase |
|---|---|---|---|
| OPEN-001 | Canonical YAML field names and exact schema | OPEN | Phase 2 |
| OPEN-002 | Required tags, allowed values, and platform-controlled tags | OPEN | Phases 2–3 |
| OPEN-003 | Exact VPC/subnet/routing design and NAT strategy | OPEN | Phase 3 / 9 |
| OPEN-004 | Per-request resource limits and quotas | OPEN | Phase 3 |
| OPEN-005 | Backend bucket/table naming, bootstrap, encryption, and access policy | OPEN | Phase 4 |
| OPEN-006 | Final module structure and versioning model | OPEN | Phase 3 |
| OPEN-007 | Complete least-privilege VPC/ECS/S3 IAM actions and resource conditions | OPEN | Phase 5 |
| OPEN-008 | Tag mutation and environment authorization controls | OPEN | Phase 5 |
| OPEN-009 | Slack/email provider and notification format | OPEN | Phase 10 |
| OPEN-010 | Teardown request syntax: YAML flag or separate PR | OPEN | Phase 11 |
| OPEN-011 | Exact Policy Engine commit SHA | OPEN | Phase 6 |
| OPEN-012 | Exact Cost Gate commit SHA | OPEN | Phase 7 |
| OPEN-013 | Final workflow job topology and plan artifact integrity mechanism | OPEN | Phase 8 |
| OPEN-014 | Cost thresholds and mapping to Cost Gate policy configuration | OPEN | Phase 7 |
| OPEN-015 | Exact production approval/reviewer configuration | OPEN | Phase 8 |

## 9. Change history

| Date | Change |
|---|---|
| 2026-12-31 | Initial Phase 0 decision baseline created from the agreed architecture, lifecycle/trust model, threat model, integration contracts, resource/cost constraints, and IAM compatibility validation. |

## 10. How to update this file

When a new decision is made:
1. Assign a unique ID in the appropriate section.
2. Record the exact decision, not just the discussion.
3. Set its status.
4. Record why it was chosen and any alternatives rejected.
5. Identify affected documents, implementation phases, and acceptance criteria.
6. If a decision changes, mark the old decision `SUPERSEDED` and add a new entry; preserve history.
7. Update the change history date.
