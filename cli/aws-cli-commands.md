# AWS CLI — Multi-Region Lab and Cleanup

The following examples reflect the CloudShell workflow used during the **bonus / secret mission**. Every command explicitly sets a Region to avoid relying on CloudShell's current context.

> **Do not re-run the create commands just to verify the lab.** `create-vpc` and `create-internet-gateway` are not idempotent and can generate duplicate resources. The original resources were removed during cleanup.

## Create a tagged VPC in Ohio (historical command)

```bash
aws ec2 create-vpc \
  --cidr-block 10.0.0.0/24 \
  --query 'Vpc.VpcId' \
  --output text \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=new-region-VPC}]' \
  --region us-east-2
```

## Create the internet gateway (historical command)

```bash
aws ec2 create-internet-gateway \
  --query 'InternetGateway.InternetGatewayId' \
  --output text \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=new-region-IG}]' \
  --region us-east-2
```

The CLI creation command does not automatically attach a gateway to a VPC; no Ohio gateway attachment is shown in the provided evidence.

## Inventory before cleanup

```bash
aws ec2 describe-vpcs \
  --region us-east-2 \
  --filters 'Name=tag:Name,Values=new-region-VPC' \
  --query 'Vpcs[].[VpcId,CidrBlock,State]' \
  --output table

aws ec2 describe-internet-gateways \
  --region us-east-2 \
  --filters 'Name=tag:Name,Values=new-region-IG' \
  --query 'InternetGateways[].[InternetGatewayId,Attachments]' \
  --output json
```

## Cleanup (commands executed during the lab)

These specific VPC IDs were identified from the lab's AWS CLI results. **Do not reuse these commands in another AWS account or against unrelated resources.**

```bash
aws ec2 delete-vpc --vpc-id vpc-076f30a21809baa95 --region us-east-2
aws ec2 delete-vpc --vpc-id vpc-0b6ed1c55a6023628 --region us-east-2

aws ec2 describe-vpcs \
  --region us-east-2 \
  --filters 'Name=tag:Name,Values=new-region-VPC' \
  --query 'Vpcs[].[VpcId,State]' \
  --output table
```

The VPC `vpc-05c265449df560c62` was also created and deleted earlier, as documented in the session. The screenshots in this repo focus on the two remaining tagged VPCs and the final empty inventory check.

The standalone Ohio internet gateway had no VPC attachment in the verification output, so it could be deleted without an explicit detach:

```bash
aws ec2 delete-internet-gateway \
  --internet-gateway-id igw-02ada8a5c8e3f0591 \
  --region us-east-2

aws ec2 describe-internet-gateways \
  --region us-east-2 \
  --filters 'Name=tag:Name,Values=new-region-IG' \
  --query 'InternetGateways[].[InternetGatewayId,Attachments]' \
  --output json
```

The final filtered gateway query returned `[]`, meaning no matching tagged gateways remained in that Region. A subsequent lookup of a deleted ID can return `InvalidInternetGatewayID.NotFound`; this is expected after deletion, not evidence that the earlier create operation failed.

## Safety notes

- The `--region` flag selects the region of the API action even if CloudShell was opened in another region.
- Inventory before delete. Confirm VPC IDs, tags, and dependent resources.
- Internet gateway attachment, network interfaces, and other dependencies may prevent deletion.
- Account ID, credentials, secrets, and temporary sign-in URLs should not be committed to GitHub.
- Use a restricted IAM identity instead of the AWS root user for lab commands.