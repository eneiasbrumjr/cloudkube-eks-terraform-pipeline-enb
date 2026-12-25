# Changelog

All notable changes to this project will be documented in this file.

The format is based on Keep a Changelog and this project follows Semantic Versioning where practical.

## [Unreleased]

### Repository rename - 2026-12-25

- Renamed the repository from `cloudkube-eks-terraform-pipeline-enb` to `cloudkube-eks-terraform-pipeline`. GitHub redirects the old URLs.
- Updated the default `github_repository`, the `Repository` tags, the expected OIDC subjects in the bootstrap tests, clone commands, badges and documentation links. Repository and owner IDs are unchanged.
- Noted in `docs/OIDC.md` that a rename can move the repository to GitHub's immutable subject format; confirm the observed subject before configuring trust. No AWS resource exists yet, so no deployed trust policy is affected.

### README overview - 2026-12-25

- Added an architecture diagram and a status table (what is validated and what is not) near the top of `README.md`.
- Moved the security posture, deployment notes and pipeline details verbatim into `docs/SECURITY_POSTURE.md`, `docs/DEPLOYMENT.md` and `docs/PIPELINE.md`; the README keeps a summary and links.
- Replaced the local contributor workflow with a link to `CONTRIBUTING.md`, updated the layout tree, and turned the document list into a table that covers every file in `docs/`.

### Documentation layout - 2026-12-25

- Moved ten reference documents from the repository root into `docs/` (architecture, compatibility, FinOps, network security, OIDC, project status, remote state, security audit and test results). Content is unchanged.
- Updated links and file mentions in `README.md`, `CONTRIBUTING.md`, `bootstrap/README.md`, Terraform comments and the cloud-configuration guard messages. `README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` and `LICENSE` stay at the root.

### Remote-state and GitHub identity bootstrap - 2026-10-23

- Added an independent operator-run Terraform root with a private, versioned S3 state bucket, customer-managed rotating KMS key, ownership/public-access controls, and HTTPS/exact-KMS upload policies.
- Separated workload and bootstrap state/lock keys, rejected collisions, and kept bootstrap state and backend administration outside routine CI role access.
- Added an explicit create/reuse choice for the GitHub OIDC provider and exact legacy/immutable subject, audience, repository ID, main-ref and production-environment trust conditions.
- Created separate plan/apply roles with scoped state/lock/KMS permissions and targeted protection policies. Optional external customer-managed API policies and a permissions boundary require operator review; defaults provide backend access only.
- Added plan-only mocked tests for bootstrap resources, generated policy JSON, input rejection and ownership choices. Preserved Terraform 1.12.2 and AWS provider 5.100.0.
- Extended automatic validation and documentation to both roots and the shared Trivy scan to repository-relative Terraform sources; preserved manual jobs for infra only.
- Added an operator runbook covering initial local state, explicit migration, GitHub configuration and recovery. Backend blocks remain commented; no AWS provisioning or deployment was performed.

### State and OIDC maintenance - 2026-10-23

- Required OpenID Connect for manual AWS jobs and removed long-lived access-key fallback. Pinned the credentials action to a reviewed release commit.
- Required an explicit account/region and distinct plan/apply role ARNs before requesting credentials; aligned the Terraform provider region with that selection.
- Strengthened initialized S3 metadata checks for native lockfiles, encryption, account, region and the default workspace, with offline regression coverage.
- Updated the fully commented backend example to native S3 locking and documented operator-owned identity, migration and recovery setup.
- Ignored common local state backup, variable JSON, backend-config and saved-plan files, including the workflow's bare `tfplan` filename.
- Breaking workflow configuration: use GitHub Actions variables `AWS_ACCOUNT_ID`, `AWS_REGION`, `AWS_PLAN_ROLE_ARN` and `AWS_APPLY_ROLE_ARN`; the previous role/access-key secrets are no longer read.
- Preserved manual/main-only execution and the `production` environment. No AWS resources, backend activation, state migration or deployment were performed; full bootstrap remains separate work.

### Effective node egress and private service paths - 2026-10-23

- Attached only the custom node security group through an explicit launch template; removed unrestricted egress from both custom groups and narrowed control-plane-to-node ports.
- Added private EC2, ECR API, ECR registry and regional STS endpoints, plus an S3 gateway policy limited to ECR layer reads and explicit additional object-read buckets.
- Added opt-ins for SSM, additional interface services, private API administration sources, specific webhook ports, SSH source groups and external HTTPS destinations.
- Enforced IMDSv2 with hop limit 1, encrypted gp3 root volumes and propagated instance/volume tags. Selected a numeric launch-template version and a unique managed-node-group name prefix.
- Made node creation wait for the required endpoints, network rules and IAM attachments; made the EBS CSI add-on wait for its IAM policy attachment.
- Expanded mocked regression coverage for actual resource wiring, traffic paths, optional resources, no-NAT/per-AZ routing and invalid combinations.
- Documented the unchanged EKS-managed control-plane SG boundary, private-endpoint costs and existing-environment migration requirements.
- Breaking defaults: NAT and SSM are off; private API access and IRSA are required; SSH needs explicit source groups. An existing node group is replaced when adopting the custom template/name prefix. The S3 endpoint policy affects all clients of the private route tables.
- Preserved Terraform/provider versions, lockfile, scanner policies and manual AWS-operation gates. No cloud deployment was performed.

### EKS compatibility and network defaults - 2026-10-23

- Set the new-cluster Kubernetes default to 1.36 and explicitly selected the AL2023 x86_64 managed-node AMI without upgrading provider versions.
- Refreshed the dated version allowlist to 1.31 through 1.37, distinguishing standard support from extended support in `COMPATIBILITY.md`.
- Disabled public API access by default and replaced advisory endpoint checks with blocking root input validations. Public access requires explicit IPv4 CIDRs; `/0`, IPv6, malformed CIDRs, and configurations with no endpoint access are rejected.
- Disabled automatic public-IP assignment in public subnets and made the private-subnet setting explicit, preserving NAT and internet-gateway routing.
- Corrected descriptions of the custom security groups and documented the remaining unrestricted-egress findings and EKS-managed group behavior.
- Added plan-only tests with mocked providers to local checks and CI.
- Raised the minimum Terraform requirement to 1.11 for plan-time provider mocks and cross-variable validation; the workflow remains on 1.12.2.
- Documented breaking defaults: existing clusters need a reviewed upgrade, AL2 node-group replacement, and administration connectivity plan before applying this configuration.

### Tooling maintenance - 2026-10-23

- Updated checkout, Terraform setup, artifact upload, and SARIF upload actions to Node24 releases pinned by commit.
- Replaced the local tfsec hook with the same Trivy script used by GitHub Actions, preserving the other hooks.
- Required Trivy 0.76.1 and an empty temporary cache for consistent bundled checks; retained advisory findings and blocking operational, parsing, and report errors.
- Required pre-commit 4.4 or newer for the local hook's current language identifier.
- Prevented failed scans from publishing partial analyses to GitHub Security.
- Updated contributor setup and local validation commands without changing Terraform or provider versions.

### Workflow repair - 2026-10-23

- Corrected unsupported secret references in workflow conditions.
- Restricted cloud plan and apply to explicit manual runs on `main`; automatic runs validate without AWS credentials.
- Made format checks and plan errors blocking.
- Required initialized S3 state before cloud operations.
- Replaced tfsec with pinned Trivy after reproducing a parser failure on existing Terraform check blocks; generated and checked SARIF output.
- Added official Linux provider checksums while preserving AWS 5.100.0 and TLS 4.2.1.
- Replaced automatic PR comments and documentation commits with summaries and generated-document artifacts.
- Scoped AWS credentials and token permissions to the jobs that need them.

### Changed
- Corrected Kubernetes resource discovery tags to use the actual EKS cluster name.
- Scoped the EKS control plane to private subnets instead of mixing public and private subnets.
- Tightened Terraform and provider version constraints and started tracking `.terraform.lock.hcl`.
- Added stronger variable validation for subnet CIDRs, scaling values, log types, and reserved tag keys.
- Updated the GitHub Actions workflow to prefer AWS OIDC with access-key fallback for compatibility.
- Rewrote repository documentation to match implemented behavior instead of aspirational claims.

### Removed
- Removed no-op variables that advertised unsupported features such as Pod Security Policy and extra add-on toggles.
