# Security Posture

Controls implemented in the Terraform source and their known limitations. This describes configuration, not a deployed cluster; see [TEST_RESULTS.md](TEST_RESULTS.md) for what was run.

Implemented in code:

- Worker nodes run in private subnets
- Kubernetes API access is private by default; public access requires explicit, restricted IPv4 CIDRs
- Private API access is required for nodes; public opt-in requires restricted IPv4 CIDRs and rejects `/0` or ranges whose combined size covers the IPv4 address space
- Public and private subnets disable automatic public IPv4 assignment
- EKS secrets encryption can be enabled with a dedicated KMS key
- IRSA supplies the EBS CSI controller role; node metadata requires IMDSv2 with hop limit 1
- The launch template attaches only the custom node security group and encrypts the gp3 root volume
- Node egress permits the private API, explicit AWS endpoints, the regional S3 prefix list, and internal node/pod traffic; external HTTPS destinations are an empty opt-in list
- Control plane logs are configurable and sent to CloudWatch Logs
- VPC Flow Logs can be enabled
- SSH requires both an EC2 key pair and explicit source security group IDs; SSM is a separate opt-in

Important limitations:

- Administration of the private API requires VPC-connected routing, DNS, authorized Kubernetes credentials, and security-group rules allowing HTTPS from the administration host or network. This repository does not provision that access path.
- EKS still creates a primary security group on its control-plane interfaces, whose rules this module does not manage. It is excluded from the node launch template. Restricting the custom control-plane group does not remove permissions from that EKS-managed group. See [NETWORK_SECURITY.md](NETWORK_SECURITY.md) for the exact ownership boundary and traffic matrix.
- Interface endpoint policies retain AWS defaults; IAM must still authorize API calls. The S3 gateway policy allows only ECR layer reads and explicitly configured additional bucket reads, and affects every client of the associated private route tables.
- Internal node-to-node traffic is allowed. Workload segmentation and Route 53 Resolver DNS Firewall are separate controls.
- The repository does not create workload IAM roles beyond the EBS CSI driver role.
- The custom network ACL is permissive and should not be treated as a hardened network boundary.
- Backend blocks remain commented. The separate `bootstrap/` root defines backing resources and identity controls, but an operator must review, provision and migrate state before use. Its roles have backend access only until resource API policies are deliberately supplied.
