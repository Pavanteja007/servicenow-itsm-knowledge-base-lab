# ServiceNow ITSM and Knowledge Base Workflow Lab

## Overview

This project demonstrates a simulated IT support environment built in a ServiceNow Personal Developer Instance (PDI). It models how a Service Desk analyst records, categorizes, prioritizes, assigns, investigates, escalates, resolves and documents employee-reported incidents.

The lab uses fictional users, support analysts and incidents. It demonstrates ServiceNow and ITSM workflow familiarity.

## Objectives

- Configure Service Desk and Infrastructure Support assignment groups
- Create fictional employee and analyst user records
- Assign ITIL permissions through support-group membership
- Process incidents across P1–P4 priority levels
- Document internal work notes and customer-visible updates
- Escalate a widespread infrastructure incident
- Record clear resolution codes and resolution notes
- Publish reusable IT support Knowledge Base articles

## Environment

- ServiceNow Personal Developer Instance
- IT Service Management incident workflow
- Knowledge Management
- Fictional organization: North Star
- Simulated support scenarios and troubleshooting outcomes

## Support Structure

| User | Function | Assignment group |
|---|---|---|
| Maya Chen | Executive employee/caller | None |
| Daniel Brooks | Finance employee/caller | None |
| Sofia Martinez | Operations employee/caller | None |
| Alex Morgan | Service Desk analyst | North Star Service Desk |
| Jordan Patel | Infrastructure analyst | North Star Infrastructure Support |

The `itil` role was assigned through the two support groups. Group membership identifies an analyst’s team, while the role provides access to ITSM incident-management functions.

![North Star assignment groups](screenshots/01-assignment-groups.png)

![Fictional lab users](screenshots/02-lab-users.png)

## Incident Scenarios

Priority was calculated using the combination of impact and urgency.

| Priority | Incident | Impact | Urgency | Outcome |
|---|---|---:|---:|---|
| P1 – Critical | Company-wide VPN outage | High | High | Triaged by Service Desk, escalated to Infrastructure Support and resolved |
| P2 – High | Executive Microsoft 365 sign-in loop | Medium | High | Resolved by Service Desk |
| P3 – Moderate | Finance shared-printer mapping failure | Medium | Medium | Resolved by Service Desk |
| P4 – Low | Intermittent secondary-monitor flickering | Low | Low | Workaround provided, faulty cable replaced and incident resolved |

## P1 — Company-Wide VPN Outage

Sofia Martinez reported that multiple remote employees could not connect to the corporate VPN. Because the outage affected multiple employees, blocked access to internal resources and had no working remote-access alternative, it was classified as P1 – Critical.

The Service Desk documented its initial checks and sent a customer-visible status update. The incident was then escalated from North Star Service Desk to North Star Infrastructure Support.

The simulated infrastructure investigation identified an expired VPN gateway authentication certificate. The certificate was renewed, the VPN service was restarted and successful connections were validated.

![P1 incident created](screenshots/05-p1-vpn-incident-created.png)

![P1 escalated assignment](screenshots/06-p1-vpn-escalated-assignment.png)

![P1 activity history](screenshots/07-p1-vpn-activity-history.png)

![P1 resolved incident](screenshots/08-p1-vpn-incident-resolved.png)

## P2 — Microsoft 365 Sign-In Loop

Maya Chen was repeatedly redirected to the Microsoft 365 sign-in page before a time-sensitive client meeting. The issue affected one executive but had high urgency, resulting in P2 – High priority.

The simulated Service Desk investigation verified that the account was active and that Microsoft 365 services were operational. Cached credentials and browser authentication data were cleared, followed by a successful fresh sign-in.

![P2 incident summary](screenshots/09-p2-microsoft365-summary.png)

![P2 resolution](screenshots/10-p2-microsoft365-resolution.png)

## P3 — Shared Network-Printer Failure

Daniel Brooks and other Finance employees could not access their shared network printer. The issue affected several users but did not block urgent work, resulting in P3 – Moderate priority.

The simulated resolution included verifying network reachability, removing the stale printer connection, restarting the Print Spooler service, remapping the printer through the approved print-server path and printing a successful test page.

![P3 incident summary](screenshots/11-p3-printer-summary.png)

![P3 resolution](screenshots/12-p3-printer-resolution.png)

## P4 — Secondary-Monitor Flickering

Daniel Brooks reported intermittent flickering on a secondary monitor. His primary display remained usable, so work could continue and the incident was classified as P4 – Low.

The customer was given an immediate workaround. The simulated investigation identified a faulty display cable, which was replaced before the monitor was tested successfully.

![P4 incident summary](screenshots/13-p4-monitor-summary.png)

![P4 resolution](screenshots/14-p4-monitor-resolution.png)

## Knowledge Base Articles

Three reusable Standard articles were published in the IT Knowledge Base:

1. Troubleshoot a Microsoft 365 sign-in loop
2. Map or restore a shared network printer
3. Troubleshoot corporate VPN connectivity

Each article includes symptoms, step-by-step troubleshooting, escalation conditions and validation procedures.

![Microsoft 365 Knowledge article](screenshots/15-kb-microsoft365-signin.png)

![Network-printer Knowledge article](screenshots/16-kb-network-printer.png)

![VPN Knowledge article](screenshots/17-kb-vpn-connectivity.png)

![Published Knowledge articles](screenshots/18-published-kb-articles.png)

## Workflow Demonstrated

1. Receive or record an employee-reported issue
2. Identify the caller and document the symptoms
3. Categorize the incident
4. Assess impact and urgency
5. Allow ServiceNow to calculate priority
6. Assign the incident to the appropriate support group and analyst
7. Record internal troubleshooting in work notes
8. Provide customer-visible status updates
9. Resolve at the Service Desk or escalate to a specialized team
10. Document the resolution and validate service restoration
11. Convert repeatable troubleshooting into Knowledge Base guidance

## Skills Demonstrated

- ServiceNow PDI navigation
- Incident Management
- Knowledge Management
- ITSM workflow fundamentals
- P1–P4 prioritization
- Impact and urgency assessment
- Assignment groups and analyst routing
- ITIL role assignment
- Internal work notes
- Customer-facing communication
- Functional escalation
- Resolution documentation
- SLA awareness
- Knowledge Base authoring

## Lab Transparency

This is a controlled portfolio lab. All names, incidents, troubleshooting actions and outcomes are fictional and were created for learning purposes.

All workflow actions were performed using the PDI administrator account. Fictional analyst records and assignment groups were used to demonstrate ticket routing, ownership and escalation. ServiceNow did not detect or repair real Microsoft 365, printer, VPN or monitor problems.

No passwords, personal information, production data or active instance credentials are included in this repository.

## Additional Documentation

- [Detailed incident workflows](docs/incident-workflows.md)
- [Knowledge Base documentation](docs/knowledge-base.md)
