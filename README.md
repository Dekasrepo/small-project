# Highly Available Web Application on AWS

Terraform configuration for a simple web application served through an Application Load Balancer and an EC2 Auto Scaling Group across three Availability Zones.

This is a learning/demo project, not a production-ready reference architecture.

## Architecture

```mermaid
flowchart TD
  U[Internet users] --> ALB[Application Load Balancer]
  subgraph VPC["VPC - three Availability Zones"]
    ALB --> TG[HTTP target group]
    TG --> ASG[EC2 Auto Scaling Group]
    ASG --> A[Amazon Linux EC2]
    ASG --> B[Amazon Linux EC2]
    ASG --> C[Optional scale-out EC2]
  end
  TF[Terraform] -. manages .-> VPC
  TF -. remote state .-> S3[S3 state bucket]
```

## Resources

- VPC with DNS support and hostnames enabled.
- Three public subnets in available Availability Zones.
- Internet gateway, public route table and subnet associations.
- Internet-facing Application Load Balancer with an HTTP listener.
- Target group with HTTP health checks.
- EC2 security group allowing application traffic only from the ALB.
- Auto Scaling Group with configurable minimum, desired and maximum capacity.
- Amazon Linux 2023 launch template with Apache installed through user data.
- IMDSv2 enforcement and encrypted gp3 root volumes.
- Optional S3 remote state backend, configured separately.

## Prerequisites

- Terraform 1.10 or later.
- AWS CLI credentials for an account where you are authorized to create VPC, EC2, ELB, Auto Scaling and S3 backend resources.
- An existing S3 bucket for Terraform state. Enable versioning, encryption and S3 Block Public Access before use.

The Terraform configuration does not create the backend bucket.

## Configuration

Copy the sample variables and edit as needed:

```bash
cp terraform.tfvars.example terraform.tfvars
```

For remote state, copy the backend example and set the bucket name:

```bash
cp backend.hcl.example backend.hcl
```

Keep both local files out of Git; they are ignored by `.gitignore`.

SSH is disabled by default. If access is required, provide an existing key pair through `key_name` and a narrow trusted CIDR through `ssh_cidr_blocks` (for example, your public IP with a `/32` suffix). Never expose SSH to `0.0.0.0/0`.

## Manual workflow

Review the plan before making infrastructure changes:

```bash
terraform init -backend-config=backend.hcl
terraform fmt -check -recursive
terraform validate
terraform plan
terraform apply
```

To remove infrastructure, run `terraform destroy` manually only after reviewing the plan and confirming the target resources.

GitHub Actions runs formatting and validation only. It does not authenticate to AWS, run a plan, apply changes or destroy resources.

## Outputs

- `alb_dns_name`: Application Load Balancer DNS name.
- `autoscaling_group_name`: Auto Scaling Group name.
- `vpc_id`: VPC ID.

## Security and design limitations

- The ALB serves HTTP only; HTTPS and ACM are not configured.
- EC2 instances use public subnets and public IPs so the bootstrap script can install Apache without a NAT gateway. The instance security group only accepts inbound HTTP from the ALB. For production, place application instances in private subnets and provide controlled egress through NAT or VPC endpoints.
- SSH is disabled unless explicitly enabled with a CIDR allow-list.
- The AMI data source selects the latest matching Amazon Linux 2023 image at plan/apply time.
- The S3 state bucket must be secured and versioned. The example enables S3 lockfile state locking.
- Add HTTPS, logging, monitoring, production-grade access controls and environment-specific policies before adapting this demo for production.

## Validation scope

CI checks formatting and validates Terraform without initializing the remote backend. It does not execute an AWS plan or deploy infrastructure. No live deployment is claimed.
