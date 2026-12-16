<div align="center">

# 🔐 AWS VPC Traffic Flow & Security Lab

### Route Tables · Security Groups · Network ACLs · AWS CLI · EC2 Global View

![AWS](https://img.shields.io/badge/AWS-VPC-FF9900?logo=amazonaws&logoColor=white)
![Network](https://img.shields.io/badge/Network-Traffic%20Flow-2563EB)
![Security](https://img.shields.io/badge/Security-Defense%20in%20Depth-16A34A)
![CLI](https://img.shields.io/badge/AWS-CLI-334155)
![Status](https://img.shields.io/badge/Status-Completed-16A34A)

</div>

## Project overview

I built on an existing Amazon VPC to configure **how traffic leaves a public subnet and how AWS evaluates network access**. In Northern California, I inspected the VPC and public subnet, verified an attached internet gateway, worked with a route table, created a security group allowing HTTP, and created a custom network ACL associated with the subnet.

I also completed a multi-region extension: **using AWS CloudShell / AWS CLI to create temporary networking resources in Ohio, locating resources with EC2 Global View, and verifying their cleanup from the command line**. Along the way, I troubleshot missing IAM permissions that prevented some console operations.

**Key outcome:** I practiced the difference between *routing*, *resource-level stateful filtering*, and *subnet-level stateless filtering*. This was an **infrastructure configuration lab**, not a deployed web application or penetration test.

**Project context:** NextWork's [VPC Traffic Flow and Security](https://learn.nextwork.org/projects/aws-networks-security) networking series. The documentation, architecture, explanations, and evidence organization in this repository are my own.

**Evidence:** [Screenshot index](screenshots/README.md) · [CLI commands](cli/aws-cli-commands.md) · [Validation and troubleshooting](docs/validation-and-troubleshooting.md)

## Architecture and traffic flow

![Logical AWS VPC network architecture, showing public subnet, route table, internet gateway, subnet NACL, security group, and multi-region inventory](architecture/aws-vpc-traffic-security.svg)

**How the pieces work together:** The **route table** selects a destination for packets, the **NACL** applies subnet-boundary traffic filtering, and the **security group** filters traffic associated with an instance/network interface. An internet gateway enables internet routing for eligible public resources; an instance also needs a public IP, appropriate routes, application service, and permission rules.

> **Architecture boundary:** No EC2 web server was launched for this project, and the screenshots do not show a completed end-to-end HTTP connectivity test. The architecture depicts where a future instance would fit. The route-entry screenshot shows the configuration on the **Edit routes** screen, not a separate post-save route-table verification.

## Environment at a glance

| Area | Configuration / evidence |
| --- | --- |
| Main AWS Region | `us-west-1` — N. California |
| VPC | `NextWork VPC`, `10.0.0.0/16` |
| Public subnet | `Public 1`, `10.0.0.0/24` |
| Internet gateway | `NextWork IG`, attached to the VPC |
| Route table | `NextWork route table`; local route and internet-gateway default route configured in edit screen |
| Security group | `NextWork Security Group`; HTTP/TCP `80` from `0.0.0.0/0` |
| Security group outbound | Lab setup displayed default allow-all outbound behavior |
| Custom NACL | `NextWork Network ACL`, associated with `Public 1` |
| NACL evidence | Inbound rule `100`: allow all IPv4 traffic; final `*` rule: deny |
| Bonus Region | `us-east-2` — Ohio |
| Bonus tools | AWS CloudShell, AWS CLI, EC2 Global View |
| Cleanup | Temporary Ohio VPCs and named internet gateway deleted and re-queried |

## Step-by-step implementation

### 1. Identify the VPC and public subnet

I worked in an isolated VPC named **NextWork VPC**, using CIDR block `10.0.0.0/16`. Inside it, the subnet named **Public 1** used `10.0.0.0/24`. Subnets divide a VPC address range into smaller network segments that can use different traffic policies.

![VPC shown as available in us-west-1](screenshots/01-vpc-overview.png)

*Evidence: The VPC overview identifies the lab VPC and shows that it was available.*

![Public 1 subnet and its CIDR block](screenshots/02-public-subnet.png)

*Evidence: `Public 1` appears in the subnet inventory with the expected VPC association and `10.0.0.0/24` range.*

**Why it matters:** The VPC defines the logical network boundary; the subnet defines where a workload's network interface belongs. A subnet is *public* because of routing to an internet gateway—not merely because of its name.

### 2. Verify the internet gateway

I confirmed that **NextWork IG** was attached to **NextWork VPC**. An internet gateway is the VPC's connection point for internet-routed traffic. It does not by itself expose a private-IP-only instance to the internet.

![Attached internet gateway shown in AWS](screenshots/03-internet-gateway-attached.png)

*Evidence: The console shows the internet gateway in the `Attached` state and the associated lab VPC.*

### 3. Configure traffic flow with the route table

I worked with **NextWork route table**, which contains the VPC-local route and was configured with an IPv4 internet destination in the edit interface:

| Destination | Target | Purpose |
| --- | --- | --- |
| `10.0.0.0/16` | `local` | Communication within the VPC's IPv4 range |
| `0.0.0.0/0` | `NextWork IG` | Forward otherwise unmatched IPv4 traffic toward the internet |

![AWS route table in the VPC](screenshots/04-route-table-overview.png)

![AWS edit-route configuration using 0.0.0.0/0 and an internet gateway](screenshots/05-internet-route-configuration.png)

*Evidence: Route-table overview and the edit screen showing the selected destination and target. I did not capture a distinct post-save route verification screen.*

**Why it matters:** Routing answers **where traffic should go**. It is not the same as a firewall authorization decision. A default route makes internet delivery possible for eligible instances but does not override a deny in an associated security group or NACL.

### 4. Create a resource-level security group

I created **NextWork Security Group** for the lab VPC. The configured inbound example allowed **HTTP on TCP/80 from `0.0.0.0/0`**. The creation screen also showed the default outbound allow-all rule.

![Security group form showing inbound HTTP rule and outbound settings](screenshots/06-security-group-rules-configured.png)

![Successful creation confirmation for the security group](screenshots/07-security-group-created.png)

*Evidence: The security-group creation settings and AWS success confirmation; the created group displays one inbound and one outbound permission entry.*

**Security explanation:** Security groups are **stateful** and support **allow rules**. Return traffic for an established, permitted flow is automatically allowed. This lab rule demonstrates how a public web server might accept HTTP traffic, but **open HTTP/TCP 80 to every IPv4 address is intentionally broad**. In a production deployment I would require HTTPS, minimize public exposure, and use only necessary ingress rules.

### 5. Add a subnet-level Network ACL

I created **NextWork Network ACL** and associated it with the **Public 1** subnet. The captured inbound rules show:

- **Rule 100:** allow all traffic from `0.0.0.0/0`
- **Final `*` rule:** deny any traffic not matched earlier

![Custom NACL creation and VPC selection](screenshots/08-network-acl-setup.png)

![Custom NACL associated with the public subnet, including inbound rules](screenshots/09-network-acl-associated-and-rules.png)

*Evidence: AWS confirms the subnet association, and the inbound-rules table shows rule 100 followed by the default catch-all deny.*

**Security explanation:** A NACL is **stateless**, evaluated separately for inbound and outbound traffic, and supports both allow and deny rules in ascending rule-number order. Associating a custom NACL introduces another policy enforcement point, but **the shown allow-all inbound rule is not a hardened restriction**. The screenshot does not independently document the final outbound rules or demonstrate successful web traffic; a production NACL would require explicit required traffic and return-port design.

### 6. Troubleshoot IAM authorization errors

While editing the subnet, the AWS console returned an authorization error for `ec2:DescribeCoipPools`. I used the error to distinguish a missing **identity permission** from an incorrectly configured network resource and adjusted the lab IAM permissions before continuing. I also had to address EC2 Global View discovery permissions later in the lab.

![Sanitized IAM authorization error from a subnet settings screen](screenshots/10-iam-permission-troubleshooting.png)

*Evidence: Subnet settings could not load because the IAM identity lacked a specific describe permission. The AWS account ID is redacted.*

**Why it matters:** API authorization and network packet filtering solve different problems. An IAM denial does not prove an incorrect VPC route or NACL rule. See the [troubleshooting notes](docs/validation-and-troubleshooting.md) for the diagnosis and scope of remediation.

### 7. Bonus: create and inspect networking resources in another Region

I used **AWS CloudShell and the AWS CLI** to create a temporary `new-region-VPC` in **Ohio (`us-east-2`)**, using a `10.0.0.0/24` CIDR block, and separately created `new-region-IG`. The command returned VPC and internet-gateway identifiers. A subsequent query identified additional VPCs with the same lab tag, which I later cleaned up.

![AWS CLI returned ID after creating the Ohio VPC](screenshots/11-cli-create-second-region-vpc.png)

![AWS CLI query lists temporary Ohio VPCs by tag](screenshots/12-cli-verify-region-vpcs.png)

**Why it matters:** `--region us-east-2` explicitly targets Ohio even if CloudShell itself was opened in N. California. Consistent tagging and inventory queries prevent accidental deletion of the wrong resources.

### 8. Inventory across Regions with EC2 Global View

Using **EC2 Global View**, I compared networking resources in N. California and Ohio. The Region Explorer showed VPCs, subnets, and security groups across both Regions. The summary counts below are **historical snapshots taken before cleanup**, not the current account inventory.

![Global View comparing us-west-1 and us-east-2](screenshots/13-ec2-global-view-region-inventory.png)

*Evidence: Region Explorer filtered to `us-west-1` and `us-east-2`.*

![Global View summary counts from before lab resource deletion](screenshots/14-ec2-global-view-resource-summary.png)

*Evidence: Region-level inventory and aggregate resource counts before deleting temporary resources. The tool improves visibility; it does not by itself detect malicious behavior.*

### 9. Validate resource cleanup in Ohio

To avoid leaving unused regional resources, I deleted the extra lab VPCs, re-ran `describe-vpcs` with the `new-region-VPC` name tag filter, and observed no matching rows. I separately queried the temporary gateway, deleted it, and verified an empty `[]` result when filtering by `new-region-IG`.

![CloudShell commands deleting and re-querying Ohio VPCs](screenshots/15-cli-delete-extra-vpcs.png)

![CloudShell commands deleting the named internet gateway and verifying no matches](screenshots/16-cli-delete-internet-gateway.png)

*Evidence: Both cleanup sequences show verification commands. A `NotFound` response after successful deletion is expected when querying a deleted resource by ID.*

**Scope:** The evidence supports cleanup of the named *Ohio* lab resources. It does **not** establish deletion of the original N. California `NextWork VPC`, which was handled separately after these screenshots.

## Validation: what the screenshots prove

| Check | Evidence | Result / limit |
| --- | --- | --- |
| VPC and subnet exist in N. California | Screenshots 01–02 | Both listed as available |
| Internet gateway attached | Screenshot 03 | Confirmed `Attached` |
| Route table and intended internet route | Screenshots 04–05 | Table identified; route inputs visible on edit screen, **not post-save verified** |
| Security group creation | Screenshots 06–07 | Success banner and HTTP/TCP 80 rule |
| NACL association and inbound rule | Screenshots 08–09 | Association confirmed; inbound rule 100 allow and `*` deny |
| IAM permission troubleshooting | Screenshot 10 | Specific denied API operation shown |
| Second-Region CLI creation/inventory | Screenshots 11–12 | Command output and tagged VPCs shown |
| Global View Region comparison | Screenshots 13–14 | Resource inventory visible across Regions |
| Ohio resource cleanup | Screenshots 15–16 | Empty filtered verification after delete operations |
| Web application connectivity | Not captured | **Not tested**; no EC2 web server deployed in this lab |

## Security decisions and lessons

| Control / observation | Security meaning | Production caveat |
| --- | --- | --- |
| Internet gateway and route table | Defines potential paths between public subnet and internet | Resources require correct addressing, filtering, and services |
| Security group on a workload | Stateful allow-list at resource/network-interface level | Restrict ports and sources; prefer TLS/HTTPS |
| Custom NACL associated with subnet | Separate stateless allow/deny enforcement point | Demonstration rule allowed all inbound; outbound/return flows must be planned |
| IAM user with explicit permissions | Demonstrates control-plane least privilege and troubleshooting | Grant only actions needed; avoid permanent broad policies |
| Global View | Centralized multi-region visibility | Does not replace audit logs, GuardDuty, or continuous monitoring |
| CLI cleanup verification | Makes teardown observable and repeatable | Filter by Region/tag/ID and inspect dependencies before deletion |

## Real-world network security workflow

The security lesson is to separate a potential network path from authorization of actual traffic. For an approved inbound web connection, a reviewer would check public addressing and internet-gateway routing, subnet NACL rules in both directions, the workload security group and the listening application. Stateful security-group return handling and stateless NACL return-port rules differ. These are conceptual checks; this lab did not deploy a web server or capture an end-to-end HTTP test.

| Operational situation | Investigation approach |
| --- | --- |
| Unexpected public exposure | Review routes, public IPs, security-group sources/ports and both NACL directions |
| Connection timeout | Establish whether a route exists before changing firewall controls; check the listener and response path |
| Access denied in AWS console | Investigate the denied IAM API action rather than changing packet-filter rules |
| Unexpected regional resources | Use region-specific CLI queries and tags to establish ownership before cleanup |

This prepares cloud security analysts to review configuration posture, network engineers to reason about packet paths and administrators to verify inventory. The allow-all NACL is a demonstration, not a hardened production configuration.

## Skills demonstrated

`Amazon VPC` · `CIDR / Subnetting` · `Internet Gateways` · `Route Tables` · `Security Groups` · `Network ACLs` · `Stateful vs. Stateless Filtering` · `IAM Troubleshooting` · `AWS CloudShell` · `AWS CLI` · `EC2 Global View` · `Multi-Region Inventory` · `Resource Cleanup`

## Reflection

The biggest surprise was that **making a subnet public requires more than attaching an internet gateway**: routing, IP addressing, and traffic-filtering controls all matter. I also learned that AWS console access can fail because of missing IAM API permissions, even when the underlying network resource exists.

I found the **troubleshooting and multi-region validation** most valuable because they required inspecting actual AWS errors, checking resource IDs and Regions, and verifying that temporary infrastructure was removed. This lab helped me connect networking fundamentals with practical cloud-security administration.

## Future improvements

1. Deploy a short-lived test EC2 web server, attach the security group, and demonstrate **allowed and blocked** connections with logs or commands.
2. Replace the demonstration allow-all NACL rule with protocol-, port-, and return-traffic-aware rules.
3. Enable VPC Flow Logs and use CloudWatch Logs or S3 to verify accepted/rejected flows.
4. Prefer HTTPS, minimize directly exposed workloads, and evaluate private-subnet access patterns.
5. Use infrastructure-as-code or a carefully parameterized CLI script to make the setup repeatable.

## Repository structure

```text
aws-vpc-traffic-flow-security-lab/
├── README.md
├── .gitignore
├── architecture/
│   └── aws-vpc-traffic-security.svg
├── cli/
│   └── aws-cli-commands.md
├── docs/
│   └── validation-and-troubleshooting.md
└── screenshots/
    ├── README.md
    └── 01-...png through 16-...png
```

---

**Project status:** Completed, with captured Ohio resource cleanup.  
**Author:** Kelvin Westbrook II  
**Source lab:** [NextWork — VPC Traffic Flow and Security](https://learn.nextwork.org/projects/aws-networks-security)  
**Project documentation:** [My completed NextWork — VPC Traffic Flow and Security project](https://nextwork.ai/kelvin-wii/docs/fe5ed473-5874-57e1-a58f-d9b3d652330c?s=wsctwiee)

*Screenshot account identifiers have been redacted. No access keys, passwords, or live AWS credentials are included. Images document the configuration at capture time, not a live environment.*