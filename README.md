# PlantMap Terraform Modules

Terraform modules for provisioning infrastructure to run PlantMap.

## Modules

### AWS (`modules/aws`)

Provisions a complete AWS environment including:
- VPC with public and private subnets
- RDS PostgreSQL instance
- ElastiCache Redis cluster
- S3 bucket for plant image storage

## Usage

```hcl
module "plantmap" {
  source  = "proxy.replicated.com/plantmap/plantmap-terraform/github"
  version = "1.0.0"

  name_prefix        = "plantmap-prod"
  availability_zones = ["us-east-1a", "us-east-1b"]
  db_password        = var.db_password
}
```
