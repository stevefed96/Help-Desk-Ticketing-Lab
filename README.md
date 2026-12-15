# Jira Service Management — Help Desk & Ticketing Lab

## Project Overview

A hands-on IT support lab demonstrating ticket management, incident troubleshooting, customer communication, escalation procedures, and knowledge base documentation using Jira Service Management.

The project simulates an enterprise IT help desk and integrates a separate Windows Server Active Directory lab to investigate and resolve an account-lockout incident.

## Technologies Used

- Jira Service Management Cloud
- Windows Server 2025
- Windows 11 Pro
- Active Directory Domain Services (AD DS)
- Windows PowerShell
- Windows Event Viewer
- Confluence Knowledge Base
- Oracle VirtualBox

## Lab Environment

| Component | Configuration |
|---|---|
| ITSM platform | Jira Service Management |
| Service project | IT Service Project |
| Domain controller | DC01 |
| Client workstation | CLIENT01 |
| Active Directory domain | ad.lab.test |
| Ticketing environment | Simulated enterprise IT Help Desk |

## Project Objectives

- Configure a customer-facing IT support portal.
- Create and manage service requests and incidents.
- Assign, prioritize, investigate, and resolve support tickets.
- Document technical findings using internal notes.
- Communicate professionally with users.
- Investigate Active Directory authentication issues.
- Recognize incidents requiring higher-tier support.
- Create customer-facing knowledge base documentation.

## Incident 1: Active Directory Account Lockout

**Ticket:** IT-1  
**Priority:** Medium  
**Final status:** Completed  
**Resolution:** Fixed

Simulated a Windows account-lockout incident affecting a single employee.

### Technical Work Performed

- Verified the user's Active Directory account status using PowerShell.
- Reviewed domain password and account-lockout policies.
- Configured a temporary fine-grained password policy for controlled testing.
- Reproduced an account lockout on CLIENT01.
- Investigated Windows Security Event ID 4740.
- Identified CLIENT01 as the computer associated with the lockout.
- Verified restored domain authentication using `whoami`.
- Documented troubleshooting findings and resolution in Jira.

The reproduced lockout was intentionally generated within an isolated lab environment.

## Incident 2: Finance Shared Drive Outage

**Priority:** High  
**Scenario:** Multiple Finance employees unable to access a shared network drive.

Practiced incident prioritization, Tier 1 assessment, customer communication, and Tier 2 escalation documentation.

The reported outage involved a fictional file server. No actual server outage or Tier 2 reassignment occurred.

## Knowledge Base Documentation

Created a customer-facing Confluence knowledge base article:

**What to Do When Your Windows Account Is Locked**

The article provides employees with safe troubleshooting guidance, instructions for submitting support requests, and steps for confirming restored access.

## Key Skills Demonstrated

- IT Service Management (ITSM)
- Incident Management
- Help Desk Ticketing
- Ticket Prioritization and Escalation
- Technical Troubleshooting
- Active Directory Administration
- Windows Security Event Analysis
- Customer Support and Communication
- Technical Documentation
- Knowledge Base Management

## Lab Documentation

| Section | Walkthrough |
|---|---|
| 01 | [Jira Service Desk Setup](documentation/01-jira-service-desk-setup.md) |
| 02 | [Ticket Management and Prioritization](documentation/02-ticket-management-and-prioritization.md) |
| 03 | [Active Directory Incident Troubleshooting](documentation/03-active-directory-incident-troubleshooting.md) |
| 04 | [Tier 2 Escalation and Incident Management](documentation/04-tier2-escalation-and-incident-management.md) |
| 05 | [Knowledge Base Documentation](documentation/05-knowledge-base-documentation.md) |

All 11 images are in the [screenshots directory](screenshots/) and linked from their relevant walkthroughs.

## Selected Evidence

**Completed Jira ticket IT-1**

![Resolved ticket: Completed and Fixed](screenshots/jira-ticket-resolved.jpg)

**Active Directory Security Event ID 4740**

![Account lockout recorded on DC01](screenshots/ad-event-4740-lockout.png)

**Published customer-facing knowledge base article**

![Published Windows account lockout article](screenshots/jira-knowledge-base-article.png)

## Related Project

[Active Directory Lab](https://github.com/stevefed96/Active-Directory-Lab) — Hands-on Windows Server, Active Directory, Group Policy, DNS, user administration, and access-control lab.

---

**Note:** This project is an educational lab. Employee identities, business incidents, and support scenarios are simulated. Technical findings are distinguished from fictional incident details.
