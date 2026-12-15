# 02 — Ticket Management and Prioritization

## Objective

Demonstrate the ability to create, categorize, assign, prioritize, track, and resolve IT support tickets using Jira Service Management.

This exercise simulates common Tier 1 Help Desk responsibilities, including evaluating business impact, managing ticket workflows, and maintaining accurate support records.

## Ticket Management Environment

**Platform:** Jira Service Management Cloud  
**Service project:** IT Service Project  
**Project key:** IT  
**Customer portal:** IT Help Desk

Two simulated incidents were used to demonstrate different levels of business impact and urgency.

## Incident 1: Active Directory Account Lockout

**Ticket ID:** IT-1  
**Issue:** Employee unable to sign in to Windows workstation  
**Affected users:** One employee  
**Priority:** Medium  
**Final resolution:** Fixed  
**Final status:** Completed

### Ticket Creation

Submitted the incident through the customer-facing IT Help Desk portal using the custom **Report an account login problem** request type.

The request included:

- Employee and affected workstation information.
- Description of the reported authentication error.
- Business impact.
- Troubleshooting already attempted.
- Request for technical assistance.

### Ticket Assignment and Prioritization

Assigned the ticket to myself as the Tier 1 technician.

Retained the existing Medium priority based on:

- A single affected employee.
- Loss of access to the employee's workstation.
- No evidence of a wider service outage.

Changed the status from Open to Work in Progress to indicate that the incident was being investigated.

### Ticket Lifecycle

The following workflow was completed:

1. Received the support request through the customer portal.
2. Reviewed the incident and assigned ownership.
3. Evaluated business impact and priority.
4. Changed the ticket to Work in Progress.
5. Sent a customer-facing acknowledgment.
6. Added internal troubleshooting notes.
7. Investigated the reported Active Directory account lockout.
8. Verified that account access was restored.
9. Documented the technical resolution.
10. Recorded simulated customer confirmation.
11. Resolved the ticket using the Fixed resolution.

### Outcome

Successfully managed IT-1 from initial submission through verified technical resolution and ticket closure.

The technical troubleshooting procedure is documented separately.

## Incident 2: Finance Shared Drive Outage

**Issue:** Multiple Finance employees unable to access a shared network drive  
**Affected users:** Approximately six employees  
**Priority:** High  
**Status during escalation exercise:** Work in Progress

### Incident Assessment

The simulated report described multiple Finance employees receiving a network-path error when attempting to access a shared drive.

The reported outage potentially affected payroll processing.

### Priority Determination

Selected High priority based on:

- Multiple employees affected.
- Shared business-critical resource unavailable.
- Potential interruption to payroll processing.
- Greater business impact than the single-user account-lockout incident.

This scenario demonstrated how ticket priority can change based on the number of affected users, service importance, and business urgency.

### Ticket Management

The incident was:

1. Submitted through the customer portal.
2. Assigned to Tier 1 IT Support.
3. Classified as High priority.
4. Moved to Work in Progress.
5. Documented with an initial incident assessment.
6. Identified as requiring Tier 2 Infrastructure Support investigation.
7. Updated with customer communication and escalation documentation.

The shared-drive outage was fictional. No actual server failure or higher-tier reassignment occurred.

## Customer Communication vs. Internal Notes

Practiced two different forms of Jira ticket communication.

| Communication Type | Purpose |
|---|---|
| Reply to customer | Acknowledge incidents, request information, and communicate updates or resolutions |
| Internal note | Record investigation details, technical findings, troubleshooting actions, and escalation recommendations |

Customer-facing replies were written in clear, professional language.

Internal notes preserved technical context for continuity and potential handoffs between support technicians.

## Prioritization Lessons

Ticket priority should reflect business impact and urgency rather than simply the order in which requests arrive.

| Factor | Account Lockout | Finance Drive Outage |
|---|---|---|
| Affected users | One | Approximately six |
| Business impact | Individual workstation access | Department operations and payroll |
| Urgency | Significant | High |
| Assigned priority | Medium | High |

Actual priority assignments depend on an organization's service-level agreements and incident management policies.

## Skills Demonstrated

- Jira Service Management ticket administration
- Incident categorization
- Ticket assignment and ownership
- Impact and urgency assessment
- Incident prioritization
- Workflow status management
- Customer communication
- Internal documentation
- Ticket resolution and closure
- IT support process management

## Supporting Evidence

**Initial support request:** Customer-submitted IT-1 incident.

![Initial support request](../screenshots/jira-first-support-ticket.jpg)

**Ticket triage:** Work in Progress, assigned technician, and Medium priority.

![Ticket triage](../screenshots/jira-ticket-triage.jpg)

**Ticket closure:** Completed status and Fixed resolution.

![Ticket closure](../screenshots/jira-ticket-resolved.jpg)
