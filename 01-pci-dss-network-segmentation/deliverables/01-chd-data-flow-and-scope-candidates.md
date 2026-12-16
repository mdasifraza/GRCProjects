# PCI DSS Scope Review — Data Flow and Scope Candidates

**Organization:** MidTech Retail Solutions (exercise scenario)  
**Prepared by:** GRC  
**Status:** Working assessment — evidence has not been supplied or tested

## Management position

The current file does not support the statement that the CDE is “fully segmented.” It shows separate zones and names a claimed boundary, but contains no verified payment flow, firewall rules, route information, or segmentation test results.

For assessment planning, keep the payment environment and all systems that may access, administer, support, or protect it in the review baseline. Do not approve an exclusion from the corporate or management zones until the responsible owners provide evidence that the system cannot reach or affect the CDE. This is a conservative planning position; it is not a final classification of every workstation or server.

## What the scenario establishes

- MidTech processes card payments through its web application.
- The diagram places web servers and a load balancer in the DMZ.
- The zone labeled CDE contains a payment application, card database, HSM, tokenization service, and log collector.
- The corporate zone contains AD domain controllers, a jump host, file servers, and workstations.
- The management zone contains a SIEM, backup server, and WSUS patch-management server.
- Existing documentation claims full segmentation, jump-host-only administration, and complete CDE traffic logging. The scenario provides no operating evidence for those claims.

## Working data-flow view

The arrows below are the likely paths to investigate, not confirmed production flows. The project README includes a sample PAN-to-web-server-to-payment-app flow, but presents it as an example. We should not treat that illustration as MidTech evidence.

```mermaid
flowchart LR
    Customer[Customer browser] -. "Confirm payment capture method" .-> Web[Web servers and load balancer<br/>DMZ]
    Web -. "Confirm data and route" .-> Pay[Payment app<br/>10.3.0.10]
    Pay -. "Confirm stored fields" .-> DB[Card database<br/>10.3.0.20]
    Pay -. "Confirm cryptographic function" .-> HSM[HSM<br/>10.3.0.30]
    Pay -. "Confirm PAN/token exchange" .-> Token[Tokenization service<br/>10.3.0.40]
    Pay -. "Inspect sanitized events" .-> Log[Log collector<br/>10.3.0.50]
    Log -. "Confirm forwarding and content" .-> SIEM[SIEM<br/>10.4.0.10]
    DB -. "Confirm backup path and contents" .-> Backup[Backup server<br/>10.4.0.20]
```

The scenario does not say whether the customer enters PAN on MidTech pages, whether a provider-hosted form is used, where TLS terminates, what the database or logs contain, or whether CDE backups go to the management server. Those questions change the scope analysis and need owner evidence.

## Initial scope posture

| Component | Why it stays in the review baseline | Evidence needed before narrowing scope |
|---|---|---|
| Payment app, database, tokenization service, HSM, and CDE log collector | Shown inside the zone labeled CDE; their functions suggest payment-data or payment-security roles. | Application and data-flow diagrams; database schema and sanitized records; tokenization and HSM design; log samples. |
| Web servers and load balancer | They support the payment web application and may receive, transmit, or influence payment data capture. | Synthetic transaction trace; integration design; TLS termination and logging configuration; firewall paths. |
| Jump host and privileged workstations | Documentation says CDE administration passes through the jump host, but the path and controls are not evidenced. | Authorized source list; routes and rules; MFA, account, and session controls; access logs. |
| AD, DNS, NTP, WSUS, and network controls | These services may authenticate, resolve names, distribute updates, provide time, or enforce separation for CDE systems. Actual dependencies are unknown. | Host configurations, service dependencies, management paths, rule exports, and owner confirmation. |
| SIEM and backup server | They may receive CDE logs, store account data, or administer and restore CDE systems. | Log feeds and sanitized events; backup jobs and catalogs; restore roles; network paths and access controls. |
| Corporate workstations and file servers | Some may be privileged sources or hold scripts, credentials, exports, or configurations that affect CDE security. The scenario does not establish that all do. | Identify privileged endpoints and shared files; test reachability; review credential and configuration use. |

PCI SSC scoping guidance includes systems that store, process, or transmit account data and systems that connect to or can affect the CDE. A component's name or zone label is not enough to make a scope decision. The [PCI SSC scoping supplement](https://www.pcisecuritystandards.org/documents/Guidance-PCI-DSS-Scoping-and-Segmentation_v1_1.pdf) is guidance; the [PCI DSS standard page](https://www.pcisecuritystandards.org/standards/PCI-DSS/) links to the current standard and supporting material.

## Decisions and evidence needed

Before approving the boundary, I would ask the system owners to close these items:

1. **Payments:** Payments owner to walk one synthetic transaction from browser to authorization response, identify each system/provider that sees PAN or tokens, and provide the current integration diagram.
2. **Data stores and logs:** Application and database owners to provide schema, sanitized samples, logging settings, masking behavior, and retention. Security Operations to show which sources reach the SIEM.
3. **Backups:** Infrastructure owner to show backup sources, destinations, contents, encryption/key custody, restore access, and retention.
4. **Administration and shared services:** IAM and infrastructure owners to show authentication, DNS, NTP, patching, and administrative paths into the CDE.
5. **Segmentation:** Network owner to provide current routes, VLANs, rule exports, and the latest test results showing both permitted and denied paths. A drawing alone does not demonstrate that the controls work.

## Current conclusion

The CDE components shown in the scenario are the starting point. The DMZ and management systems remain scope candidates where they carry payment data, connect to the CDE, support PCI controls, or can affect CDE security. There is not enough evidence to conclude that the corporate or management zones are out of scope. We can refine that position after the owners provide the evidence above and segmentation is tested.
