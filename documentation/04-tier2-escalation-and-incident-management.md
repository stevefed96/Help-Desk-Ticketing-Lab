# 04 — Tier 2 Escalation and Incident Management

## Objective

Demonstrate the ability to assess a multi-user IT incident, determine its business impact, document initial Tier 1 findings, and prepare a structured escalation to Tier 2 Infrastructure Support using Jira Service Management.

This exercise focuses on incident prioritization, escalation decisions, customer communication, and technical handoff documentation.

## Lab Environment

| Component | Configuration |
|---|---|
| ITSM platform | Jira Service Management Cloud |
| Service project | IT Service Project |
| Customer portal | IT Help Desk |
| Support level | Tier 1 Help Desk |
| Escalation target | Tier 2 Infrastructure Support (simulated) |
| Incident type | Shared network drive outage |
| Environment | Fictional enterprise support scenario |

## Incident Summary

A simulated employee from the Finance Department reported that multiple employees were unable to access a shared network drive.

**Reported by:** Sarah Mitchell, Finance Department

**Affected users:** Approximately six Finance employees

**Affected resource:** `\\FS01\Finance`

**Reported error:**

> The network path was not found.

**Business impact:** Employees could not access shared financial documents required for payroll processing.

**Reported troubleshooting:** Several employees restarted their computers, but the issue persisted.

### Important Lab Distinction

FS01 represents a fictional company file server used for this IT support simulation.

No actual outage was created or diagnosed on a server named FS01. The exercise demonstrates how a Tier 1 technician should document and escalate such an incident based on the information provided.

## Step 1: Incident Intake

Submitted the incident through the Jira IT Help Desk customer portal using the existing **Report a system problem** request type.

The request documented:

- The affected department.
- The approximate number of affected employees.
- The unavailable shared resource.
- The reported Windows error message.
- The business impact on payroll processing.
- Troubleshooting actions reported by employees.

This information provided the foundation for assessing incident severity and determining appropriate next steps.

## Step 2: Ticket Assignment and Prioritization

Assigned the ticket to myself as the Tier 1 Help Desk technician.

Changed the ticket status to **Work in Progress** to indicate that the incident had entered the investigation workflow.

### Priority Assessment

| Factor | Assessment |
|---|---|
| Number of affected users | Approximately six |
| Affected department | Finance |
| Affected service | Shared network drive |
| Business impact | Potential payroll processing delay |
| Urgency | High |
| Assigned priority | High |

### Reasoning

Unlike the earlier single-user account-lockout incident, this issue potentially affected an entire department and a time-sensitive business process.

The combination of multiple affected employees and potential payroll disruption justified a High priority classification for the simulation.

In a production environment, priority would be determined according to the organization's impact, urgency, and service-level policies.

## Step 3: Tier 1 Incident Assessment

Reviewed the information provided in the ticket before recommending escalation.

### Reported Symptoms

- Multiple employees could not access the same shared network drive.
- Windows displayed "The network path was not found."
- Restarting affected computers reportedly did not resolve the problem.
- Employees could not access documents required for payroll.

### Potential Technical Causes

The reported symptoms could be associated with:

1. **Server availability:** FS01 may be offline or experiencing a service failure.
2. **DNS resolution:** Client systems may be unable to resolve the server hostname.
3. **Network connectivity:** The file server may be unreachable from the affected network.
4. **SMB services:** Windows file-sharing services or the share itself may be unavailable.
5. **Access controls:** Share permissions or NTFS permissions may be misconfigured, although the reported network-path error does not independently establish a permissions issue.

These were possible causes, not verified findings.

### Investigation Limitations

Because FS01 was fictional, no actual DNS, network connectivity, SMB, or file-server diagnostics were performed.

The exercise therefore focused on accurately recording the incident and preparing a technically meaningful escalation without inventing test results.

## Step 4: Determine Whether Escalation Is Appropriate

Recommended escalation to **Tier 2 Infrastructure Support**.

### Escalation Rationale

The incident involved:

- Multiple affected users.
- A shared infrastructure resource.
- Potential disruption to payroll.
- Possible server-side or network-level causes.
- An investigation that could require infrastructure-level administrative access and specialized troubleshooting.

These conditions justified prompt Tier 2 involvement while Tier 1 maintained incident visibility.

### Tier 1 vs. Tier 2 Responsibilities

| Tier 1 Help Desk | Tier 2 Infrastructure Support |
|---|---|
| Receive and categorize incidents | Perform advanced infrastructure diagnostics |
| Assess impact and urgency | Investigate server and network failures |
| Gather user reports and error messages | Review DNS, SMB, and file server configurations |
| Perform authorized initial troubleshooting | Apply infrastructure-level corrective actions |
| Document findings and escalation details | Validate infrastructure recovery |
| Communicate updates to affected users | Provide technical findings for closure |

The specific responsibility boundaries depend on the organization's support model.

## Step 5: Communicate With the Customer

Used Jira's **Reply to customer** feature to provide a professional incident update.

The communication:

- Acknowledged the reported Finance shared drive issue.
- Explained that the problem might involve shared infrastructure.
- Identified the need for Tier 2 investigation.
- Communicated the High priority classification.
- Indicated that further updates would follow as information became available.

### Communication Principles

Customer-facing updates should:

- Be clear and professional.
- Explain what is known.
- Avoid unverified root-cause claims.
- Communicate the next action.
- Avoid promising a resolution time without supporting information.

## Step 6: Prepare the Tier 2 Handoff

Created an internal Jira note containing the information required for a higher-tier technician to continue investigating.

### Handoff Summary

**Escalation target:** Tier 2 Infrastructure Support

**Priority:** High

**Affected resource:** `\\FS01\Finance`

**Affected users:** Approximately six Finance employees

**Business impact:** Payroll processing potentially delayed.

**Reported error:** "The network path was not found."

### Information Provided to Tier 2

- Summary of the employee-reported symptoms.
- Affected department and number of users.
- Business impact and urgency.
- Troubleshooting reported by employees.
- Potential infrastructure-related causes.
- Outstanding diagnostic work.
- Recommended next steps.

### Recommended Tier 2 Investigation

1. Verify whether FS01 is online and reachable.
2. Test DNS resolution for FS01.
3. Review network connectivity to the file server.
4. Check SMB services and shared-folder availability.
5. Review relevant server and system logs.
6. Restore access once the underlying problem is identified.
7. Confirm successful access with affected Finance employees.

These items were recommendations for further investigation, not actions already completed.

## Step 7: Document the Escalation Status

Because no separate Tier 2 technician or support group was configured in the Jira lab, the escalation remained a **documented simulation**.

### Final Exercise State

| Field | Result |
|---|---|
| Incident priority | High |
| Assigned technician | Tier 1 lab account |
| Workflow status | Work in Progress |
| Tier 1 assessment | Documented |
| Customer update | Documented |
| Tier 2 handoff note | Documented |
| Actual Tier 2 reassignment | Not performed |
| Technical resolution | Not performed |

The incident was intentionally left open rather than falsely marked as resolved.

### Why This Matters

Accurate incident management requires distinguishing between:

- A problem that has been reported.
- A problem that has been investigated.
- A problem recommended for escalation.
- An escalation that has actually been assigned.
- A problem that has been resolved and verified.

This exercise demonstrated the first three stages and preparation of a structured handoff, without claiming an actual team transfer or resolution.

## Skills Demonstrated

- Incident intake and categorization
- Business impact assessment
- Incident prioritization
- Tier 1 troubleshooting assessment
- Escalation decision-making
- Tier 2 handoff documentation
- Customer-facing incident communication
- Internal technical documentation
- Jira workflow management
- Incident ownership and accountability
- Evidence-based technical reporting

## Supporting Evidence

Screenshot captured during the exercise:

- `jira-tier2-escalation.png` — High-priority incident and simulated Tier 2 escalation documentation

The screenshot will be added to the repository's documentation assets.

## Conclusion

This exercise demonstrated how a Tier 1 Help Desk technician can assess a potentially business-critical incident, determine its priority, identify when advanced infrastructure support may be necessary, communicate with affected employees, and prepare a structured technical handoff.

The exercise emphasized accurate incident documentation and avoiding unsupported claims about troubleshooting results or successful escalation.

---

**Lab note:** This was a fictional support scenario. No production systems were accessed, no actual shared-drive outage was created, and no real Tier 2 assignment occurred.
