# PCI DSS Scope Review — Segmentation Gap Analysis

**Organization:** MidTech Retail Solutions (exercise scenario)  
**Prepared by:** GRC  
**Status:** Draft findings — no technical evidence or test results supplied

## Executive assessment

The supplied material is not enough to accept the claim that the corporate and management networks are segmented from the CDE. It shows zones and describes intended practices, but does not include the data-flow evidence, access rules, configuration, or test results needed to support a scope reduction.

These are **evidence gaps and conditional risks**, not confirmed technical control failures. The immediate management decision is to keep the connected and security-impacting systems in the review baseline and defer out-of-scope decisions until the evidence in each finding is reviewed. PCI SSC guidance says segmentation must be verified before relying on it to exclude systems from assessment scope; applicable requirements still depend on the system's function.

### Finding summary

| ID | Finding | Provisional risk | Priority |
|---|---|---:|---:|
| SEG-01 | Segmentation boundary is asserted but not demonstrated | High | P1 |
| SEG-02 | Payment data path and DMZ exposure are not established | High | P1 |
| SEG-03 | CDE administrative and identity paths are not evidenced | High | P1 |
| SEG-04 | Backup contents and restore paths are unknown | High | P1 |
| SEG-05 | Logging claim and account-data handling are unverified | Medium | P2 |
| SEG-06 | Patch-management path into the CDE is unknown | High | P1 |
| SEG-07 | DNS and time dependencies are not inventoried | Medium | P2 |

**Rating note:** These are preliminary scenario judgments based on potential impact and missing assurance. Likelihood and control effectiveness have not been measured, so these are not residual-risk ratings.

## SEG-01 — Segmentation boundary is asserted but not demonstrated

**Current state:** The diagram separates DMZ, corporate, CDE, and management zones and marks a claimed segmentation boundary. Documentation says the CDE is fully segmented. No current rule set, route map, internal enforcement point, or segmentation test is provided.

**Assessment:** The supplied record supports that a segmentation design is intended. It does not show that the control blocks unauthorized paths in operation. This is a confirmed evidence gap in the exercise packet; it is not proof that the network is technically flat or that a firewall rule has failed.

**Provisional risk:** **High.** If the boundary does not work as intended, the organization could exclude systems that can reach or affect the CDE, leaving scope and control coverage incomplete.

**Likely QSA challenge:** “Show me how you know systems in the corporate and management zones cannot reach the CDE or affect its security. What paths did you test?”

**Action to close:** Network Security should provide the current logical and physical topology, VLANs/routes, full relevant firewall and ACL exports, rule owners, and change history. Run and document tests from representative in-scope and proposed out-of-scope segments, including allowed and denied paths and intermediary/jump-host routes.

**Closure evidence:** Approved current diagram; rules reconciled to the diagram; dated test scope, source/destination/port results, exceptions, and remediation; independent review of the proposed exclusions.

## SEG-02 — Payment data path and DMZ exposure are not established

**Current state:** MidTech processes card payments through a web application. The web servers and load balancer are in the DMZ; the payment app is in the labeled CDE. The README's browser-to-web-to-payment example is illustrative, not an observed flow.

**Assessment:** It is not known whether PAN reaches the web servers or load balancer, whether the browser uses a hosted payment flow, where TLS terminates, or whether request bodies enter logs. The web tier therefore cannot be excluded based on the provided information.

**Provisional risk:** **High.** If the DMZ handles PAN or can influence payment capture or redirect behavior, it may transmit CHD or affect CDE security.

**Likely QSA challenge:** “Trace one transaction from card entry through authorization. Which systems see PAN, tokens, or payment references, and where is each one stored or logged?”

**Action to close:** The Payments Application Owner should lead a transaction walkthrough using synthetic data. Document each hop, payload type, TLS termination, third-party handoff, and response path. Network Security should reconcile the flow to routes and rules.

**Closure evidence:** Owner-approved flow diagram; integration and provider documentation; sanitized request/log samples; data fields and retention; configuration showing the documented path.

## SEG-03 — CDE administrative and identity paths are not evidenced

**Current state:** A jump host and AD domain controllers are shown in the corporate zone. Documentation claims all CDE administration passes through the jump host. No source endpoint list, authentication dependency, route, session record, or emergency-access path is provided.

**Assessment:** The design may centralize administration, but the scenario does not prove that it does. Corporate identity services, the jump host, and privileged source endpoints may provide direct or indirect access to the CDE.

**Provisional risk:** **High.** A compromised privileged account or access intermediary could provide a path into the CDE or change its security.

**Likely QSA challenge:** “Which accounts and endpoints can administer CDE systems? Can an administrator bypass the jump host, and how do you detect or review those sessions?”

**Action to close:** IAM and Server Operations should inventory privileged users and service accounts, identify all source endpoints, map the complete access path, and verify MFA, separate admin identities, session controls, logging, and emergency access.

**Closure evidence:** Access matrix tied to system inventory; route and firewall evidence; successful and denied access test results; privileged session records and review evidence.

## SEG-04 — Backup contents and restore paths are unknown

**Current state:** A backup server is shown in management. The scenario asks whether backups contain CHD but does not identify source systems, destinations, retention, or restore privileges.

**Assessment:** The backup server may hold CHD copies, and backup administrators may be able to restore or alter CDE systems. Neither data exposure nor management access is established.

**Provisional risk:** **High.** Unprotected copies can expose account data; a privileged restore path can affect CDE integrity and availability.

**Likely QSA challenge:** “What CDE data is included in backups, where are the copies stored, and who can restore them into the payment environment?”

**Action to close:** Backup and Data Owners should map source jobs and destinations, inspect sanitized catalogs/samples, document encryption and key custody, identify retention/deletion, and test restore permissions.

**Closure evidence:** Complete job-to-destination inventory; documented data classification; access and network rules; retention and deletion evidence; restore-test record and owner approval.

## SEG-05 — Logging claim and account-data handling are unverified

**Current state:** A log collector is shown inside the CDE and a SIEM in management. The company claims all CDE traffic is logged and monitored. No source list, event samples, coverage report, or masking evidence is supplied.

**Assessment:** “All traffic” may overstate what the logging design collects. The material also does not show whether logs contain PAN or other sensitive data, or whether the SIEM can affect CDE monitoring and evidence.

**Provisional risk:** **Medium.** Poor coverage can delay detection and weaken investigations; unmasked account data in logs creates additional exposure.

**Likely QSA challenge:** “What do you mean by all CDE traffic? Show the sources, events, alert coverage, and proof that account data is not exposed in logs.”

**Action to close:** Security Operations should define the monitoring claim precisely, map CDE sources through collector to SIEM, test representative event generation and alerting, and inspect sanitized events for account data.

**Closure evidence:** Source-to-destination map; coverage and alert tests; masked sample events; access, retention, time-sync, and tamper-protection settings.

## SEG-06 — Patch-management path into the CDE is unknown

**Current state:** WSUS is shown in management. The scenario does not identify CDE target groups, update routes, service accounts, approval controls, or update records.

**Assessment:** WSUS may be a security-impacting service if it distributes software or configuration to CDE systems. The scenario does not establish whether it has that role.

**Provisional risk:** **High if connected.** A compromised distribution or approval path could alter CDE software; an incomplete patch path could leave known weaknesses unresolved.

**Likely QSA challenge:** “Which systems receive updates from this server, and what prevents an unauthorized update from reaching the CDE?”

**Action to close:** The Patch Management Owner should identify CDE targets and routes, document approvals and service-account privileges, and reconcile a sample of update records to the CDE asset list.

**Closure evidence:** Target-group export; approved change records; update history; network rules; service-account permissions; documented exception and remediation process.

## SEG-07 — DNS and time dependencies are not inventoried

**Current state:** The scenario names no DNS or NTP servers and gives no CDE host configuration. The exercise flags both as trust relationships to investigate.

**Assessment:** Name resolution may affect where CDE services connect; time sources support reliable logs and incident timelines. The current package does not establish which services are used or whether they can affect CDE security.

**Provisional risk:** **Medium pending confirmation.** The impact depends on the hosts and controls that rely on these services.

**Likely QSA challenge:** “Which resolvers and time sources do CDE systems trust, and how are changes to those services controlled?”

**Action to close:** Infrastructure should collect DNS and NTP configuration from each CDE system, document upstream services and administration, and verify change control, access restrictions, and drift monitoring.

**Closure evidence:** Host-level configuration inventory; service ownership; network paths; administrative controls; monitoring records and documented scope determination.

## Management actions

1. **Hold scope exclusions** for the corporate and management zones until SEG-01 is closed and the connected/security-impacting services in the other findings are assessed.
2. **Resolve P1 items first:** boundary evidence, payment flow, privileged access, backups, and patch distribution. Assign an accountable owner for each evidence package.
3. **Record decisions and exceptions:** if evidence is unavailable or a dependency cannot be removed, document the resulting scope position, residual risk, and the executive who accepts that risk.
4. **Reassess ratings after evidence:** these ratings describe potential exposure today; they do not represent residual risk after controls are tested.

## References

- PCI Security Standards Council, [Guidance for PCI DSS Scoping and Network Segmentation](https://www.pcisecuritystandards.org/documents/Guidance-PCI-DSS-Scoping-and-Segmentation_v1_1.pdf), including connected and security-impacting systems and segmentation verification.
- PCI Security Standards Council, [PCI DSS requirement applicability FAQ](https://www.pcisecuritystandards.org/faqs/do-all-pci-dss-requirements-apply-to-every-system-component/).
- PCI Security Standards Council, [PCI DSS standard page](https://www.pcisecuritystandards.org/standards/PCI-DSS/).
