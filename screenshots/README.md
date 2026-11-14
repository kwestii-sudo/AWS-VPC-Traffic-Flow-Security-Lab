# Screenshot index — AWS VPC Traffic Flow & Security

All screenshots are taken from the user's actual AWS lab session. Files were renamed in project order. AWS account-number fields and the IAM account ID in error output were masked before publication. These are historical screenshots; most temporary resources were subsequently deleted.

| File | Purpose / what it proves |
|---|---|
| [`01-vpc-overview.png`](01-vpc-overview.png) | VPC overview |
| [`02-public-subnet.png`](02-public-subnet.png) | Public 1 subnet |
| [`03-internet-gateway-attached.png`](03-internet-gateway-attached.png) | NextWork IG attached to NextWork VPC |
| [`04-route-table-overview.png`](04-route-table-overview.png) | NextWork route table |
| [`05-internet-route-configuration.png`](05-internet-route-configuration.png) | Default IPv4 route targeting the internet gateway (edit screen) |
| [`06-security-group-rules-configured.png`](06-security-group-rules-configured.png) | HTTP inbound and outbound security group settings before creation |
| [`07-security-group-created.png`](07-security-group-created.png) | Security group successfully created |
| [`08-network-acl-setup.png`](08-network-acl-setup.png) | Custom network ACL configuration |
| [`09-network-acl-associated-and-rules.png`](09-network-acl-associated-and-rules.png) | Network ACL associated with Public 1; inbound rule 100 allows traffic |
| [`10-iam-permission-troubleshooting.png`](10-iam-permission-troubleshooting.png) | IAM policy missing ec2:DescribeCoipPools |
| [`11-cli-create-second-region-vpc.png`](11-cli-create-second-region-vpc.png) | CLI VPC creation in us-east-2 |
| [`12-cli-verify-region-vpcs.png`](12-cli-verify-region-vpcs.png) | CLI inventory of Ohio VPCs |
| [`13-ec2-global-view-region-inventory.png`](13-ec2-global-view-region-inventory.png) | EC2 Global View filtered to N. California and Ohio |
| [`14-ec2-global-view-resource-summary.png`](14-ec2-global-view-resource-summary.png) | EC2 Global View resource counts before cleanup |
| [`15-cli-delete-extra-vpcs.png`](15-cli-delete-extra-vpcs.png) | CLI deletion of extra Ohio VPCs |
| [`16-cli-delete-internet-gateway.png`](16-cli-delete-internet-gateway.png) | CLI deletion and verification of Ohio IGW |

## Evidence boundaries

- `05-internet-route-configuration.png` shows the **Edit routes** form with the intended default route. It is **not** a post-save confirmation.
- `06-security-group-rules-configured.png` documents configuration inputs, while `07-security-group-created.png` captures actual creation success.
- `09-network-acl-associated-and-rules.png` shows NACL subnet association and **inbound** rules; it does not prove any final outbound rule set or end-to-end connectivity.
- `13` and `14` show **pre-cleanup** EC2 Global View inventory, so their counts should not be interpreted as the present environment.
- `15` and `16` show cleanup in **Ohio**. They do not show removal of the original Northern California VPC.

## Redaction

Solid masks hide AWS account-number fields where they appeared in the selected images. Public IP addresses, instance secrets, IAM passwords, and access keys were not intentionally included. Always review the images and metadata again before using them outside this repository.