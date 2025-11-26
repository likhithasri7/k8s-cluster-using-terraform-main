# AWS EKS Cluster with Terraform

This project provisions a complete Amazon Elastic Kubernetes Service (EKS) cluster using Terraform. The infrastructure includes a VPC, EKS cluster, managed node groups, and all necessary security configurations.

## 🏗️ Architecture Overview

The project creates the following AWS resources:
- **VPC** with public and private subnets across multiple AZs
- **EKS Cluster** with Kubernetes version 1.30
- **Managed Node Groups** with auto-scaling capabilities
- **Security Groups** for cluster and worker node communication
- **IAM Roles and Policies** for EKS cluster and node groups
- **KMS Keys** for encryption at rest

## 📁 Project Structure

```
k8s-cluster-using-terraform/
├── README.md                    # This file
├── versions.tf                  # Terraform and provider version constraints
├── variables.tf                 # Input variables
├── vpc.tf                       # VPC, subnets, and networking resources
├── security-groups.tf           # Security groups for worker nodes
├── eks-cluster.tf              # EKS cluster and managed node groups
├── outputs.tf                  # Output values
├── .terraform/                 # Terraform working directory (auto-generated)
├── .terraform.lock.hcl         # Provider version lock file
└── terraform.tfstate          # Terraform state file
```

## 📄 File Descriptions with Code Explanations

### `versions.tf` - Provider and Version Management
Defines the Terraform version requirements and provider configurations:

```hcl
terraform {
  required_version = ">= 0.12"
  required_providers {
    random = {
      source  = "hashicorp/random"
      version = "~> 3.1.0"
    }
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = ">=2.7.1"
    }
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
    local = {
      source  = "hashicorp/local"
      version = "~> 2.1.0"
    }
    null = {
      source  = "hashicorp/null"
      version = "~> 3.1.0"
    }
    cloudinit = {
      source  = "hashicorp/cloudinit"
      version = "~> 2.2.0"
    }
  }
}
```

**Code Breakdown:**
- **`required_version`**: Ensures Terraform >= 0.12 for module compatibility
- **`required_providers`**: Locks provider versions to prevent breaking changes
- **`~> 5.0`**: Uses pessimistic version constraint (allows 5.x but not 6.x)
- **AWS Provider v5.x**: Compatible with EKS module v20.10.0 (v6.x causes errors)
- **Multiple Providers**: Each serves specific purposes in the EKS ecosystem

### `variables.tf` - Input Variables and Configuration
Contains all configurable input variables with default values:

```hcl
variable "kubernetes_version" {
  default     = "1.30"
  description = "kubernetes version"
}

variable "vpc_cidr" {
  default     = "10.0.0.0/16"
  description = "default CIDR range of the VPC"
}

variable "aws_region" {
  default     = "us-west-1"
  description = "aws region"
}
```

**Code Breakdown:**
- **`kubernetes_version`**: 
  - Default: "1.30" (latest AWS EKS supported version)
  - Used by: EKS cluster and node groups
  - Note: String format required for EKS module
- **`vpc_cidr`**: 
  - Default: "10.0.0.0/16" (65,536 IP addresses)
  - Provides: Private IP space for entire infrastructure
  - Subnets: Carved from this CIDR block
- **`aws_region`**: 
  - Default: "us-west-1" (California region)
  - Used by: AWS provider and resource placement
  - Impact: Affects availability zones and pricing

### `vpc.tf` - Network Infrastructure and AWS Provider
Creates the foundational networking infrastructure and configures AWS provider:

```hcl
# AWS Provider Configuration
provider "aws" {
  region = var.aws_region
}

# Get all available AZs in the region
data "aws_availability_zones" "available" {}

# Generate random suffix for unique naming
locals {
  cluster_name = "anki-eks-${random_string.suffix.result}"
}

resource "random_string" "suffix" {
  length  = 8
  special = false
}

# VPC Module - Creates complete networking stack
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.7.0"

  name                 = "anki-eks-vpc"
  cidr                 = var.vpc_cidr
  azs                  = data.aws_availability_zones.available.names
  private_subnets      = ["10.0.1.0/24", "10.0.2.0/24"]
  public_subnets       = ["10.0.4.0/24", "10.0.5.0/24"]
  enable_nat_gateway   = true
  single_nat_gateway   = true
  enable_dns_hostnames = true
  enable_dns_support   = true

  # Kubernetes cluster discovery tags
  tags = {
    "kubernetes.io/cluster/${local.cluster_name}" = "shared"
  }

  # Public subnet tags for external load balancers
  public_subnet_tags = {
    "kubernetes.io/cluster/${local.cluster_name}" = "shared"
    "kubernetes.io/role/elb"                      = "1"
  }

  # Private subnet tags for internal load balancers
  private_subnet_tags = {
    "kubernetes.io/cluster/${local.cluster_name}" = "shared"
    "kubernetes.io/role/internal-elb"             = "1"
  }
}
```

**Code Breakdown:**

**Provider Block:**
```hcl
provider "aws" {
  region = var.aws_region
}
```
- Configures AWS provider to use the specified region
- All AWS resources will be created in this region

**Data Source:**
```hcl
data "aws_availability_zones" "available" {}
```
- Dynamically fetches all AZs in the current region
- Ensures high availability across multiple zones
- Adapts automatically if AZs change

**Local Values:**
```hcl
locals {
  cluster_name = "anki-eks-${random_string.suffix.result}"
}
```
- Creates unique cluster name with random suffix
- Prevents naming conflicts when deploying multiple clusters
- Format: "anki-eks-abc12345"

**VPC Module Configuration:**
- **`source`**: Uses community-maintained VPC module
- **`version`**: Pinned to 5.7.0 for stability
- **`cidr`**: 10.0.0.0/16 provides 65,536 IP addresses
- **`azs`**: Spreads resources across all available AZs
- **`private_subnets`**: For EKS nodes (no direct internet access)
  - 10.0.1.0/24 (256 IPs) - AZ 1
  - 10.0.2.0/24 (256 IPs) - AZ 2
- **`public_subnets`**: For load balancers and NAT gateway
  - 10.0.4.0/24 (256 IPs) - AZ 1  
  - 10.0.5.0/24 (256 IPs) - AZ 2
- **`single_nat_gateway`**: Cost optimization (one NAT vs per-AZ)
- **`enable_dns_*`**: Required for EKS cluster communication

**Kubernetes-Specific Tags:**
- **Cluster Discovery**: `kubernetes.io/cluster/${cluster_name} = "shared"`
- **ELB Role**: `kubernetes.io/role/elb = "1"` (public subnets)
- **Internal ELB**: `kubernetes.io/role/internal-elb = "1"` (private subnets)
- These tags help AWS Load Balancer Controller find correct subnets

### `security-groups.tf` - Network Security Configuration
Defines security groups for EKS worker nodes with specific ingress/egress rules:

```hcl
# Security group for all worker node management
resource "aws_security_group" "all_worker_mgmt" {
  name_prefix = "all_worker_management"
  vpc_id      = module.vpc.vpc_id
}

# Ingress rule - Allow inbound traffic from private networks
resource "aws_security_group_rule" "all_worker_mgmt_ingress" {
  description       = "allow inbound traffic from eks"
  from_port         = 0
  protocol          = "-1"
  to_port           = 0
  security_group_id = aws_security_group.all_worker_mgmt.id
  type              = "ingress"
  cidr_blocks = [
    "10.0.0.0/8",      # Private Class A
    "172.16.0.0/12",   # Private Class B  
    "192.168.0.0/16",  # Private Class C
  ]
}

# Egress rule - Allow all outbound traffic
resource "aws_security_group_rule" "all_worker_mgmt_egress" {
  description       = "allow outbound traffic to anywhere"
  from_port         = 0
  protocol          = "-1"
  security_group_id = aws_security_group.all_worker_mgmt.id
  to_port           = 0
  type              = "egress"
  cidr_blocks       = ["0.0.0.0/0"]
}
```

**Code Breakdown:**

**Security Group Resource:**
```hcl
resource "aws_security_group" "all_worker_mgmt" {
  name_prefix = "all_worker_management"
  vpc_id      = module.vpc.vpc_id
}
```
- **`name_prefix`**: AWS generates unique name with this prefix
- **`vpc_id`**: Associates with the VPC created by vpc module
- Purpose: Controls network traffic to/from EKS worker nodes

**Ingress Rule (Inbound Traffic):**
```hcl
from_port = 0
protocol  = "-1"  # All protocols
to_port   = 0
```
- **Port Range**: 0-0 with protocol "-1" means ALL ports and protocols
- **CIDR Blocks**: RFC 1918 private IP ranges
  - `10.0.0.0/8`: 16.7M addresses (Class A private)
  - `172.16.0.0/12`: 1M addresses (Class B private)
  - `192.168.0.0/16`: 65K addresses (Class C private)
- **Purpose**: Allows EKS control plane and other private services to communicate

**Egress Rule (Outbound Traffic):**
```hcl
cidr_blocks = ["0.0.0.0/0"]  # All destinations
```
- **Destination**: Anywhere on the internet
- **Purpose**: Allows worker nodes to:
  - Download container images from registries
  - Access AWS APIs
  - Communicate with external services
  - Install packages and updates

**Security Considerations:**
- **Ingress**: Restricted to private networks only (no direct internet access)
- **Egress**: Open for functionality (pods need internet access)
- **Defense in Depth**: Additional security at pod/namespace level via Network Policies

### `eks-cluster.tf` - EKS Cluster and Node Groups
The core EKS cluster configuration with managed node groups:

```hcl
module "eks" {
  source          = "terraform-aws-modules/eks/aws"
  version         = "20.10.0"
  cluster_name    = local.cluster_name
  cluster_version = var.kubernetes_version
  subnet_ids      = module.vpc.private_subnets

  enable_irsa = true

  tags = {
    cluster = "demo"
  }

  vpc_id = module.vpc.vpc_id

  eks_managed_node_group_defaults = {
    ami_type               = "AL2_x86_64"
    instance_types         = ["t3.medium"]
    vpc_security_group_ids = [aws_security_group.all_worker_mgmt.id]
  }

  eks_managed_node_groups = {
    node_group = {
      min_size     = 2
      max_size     = 6
      desired_size = 2
    }
  }
}
```

**Code Breakdown:**

**EKS Module Configuration:**
```hcl
source          = "terraform-aws-modules/eks/aws"
version         = "20.10.0"
```
- **Source**: Community-maintained EKS module (highly tested)
- **Version**: Pinned to prevent breaking changes
- **Functionality**: Creates 50+ AWS resources automatically

**Core Cluster Settings:**
```hcl
cluster_name    = local.cluster_name
cluster_version = var.kubernetes_version
subnet_ids      = module.vpc.private_subnets
```
- **`cluster_name`**: Uses generated name from vpc.tf locals
- **`cluster_version`**: "1.30" - latest AWS-supported Kubernetes
- **`subnet_ids`**: Places control plane ENIs in private subnets
- **Security**: Control plane not directly accessible from internet

**IRSA (IAM Roles for Service Accounts):**
```hcl
enable_irsa = true
```
- **Purpose**: Allows pods to assume IAM roles without node credentials
- **Security**: Pod-level permissions instead of node-level
- **Example**: S3 access for specific pods only

**Node Group Defaults:**
```hcl
eks_managed_node_group_defaults = {
  ami_type               = "AL2_x86_64"
  instance_types         = ["t3.medium"]
  vpc_security_group_ids = [aws_security_group.all_worker_mgmt.id]
}
```
- **`ami_type`**: Amazon Linux 2 optimized for EKS
- **`instance_types`**: 
  - t3.medium: 2 vCPU, 4 GB RAM, $30.37/month
  - Burstable performance for variable workloads
- **`vpc_security_group_ids`**: Applies custom security group from security-groups.tf

**Node Group Configuration:**
```hcl
eks_managed_node_groups = {
  node_group = {
    min_size     = 2
    max_size     = 6  
    desired_size = 2
  }
}
```
- **`min_size`**: Minimum 2 nodes for high availability
- **`max_size`**: Maximum 6 nodes for auto-scaling
- **`desired_size`**: Start with 2 nodes
- **Auto-scaling**: Based on pod resource requests and cluster utilization

**What This Creates:**
1. **EKS Control Plane**: Managed Kubernetes API servers
2. **Node Groups**: EC2 instances running kubelet
3. **IAM Roles**: For cluster and node permissions
4. **Security Groups**: For cluster-node communication
5. **Launch Template**: For consistent node configuration
6. **OIDC Provider**: For IRSA functionality

### `outputs.tf` - Exported Resource Information
Exports important resource attributes for external consumption:

```hcl
output "cluster_id" {
  description = "EKS cluster ID."
  value       = module.eks.cluster_id
}

output "cluster_endpoint" {
  description = "Endpoint for EKS control plane."
  value       = module.eks.cluster_endpoint
}

output "cluster_security_group_id" {
  description = "Security group ids attached to the cluster control plane."
  value       = module.eks.cluster_security_group_id
}

output "region" {
  description = "AWS region"
  value       = var.aws_region
}

output "oidc_provider_arn" {
  value = module.eks.oidc_provider_arn
}

# Commented out kubectl configuration command
#output "zz_update_kubeconfig_command" {
#  value = format("%s %s %s %s", "aws eks update-kubeconfig --name", module.eks.cluster_id, "--region", var.aws_region)
#}
```

**Code Breakdown:**

**Cluster Identification:**
```hcl
output "cluster_id" {
  description = "EKS cluster ID."
  value       = module.eks.cluster_id
}
```
- **Purpose**: Unique identifier for the EKS cluster
- **Usage**: Required for kubectl configuration and AWS CLI commands
- **Example Value**: "anki-eks-abc12345"

**API Server Endpoint:**
```hcl
output "cluster_endpoint" {
  description = "Endpoint for EKS control plane."
  value       = module.eks.cluster_endpoint
}
```
- **Purpose**: Kubernetes API server URL
- **Usage**: kubectl and other K8s tools connect here
- **Example**: "https://ABC123.gr7.us-west-1.eks.amazonaws.com"
- **Security**: Private endpoint (no direct internet access)

**Security Group Information:**
```hcl
output "cluster_security_group_id" {
  description = "Security group ids attached to the cluster control plane."
  value       = module.eks.cluster_security_group_id
}
```
- **Purpose**: Security group created by EKS module for control plane
- **Usage**: Referenced by additional security rules if needed
- **Function**: Controls traffic to/from EKS control plane

**Region Information:**
```hcl
output "region" {
  description = "AWS region"
  value       = var.aws_region
}
```
- **Purpose**: AWS region where resources are deployed
- **Usage**: Required for AWS CLI commands and kubectl config
- **Example**: "us-west-1"

**OIDC Provider ARN:**
```hcl
output "oidc_provider_arn" {
  value = module.eks.oidc_provider_arn
}
```
- **Purpose**: ARN of OIDC identity provider for IRSA
- **Usage**: Creating IAM roles that can be assumed by pods
- **Example**: "arn:aws:iam::123456789012:oidc-provider/oidc.eks.us-west-1.amazonaws.com/id/ABC123"

**Commented kubectl Command:**
```hcl
#output "zz_update_kubeconfig_command" {
#  value = format("%s %s %s %s", "aws eks update-kubeconfig --name", module.eks.cluster_id, "--region", var.aws_region)
#}
```
- **Purpose**: Would generate ready-to-use kubectl configuration command
- **Why Commented**: Users can manually construct this command
- **Example Output**: "aws eks update-kubeconfig --name anki-eks-abc12345 --region us-west-1"

**How to Use Outputs:**
```bash
# After terraform apply, get outputs:
terraform output

# Use specific output:
terraform output cluster_id

# Configure kubectl:
aws eks update-kubeconfig --name $(terraform output -raw cluster_id) --region $(terraform output -raw region)
```

## 🔄 Code Flow and Dependencies

### Execution Order and Dependencies
Terraform automatically resolves dependencies, but here's the logical flow:

1. **`versions.tf`** → Sets up provider requirements
2. **`variables.tf`** → Defines configurable values
3. **`vpc.tf`** → Creates networking foundation
   - Depends on: variables (region, CIDR)
   - Creates: VPC, subnets, NAT gateway, route tables
4. **`security-groups.tf`** → Creates security rules
   - Depends on: VPC ID from vpc.tf
   - Creates: Security groups for worker nodes
5. **`eks-cluster.tf`** → Creates EKS infrastructure
   - Depends on: VPC subnets, security groups, variables
   - Creates: EKS cluster, node groups, IAM roles
6. **`outputs.tf`** → Exports important values
   - Depends on: EKS module outputs, variables

### Resource Dependencies Diagram
```
variables.tf
    ↓
vpc.tf (creates VPC + subnets)
    ↓
security-groups.tf (uses VPC ID)
    ↓
eks-cluster.tf (uses subnets + security groups)
    ↓
outputs.tf (exports cluster info)
```

### Inter-file References
```hcl
# vpc.tf uses:
var.aws_region          # from variables.tf
var.vpc_cidr           # from variables.tf

# security-groups.tf uses:
module.vpc.vpc_id      # from vpc.tf

# eks-cluster.tf uses:
local.cluster_name     # from vpc.tf
var.kubernetes_version # from variables.tf
module.vpc.private_subnets         # from vpc.tf
aws_security_group.all_worker_mgmt.id  # from security-groups.tf

# outputs.tf uses:
module.eks.cluster_id          # from eks-cluster.tf
var.aws_region                 # from variables.tf
```

## 🚀 Getting Started

### Prerequisites
- AWS CLI configured with appropriate permissions
- Terraform >= 0.12 installed
- kubectl installed (for cluster management)

### Deployment Steps

1. **Clone and Navigate**
   ```bash
   git clone <repository-url>
   cd k8s-cluster-using-terraform
   ```

2. **Initialize Terraform**
   ```bash
   terraform init
   ```

3. **Review Configuration**
   ```bash
   terraform plan
   ```

4. **Deploy Infrastructure**
   ```bash
   terraform apply
   ```

5. **Configure kubectl**
   ```bash
   aws eks update-kubeconfig --region us-west-1 --name <cluster-name>
   ```

### Verification
```bash
# Check cluster status
kubectl get nodes

# Verify cluster info
kubectl cluster-info
```

## 🔧 Customization

### Changing Region
Edit `variables.tf`:
```hcl
variable "aws_region" {
  default = "us-east-1"  # Change to desired region
}
```

### Scaling Node Groups
Edit `eks-cluster.tf`:
```hcl
node_group = {
  min_size     = 3  # Increase minimum
  max_size     = 10 # Increase maximum
  desired_size = 5  # Increase desired
}
```

### Instance Types
Edit `eks-cluster.tf`:
```hcl
eks_managed_node_group_defaults = {
  instance_types = ["t3.large", "t3.xlarge"]  # Larger instances
}
```

## 💰 Cost Considerations

**Estimated Monthly Costs:**
- EKS Cluster: ~$73/month
- EC2 Instances (2x t3.medium): ~$60/month
- NAT Gateway: ~$45/month
- **Total**: ~$178/month

**Cost Optimization:**
- Use Spot instances for non-production workloads
- Implement cluster autoscaler
- Consider Fargate for serverless workloads

## 🔒 Security Features

- **Encryption at Rest**: KMS encryption for EKS secrets
- **Private Subnets**: Worker nodes in private subnets
- **Security Groups**: Restrictive ingress/egress rules
- **IAM Roles**: Least privilege access principles
- **IRSA**: Pod-level IAM permissions without node credentials

## 🧹 Cleanup

To destroy all resources:
```bash
terraform destroy
```

**⚠️ Warning**: This will permanently delete all resources and data.

## 📚 Additional Resources

- [AWS EKS Documentation](https://docs.aws.amazon.com/eks/)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest)
- [EKS Terraform Module](https://registry.terraform.io/modules/terraform-aws-modules/eks/aws/latest)
- [Kubernetes Documentation](https://kubernetes.io/docs/)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

