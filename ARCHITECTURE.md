# GCP Terraform DevOps Infrastructure - Architecture Documentation

## Overview
This codebase implements a **DevOps CI/CD pipeline** for deploying infrastructure on Google Cloud Platform (GCP) using **Terraform** and **Google Cloud Build**. It follows Infrastructure as Code (IaC) principles to provision and manage cloud resources across multiple environments.

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              GitHub Repository                               │
│                         (terraform-gcp-devops)                              │
└─────────────────┬───────────────────────────────────────────────────────────┘
                  │
                  │ Git Push (branch: dev/prod)
                  │
                  ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          Google Cloud Build                                  │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                      cloudbuild.yaml                                 │   │
│  │  Steps:                                                              │   │
│  │    1. Display Branch Name                                            │   │
│  │    2. Terraform Init  (Initialize backend & providers)              │   │
│  │    3. Terraform Plan  (Preview changes)                             │   │
│  │    4. Terraform Apply (Deploy infrastructure - auto-approve)        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────┬───────────────────────────────────────────────────────────┘
                  │
                  │ Terraform State Storage
                  ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    Google Cloud Storage (GCS)                                │
│                      Bucket: gcplearn9-tfstate                              │
│                  Prefixes: env/dev, env/prod                                │
└─────────────────────────────────────────────────────────────────────────────┘

                  Terraform Provisions Resources ▼

┌─────────────────────────────────────────────────────────────────────────────┐
│                        GCP Project: gcplearn9                                │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────┐    │
│  │                    VPC Network: {name}-vpc                          │    │
│  │  ┌──────────────────────────────────────────────────────────────┐  │    │
│  │  │  Subnet: {name}-{region}-subnet                               │  │    │
│  │  │  CIDR: 10.128.0.0/20                                          │  │    │
│  │  │  Region: us-central1                                          │  │    │
│  │  │                                                                │  │    │
│  │  │  ┌──────────────────────────────────────────────────────┐    │  │    │
│  │  │  │   Compute Engine Instance                            │    │  │    │
│  │  │  │   Name: {name}-myapp1                                │    │  │    │
│  │  │  │   Machine Type: e2-micro                             │    │  │    │
│  │  │  │   Zone: us-central1-a                                │    │  │    │
│  │  │  │   OS: Debian 12                                      │    │  │    │
│  │  │  │   Disk: 10 GB                                        │    │  │    │
│  │  │  │   Tags: [ssh-tag, webserver-tag]                     │    │  │    │
│  │  │  │                                                       │    │  │    │
│  │  │  │   Startup Script:                                    │    │  │    │
│  │  │  │   - Install Nginx                                    │    │  │    │
│  │  │  │   - Deploy Web Application                           │    │  │    │
│  │  │  │                                                       │    │  │    │
│  │  │  │   ┌─────────────────────────────────────┐           │    │  │    │
│  │  │  │   │  Public IP (External)               │           │    │  │    │
│  │  │  │   └─────────────────────────────────────┘           │    │  │    │
│  │  │  └──────────────────────────────────────────────────────┘    │  │    │
│  │  └──────────────────────────────────────────────────────────────┘  │    │
│  │                                                                     │    │
│  │  Firewall Rules:                                                   │    │
│  │  ┌─────────────────────────────────────────────────────────────┐  │    │
│  │  │ 1. SSH Rule (Port 22)                                       │  │    │
│  │  │    - Source: 0.0.0.0/0                                      │  │    │
│  │  │    - Target Tags: ssh-tag                                   │  │    │
│  │  │    - Priority: 1000                                         │  │    │
│  │  └─────────────────────────────────────────────────────────────┘  │    │
│  │  ┌─────────────────────────────────────────────────────────────┐  │    │
│  │  │ 2. HTTP Rule (Port 80)                                      │  │    │
│  │  │    - Source: 0.0.0.0/0                                      │  │    │
│  │  │    - Target Tags: webserver-tag                             │  │    │
│  │  │    - Priority: 1000                                         │  │    │
│  │  └─────────────────────────────────────────────────────────────┘  │    │
│  └────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘

                                    │
                                    │ HTTP Traffic (Port 80)
                                    │ SSH Access (Port 22)
                                    ▼
                        ┌────────────────────────┐
                        │    End Users/DevOps    │
                        │       Engineers        │
                        └────────────────────────┘
```

---

## Component Breakdown

### 1. **CI/CD Pipeline (Google Cloud Build)**

**File**: `cloudbuild.yaml`

**Purpose**: Automates the deployment of infrastructure through a multi-stage pipeline.

**Stages**:
- **Stage 1 - Branch Detection**: Displays the current Git branch name
- **Stage 2 - Terraform Init**: Initializes Terraform working directory, configures backend (GCS)
- **Stage 3 - Terraform Plan**: Generates an execution plan showing what will be changed
- **Stage 4 - Terraform Apply**: Applies changes automatically if branch matches an environment (dev/prod)

**Logic**:
- If `$BRANCH_NAME` matches an environment folder (`dev` or `prod`), it deploys ONLY that environment
- If branch doesn't match, it runs init/plan on ALL environments but SKIPS apply (safety mechanism)

**Terraform Version**: 1.9.0

---

### 2. **Environment Structure**

The codebase supports multiple environments with identical structure:

#### **Development Environment** (`environments/dev/`)
- **Project**: gcplearn9
- **Region**: us-central1
- **Machine Type**: e2-micro
- **Business Division**: hr
- **State File**: `gs://gcplearn9-tfstate/env/dev`

#### **Production Environment** (`environments/prod/`)
- **Project**: gcplearn9
- **Region**: us-central1
- **Machine Type**: e2-micro
- **Business Division**: hr
- **State File**: `gs://gcplearn9-tfstate/env/prod`

**Environment Files**:
- `c1-versions.tf` - Terraform and provider version constraints
- `c2-variables.tf` - Input variable definitions
- `c3-locals.tf` - Local values for naming and tagging
- `c4-vpc.tf` - VPC and subnet configuration
- `c5-firewalls.tf` - Firewall rules
- `c6-vminstance.tf` - VM instance module invocation
- `c7-outputs.tf` - Output values (VPC ID, Subnet ID, VM External IP)
- `terraform.tfvars` - Environment-specific variable values

---

### 3. **Network Components**

#### **VPC Network**
**File**: `c4-vpc.tf`

- **Name**: `{business_division}-{environment}-vpc` (e.g., `hr-dev-vpc`)
- **Auto-create subnets**: Disabled (custom subnets)
- **Purpose**: Isolated network for each environment

#### **Subnet**
- **Name**: `{name}-{region}-subnet` (e.g., `hr-dev-us-central1-subnet`)
- **CIDR Range**: 10.128.0.0/20 (provides 4,096 IP addresses)
- **Region**: us-central1

---

### 4. **Security Components**

#### **Firewall Rules**
**File**: `c5-firewalls.tf`

1. **SSH Firewall Rule**
   - **Name**: `{name}-fwrule-allow-ssh22`
   - **Protocol**: TCP
   - **Port**: 22
   - **Source**: 0.0.0.0/0 (anywhere)
   - **Target Tags**: ssh-tag
   - **Priority**: 1000

2. **HTTP Firewall Rule**
   - **Name**: `{name}-fwrule-allow-http80`
   - **Protocol**: TCP
   - **Port**: 80
   - **Source**: 0.0.0.0/0 (anywhere)
   - **Target Tags**: webserver-tag
   - **Priority**: 1000

---

### 5. **Compute Resources**

#### **VM Instance Module**
**Location**: `modules/vminstance/`

**Configuration** (`c6-vminstance.tf`):
- **Module Source**: Local path `../../modules/vminstance`
- **Instance Name**: `{business_division}-{environment}-myapp1`
- **Machine Type**: e2-micro (2 vCPUs, 1 GB memory - burstable)
- **Zone**: us-central1-a
- **Network Tags**: ssh-tag, webserver-tag (for firewall targeting)
- **Subnet**: References the created subnet

**VM Specifications** (`modules/vminstance/main.tf`):
- **Boot Disk**: Debian 12 (10 GB)
- **External IP**: Auto-assigned via access_config
- **Startup Script**: `app1-webserver-install.sh`

#### **Startup Script** (`app1-webserver-install.sh`)
Executes on first boot:
1. Installs telnet
2. Installs Nginx web server
3. Enables Nginx service
4. Creates custom HTML pages at:
   - `/var/www/html/index.html`
   - `/var/www/html/app1/index.html`
5. Displays hostname and IP address dynamically

---

### 6. **State Management**

**Backend**: Google Cloud Storage (GCS)
**Bucket**: `gcplearn9-tfstate`
**Structure**:
- `env/dev/` - Development state files
- `env/prod/` - Production state files

**Benefits**:
- Centralized state storage
- State locking (prevents concurrent modifications)
- Team collaboration
- State versioning

---

### 7. **Naming Convention**

Uses locals for consistent naming:
```
{business_division}-{environment}-{resource}
Example: hr-dev-vpc, hr-prod-myapp1
```

---

## Purpose and Use Cases

### **What This Codebase Is For**

1. **Automated Infrastructure Deployment**: Eliminates manual GCP console work
2. **Multi-Environment Management**: Separate dev/prod with identical structure
3. **Web Application Hosting**: Deploys VM instances with pre-configured web servers
4. **CI/CD Learning/Demo**: Educational example of Terraform + Cloud Build integration
5. **Infrastructure as Code**: Version-controlled infrastructure

### **When to Use This**

- Learning GCP + Terraform + CI/CD concepts
- Building simple web application hosting on GCP
- Creating proof-of-concept environments
- Establishing a foundation for more complex infrastructure
- Demonstrating GitOps workflows

---

## Best Practices Evaluation

### ✅ **Strengths**

1. **Environment Separation**: Clear dev/prod isolation
2. **Remote State**: Uses GCS backend for state management
3. **Modular Design**: VM instance extracted into reusable module
4. **Automated CI/CD**: Cloud Build integration for automated deployments
5. **Version Pinning**: Terraform and provider versions specified
6. **Consistent Naming**: Uses locals for standardized resource names
7. **Infrastructure as Code**: All resources defined declaratively
8. **Output Values**: Key information exposed for reference

### ⚠️ **Areas Not Following Best Practices**

1. **Security Issues**:
   - SSH (port 22) open to entire internet (0.0.0.0/0) - **HIGH RISK**
   - HTTP (port 80) open to entire internet - acceptable for public web, but no HTTPS
   - No network segmentation or private subnets
   - Auto-approve on terraform apply (bypasses manual review)

2. **State Management**:
   - GCS bucket name hardcoded (should be variable)
   - No state locking configuration visible
   - No encryption configuration for state bucket

3. **Code Quality**:
   - Typo in variable name: `business_divsion` should be `business_division`
   - Commented-out code (c6-vminstance.tf:6, main.tf:11)
   - No input validation or constraints
   - Hardcoded zone in module call (should be variable)

4. **Resource Configuration**:
   - No backup/snapshot policies
   - No monitoring or alerting setup
   - No logging configuration
   - No IAM service accounts for VM (uses default compute service account)

5. **Documentation**:
   - Minimal README
   - No variable descriptions in tfvars
   - No architecture diagrams (until now!)

6. **High Availability**:
   - Single VM (no load balancing, auto-scaling, or redundancy)
   - Single zone deployment (no multi-zone/region)

7. **Secrets Management**:
   - No secrets management solution (if needed)
   - Startup script doesn't use secure credential handling

---

## Recommended Improvements

### **High Priority (Security & Reliability)**

1. **Restrict SSH Access**:
   ```hcl
   # Instead of 0.0.0.0/0, use:
   source_ranges = ["YOUR_OFFICE_IP/32"]
   # Or use IAP (Identity-Aware Proxy):
   source_ranges = ["35.235.240.0/20"]  # IAP IP range
   ```

2. **Remove Auto-Approve**:
   ```yaml
   # In cloudbuild.yaml, remove -auto-approve
   # Or add a manual approval step
   terraform apply
   ```

3. **Add HTTPS Support**:
   - Implement SSL/TLS certificates
   - Add firewall rule for port 443
   - Use Google-managed SSL certificates or Let's Encrypt

4. **Fix Typo**:
   - Rename `business_divsion` → `business_division` everywhere

5. **Enable State Locking**:
   ```hcl
   backend "gcs" {
     bucket = "gcplearn9-tfstate"
     prefix = "env/dev"
     # State locking is automatic with GCS
   }
   ```

6. **Add Service Account**:
   ```hcl
   resource "google_service_account" "vm_sa" {
     account_id = "${local.name}-vm-sa"
   }

   # Use in VM instance
   service_account {
     email  = google_service_account.vm_sa.email
     scopes = ["cloud-platform"]
   }
   ```

### **Medium Priority (Scalability & Maintainability)**

7. **Variable Validation**:
   ```hcl
   variable "environment" {
     type = string
     validation {
       condition     = contains(["dev", "staging", "prod"], var.environment)
       error_message = "Environment must be dev, staging, or prod."
     }
   }
   ```

8. **Add Tags for Cost Tracking**:
   ```hcl
   labels = {
     environment      = var.environment
     business_division = var.business_division
     managed_by       = "terraform"
     cost_center      = "engineering"
   }
   ```

9. **Parameterize Zone**:
   ```hcl
   variable "zone" {
     default = "us-central1-a"
   }
   ```

10. **Add Monitoring**:
    - Enable Cloud Monitoring
    - Set up uptime checks
    - Configure alerting policies

11. **Implement Health Checks**:
    ```hcl
    resource "google_compute_health_check" "http" {
      name = "${local.name}-health-check"
      http_health_check {
        port = 80
      }
    }
    ```

12. **Add Managed Instance Group** (for scaling):
    - Replace single VM with instance template
    - Create managed instance group
    - Add autoscaling policies
    - Implement load balancer

### **Low Priority (Enhancements)**

13. **Pre-commit Hooks**:
    - Add terraform fmt checks
    - Add terraform validate
    - Add tflint for linting

14. **Terraform Docs**:
    - Auto-generate documentation with terraform-docs

15. **Testing**:
    - Add Terratest for integration testing
    - Add policy-as-code (OPA, Sentinel)

16. **Better README**:
    - Setup instructions
    - Prerequisites
    - How to deploy
    - Architecture diagram

17. **Git Workflow Improvements**:
    - Add branch protection rules
    - Require PR approvals
    - Add CODEOWNERS file

18. **Separate Network Module**:
    - Extract VPC/subnet into separate module
    - Make it reusable across environments

19. **Add Outputs Module**:
    - Centralize all outputs
    - Add more useful outputs (URLs, etc.)

20. **Environment-specific Configurations**:
    - Different machine types per environment
    - Different scaling policies
    - Different backup policies

---

## Deployment Workflow

### Current Flow:
```
Developer → Git Push to dev/prod branch → Cloud Build Trigger
→ Terraform Init → Terraform Plan → Terraform Apply (auto)
→ Resources Created in GCP
```

### Recommended Flow:
```
Developer → Git Push to feature branch → Cloud Build Trigger
→ Terraform Init → Terraform Plan → Manual Review
→ Merge to dev → Auto-deploy to Dev → Testing
→ Merge to prod → Manual Approval → Deploy to Prod
```

---

## Cost Considerations

**Current Monthly Cost Estimate** (per environment):
- **VM Instance** (e2-micro): ~$7-10/month
- **External IP**: ~$3-4/month
- **Network Egress**: Variable (typically $0.12/GB)
- **Cloud Storage** (state): <$1/month

**Total**: ~$10-15/month per environment

**Ways to Reduce Costs**:
1. Use preemptible VMs for dev (60-90% discount)
2. Use committed use discounts for prod
3. Auto-shutdown dev instances during off-hours
4. Use Cloud NAT instead of external IPs

---

## Quick Start Commands

### Local Development:
```bash
# Navigate to environment
cd environments/dev

# Initialize Terraform
terraform init

# Plan changes
terraform plan

# Apply changes (requires approval)
terraform apply

# Destroy resources
terraform destroy
```

### Cloud Build Deployment:
```bash
# Deploy dev environment
git checkout dev
git push origin dev

# Deploy prod environment
git checkout prod
git push origin prod
```

---

## Conclusion

This is a **solid foundational infrastructure** for learning and simple deployments, but **requires security hardening** before production use. The architecture demonstrates good practices in:
- Environment separation
- Infrastructure as Code
- CI/CD automation
- Modular design

However, it needs improvements in:
- Security (SSH access restrictions, HTTPS, service accounts)
- High availability (load balancing, auto-scaling)
- Monitoring and observability
- Code quality (remove commented code, fix typos)

**Recommended next steps**:
1. Fix security issues (SSH restrictions, remove auto-approve)
2. Add HTTPS support
3. Implement monitoring
4. Add service accounts
5. Consider managed instance groups for scalability
