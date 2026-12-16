# PCI DSS Scope Review — Trust Relationships

**Organization:** MidTech Retail Solutions (exercise scenario)  
**Prepared by:** GRC  
**Status:** Working assessment — dependencies and controls are unverified  
**Related note:** [Data flow and scope candidates](01-chd-data-flow-and-scope-candidates.md)

## Management view

The most consequential unresolved dependencies are privileged access, identity, patch distribution, backup/restore, and the controls that enforce the claimed network boundary. Any one of these could provide a route into the CDE or change its security. The exercise gives initial risk prompts, but it does not establish that the paths exist or that controls are effective.

The ratings below are preliminary priorities for evidence collection. They are not measured likelihoods, residual-risk ratings, or findings that a control has failed. Proposed accountable roles are suggestions for the exercise; the scenario supplies no named owners.

## Trust relationship register

| Relationship | What we know / what we do not know | GRC risk judgment | Proposed owner and closure evidence |
|---|---|---|---|
| **CDE authentication ↔ corporate AD** | AD servers are shown in the corporate zone. Whether CDE users or services authenticate through them is unknown. | **High if connected.** Compromise of a shared identity plane or privileged account could grant access or change CDE privileges. | **IAM + CDE system owners:** map authentication sources, trusts, privileged groups, MFA, service accounts, and authentication logs. Confirm whether the CDE depends on corporate AD. |
| **CDE name resolution ↔ DNS** | No DNS server or resolver is identified. | **Medium if relied upon.** A changed or compromised response could redirect CDE services or disrupt security and payment functions. | **Infrastructure owner:** collect resolver settings from CDE hosts; document forwarding, administration, and allowed paths; confirm whether the service can affect CDE security. |
| **CDE time ↔ NTP** | No time source is identified. The exercise's starting prompt rates this low. | **Low to moderate, depending on use.** Incorrect time can undermine event correlation and incident reconstruction. | **Infrastructure + Security Operations:** record host time sources, upstream dependencies, access controls, and drift monitoring; show how log timelines remain reliable. |
| **WSUS → CDE systems** | WSUS is shown in management. The target groups and route to CDE systems are unknown. | **High if it manages CDE updates.** A compromised service or approval path could change CDE software or leave known weaknesses unaddressed. | **Endpoint/patch owner:** provide CDE target groups, approval process, service accounts, network rules, change records, and sample update history. |
| **CDE → backup platform / restore path** | A backup server is shown in management. Backup contents, routes, and restore privileges are unknown. | **High if connected.** Copies may contain CHD; restore credentials or management paths may also change CDE systems. | **Backup + data owners:** provide job definitions, catalog, sanitized content evidence, encryption and key custody, retention, access, network paths, and restore-test results. |
| **CDE logs → collector / SIEM** | A Splunk forwarder is shown in CDE and a SIEM in management. The documentation claims all CDE traffic is monitored, but feeds and coverage are not shown. | **Medium pending proof.** Logs could carry account data; incomplete or alterable logs can impair detection and incident response. | **Security Operations + application owners:** map sources and destinations; provide sanitized events, masking tests, coverage, access, retention, time sync, and tamper protection. |
| **Administrator workstation → jump host → CDE** | The jump host is shown in corporate; documentation claims all CDE administration uses it. No route, source list, or session evidence is supplied. | **High if this is the access path.** A compromised endpoint, credential, or jump host may become a bridge into the CDE. | **IAM + server owners:** identify administrators and source endpoints; verify routes/rules, MFA, separate accounts, session controls, logging, and emergency access. |
| **Firewall / network controls → CDE boundary** | A Palo Alto perimeter firewall is shown; the diagram also marks a claimed segmentation boundary. The enforcing device, rules, and test results are absent. | **High until verified.** If the boundary is permissive or bypassable, the scope-reduction argument fails. | **Network Security:** provide current topology, routes, VLANs, rule exports, rule ownership/change history, and segmentation test results for allowed and denied paths. |
| **DMZ web tier / load balancer → payment app** | Web servers and a load balancer are shown in the DMZ; payment uses the web application. The actual integration and payload are unknown. | **High pending data-flow confirmation.** The web tier may transmit PAN or influence payment capture even if it does not store PAN. | **Payments application + Network Security:** trace a synthetic payment; document payloads, TLS termination, request logging, routes, and firewall rules. Classify the components from verified function and access. |
| **Privileged endpoints → jump host** | Corporate workstations are shown as a subnet, but the scenario does not identify which endpoints can administer the CDE. | **High for confirmed admin endpoints; unresolved for the subnet.** Do not apply the privileged-workstation conclusion to every corporate workstation without evidence. | **IAM + endpoint owner:** identify approved admin endpoints and users; show endpoint protections and jump-host allowlists; test that ordinary workstations cannot use the administrative path. |

## Required management decisions

- Keep these dependencies in the scope review until their owners confirm whether the paths exist and provide operating evidence.
- Do not accept “fully segmented” or “jump-host only” as a control conclusion based on the written claim alone.
- Where a system is in scope, determine requirement applicability from its actual function. PCI SSC says a requirement may be treated as not applicable only when that conclusion is verified and documented; a risk rating alone is not grounds to omit it. See the Council's [FAQ on requirement applicability](https://www.pcisecuritystandards.org/faqs/do-all-pci-dss-requirements-apply-to-every-system-component/).

PCI SSC's [scoping and segmentation supplement](https://www.pcisecuritystandards.org/documents/Guidance-PCI-DSS-Scoping-and-Segmentation_v1_1.pdf#page=12) identifies authentication, name resolution, patching, time, audit logging, jump systems, and segmentation controls as examples of connected or security-impacting services. The current standard and related resources are on the [PCI DSS page](https://www.pcisecuritystandards.org/standards/PCI-DSS/).
