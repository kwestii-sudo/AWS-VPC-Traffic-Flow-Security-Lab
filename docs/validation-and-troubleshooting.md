# Validation and troubleshooting record

This document separates **what was observed** from general security explanations and improvements.

## IAM permissions during subnet configuration

**Observed:** AWS showed `not authorized to perform: ec2:DescribeCoipPools` while the IAM lab user opened **Edit subnet settings**. The error named an identity-based policy decision. See [`10-iam-permission-troubleshooting.png`](../screenshots/10-iam-permission-troubleshooting.png).

**Interpretation:** This was a control-plane access problem, not direct evidence that the VPC/subnet was absent or the data-plane routes were broken. The group was assigned Amazon VPC permissions; an additional describe permission was needed for this console view. Lab permissions were reviewed and amended to continue. A production administrator should use an explicit minimum action set and review policies regularly.

## CloudShell environment and EC2 Global View

**Observed in the project workflow:** Initial CloudShell access encountered an environment/permission error. After opening the regular Regional CloudShell and using the appropriate IAM permissions, the AWS CLI commands ran successfully. Global View initially could not describe Regions (`ec2:DescribeRegions`); later errors mentioned AWS Outposts subscription access rather than the VPC itself.

**Interpretation:** AWS console features often call multiple read APIs. Successful access to one feature or Region does not grant the ability to list every resource type. The screenshot evidence later shows resource inventory in Global View, including N. California and Ohio.

## Configuration verification

| Item | Evidence | Observation |
|---|---|---|
| Public VPC + subnet | 01–02 | Listed as available in `us-west-1` |
| Internet gateway | 03 | Attached to main lab VPC |
| Route table | 04–05 | Table listed; edit screen shows default route inputs; post-save result not captured |
| Security group | 06–07 | Successful creation; HTTP/TCP 80 rule visible |
| NACL | 08–09 | Creation and subnet association; inbound allow-all and catch-all deny shown |
| Ohio VPC(s) | 11–12 | Created via CLI and later inventoried by tag |
| Region inventory | 13–14 | Global View shows resources across two filtered Regions |
| Cleanup | 15–16 | Filtered `describe` queries show no remaining tagged Ohio lab resources |

## What was not verified

- No EC2 web app was launched as part of this networking project.
- No packet-level connectivity or port scan test was captured.
- The `0.0.0.0/0` route appears in **Edit routes**, not in a saved/active route status screenshot.
- Final outbound NACL rules were not captured; therefore this repo does not claim successful return-path traffic.
- Cleanup evidence covers specifically tagged Ohio resources; it does not independently validate deletion of the Northern California lab VPC.

## Next hardening steps

- Use HTTPS (TCP 443) and restricted inbound sources where practical.
- Confirm necessary ephemeral ports / both NACL directions for any actual test workload.
- Add VPC Flow Logs and capture allow/deny test results.
- Keep IAM lab permissions scoped and remove temporary grants after completion.