# Terraform AWS Multi-Tier Infrastructure

A production-ready Terraform project that creates a complete AWS infrastructure with a MySQL RDS database, EC2 compute instance, and VPC networking with security group isolation.

## What This Does

This project demonstrates **infrastructure as code** by building a real, working AWS environment from a single `terraform apply` command. Everything is version-controlled, reproducible, and destroyable.

**Resources created:**
- 1 VPC (isolated network)
- 2 subnets across different availability zones (RDS requirement)
- 1 EC2 instance (application server)
- 1 RDS MySQL database (data layer)
- 2 security groups with dependency-based access control (EC2 can reach RDS, nothing else can)

## Quick Start

### Prerequisites
- AWS account with CLI credentials configured (`aws s3 ls` should work)
- Terraform installed (`terraform version` to verify)
- Git (for version control)

### Deploy
```bash
git clone <this-repo>
cd terraform-learn
terraform init
terraform apply
```

Type `yes` when prompted. Takes ~5 minutes.

### Verify
Check your AWS console:
- Go to **VPC → VPCs** — you'll see `vpc-xxx` with CIDR `10.0.0.0/16`
- Go to **EC2 → Instances** — one running instance
- Go to **RDS → Databases** — one MySQL instance
- Go to **EC2 → Security Groups** — two groups (`ec2-sg` and `rds-sg`)

### Get Outputs
```bash
terraform output
```

Returns:
- `rds_endpoint`: Connection string for the MySQL database
- `ec2_public_ip`: Public IP of the EC2 instance (will be empty if not in public subnet)

### Destroy (Clean Up)
```bash
terraform destroy
```

Type `yes`. All resources deleted in ~2 minutes. **No manual cleanup needed.**

---

## Architecture

```
┌─────────────────────────────────────────────────┐
│            AWS VPC (10.0.0.0/16)                │
│                                                 │
│  ┌──────────────────────────────────────────┐  │
│  │ Subnet 1: 10.0.1.0/24 (us-east-1a)       │  │
│  │                                          │  │
│  │  ┌──────────────────────────────────┐   │  │
│  │  │ EC2 Instance (t2.micro)          │   │  │
│  │  │ Security Group: ec2-sg           │   │  │
│  │  └──────────────────────────────────┘   │  │
│  └──────────────────────────────────────────┘  │
│                       ↓                         │
│                  Port 3306/TCP                  │
│                       ↓                         │
│  ┌──────────────────────────────────────────┐  │
│  │ Subnet 2: 10.0.2.0/24 (us-east-1b)       │  │
│  │                                          │  │
│  │  ┌──────────────────────────────────┐   │  │
│  │  │ RDS MySQL Database               │   │  │
│  │  │ Security Group: rds-sg           │   │  │
│  │  │ (only allows traffic from ec2-sg)│   │  │
│  │  └──────────────────────────────────┘   │  │
│  └──────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘
```

### Why This Matters

**Security Group Isolation**: The RDS security group has one ingress rule:
- Protocol: TCP
- Port: 3306
- Source: `aws_security_group.ec2.id` (the EC2 instance's security group)

This means **only the EC2 instance can talk to the database**. Nothing else on the internet can reach it. This is how real production infrastructure works.

**Subnet Distribution**: RDS requires at least 2 subnets in different availability zones for redundancy. Terraform would fail if you tried with just 1.

**Dependency Graph**: Terraform automatically figures out:
1. VPC must exist first
2. Subnets depend on VPC
3. Security groups depend on VPC
4. RDS depends on security group + subnet group
5. EC2 depends on security group + subnet

You don't specify this order—Terraform reads your resource references and builds it.

---

## File Structure

```
terraform-learn/
├── rds.tf              # All resource definitions
├── terraform.tfstate   # State file (git-ignored in production)
├── .terraform/         # Downloaded provider plugins
├── .terraform.lock.hcl # Dependency lock file
└── README.md           # This file
```

### rds.tf Breakdown

- **data "aws_ami"**: Looks up the latest Amazon Linux 2 AMI (no hardcoded IDs)
- **aws_vpc**: Creates isolated network
- **aws_subnet** (x2): Two subnets in different AZs
- **aws_security_group** (x2): Network access rules
- **aws_db_subnet_group**: RDS requirement (groups subnets for placement)
- **aws_db_instance**: MySQL database
- **aws_instance**: EC2 compute
- **output**: Terraform displays these after `apply`

---

## Cost

**Estimated monthly cost: ~$30-40 USD**

- RDS (db.t3.micro, 20GB): ~$20
- EC2 (t2.micro): Free tier (first 750 hrs/month)
- VPC/subnets/security groups: Free
- Data transfer: ~$1-5

**Run this only when testing.** Every minute it runs costs money. Use `terraform destroy` to stop.

---

## Key Learnings

### 1. State is Everything
The `.terraform/terraform.tfstate` file is Terraform's memory. It contains what resources exist in AWS.
- Delete state → Terraform forgets everything → `terraform apply` tries to recreate
- Corrupt state → Terraform gets confused
- Lose state → You manually own the AWS resources

**Lesson**: Always version-control state in production (use S3 backends), never delete it lightly.

### 2. Idempotency
Running `terraform apply` twice doesn't create two databases. Terraform compares state to code:
- If they match → `No changes. Infrastructure is up-to-date.`
- If they differ → Terraform fixes it

This is why destroy + fresh apply works perfectly. State is the source of truth.

### 3. Dependencies Are Automatic
You never hardcode "create VPC, then subnet, then security group." Terraform reads:
```hcl
vpc_id = aws_vpc.main.id
```
...and knows VPC must exist first. Complex infrastructure graphs are handled for you.

### 4. Reproducibility
Commit code → anyone (or you, months later) can run `terraform apply` and get identical infrastructure. No manual clicking in the console. No "did I create that security group rule?"

---

## Troubleshooting

### "Error: creating RDS DB Instance... Cannot find version X.X.X"
AWS removes old MySQL versions. Remove the `engine_version` line:
```hcl
# Delete this:
# engine_version = "8.0.35"

# Now it uses the default latest version
```

### "Error: InvalidAMIID.NotFound"
AMI IDs change over time. The `data "aws_ami"` block finds the latest automatically—don't hardcode IDs.

### "Bucket already exists" or "Resource already exists"
This means state is out of sync with AWS. Either:
1. Someone created the resource manually in the console
2. You ran `terraform apply` then lost the state file

**Fix**: `terraform import` (advanced) or `terraform destroy` + `terraform apply` fresh.

### EC2 can't reach RDS
Check:
1. Both in same VPC? (`vpc_id`)
2. Both in same subnet group? (RDS needs both subnets)
3. RDS security group has ingress rule from EC2 security group? (should be automatic in this code)

Run `terraform plan` to verify what Terraform thinks should exist.

---

## Next Steps (After This Project)

1. **Add an internet gateway** so EC2 can reach the public internet
2. **Move to remote state** (S3 backend) so multiple people can share infrastructure
3. **Use variables** instead of hardcoded values (CIDR blocks, instance types, etc.)
4. **Split into modules** (separate files for networking, compute, database)
5. **Add monitoring** (CloudWatch alarms, auto-scaling)
6. **Implement CI/CD** (GitHub Actions runs `terraform plan` on pull requests)

---

## Production Checklist

Before using this in real work:
- [ ] Store passwords in AWS Secrets Manager (not plaintext in code)
- [ ] Use remote state (S3 backend, not local `.tfstate`)
- [ ] Enable state locking (DynamoDB)
- [ ] Use `terraform plan` in a code review before `apply`
- [ ] Tag all resources (cost tracking, ownership)
- [ ] Set up `terraform destroy` guards (prevent accidental deletion)
- [ ] Encrypt RDS database
- [ ] Put EC2 in an autoscaling group
- [ ] Add load balancer in front of EC2

---

## Resources

- [Terraform AWS Provider Docs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Terraform State Management](https://www.terraform.io/language/state)
- [AWS VPC Concepts](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [RDS Subnet Groups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSSubnets.html)

---

## License

MIT — use freely, modify as needed.

---

**Built with Terraform 1.9+**