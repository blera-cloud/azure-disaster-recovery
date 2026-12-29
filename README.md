# Azure Disaster Recovery | Cross-Region Application Architecture

**Status:** Independent architecture case study · Design only · Not deployed or tested

This project proposes a regional disaster recovery strategy for a fictional internal service at Northstar Services. It illustrates how to coordinate recovery of Azure virtual machines, an Azure SQL Database dependency, private networking, and application availability. It does not contain employer information or production configurations.

[Operational runbook: failover, reprotection and failback](RUNBOOK.md)

## 1. Business requirements

| Requirement | Proposed design target |
| --- | --- |
| Application recovery time objective (RTO) | 2 hours from service interruption to verified business functionality |
| Application VM recovery point objective (RPO) | 30 minutes, measured independently of database recovery |
| Database RPO | 5 minutes, subject to actual asynchronous replication lag and failover type |
| Access | Approved corporate users only; private ingress and database private endpoints |
| Operational ownership | Incident commander approves failover; platform, database, network and application owners verify recovery |

Targets are illustrative business objectives, not measured results or Azure SLAs. A forced regional failover can exceed the RPO; recovery is incomplete until required application functionality is confirmed.

## 2. Target architecture

```mermaid
flowchart LR
  user[Corporate clients] --> dns[Private application DNS: active region only]
  subgraph east[Primary region: East US 2]
    h1[Hub and approved hybrid route]
    lb1[Private application frontend]
    vm1[Application VMs: active]
    cache[ASR cache storage]
    pe1[SQL private endpoint]
    sql1[Azure SQL primary database]
    h1 --> lb1 --> vm1 --> pe1 --> sql1
    vm1 --> cache
  end
  subgraph central[Secondary region: Central US]
    h2[Standby hub and approved hybrid route]
    lb2[Private application frontend: standby]
    rsv[Recovery Services vault / ASR recovery plan]
    disk[ASR replica managed disks]
    vm2[Recovered app VMs: created at failover]
    pe2[SQL private endpoint]
    sql2[Azure SQL geo-secondary database]
    h2 --> lb2 --> vm2 --> pe2 --> sql2
    rsv -.-> disk
    disk -.-> vm2
  end
  dns --> h1
  dns -.->|Approved DNS cutover| h2
  cache -->|Asynchronous ASR replication| disk
  sql1 -->|SQL geo-replication| sql2
  listener[SQL failover-group read-write listener] -.-> sql1
  listener -.->|After database failover| sql2
  mon[Azure Monitor / Log Analytics / App Insights] -.-> vm1
  mon -.-> vm2
  vaultbackup[Independent backup and retention] -.-> vm1
  vaultbackup -.-> sql1
```

The application and database use different recovery mechanisms: Azure Site Recovery (ASR) replicates supported managed-disk VMs; Azure SQL Database uses a failover group and asynchronous geo-replication. The SQL connection string references the read-write listener, not a fixed server name. The application DNS record is routed to the active private frontend by an approved cutover. The diagram describes the target end state and does not represent concurrent active writes in both regions.

## 3. Platform design and implementation stages

| Design area | Decision |
| --- | --- |
| Compute | Protect app VMs using ASR. Pre-validate region, SKU, disk support, target compute quota and capacity; target VMs are created during failover. |
| Replication | Configure source cache storage, replica disks, approved target resource group, NIC mappings and recovery-point policy. Retain a selection of points based on recovery requirements. |
| Orchestration | Use an ASR recovery plan with staged app VM start, explicit prerequisites and manual approval gates. SQL failover is a coordinated database-admin step, not performed by ASR. |
| Private networking | Pre-create target hub, workload subnet, frontend, routes, firewall/NSG rules and hybrid connectivity. Keep CIDRs distinct; no unreviewed public exposure. |
| DNS | Confirm private zone links and resolvers for both regions; create private endpoints for both SQL logical servers and use the failover-group listener. Test resolution from actual clients before cutover. |
| Database | Configure Azure SQL failover group with customer-managed failover policy for controlled coordination; monitor lag, capacity and replication health. Verify identities, necessary logins and server-level configuration on the partner. |
| Security | Least-privilege operator access, managed identity where supported, Key Vault authorization, certificate availability, private access and audit logs in both regions. |
| Backup | ASR is replication, not a substitute for backups. Azure Backup and Azure SQL point-in-time/long-term retention policies address deletion, corruption and other recovery scenarios. Test recovery independently. |
| Monitoring | Track ASR health, recovery-point age, replication errors, SQL replication/availability, private frontend/backend health and app-level synthetic transactions. |
| Cost | Budget for replicated disks, cache writes, vault protection, backup retention, network infrastructure, secondary SQL compute, temporary test VMs and failover compute. Compare cold/warm/hot alternatives for criticality. |

### Example addressing (fictional)

| Region | Network | CIDR |
| --- | --- | --- |
| East US 2 | Hub | 10.80.0.0/16 |
| East US 2 | App | 10.81.0.0/16 |
| Central US | Hub | 10.82.0.0/16 |
| Central US | App | 10.83.0.0/16 |
| Central US | Isolated test VNet | 10.84.0.0/16 |

Application, frontend and private endpoint subnets must be sized and validated before deployment. Network peering, routing and DNS are deliberate configurations; ASR does not automatically reproduce every shared platform service.

## 4. Recovery strategy

- **Readiness:** Verify replication, restore points, target capacity, network/security parity, DNS, dependency maps, application credentials and independent backups.
- **Isolated exercise:** Use ASR test failover with a dedicated test VNet and a synthetic database. Do not switch the live SQL listener or production DNS. Clean up the test failover in ASR afterward.
- **Regional failover:** Incident commander declares disaster; freeze/fence original writers, coordinate database promotion and app recovery, validate DR privately, then switch application DNS and release traffic. ASR source shutdown is best-effort, so verify single-writer safety independently.
- **Reprotection and failback:** Commit the selected ASR recovery point only after acceptance, restore replication in reverse, confirm source-region readiness and schedule a controlled reverse cutover; reprotect primary-to-secondary afterward.

## 5. Acceptance evidence (planned; no results claimed)

| Check | Evidence expected |
| --- | --- |
| Replication | Recovery point timestamps, job IDs, healthy replication status and measured lag |
| Connectivity | Private DNS resolution, approved network routes and application-to-SQL authenticated connection |
| Functionality | Login, representative read and approved synthetic write; verify committed transaction and data integrity |
| Single writer | Original application ingress disabled/fenced and one SQL primary authoritative |
| RTO/RPO | UTC timestamped recovery log and last durable synthetic transaction; record actual downtime and data-loss interval separately |
| Operations | Monitor alerts received; failback, reverse replication and backups verified |

See [RUNBOOK.md](RUNBOOK.md) for the operational sequence and stop conditions.

## References

- [Azure-to-Azure Site Recovery architecture](https://learn.microsoft.com/en-us/azure/site-recovery/azure-to-azure-architecture)
- [Azure Site Recovery reliability](https://learn.microsoft.com/en-us/azure/reliability/reliability-site-recovery)
- [Create recovery plans](https://learn.microsoft.com/en-us/azure/site-recovery/site-recovery-create-recovery-plans)
- [Run isolated test failover](https://learn.microsoft.com/en-us/azure/site-recovery/site-recovery-test-failover-to-azure)
- [Azure-to-Azure failover](https://learn.microsoft.com/en-us/azure/site-recovery/azure-to-azure-tutorial-failover-failback)
- [Reprotect VMs](https://learn.microsoft.com/en-us/azure/site-recovery/azure-to-azure-how-to-reprotect)
- [Azure-to-Azure failback](https://learn.microsoft.com/en-us/azure/site-recovery/azure-to-azure-tutorial-failback)
- [Azure SQL Database failover groups](https://learn.microsoft.com/en-us/azure/azure-sql/database/failover-group-sql-db)
- [Configure failover groups with private endpoints](https://learn.microsoft.com/en-us/azure/azure-sql/database/failover-group-configure-sql-db)
