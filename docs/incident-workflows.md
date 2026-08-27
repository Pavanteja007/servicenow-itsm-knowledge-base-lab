# Incident Workflows

## Purpose

This document summarizes the four simulated incidents processed in the ServiceNow PDI. Each scenario demonstrates categorization, impact and urgency assessment, assignment, communication, resolution and, where appropriate, escalation.

## Priority Matrix Used

| Impact | Urgency | Resulting priority |
|---|---|---|
| High | High | P1 – Critical |
| Medium | High | P2 – High |
| Medium | Medium | P3 – Moderate |
| Low | Low | P4 – Low |

Priority reflects business impact and urgency rather than the technical complexity of an issue.

## P1 — Company-Wide VPN Outage

- Caller: Sofia Martinez
- Category: Network
- Subcategory: VPN
- Initial assignment: North Star Service Desk / Alex Morgan
- Escalated assignment: North Star Infrastructure Support / Jordan Patel
- Impact: High
- Urgency: High
- Priority: P1 – Critical
- Resolution code: Solution provided

### Triage

The Service Desk confirmed that general internet connectivity remained available and that the VPN failure affected multiple remote employees. This ruled out a single-device or home-network problem.

### Escalation

The incident was transferred to Infrastructure Support because it affected multiple users, blocked access to internal resources and had no approved remote-access alternative.

### Simulated resolution

Infrastructure Support identified an expired VPN gateway authentication certificate. The certificate was renewed, the VPN service was restarted and successful connections were validated.

## P2 — Microsoft 365 Sign-In Loop

- Caller: Maya Chen
- Category: Software/Application
- Assignment: North Star Service Desk / Alex Morgan
- Impact: Medium
- Urgency: High
- Priority: P2 – High
- Resolution code: Solution provided

### Triage and resolution

The Service Desk verified that the account was active, the user was not locked out and Microsoft 365 services were operational. Cached credentials and browser authentication data were cleared before a successful fresh sign-in was completed.

The issue was resolved by the Service Desk without escalation.

## P3 — Shared Network-Printer Failure

- Caller: Daniel Brooks
- Category: Hardware
- Assignment: North Star Service Desk / Alex Morgan
- Impact: Medium
- Urgency: Medium
- Priority: P3 – Moderate
- Resolution code: Solution provided

### Triage and resolution

The Service Desk verified that the printer was powered on and reachable. The stale printer connection was removed, the Print Spooler service was restarted and the printer was remapped using the approved print-server path. A test page confirmed successful restoration.

## P4 — Secondary-Monitor Flickering

- Caller: Daniel Brooks
- Category: Hardware
- Subcategory: Monitor
- Assignment: North Star Service Desk / Alex Morgan
- Impact: Low
- Urgency: Low
- Priority: P4 – Low
- Resolution code: Solution provided

### Workaround and resolution

Daniel was advised to continue using the functional primary display while the secondary monitor was investigated. The simulated investigation identified a faulty display cable. After replacement, the monitor was tested for 15 minutes without further flickering.

## Communication Practices

### Internal work notes

Internal notes recorded:

- Diagnostic observations
- Scope confirmation
- Troubleshooting performed
- Escalation reasoning
- Technical resolution details

### Customer-visible comments

Customer updates communicated:

- Current incident status
- Available workarounds
- Escalation or investigation progress
- Service restoration
- Instructions for reporting recurring symptoms

## Lab Limitation

These incidents and technical outcomes were simulated for workflow practice. No real production systems were accessed, diagnosed or repaired.
