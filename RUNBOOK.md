# Disaster recovery operating runbook

**Design-only example.** This runbook is for a fictional application. It is not an approved procedure for an existing environment. Never initiate a real failover, shutdown, DNS change, write test, or deletion without the appropriate incident/change authority and environment-specific validation.

## Roles and controls

| Role | Responsibility |
| --- | --- |
| Incident commander / change owner | Approve impact, data-loss risk, communications and recovery milestones. |
| Cloud platform owner | ASR replication, recovery plans, VM recovery/reprotection. |
| Network owner | Hybrid paths, routing, traffic controls, frontend and DNS. |
| Database owner | SQL replication health, promotion, authoritative writer, data reconciliation. |
| Application owner | Freeze/resume writes and validate expected business functionality. |

One active application writer and authoritative database primary at all times. Do not use recovered VMs to write against a live production database during an isolated drill. A successful VM boot does not mean the application has recovered.

## 1. Readiness checklist

- [ ] Confirm service scope, dependencies, RTO/RPO targets, contacts and communication plan.
- [ ] Recovery Services vault is available in a supported region outside the source; ASR protected items healthy and recovery points recent enough for agreed RPO.
- [ ] Validate target SKU/zone capacity, VM sizes, disks, permissions, resource groups, target NIC mappings and recovery plan group order.
- [ ] Validate secondary network, routes, NSGs/firewall, corporate reachability, private frontend and certificate/secrets access.
- [ ] SQL failover group configured and healthy. Partner server identities, authentication, private endpoints, DNS and connection string to read-write listener verified.
- [ ] Confirm backup retention and a usable restore path, separately from replication.
- [ ] Record latest durable synthetic transaction ID/time, known-good app response, and baseline telemetry in an approved lab before exercising recovery.

**Stop if:** replication status unknown/unhealthy, target lacks capacity, database writer cannot be determined, or required decision owner is unavailable. Escalate and document a revised recovery decision rather than assuming success.

## 2. Isolated test failover (planned practice, not executed)

1. Create or designate a separate test VNet with no production routes or live data dependencies. Use an isolated test SQL database populated with synthetic data; recovered apps must not connect to a production writer. Ensure duplicate hostnames cannot register in production DNS.
2. Recovery Services vault → Site Recovery → Recovery Plans → select approved recovery plan → Test failover. Choose the appropriate recorded recovery point and isolated test network.
3. Monitor job progress and record UTC timestamps; verify VM state, private network placement, and application services.
4. Use authorized test clients for DNS resolution, database authentication and expected synthetic read/write transaction. Confirm alerts/reporting, recovery times and limitations. Do not change live application or SQL listener DNS.
5. Record findings; select Cleanup test failover for the plan when authorized. Verify test VMs and temporary resources are removed; production replication remains healthy.

A drill only validates the paths actually exercised. A separate approved application-contingency or database failover exercise is required to validate the production SQL transition and live DNS cutover.

## 3. Actual regional recovery: controlled decision sequence

| Gate | Action | Required verification |
| --- | --- | --- |
| A. Declare incident | Assess outages and local recovery alternatives; business owner approves DR activation and potential loss. | Incident ID, UTC impact start, chosen recovery point, expected impact. |
| B. Fence writers | Stop or isolate primary app ingress and write processing where possible. Prevent its return to service without coordination. | No duplicate writer; no old application endpoints serving clients. |
| C. Prepare data tier | Database owner attempts planned/no-data-loss failover when feasible; forced failover only after explicit risk acceptance. | Failover group shows partner as primary, listener resolves privately, database writable for approved validation, measured lag/loss documented. |
| D. Recover VMs | Vault → Recovery Plans → select plan → Failover; choose recovery point. If source available, request ASR shutdown before failover. ASR shutdown failures do not guarantee source isolation. | ASR job result, recovered VM private subnet, expected service state, independent fence verified. |
| E. Validate privately | Confirm app connects to intended SQL listener and authentication works. Verify read and approved write against synthetic data in safe test path or approved transaction in production. | Successful end-to-end transaction, dependency telemetry and healthy frontend; compare eligible recovery point/last committed transaction. |
| F. Switch traffic | Network owner updates private DNS/traffic routing only after app and DB owners approve. Account for DNS TTL, caching and app connection retries. | Representative authorized clients reach DR region; original app stays fenced; alerts and logs visible. |
| G. Commit recovery | Once validated and authorized, commit ASR failover to retain chosen recovery point. | Acceptance signed; understand committing removes ability to switch among earlier ASR failover recovery points. |

Do not commit or change recovery point after new business writes without assessing data implications. If recovery fails, stop traffic release or isolate the failed frontend, preserve authoritative database and logs, and escalate to incident command. A reverse DNS change is not a safe rollback if writes occurred in a different database primary. Confirm data reconciliation and a new approved rollback plan first.

## 4. Reprotect in the reverse direction

1. Confirm original region is available; original source VM is not serving traffic. Review source disk/VM recovery state and compute permissions. Determine whether existing source data is usable; damaged/deleted source disks may require a different recovery plan.
2. Vault → Site Recovery → Replicated items or recovery plan as applicable → Re-protect. Configure replication from DR back to primary, confirm reverse cache/network mappings and prerequisites.
3. Wait for healthy reverse replication and an acceptable recovery point. Check actual status and document any remaining gap; do not prematurely reverse traffic.

## 5. Failback to the primary region

1. Schedule a controlled outage/change with all owners. Verify reverse ASR replication, original region capacity, network/DNS, SQL partner replication, backup coverage and target health. Test reverse recovery safely where practical.
2. Freeze traffic/writers on the active DR app; confirm original source VM is stopped before ASR reverse failover. Coordinate a planned SQL failover to the original server without data loss if both sides healthy; if not, pause or seek explicit data-loss-risk approval.
3. Execute ASR failback using validated recovery point and direction; verify original-region VM placement, database primary/listener, app and dependency transaction checks before reopening ingress.
4. Switch application DNS/approved route to primary; confirm evidence from representative clients and verify DR is no longer serving writes. Commit failback after acceptance.
5. Reprotect from primary to secondary and verify replication. Verify SQL replication partner, alerts, backups, cost cleanup and recovery readiness. Do not manually delete replica disks or dependencies before confirming protection and a separately approved cleanup plan.

## 6. Recovery evidence template (blank)

| Field | Record during an authorized exercise |
| --- | --- |
| Environment, incident/change ID, owners | Pending |
| Service impact UTC start / UTC functional recovery | Pending / Pending |
| Latest recoverable transaction timestamp; last acknowledged pre-impact write | Pending |
| Selected ASR recovery point, SQL replica lag/promotion type | Pending |
| Measured RTO / measured data-loss interval vs RPO target | Pending |
| DNS, connectivity, read/write evidence, alert delivery | Pending |
| Approval to commit; reprotection status and timestamp | Pending |
| Cleanup, issues and follow-up owner | Pending |

An RTO clock covers the full user-visible outage, not merely VM provisioning time. RPO is assessed from the most recent recoverable durable business data; report the actual loss interval independently of RTO. Do not infer either from a configured policy alone.
