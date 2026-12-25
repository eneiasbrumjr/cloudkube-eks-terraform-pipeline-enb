# CI/CD Pipeline

The workflow checks both Terraform roots without AWS credentials. Manual cloud operations remain limited to `infra/`; the bootstrap is never automatically applied.

| Trigger | Behavior |
| --- | --- |
| Pull request targeting `main`, or push to `main`, matching the workflow path filters | Format/init/validate/mock tests for `infra` and `bootstrap`, cloud-guard tests, combined advisory security report, and separate documentation artifacts |
| Manual run with `operation: validate` (default) | The same checks, without cloud authentication |
| Manual run on `main` with `operation: plan` | Checks, AWS authentication, remote-state verification, and Terraform plan |
| Manual run on `main` with `operation: apply` | Checks, AWS authentication, remote-state verification, plan, and apply through the `production` environment |

A push or pull request never starts a cloud plan or apply. Test runs explicitly use `command = plan` with mocked AWS and TLS providers; they evaluate configuration without querying an AWS account. Format failures, initialization errors, validation errors, failed tests, and cloud plan errors fail their jobs.

### Reports and generated documentation

- The Trivy configuration scan remains **advisory**: findings at medium severity or above are reported without blocking this infrastructure baseline.
- The scan uses synthetic inputs from `bootstrap/terraform.tfvars.example`. Trivy applies that file to both roots; the only shared variable currently is `aws_region`, whose example value matches the workload default. This is one explicit static scenario, not validation of every deployment override.
- Trivy runs after Terraform validation through the same script used by the local security hook. Its version is pinned, and each scan uses an empty temporary cache to select bundled checks. Parsing diagnostics, scanner execution failures, and a missing or invalid SARIF report fail the job. A successful security job does not mean there are no findings.
- Generated scan reports are uploaded as `trivy-results` artifacts. Successful push and manual scans also upload SARIF to GitHub Security; pull requests use the artifact without requiring a write-capable token. A failed scan cannot publish a partial analysis to GitHub Security.
- Validation outcomes and the security finding count appear in the workflow summary.
- Terraform documentation is generated as `terraform-documentation` for the workload and `bootstrap-terraform-documentation` for the bootstrap. The workflow does not commit or push generated changes into a branch.
- Saved Terraform plans remain in the apply runner and are not published as artifacts.

### Manual cloud operations

Before selecting `plan` or `apply` in **Actions > Terraform EKS Pipeline > Run workflow**:

1. Prepare the S3 bucket and encryption key using the separate [bootstrap](../bootstrap/README.md) or reviewed existing resources, then activate the complete backend configuration in `infra/backend.tf`. Require `encrypt = true`, `use_lockfile = true`, the correct KMS key and `allowed_account_ids`; see [REMOTE_STATE.md](REMOTE_STATE.md).
2. Prepare separate AWS IAM roles for plan and apply, review their permissions and exact OIDC trust, and configure the variables listed below. Review Terraform inputs for the same account, region and state key.
3. Select `main` and the intended operation. Other branches run the local checks but skip cloud jobs.
4. Configure required reviewers and deployment branch restrictions for the `production` environment before using `apply`. Merely naming that environment in YAML does not create those protections. Its approval precedes the plan generated inside the apply job; it is not approval of that exact saved plan.

The backend remains a commented example. Cloud operations remain blocked until identity and backend configuration are supplied. Before requesting AWS credentials, the workflow checks the required account, region and two distinct role ARNs. After initialization, it checks S3 metadata, native locking, encryption, the expected account and region, a non-empty bucket/key, and the `default` workspace. These local checks do not verify bucket ownership, actual bucket/KMS policies, versioning, recovery or effective AWS permissions.

Authentication is **OpenID Connect (OIDC) only**. Configure these GitHub Actions **variables**, not access-key secrets:

| Variable | Required value |
| --- | --- |
| `AWS_ACCOUNT_ID` | Intended AWS account, exactly 12 digits |
| `AWS_REGION` | Explicit region for the backend and Terraform provider; no default fallback |
| `AWS_PLAN_ROLE_ARN` | IAM role in that account, authorized for plan and lockfile operations |
| `AWS_APPLY_ROLE_ARN` | A different IAM role in that account, authorized for reviewed infrastructure changes |

Set repository variables so both jobs can validate the role pair. Review any `production` environment overrides against the same account and role contract. The provider receives `TF_VAR_aws_region` from the selected region. The credentials action is pinned by commit and checks the assumed account. Existing `AWS_ROLE_ARN`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and secret-scoped `AWS_REGION` settings are no longer consumed by these jobs.

Only manual cloud jobs request an OIDC token. The bootstrap defines the AWS OIDC provider, role trust and backend permissions; account-specific resource policies and GitHub settings still need operator review. [OIDC.md](OIDC.md) documents exact subjects, repository IDs and branch/environment conditions. No bootstrap resources have been provisioned or AWS deployment validated by this repository work.

See [TEST_RESULTS.md](TEST_RESULTS.md) for executed checks and their limits.
