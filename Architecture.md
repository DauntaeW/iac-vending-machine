# IaC Vending Machine — Architecture

**Document status:** Phase 0 design baseline  
**Version:** 1.0  
**Last updated:** 2026-12-31  
**Scope:** Logical architecture, component ownership, trust boundaries, integration contracts, and operational design.  
**Decision history:** See [`decisions.md`](decisions.md).

---

## 1. Purpose

The IaC Vending Machine is a self-service internal developer platform (IDP). Developers request approved infrastructure by submitting YAML through GitHub pull requests. They do not write arbitrary Terraform, supply AWS credentials, or receive unrestricted AWS access.

The platform validates each request, translates it into Terraform inputs, evaluates the resulting plan against independent security and financial controls, applies approved changes through GitHub Actions OIDC, and supports drift detection and controlled teardown.

The platform—not the infrastructure it dispenses—is the primary product. VPC, ECS Fargate, and S3 are the initial service catalog. The catalog should be extensible through reviewed additions without redesigning request processing or the lifecycle engine.

## 2. Goals and non-goals

### 2.1 Goals

- Provide a controlled YAML request interface through GitHub PRs.
- Reject malformed, unsupported, or unauthorized requests before Terraform planning.
- Generate Terraform inputs from validated requests.
- Provision only approved infrastructure patterns.
- Enforce security and financial governance as independent mandatory gates.
- Use GitHub OIDC and environment-specific AWS IAM roles; do not use static AWS credentials.
- Preserve the exact Terraform plan and source revision that were evaluated and approved.
- Require human approval for production deployment.
- Separate environment state and authorization in the single AWS account.
- Detect drift without automatically applying remediation.
- Support verified teardown and evidence-based confirmation that billable resources are gone.
- Preserve actionable execution and audit evidence.

### 2.2 Non-goals and limitations

- The vending machine is not unrestricted Terraform-as-a-service.
- Developers cannot choose IAM roles, arbitrary AWS services, arbitrary network layouts, or arbitrary CPU/memory values.
- Cost estimates are not actual AWS billing measurements.
- Cost Gate does not deploy infrastructure or enforce runtime AWS spending limits.
- Drift detection reports differences; it does not silently apply changes.
- Passing Terraform apply does not establish application health.
- LocalStack does not prove real AWS IAM, OIDC, pricing, or all service behaviors.
- AWS Organizations/SCP administration is not part of this single-account project and is unavailable in the current test account context.

## 3. Architecture principles

1. **Separation of responsibility:** request validation, security evaluation, financial evaluation, deployment authorization, and AWS authorization have distinct owners.
2. **Constrained self-service:** developers choose from a catalog; they do not supply arbitrary infrastructure code.
3. **Independent mandatory gates:** security PASS and financial PASS are both required.
4. **Fail closed:** missing, malformed, failed, or indeterminate governance results block deployment.
5. **Immutable deployment intent:** the plan applied must be the exact plan evaluated and approved.
6. **Identity over tags:** IAM permissions and boundaries are the authorization controls; tags are an additional condition and governance attribute.
7. **Ephemeral test infrastructure:** AWS resources created for verification are destroyed after testing and their absence is checked.
8. **LocalStack-first, AWS-verified:** use emulation for repeatable local regression; use real AWS for cloud-specific claims.
9. **Explicit version control:** governance engines and critical dependencies are upgraded through reviewed changes.
10. **Evidence over assertion:** completion claims require recorded test output and observable results.

## 4. Logical architecture

```mermaid
flowchart TB
    DEV["Developer"]
    REPO["GitHub repository<br/>requests/*.yaml"]
    PR["Pull request"]
    VALIDATE["Python request validator<br/>YAML schema + business rules"]
    INPUTS["Terraform input generator<br/>terraform.tfvars"]
    PLAN["Terraform plan<br/>one immutable plan artifact"]
    POLICY["Policy-as-Code Engine<br/>Conftest / OPA / Rego"]
    ESTIMATE["Infracost<br/>cost estimate"]
    COST["Cost Gate<br/>financial policy evaluation"]
    APPROVAL["GitHub Environment<br/>production approval"]
    OIDC["GitHub Actions OIDC"]
    IAM["Environment-scoped AWS IAM role<br/>permission boundary"]
    APPLY["Terraform apply / destroy"]
    AWS["AWS account<br/>VPC · ECS Fargate · S3"]
    STATE["S3 remote state<br/>DynamoDB locking"]
    DRIFT["Scheduled drift detection"]
    ALERT["Slack/email notification"]
    EVIDENCE["Protected logs and evidence"]

    DEV --> REPO --> PR --> VALIDATE
    VALIDATE -->|valid| INPUTS --> PLAN
    VALIDATE -->|invalid: stop| EVIDENCE
    PLAN --> POLICY
    PLAN --> ESTIMATE --> COST
    POLICY -->|PASS| APPROVAL
    COST -->|PASS| APPROVAL
    POLICY -->|DENY or ERROR: block| EVIDENCE
    COST -->|DENY or ERROR: block| EVIDENCE
    APPROVAL --> OIDC --> IAM --> APPLY --> AWS
    APPLY <--> STATE
    AWS --> DRIFT --> ALERT
    PR -.-> EVIDENCE
    POLICY -.-> EVIDENCE
    COST -.-> EVIDENCE
    APPLY -.-> EVIDENCE
    DRIFT -.-> EVIDENCE
```

This is a logical information-flow diagram, not a final AWS deployment topology. Exact workflow job boundaries, backend bootstrap, artifact transport, network topology, and notification provider are implementation details to be finalized in their relevant phases.

## 5. Architectural layers and component ownership

| Layer | Components | Responsibility |
|---|---|---|
| Developer interface | GitHub repository, YAML requests, PRs | Accept requests, provide examples, track reviews, display feedback |
| Request processing | Python, YAML parser/schema, business rules, Terraform | Validate input, generate Terraform variables, create the plan |
| Governance | Policy Engine, Infracost, Cost Gate | Evaluate security and financial policy independently |
| Deployment authorization | GitHub Environments and protected workflow rules | Require production approval and enforce deployment conditions |
| Provisioning | GitHub OIDC, AWS IAM, Terraform, AWS | Authenticate, authorize, apply or destroy approved infrastructure |
| State and evidence | S3 backend, DynamoDB lock, protected artifacts/logs | Preserve state, prevent concurrent state operations, retain evidence |
| Operations | Scheduled workflow, Terraform plan, notification integration | Detect/report drift, process teardown, retain lifecycle evidence |

### 5.1 Component boundaries

**GitHub repository and PRs**
- Accept request YAML under `requests/`.
- Provide examples and review history.
- Display validation, security, and cost feedback.
- Do not authorize arbitrary AWS operations merely because a PR exists.

**Python request processor**
- Parse YAML.
- Validate schema and required fields.
- Enforce allowed values and request business rules.
- Reject unknown fields and malformed input.
- Generate Terraform variables from validated data.
- Does not duplicate security policy or financial policy evaluation.

**Terraform**
- Defines and provisions the approved infrastructure catalog.
- Produces the plan that is evaluated by governance.
- Applies only the exact reviewed plan after required gates and authorization pass.
- Uses the correct environment/request state.

**Policy-as-Code Engine**
- Owns security and compliance policy logic.
- Evaluates Terraform plan JSON using Conftest/OPA/Rego.
- Returns structured violations.
- The vending machine consumes the result; it does not reimplement Rego policy logic.

**Infracost**
- Estimates the cost of the proposed Terraform change.
- Provides real monthly cost visibility in the PR.
- Is not the actual AWS billing system.

**Cost Gate**
- Owns financial policy evaluation using its existing implementation and configuration.
- Consumes the normalized Infracost report.
- Does not deploy resources or measure actual account expenditure.

**GitHub Environments**
- Enforce the human approval gate for production.
- Approval is tied to the exact reviewed revision and plan.
- Any request/revision/plan change after approval invalidates the prior approval and requires re-evaluation and fresh approval.

**GitHub OIDC and AWS IAM**
- OIDC authenticates the GitHub Actions workload.
- IAM trust policies determine which workflow identities may assume each role.
- Identity policies grant only required actions; permission boundaries cap the maximum permissions.
- Request YAML must never select a role or grant permissions.

**Operations**
- Drift detection reports differences and notifies maintainers; it does not auto-apply.
- Teardown verifies request, environment, and state identity before destroy.
- Apply success is not equivalent to application health.

## 6. Request contract and catalog

### 6.1 Request interface

The agreed logical request fields are:

```yaml
app_name: payments-api
environment: dev
instance_size: small
```

The final external field spelling/schema will be fixed in Phase 2. The original scope also refers to `app-name`, `env`, and `instance-size`; implementation must select one canonical schema and document it rather than accept inconsistent aliases silently.

Request fields must not expose:
- arbitrary Terraform expressions or code;
- arbitrary AWS service/resource definitions;
- AWS role names or permissions;
- unrestricted network configuration;
- arbitrary Fargate CPU/memory values.

### 6.2 Initial infrastructure catalog

| Service/pattern | Initial scope |
|---|---|
| Amazon VPC | Approved network foundation |
| Amazon ECS Fargate | Managed container execution |
| Amazon S3 | Object storage |

Initially excluded: RDS, EKS/Kubernetes, arbitrary EC2, arbitrary IAM roles, arbitrary VPC/network configuration, and unapproved AWS services.

The catalog is intentionally small but should be extensible through a reviewed catalog change.

### 6.3 Initial Fargate profiles

These are initial catalog defaults, not permanent platform limits.

| Profile | CPU | Memory |
|---|---:|---:|
| small | 256 CPU units | 512 MiB |
| medium | 512 CPU units | 1 GiB |
| large | 1024 CPU units | 2 GiB |

The request selects a profile; the platform maps it to approved CPU/memory values. Developers do not provide arbitrary combinations.

## 7. Request and deployment lifecycle

```mermaid
stateDiagram-v2
    [*] --> Submitted
    Submitted --> Validating
    Validating --> Rejected: invalid request
    Validating --> Planned: valid request
    Planned --> Governance
    Governance --> Blocked: security or cost DENY/ERROR
    Governance --> AwaitingApproval: both PASS, prod
    Governance --> Applying: both PASS, dev
    AwaitingApproval --> Applying: approved
    AwaitingApproval --> Rejected: denied/cancelled
    Applying --> Deployed: Terraform apply succeeds
    Applying --> Failed: apply error
    Deployed --> DriftDetected: unexpected difference
    DriftDetected --> Deployed: reviewed/no remediation or controlled remediation
    Deployed --> TeardownRequested
    TeardownRequested --> Destroying
    Destroying --> Decommissioned: destroy + absence verification
    Destroying --> Failed: destroy/verification error
    Failed --> [*]
    Rejected --> [*]
    Blocked --> [*]
    Decommissioned --> [*]
```

Lifecycle rules:
- Invalid YAML/schema/business-rule input is rejected before Terraform plan.
- Security and financial checks are independent and both mandatory.
- Any DENY, ERROR, missing output, malformed output, or execution failure blocks apply.
- Development may auto-apply only after all required gates pass.
- Production requires human approval through a protected GitHub Environment.
- Approval applies to the exact revision and plan. Any change requires a new plan, governance run, and approval.
- A Terraform apply success means infrastructure provisioning completed; it does not prove the deployed application is healthy.
- Drift detection reports unexpected changes and does not silently remediate.
- Teardown must identify and verify the exact request, environment, and state before destroy.

## 8. Trust boundaries

| Boundary | Main risk | Required controls |
|---|---|---|
| Developer → GitHub | Malformed or malicious request; unauthorized change | Strict schema, allowlisted values, PR review, branch protection |
| GitHub/PR → Actions | Untrusted PR code influences privileged execution | Separate untrusted validation from deployment; no privileged OIDC for untrusted PR code; avoid unsafe `pull_request_target` checkout/execution |
| Request processor → Terraform | Injection or unsupported configuration | Validated typed inputs; no arbitrary request code; reject unknown fields |
| Plan → Governance | Wrong, incomplete, or tampered evaluation input | Same immutable plan artifact for both gates; validate outputs; fail closed |
| Governance → Deployment | Bypass or stale approval | Mandatory job dependencies; bind approval to exact revision and plan |
| Actions → AWS | Unauthorized federation or excessive role permissions | Restricted OIDC `sub`/`aud`, separate environment roles, least privilege, boundaries |
| Terraform → State/AWS | Cross-environment access, state disclosure, wrong target | Separate state, encryption, access control, locking, verified request/environment mapping |
| Operations → Teardown | Wrong-state destruction | Explicit target verification, authorization, evidence, post-destroy absence check |

`id-token: write` permits a job to request an OIDC token; it does not itself grant AWS permissions. AWS trust and authorization policies govern the result. Only the job that requires federation should receive this permission. Validation and governance jobs should not receive AWS write credentials.

## 9. Terraform state and environment isolation

- Use an S3 remote backend.
- Use DynamoDB state locking.
- Use one state per environment, with directory-based separation rather than Terraform workspaces.
- Keep state private and encrypted; state may contain sensitive values.
- Restrict state access to authorized environment identities.
- Protect state and plan artifacts from public PR comments and ordinary logs.
- Verify request/environment/state mapping before apply and destroy.
- Use environment tags (`dev`, `staging`, `prod`) consistently.
- Tags are not sufficient as the sole authorization boundary. IAM permissions and permission boundaries must independently constrain each environment role. Prevent unauthorized tag manipulation and resource creation.

The exact backend bucket/table bootstrap and account-level policies will be defined in Phase 4 and Phase 5.

## 10. Policy Engine integration contract

### 10.1 Distribution and versioning

- Check out `policy-as-code-engine` as a separate repository at an explicitly reviewed immutable commit SHA.
- Do not copy policy directories into the vending machine.
- Record the pinned SHA in repository configuration/documentation.
- Upgrade only through a reviewed change and successful consumer integration tests.

Repository: https://github.com/DauntaeW/policy-as-code-engine

### 10.2 Input and policy domains

Input: the Terraform plan JSON generated from the request's plan.

The existing engine uses:
- Open Policy Agent (OPA)
- Rego
- Conftest
- Terraform plan JSON

Documented policy domains include:
- Network
- Encryption
- Governance

The engine currently documents 13 policies. The vending machine must consume the engine's current policy set at the pinned revision, not assume a static copy.

### 10.3 Conftest invocations

```bash
conftest test plan.json \
  --policy policy-engine/policies/network \
  --output json

conftest test plan.json \
  --policy policy-engine/policies/encryption \
  --data policy-engine/policies/encryption/data \
  --output json

conftest test plan.json \
  --policy policy-engine/policies/governance \
  --output json
```

The final workflow must use the paths and exact invocation supported by the pinned repository revision.

### 10.4 Violation contract

Each violation is expected to expose:

| Field | Meaning |
|---|---|
| `policy_id` | Stable policy identifier |
| `title` | Short policy title |
| `severity` | Risk classification |
| `category` | Policy domain |
| `resource` | Affected Terraform resource |
| `message` | Explanation |
| `remediation` | Corrective guidance |

The consumer must distinguish:
- successful evaluation with no violations;
- policy violations;
- Conftest execution failure;
- missing, malformed, or incomplete output.

A nonzero Conftest exit alone must not be treated as proof of a policy violation. Unexpected execution/output conditions are errors and block deployment.

## 11. Cost Gate integration contract

### 11.1 Distribution and versioning

- Consume Cost Gate through a pinned repository revision.
- Use its existing scripts, policy files, schemas, and required configuration.
- Do not recreate financial evaluation logic in the vending machine.
- Upgrade only through explicit review and consumer integration tests.

Repository: https://github.com/DauntaeW/cost-gate

### 11.2 Required pipeline

Preserve the Cost Gate pipeline:

1. Terraform plan JSON generation.
2. Infracost estimation.
3. Infracost report normalization.
4. Plan-to-cost reconciliation.
5. Pricing integrity validation.
6. Cost policy evaluation.

The evaluator consumes the normalized Infracost report, not raw Infracost output or raw Terraform plan JSON.

### 11.3 Evaluator invocation

```bash
python scripts/cost_policy.py \
  --policy policies/cost-policy.json \
  --report artifacts/normalized/head.json \
  --uncertainty-policy policies/estimation-uncertainty-policy.json \
  --environment dev \
  --output artifacts/policy/evaluation.json
```

Paths and flags must be verified against the pinned Cost Gate revision.

### 11.4 Exit-code contract

| Exit code | Meaning | Vending-machine behavior |
|---:|---|---|
| 0 | PASS | Continue to combined deployment authorization |
| 1 | DENY | Block deployment |
| 2 | ERROR | Block deployment and report execution/evaluation error |

Missing or malformed report/evaluation output also blocks. Do not collapse ERROR into DENY in evidence or reporting.

### 11.5 Estimate versus actual expenditure

- Infracost estimates the cost of proposed infrastructure changes.
- Cost Gate applies financial policy to the estimate.
- Actual AWS expenditure is measured separately through AWS billing/cost data and AWS Budgets.
- AWS Budgets alerts are notifications, not an instantaneous hard spending stop.
- Cost Gate does not deploy infrastructure, ingest actual billing, or enforce runtime spending limits.
- Any illustrative environment baselines are examples, not actual AWS cost guarantees.

## 12. Governance and deployment orchestration

Security and cost evaluation run independently, in parallel, against the same immutable Terraform plan. Deployment is permitted only when both pass.

| Security result | Cost result | Deployment |
|---|---|---|
| PASS | PASS | Eligible to proceed to environment authorization |
| DENY | PASS | Block |
| PASS | DENY | Block |
| DENY | DENY | Block |
| ERROR | Any | Block |
| Any | ERROR | Block |
| Missing/invalid result | Any | Block |

No parallel apply. The workflow must:
1. Generate one plan from a specific source revision.
2. Preserve the plan as a protected artifact and record its digest/identity.
3. Run both governance systems against that same plan.
4. Present actionable PR feedback and cost estimate.
5. For dev, apply only after both gates pass and deployment authorization succeeds.
6. For prod, wait for protected human approval.
7. Verify the plan artifact and revision are unchanged before apply.
8. Never generate a replacement plan after approval and treat it as equivalent.

## 13. AWS identity and authorization baseline

GitHub Actions authenticates using OIDC, not static AWS access keys.

Initial compatibility validation in the test AWS account established:
- OIDC provider: `arn:aws:iam::630013976794:oidc-provider/token.actions.githubusercontent.com`
- Repository: `DauntaeW/iac-vending-machine`
- Repository ID: `1515784874`
- Owner ID: `152010719`
- Observed subject format:
  `repo:DauntaeW@152010719/iac-vending-machine@1515784874:environment:dev`
  and corresponding `environment:prod`.
- Environment-specific roles were created and successfully assumed from GitHub Actions.
- Dev and Prod permission boundaries were tested with SSM probe parameters in `us-east-2`.
- Dev could read its Dev probe but was denied access to the Prod probe.
- Prod could read its Prod probe but was denied access to the Dev probe.

This is **limited compatibility evidence**, not proof of complete VPC/ECS/S3 isolation or complete least-privilege provisioning. Broader resource actions, tag controls, and final role policies remain Phase 5 work.

Effective AWS permissions are constrained by the applicable identity policy, permission boundary, SCP, session policy, and resource policy. A permission boundary sets a maximum; it does not grant permissions by itself. Missing Allow in the boundary results in an implicit deny.

Account limitations observed:
- Region-specific SCP restrictions affected SSM actions in `us-east-1`.
- SSM probe validation was successful in `us-east-2`.
- The current account experience does not provide user-managed Organizations administration.
- Do not attempt to bypass or modify AWS-managed SCPs.
- The project does not depend on Organizations for its single-account design.

## 14. Cost and test-environment strategy

### 14.1 LocalStack-first, AWS-verified

LocalStack Hobby is the primary local development and regression environment for supported emulated behaviors. It can help validate request processing, Terraform orchestration, catalog workflows, and lifecycle logic.

LocalStack does **not** establish real AWS IAM permission-boundary behavior, GitHub OIDC-to-AWS federation, actual AWS pricing, or all production AWS service semantics. Those require targeted AWS verification.

### 14.2 AWS account usage

- The current test account has approximately USD $120 in promotional credits, subject to account/provider terms and remaining balance.
- Ordinary development target: USD $0 AWS infrastructure spend.
- AWS provisioning tests are disabled unless explicitly enabled.
- AWS tests are short-lived, controlled integration tests.
- Every test provisions, verifies, destroys, and checks for remaining resources.
- Teardown reduces exposure but does not guarantee zero charges: usage may accrue before destruction.
- AWS Budgets alerts are used for visibility; they are not a hard stop.
- No paid-plan upgrade is assumed.
- The architecture must not depend on Organizations or SCP changes unavailable to the account.

### 14.3 Network topology

A production-style private ECS deployment with NAT was discussed as a possible target topology. NAT cost is undesirable for ephemeral tests. The final network design and any NAT omission/alternative must be settled and documented during Terraform module and AWS provisioning phases. Do not treat the topology as fully finalized by this document.

## 15. Drift detection

- Run nightly against all deployed requests.
- Use `terraform plan -detailed-exitcode`.
- Interpret exit codes correctly:
  - `0`: no changes.
  - `1`: error.
  - `2`: changes present.
- Exit code `2` is a drift signal only when comparing deployed infrastructure with the intended committed configuration and no expected configuration change is pending.
- Drift detection must not silently apply changes.
- Notify maintainers through Slack or email; provider and exact notification payload remain implementation choices.
- Record the request, environment, source revision, run time, result, and relevant evidence.
- Test detection by making a controlled external change and observing the plan result.

## 16. Teardown and offboarding

The original scope allows a second YAML flag or a separate PR. The exact request syntax will be chosen during implementation.

Required behavior:
- identify the exact request and environment;
- map it to the correct state;
- authorize the destroy operation;
- prevent cross-environment or wrong-request destruction;
- run controlled `terraform destroy`;
- preserve destroy output and errors;
- verify expected resources are absent;
- report remaining/orphaned billable resources;
- retain teardown evidence.

Do not destroy shared backend resources as part of an application request teardown.

## 17. Evidence and auditability

Preserve evidence for:
- request validation accepted/rejected outcomes;
- Terraform plan identity/revision and integrity check;
- Policy Engine evaluation and violation details;
- Infracost estimate;
- Cost Gate PASS/DENY/ERROR;
- production approval;
- OIDC identity and role assumption;
- environment-isolation denial tests;
- apply result;
- drift detection;
- teardown and post-destroy absence verification.

Do not publish secrets, OIDC tokens, AWS credentials, sensitive Terraform state, or sensitive plan values in ordinary logs or public PR comments.

## 18. Known open design items

These are intentionally not presented as settled decisions:

1. Canonical request YAML key spelling and exact schema.
2. Required tag names, values, and which are generated/controlled by the platform.
3. Exact VPC/subnet/routing design and NAT strategy.
4. Final resource limits and per-request quotas.
5. Backend bootstrap and state-bucket/table protections.
6. Exact Terraform module structure and versioning approach.
7. Final least-privilege VPC/ECS/S3 IAM permissions and tag-manipulation controls.
8. Exact Slack/email provider and notification format.
9. Teardown request syntax (flag vs separate PR).
10. Exact pinned commit SHAs for Policy Engine and Cost Gate at implementation time.
11. Final GitHub workflow job topology and artifact integrity mechanism.
12. Final cost thresholds and how they map to the Cost Gate policy configuration.

These items must be resolved in the phase where they are implemented and added to `decisions.md`.

## 19. Architecture acceptance

This architecture is the Phase 0 baseline. It is not proof that the platform is implemented. Implementation evidence is tracked in `PLAN.md` and later phase records.

Architecture acceptance requires:
- clear component ownership and boundaries;
- independent mandatory security and cost gates;
- immutable plan/revision approval model;
- OIDC and environment-specific IAM authorization design;
- separated state and teardown target verification;
- explicit LocalStack/AWS evidence boundaries;
- documented cost and resource constraints;
- no unresolved ambiguity represented as a finalized decision.
