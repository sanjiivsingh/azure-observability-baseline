# Azure Observability Baseline — Operational Runbook

## 1. Overview
Centralized Azure Monitor baseline: Log Analytics workspace, diagnostic settings module (`modules/diagnostic_settings/`), KQL hunting packs (`kql/security_and_ops_pack.kql`), and alerts.

## 2. Pre-Flight Validation
```bash
terraform init -backend=false
terraform fmt -check -recursive
terraform validate
```

## 3. Operations & KQL Verification
1. After `terraform apply`, verify diagnostic settings are streaming logs to the target Log Analytics workspace.
2. Run queries from `kql/security_and_ops_pack.kql` in Log Analytics Logs blade to validate ingestion latency and alert rule triggers.
