# Infrastructure Improvements Roadmap

## Critical Security Fixes (Do First - Sprint 1)

### 1. Restrict SSH Access
**Current State**: SSH port 22 open to 0.0.0.0/0 (entire internet)
**Risk**: High - Anyone can attempt to access your VMs
**Fix**:

**Option A - Corporate IP Restriction**:
```hcl
# environments/dev/c5-firewalls.tf
resource "google_compute_firewall" "fw_ssh" {
  name = "${local.name}-fwrule-allow-ssh22"
  allow {
    ports    = ["22"]
    protocol = "tcp"
  }
  direction     = "INGRESS"
  network       = google_compute_network.myvpc.id
  priority      = 1000
  source_ranges = ["YOUR_OFFICE_IP/32"]  # Replace with your IP
  target_tags   = ["ssh-tag"]
}
```

**Option B - Identity-Aware Proxy (IAP) - Recommended**:
```hcl
# environments/dev/c5-firewalls.tf
resource "google_compute_firewall" "fw_iap_ssh" {
  name = "${local.name}-fwrule-allow-iap-ssh"
  allow {
    ports    = ["22"]
    protocol = "tcp"
  }
  direction     = "INGRESS"
  network       = google_compute_network.myvpc.id
  priority      = 1000
  source_ranges = ["35.235.240.0/20"]  # Google IAP range
  target_tags   = ["ssh-tag"]
}
```

**Connection with IAP**:
```bash
gcloud compute ssh INSTANCE_NAME --tunnel-through-iap
```

---

### 2. Remove Auto-Approve from CI/CD

**Current State**: Terraform applies changes without human review
**Risk**: Medium - Accidental infrastructure changes could be deployed
**Fix**:

```yaml
# cloudbuild.yaml - Replace auto-approve with manual gate
- id: 'tf apply'
  name: 'hashicorp/terraform:1.9.0'
  entrypoint: 'sh'
  args:
  - '-c'
  - |
      if [ -d "environments/$BRANCH_NAME/" ]; then
        cd environments/$BRANCH_NAME
        terraform apply  # Remove -auto-approve
      else
        echo "***************************** SKIPPING APPLYING *******************************"
        echo "Branch '$BRANCH_NAME' does not represent an official environment."
        echo "*******************************************************************************"
      fi
```

**Better Alternative - Separate Apply Job**:
Create a separate Cloud Build trigger for apply that requires manual invocation:
- One trigger for PR: runs init + plan only
- One trigger for apply: manual trigger with approval

---

### 3. Fix Variable Typo

**Current State**: `business_divsion` (incorrect spelling)
**Risk**: Low - But impacts code quality
**Fix**: Rename everywhere to `business_division`

**Files to update**:
- `environments/dev/c2-variables.tf:31`
- `environments/dev/c3-locals.tf:3,5`
- `environments/dev/terraform.tfvars:5`
- `environments/prod/c2-variables.tf`
- `environments/prod/c3-locals.tf`
- `environments/prod/terraform.tfvars`

---

### 4. Add HTTPS Support

**Current State**: Only HTTP (port 80) exposed - unencrypted traffic
**Risk**: Medium - Data transmitted in clear text
**Fix**:

```hcl
# environments/dev/c5-firewalls.tf
resource "google_compute_firewall" "fw_https" {
  name = "${local.name}-fwrule-allow-https443"
  allow {
    ports    = ["443"]
    protocol = "tcp"
  }
  direction     = "INGRESS"
  network       = google_compute_network.myvpc.id
  priority      = 1000
  source_ranges = ["0.0.0.0/0"]
  target_tags   = ["webserver-tag"]
}
```

**Startup script update**:
```bash
# modules/vminstance/app1-webserver-install.sh
# Add SSL certificate installation
sudo apt install -y certbot python3-certbot-nginx
# Configure SSL (requires domain name)
```

---

### 5. Add Service Account for VM

**Current State**: VM uses default Compute Engine service account
**Risk**: Medium - Too broad permissions
**Fix**:

```hcl
# environments/dev/c6-vminstance.tf (add before module)
resource "google_service_account" "vm_sa" {
  account_id   = "${local.name}-vm-sa"
  display_name = "Service Account for ${local.name} VM"
}

resource "google_project_iam_member" "vm_logging" {
  project = var.gcp_project
  role    = "roles/logging.logWriter"
  member  = "serviceAccount:${google_service_account.vm_sa.email}"
}

resource "google_project_iam_member" "vm_monitoring" {
  project = var.gcp_project
  role    = "roles/monitoring.metricWriter"
  member  = "serviceAccount:${google_service_account.vm_sa.email}"
}

# Update module call
module "myvminstance" {
  source  = "../../modules/vminstance"
  vminstance_name = "${local.name}-myapp1"
  machine_type = var.machine_type
  zone = "us-central1-a"
  firewall_tags = [tolist(google_compute_firewall.fw_ssh.target_tags)[0], tolist(google_compute_firewall.fw_http.target_tags)[0]]
  subnetwork = google_compute_subnetwork.mysubnet.id
  service_account_email = google_service_account.vm_sa.email  # Add this
}
```

```hcl
# modules/vminstance/variables.tf (add)
variable "service_account_email" {
  description = "Service account email for VM"
  type        = string
}
```

```hcl
# modules/vminstance/main.tf (add to VM resource)
resource "google_compute_instance" "myapp1" {
  # ... existing config ...

  service_account {
    email  = var.service_account_email
    scopes = ["cloud-platform"]
  }
}
```

---

## High Priority Improvements (Sprint 2)

### 6. Add Input Validation

```hcl
# environments/dev/c2-variables.tf
variable "environment" {
  description = "Environment Variable used as a prefix"
  type = string
  default = "dev"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}

variable "gcp_region1" {
  description = "Region in which GCP Resources to be created"
  type = string
  default = "us-east1"

  validation {
    condition     = can(regex("^[a-z]+-[a-z]+[0-9]$", var.gcp_region1))
    error_message = "Region must be a valid GCP region format."
  }
}
```

---

### 7. Add Resource Labels

```hcl
# environments/dev/c3-locals.tf
locals {
  owners = var.business_division
  environment = var.environment
  name = "${var.business_division}-${var.environment}"

  common_tags = {
    environment       = local.environment
    business_division = local.owners
    managed_by        = "terraform"
    cost_center       = var.business_division
    project           = var.gcp_project
    terraform_workspace = terraform.workspace
  }
}
```

Apply to resources:
```hcl
# Example in c4-vpc.tf
resource "google_compute_network" "myvpc" {
  name = "${local.name}-vpc"
  auto_create_subnetworks = false
  labels = local.common_tags  # Add this
}
```

---

### 8. Enable Cloud Logging and Monitoring

```hcl
# environments/dev/c8-monitoring.tf (new file)
resource "google_monitoring_uptime_check_config" "http_check" {
  display_name = "${local.name}-http-uptime-check"
  timeout      = "10s"
  period       = "60s"

  http_check {
    path           = "/"
    port           = 80
    request_method = "GET"
  }

  monitored_resource {
    type = "uptime_url"
    labels = {
      project_id = var.gcp_project
      host       = module.myvminstance.vm_external_ip
    }
  }

  content_matchers {
    content = "Welcome to StackSimplify"
  }
}

resource "google_monitoring_alert_policy" "vm_down" {
  display_name = "${local.name}-vm-down-alert"
  combiner     = "OR"

  conditions {
    display_name = "VM Instance Down"

    condition_threshold {
      filter          = "resource.type = \"gce_instance\" AND resource.labels.instance_id = \"${module.myvminstance.vm_id}\""
      duration        = "60s"
      comparison      = "COMPARISON_GT"
      threshold_value = 0

      aggregations {
        alignment_period   = "60s"
        per_series_aligner = "ALIGN_RATE"
      }
    }
  }

  notification_channels = [google_monitoring_notification_channel.email.name]
}

resource "google_monitoring_notification_channel" "email" {
  display_name = "${local.name}-email-channel"
  type         = "email"

  labels = {
    email_address = "devops@example.com"  # Update this
  }
}
```

---

### 9. Add Backup Policy

```hcl
# modules/vminstance/main.tf
resource "google_compute_resource_policy" "backup_policy" {
  name   = "${var.vminstance_name}-backup-policy"
  region = var.region

  snapshot_schedule_policy {
    schedule {
      daily_schedule {
        days_in_cycle = 1
        start_time    = "04:00"  # 4 AM
      }
    }

    retention_policy {
      max_retention_days    = 7
      on_source_disk_delete = "KEEP_AUTO_SNAPSHOTS"
    }

    snapshot_properties {
      labels = {
        environment = var.environment
        backup_type = "automated"
      }
    }
  }
}

resource "google_compute_disk_resource_policy_attachment" "backup_attachment" {
  name = google_compute_resource_policy.backup_policy.name
  disk = google_compute_instance.myapp1.boot_disk[0].source
  zone = var.zone
}
```

---

### 10. Parameterize Hardcoded Values

```hcl
# modules/vminstance/variables.tf - Add new variables
variable "region" {
  description = "Region for regional resources"
  type        = string
}

variable "environment" {
  description = "Environment name"
  type        = string
}

variable "boot_disk_size" {
  description = "Boot disk size in GB"
  type        = number
  default     = 10
}

variable "boot_disk_image" {
  description = "Boot disk image"
  type        = string
  default     = "debian-cloud/debian-12"
}
```

Update module call:
```hcl
# environments/dev/c6-vminstance.tf
module "myvminstance" {
  source  = "../../modules/vminstance"
  vminstance_name = "${local.name}-myapp1"
  machine_type = var.machine_type
  zone = var.zone  # Make this a variable
  region = var.gcp_region1
  environment = var.environment
  firewall_tags = [tolist(google_compute_firewall.fw_ssh.target_tags)[0], tolist(google_compute_firewall.fw_http.target_tags)[0]]
  subnetwork = google_compute_subnetwork.mysubnet.id
}
```

---

## Medium Priority (Sprint 3)

### 11. Clean Up Commented Code

Remove all commented code:
- `environments/dev/c6-vminstance.tf:6`
- `modules/vminstance/main.tf:11`
- `environments/dev/c3-locals.tf:6`
- `environments/dev/c7-outputs.tf:12`

---

### 12. Add Pre-commit Hooks

Create `.pre-commit-config.yaml`:
```yaml
repos:
  - repo: https://github.com/antonbabenko/pre-commit-terraform
    rev: v1.88.0
    hooks:
      - id: terraform_fmt
      - id: terraform_validate
      - id: terraform_docs
      - id: terraform_tflint
```

Install:
```bash
pip install pre-commit
pre-commit install
```

---

### 13. Implement Load Balancer + MIG

Replace single VM with Managed Instance Group:

```hcl
# environments/dev/c6-compute.tf (rename from c6-vminstance.tf)

# Instance Template
resource "google_compute_instance_template" "app_template" {
  name_prefix  = "${local.name}-template-"
  machine_type = var.machine_type
  region       = var.gcp_region1

  disk {
    source_image = "debian-cloud/debian-12"
    auto_delete  = true
    boot         = true
    disk_size_gb = 10
  }

  network_interface {
    subnetwork = google_compute_subnetwork.mysubnet.id
    access_config {}
  }

  metadata_startup_script = file("../../modules/vminstance/app1-webserver-install.sh")

  tags = ["webserver-tag"]

  lifecycle {
    create_before_destroy = true
  }
}

# Health Check
resource "google_compute_health_check" "http" {
  name = "${local.name}-health-check"

  http_health_check {
    port         = 80
    request_path = "/"
  }

  check_interval_sec  = 10
  timeout_sec         = 5
  healthy_threshold   = 2
  unhealthy_threshold = 3
}

# Managed Instance Group
resource "google_compute_region_instance_group_manager" "app_mig" {
  name               = "${local.name}-mig"
  base_instance_name = "${local.name}-vm"
  region             = var.gcp_region1
  target_size        = var.min_instances

  version {
    instance_template = google_compute_instance_template.app_template.id
  }

  named_port {
    name = "http"
    port = 80
  }

  auto_healing_policies {
    health_check      = google_compute_health_check.http.id
    initial_delay_sec = 300
  }
}

# Autoscaler
resource "google_compute_region_autoscaler" "app_autoscaler" {
  name   = "${local.name}-autoscaler"
  region = var.gcp_region1
  target = google_compute_region_instance_group_manager.app_mig.id

  autoscaling_policy {
    min_replicas    = var.min_instances
    max_replicas    = var.max_instances
    cooldown_period = 60

    cpu_utilization {
      target = 0.7
    }
  }
}

# Load Balancer
resource "google_compute_global_address" "lb_ip" {
  name = "${local.name}-lb-ip"
}

resource "google_compute_backend_service" "app_backend" {
  name          = "${local.name}-backend"
  health_checks = [google_compute_health_check.http.id]

  backend {
    group           = google_compute_region_instance_group_manager.app_mig.instance_group
    balancing_mode  = "UTILIZATION"
    capacity_scaler = 1.0
  }
}

resource "google_compute_url_map" "app_lb" {
  name            = "${local.name}-lb"
  default_service = google_compute_backend_service.app_backend.id
}

resource "google_compute_target_http_proxy" "app_proxy" {
  name    = "${local.name}-http-proxy"
  url_map = google_compute_url_map.app_lb.id
}

resource "google_compute_global_forwarding_rule" "app_forwarding_rule" {
  name       = "${local.name}-forwarding-rule"
  target     = google_compute_target_http_proxy.app_proxy.id
  port_range = "80"
  ip_address = google_compute_global_address.lb_ip.address
}
```

Add variables:
```hcl
# environments/dev/c2-variables.tf
variable "min_instances" {
  description = "Minimum number of instances"
  type        = number
  default     = 1
}

variable "max_instances" {
  description = "Maximum number of instances"
  type        = number
  default     = 3
}
```

---

### 14. Add Testing with Terratest

Create `test/terraform_test.go`:
```go
package test

import (
    "testing"
    "github.com/gruntwork-io/terratest/modules/terraform"
    "github.com/stretchr/testify/assert"
)

func TestTerraformDevEnvironment(t *testing.T) {
    terraformOptions := &terraform.Options{
        TerraformDir: "../environments/dev",
    }

    defer terraform.Destroy(t, terraformOptions)
    terraform.InitAndApply(t, terraformOptions)

    vpcID := terraform.Output(t, terraformOptions, "vpc_id")
    assert.NotEmpty(t, vpcID)
}
```

---

### 15. Improve Documentation

Enhance README.md:
```markdown
# GCP Terraform DevOps Infrastructure

## Prerequisites
- Terraform >= 1.9.0
- GCP Project with billing enabled
- GCS bucket for state storage
- gcloud CLI configured

## Quick Start

### 1. Configure GCS Backend
```bash
gsutil mb gs://YOUR-BUCKET-NAME
```

### 2. Update Variables
Edit `environments/dev/terraform.tfvars`

### 3. Deploy
```bash
cd environments/dev
terraform init
terraform plan
terraform apply
```

## Architecture
See [ARCHITECTURE.md](ARCHITECTURE.md)

## Security
See [SECURITY.md](SECURITY.md) for security best practices

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md)
```

---

## Low Priority Enhancements (Backlog)

### 16. Multi-Region Deployment
- Deploy across multiple regions for disaster recovery
- Implement global load balancer

### 17. Cloud Armor (WAF)
- Add security policies
- DDoS protection
- IP allow/deny lists

### 18. VPC Flow Logs
```hcl
resource "google_compute_subnetwork" "mysubnet" {
  # ... existing config ...

  log_config {
    aggregation_interval = "INTERVAL_10_MIN"
    flow_sampling        = 0.5
    metadata             = "INCLUDE_ALL_METADATA"
  }
}
```

### 19. Secret Manager Integration
- Store secrets in GCP Secret Manager
- Reference in startup scripts

### 20. Cost Optimization
- Implement preemptible VMs for dev
- Add auto-shutdown schedules
- Budget alerts

---

## Implementation Checklist

- [ ] Sprint 1: Critical Security Fixes
  - [ ] Restrict SSH to IAP or specific IPs
  - [ ] Remove auto-approve from CI/CD
  - [ ] Fix business_division typo
  - [ ] Add HTTPS firewall rule
  - [ ] Implement VM service account

- [ ] Sprint 2: High Priority
  - [ ] Add input validation
  - [ ] Implement resource labels
  - [ ] Enable monitoring and logging
  - [ ] Add backup policies
  - [ ] Parameterize hardcoded values

- [ ] Sprint 3: Medium Priority
  - [ ] Clean up commented code
  - [ ] Add pre-commit hooks
  - [ ] Implement load balancer + MIG
  - [ ] Add infrastructure tests
  - [ ] Improve documentation

- [ ] Backlog: Low Priority
  - [ ] Multi-region deployment
  - [ ] Cloud Armor integration
  - [ ] VPC flow logs
  - [ ] Secret Manager
  - [ ] Cost optimization automation

---

## Estimated Effort

| Sprint | Effort | Timeline |
|--------|--------|----------|
| Sprint 1 (Critical) | 8-16 hours | Week 1 |
| Sprint 2 (High) | 16-24 hours | Week 2-3 |
| Sprint 3 (Medium) | 24-32 hours | Week 4-6 |
| Backlog (Low) | 40+ hours | Ongoing |

**Total Initial Investment**: 48-72 hours for critical and high-priority items
