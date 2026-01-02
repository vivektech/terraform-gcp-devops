# Terraform GCP Best Practices Checklist

Use this checklist to evaluate and improve your Terraform infrastructure.

## Security ✓

### Network Security
- [ ] SSH access restricted to specific IPs or IAP
- [ ] HTTP firewall rules limited to necessary sources
- [ ] HTTPS enabled with valid SSL certificates
- [ ] No overly permissive firewall rules (0.0.0.0/0 for sensitive ports)
- [ ] VPC flow logs enabled
- [ ] Cloud Armor (WAF) configured for public endpoints

### Identity & Access Management
- [ ] VMs use custom service accounts (not default)
- [ ] Service accounts follow principle of least privilege
- [ ] No service account keys stored in code
- [ ] IAM roles assigned at appropriate scope
- [ ] Workload Identity enabled for GKE (if applicable)

### Data Protection
- [ ] Terraform state encrypted at rest
- [ ] Terraform state stored remotely (GCS, S3, etc.)
- [ ] State locking enabled
- [ ] Secrets managed via Secret Manager (not hardcoded)
- [ ] Disk encryption enabled
- [ ] Regular backups configured

### Compliance
- [ ] Resources tagged/labeled appropriately
- [ ] Audit logging enabled (Cloud Audit Logs)
- [ ] Security scanning in CI/CD pipeline
- [ ] Policy-as-code implemented (OPA, Sentinel, etc.)

**Current Status**: 3/22 (14%)

---

## Code Quality ✓

### Terraform Structure
- [ ] Consistent file naming convention
- [ ] Logical separation of resources
- [ ] Modules used for reusable components
- [ ] Variables defined with descriptions
- [ ] Outputs documented
- [ ] No hardcoded values (use variables)

### Code Standards
- [ ] terraform fmt applied consistently
- [ ] terraform validate passes
- [ ] No commented-out code
- [ ] No spelling errors in variables/resources
- [ ] Meaningful resource names
- [ ] Version constraints specified

### Documentation
- [ ] README with setup instructions
- [ ] Architecture diagrams
- [ ] Variable documentation
- [ ] Module documentation (terraform-docs)
- [ ] CHANGELOG maintained
- [ ] Examples provided

**Current Status**: 10/18 (56%)

---

## Reliability ✓

### High Availability
- [ ] Multi-zone deployment
- [ ] Multi-region deployment (if required)
- [ ] Load balancer configured
- [ ] Auto-scaling implemented
- [ ] Health checks configured
- [ ] Graceful shutdown handling

### Disaster Recovery
- [ ] Automated backups enabled
- [ ] Backup retention policy defined
- [ ] DR runbook documented
- [ ] Regular restore testing
- [ ] RTO/RPO targets defined
- [ ] Cross-region replication (if needed)

### Monitoring & Alerting
- [ ] Cloud Monitoring enabled
- [ ] Uptime checks configured
- [ ] Alerting policies defined
- [ ] Notification channels configured
- [ ] SLIs/SLOs defined
- [ ] Dashboards created

**Current Status**: 0/18 (0%)

---

## Performance ✓

### Compute Optimization
- [ ] Right-sized machine types
- [ ] Committed use discounts evaluated
- [ ] Preemptible VMs for non-critical workloads
- [ ] Auto-scaling policies tuned
- [ ] Resource quotas appropriate

### Network Optimization
- [ ] CDN enabled for static content
- [ ] Cloud NAT for outbound traffic
- [ ] Private Google Access enabled
- [ ] Network topology optimized

**Current Status**: 1/9 (11%)

---

## Cost Management ✓

### Cost Optimization
- [ ] Resource labels for cost allocation
- [ ] Budget alerts configured
- [ ] Idle resource detection
- [ ] Auto-shutdown for dev/test environments
- [ ] Cost anomaly detection enabled
- [ ] Regular cost reviews scheduled

### Resource Management
- [ ] Lifecycle policies for storage
- [ ] Automatic cleanup of old resources
- [ ] Resource quotas defined
- [ ] Commitment analysis performed

**Current Status**: 1/10 (10%)

---

## DevOps Practices ✓

### CI/CD Pipeline
- [ ] Automated testing (terraform plan)
- [ ] Manual approval for production
- [ ] Separate apply step from plan
- [ ] Branch protection rules
- [ ] PR review required
- [ ] No auto-approve in production

### Version Control
- [ ] .gitignore configured properly
- [ ] No secrets in version control
- [ ] Meaningful commit messages
- [ ] Tagged releases
- [ ] CODEOWNERS file
- [ ] Branch naming convention

### Testing
- [ ] Unit tests (terraform validate)
- [ ] Integration tests (Terratest, Kitchen-Terraform)
- [ ] Policy tests (Conftest, OPA)
- [ ] Security scanning (tfsec, Checkov)
- [ ] Pre-commit hooks configured

**Current Status**: 5/16 (31%)

---

## Operational Excellence ✓

### Change Management
- [ ] Change approval process
- [ ] Rollback procedures documented
- [ ] Maintenance windows defined
- [ ] Change notifications automated

### Incident Response
- [ ] Runbooks for common issues
- [ ] On-call rotation defined
- [ ] Incident response plan
- [ ] Post-mortem process

### Knowledge Sharing
- [ ] Architecture decision records (ADRs)
- [ ] Onboarding documentation
- [ ] Team training materials
- [ ] Best practices guide

**Current Status**: 0/12 (0%)

---

## Environment Management ✓

### Environment Separation
- [x] Separate environments (dev/staging/prod)
- [x] Environment-specific configurations
- [ ] Environment parity maintained
- [ ] Promotion process defined
- [ ] Environment-specific access controls

### State Management
- [x] Remote state backend
- [ ] State locking enabled
- [ ] State encryption enabled
- [ ] State backup policy
- [ ] Separate state per environment

**Current Status**: 4/10 (40%)

---

## Compliance & Governance ✓

### Regulatory Compliance
- [ ] Data residency requirements met
- [ ] Compliance certifications validated
- [ ] Regular compliance audits
- [ ] Compliance reports automated

### Governance
- [ ] Resource naming standards enforced
- [ ] Tagging policies enforced
- [ ] Policy-as-code implemented
- [ ] Resource approval workflows
- [ ] Quota management

**Current Status**: 1/9 (11%)

---

## Overall Score

| Category | Score | Status |
|----------|-------|--------|
| Security | 14% | 🔴 Critical |
| Code Quality | 56% | 🟡 Needs Work |
| Reliability | 0% | 🔴 Critical |
| Performance | 11% | 🔴 Critical |
| Cost Management | 10% | 🔴 Critical |
| DevOps Practices | 31% | 🔴 Critical |
| Operational Excellence | 0% | 🔴 Critical |
| Environment Management | 40% | 🟡 Needs Work |
| Compliance & Governance | 11% | 🔴 Critical |

**Overall Score**: 19% 🔴

---

## Priority Actions

### Immediate (This Week)
1. Restrict SSH access (Security)
2. Remove auto-approve (DevOps)
3. Fix variable typo (Code Quality)
4. Add service accounts (Security)

### Short Term (This Month)
5. Implement monitoring (Reliability)
6. Add resource labels (Cost Management)
7. Enable backups (Reliability)
8. Add input validation (Code Quality)

### Medium Term (This Quarter)
9. Implement load balancer (Reliability)
10. Add automated testing (DevOps)
11. Enable compliance logging (Compliance)
12. Create runbooks (Operational Excellence)

---

## Certification Targets

### Level 1: Basic (Current)
- Infrastructure deploys successfully
- Basic security (firewalls)
- Remote state storage

### Level 2: Production-Ready
- All security fixes implemented (SSH, IAP, service accounts)
- Monitoring and alerting configured
- Backups enabled
- Manual approval for changes
- Resource tagging

### Level 3: Enterprise-Grade
- High availability (load balancer, auto-scaling)
- Multi-region deployment
- Automated testing
- Policy-as-code
- Complete documentation
- Disaster recovery tested

---

## Review Schedule

- [ ] Weekly: Security review
- [ ] Monthly: Cost optimization review
- [ ] Quarterly: Architecture review
- [ ] Annually: Compliance audit

---

## Resources

### Tools
- **Security**: tfsec, Checkov, terraform-compliance
- **Testing**: Terratest, Kitchen-Terraform
- **Documentation**: terraform-docs
- **Linting**: tflint
- **Formatting**: terraform fmt

### References
- [Google Cloud Best Practices](https://cloud.google.com/docs/terraform/best-practices-for-terraform)
- [Terraform Best Practices](https://www.terraform-best-practices.com/)
- [GCP Security Best Practices](https://cloud.google.com/security/best-practices)
- [CIS GCP Foundations Benchmark](https://www.cisecurity.org/benchmark/google_cloud_computing_platform)

---

## Notes

This checklist is based on industry best practices and should be customized for your organization's specific requirements and risk tolerance.

Last Updated: 2026-01-02
