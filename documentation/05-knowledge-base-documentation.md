# 05 — Knowledge Base Documentation

## Objective

Create and publish a customer-facing IT support knowledge base article using Confluence integrated with Jira Service Management.

This exercise demonstrates the ability to document common technical problems, provide clear self-service troubleshooting instructions, and support efficient IT service delivery.

## Lab Environment

| Component | Configuration |
|---|---|
| ITSM platform | Jira Service Management Cloud |
| Knowledge base platform | Confluence |
| Service project | IT Service Project |
| Customer portal | IT Help Desk |
| Knowledge base type | External |
| Article audience | Employees and service desk customers |
| Environment | Educational IT support lab |

## Step 1: Configure the Knowledge Base

Opened the Knowledge Base settings within Jira Service Management.

Connected a Confluence knowledge source associated with the IT Service Project.

Configured the knowledge base as an **External** knowledge source to support customer-facing documentation.

### Configuration Issue Encountered

During setup, attempting to create an article produced an error.

The knowledge source's editing permissions were initially configured for **Only Confluence users**.

Updated the **Who can edit** setting to **Service space users**.

After adjusting the permissions, the article editor opened successfully.

### Lesson Learned

Knowledge base access and editing permissions can affect whether service desk agents are able to create documentation.

Troubleshooting involved checking the integration configuration and adjusting the relevant editing permission rather than repeatedly attempting the same failed action.

## Step 2: Determine the Article's Purpose

Selected an account-lockout troubleshooting topic based on the earlier Jira incident involving John Smith.

**Article title:**

What to Do When Your Windows Account Is Locked

**Target audience:** Employees experiencing Windows authentication issues.

**Purpose:** Help employees recognize account-lockout problems, avoid actions that could worsen the issue, and submit effective IT support requests.

The article was designed for nontechnical employees rather than Active Directory administrators.

## Step 3: Create the Troubleshooting Article

Opened the Confluence article editor and created a new page within the IT Service Project knowledge source.

Organized the article into the following sections.

### Overview

Explained what an account lockout is and why organizations use account-lockout controls to protect user accounts.

### Step 1: Stop Attempting to Sign In

Instructed employees to:

- Avoid repeatedly entering incorrect passwords.
- Record the exact error message.
- Avoid attempting unauthorized workarounds.

### Step 2: Check Your Connection

Provided basic guidance for verifying network connectivity and following normal remote-access procedures.

Clarified that connectivity problems can cause login difficulties but do not necessarily indicate an account lockout.

### Step 3: Contact IT Support

Directed employees to the IT Help Desk customer portal.

Specified the request type:

**Logins and Accounts → Report an account login problem**

Explained what information employees should include:

- Name and department.
- Affected computer or application.
- Exact error message.
- When the problem started.
- Other affected devices or applications.
- Troubleshooting already attempted.
- Business impact.

Included a security reminder not to share passwords, authentication codes, or other sensitive credentials.

### Step 4: Follow IT Support Instructions

Explained that IT Support may need to verify employee identity, investigate authentication errors, and restore access through approved procedures.

Avoided publishing internal administrator commands or privileged account-management instructions.

### Step 5: Confirm the Issue Is Resolved

Instructed employees to:

1. Attempt to sign in using their normal credentials.
2. Verify workstation access.
3. Confirm required applications work.
4. Update their support ticket with the outcome.

This reinforces the importance of resolution verification and customer communication.

## Step 4: Publish and Verify the Article

Published the article in Confluence.

Verified that the published page displayed:

- The correct title.
- The troubleshooting sections.
- Clear employee-facing instructions.
- Security-conscious guidance.
- Instructions for requesting additional support.

The article was connected to the Jira Service Management knowledge source.

## Knowledge Base Design Decisions

### Why Use a Customer-Facing Article?

A customer-facing knowledge base provides employees with accessible guidance for common IT problems.

This can improve support operations by:

- Helping employees recognize common issues.
- Reducing incomplete support requests.
- Encouraging safe troubleshooting practices.
- Improving the information provided to technicians.
- Supporting consistent communication.

### Why Not Include Administrator Commands?

The external knowledge base is intended for employees and service desk customers.

Internal troubleshooting procedures involving Active Directory administration, privileged commands, and security event investigation were instead documented separately in the technical lab documentation.

This separates customer guidance from administrator-focused procedures.

## Relationship to Jira Incident IT-1

The knowledge base topic was informed by the Active Directory account-lockout exercise.

| Jira Incident Activity | Knowledge Base Application |
|---|---|
| Employee reported account lockout | Guidance for recognizing the problem |
| Technician gathered incident details | Instructions for submitting useful information |
| Account status was investigated | Explanation of IT Support responsibilities |
| Access was restored and verified | Instructions for confirming successful sign-in |
| Customer communication was documented | Guidance for responding to the support ticket |

The article converts lessons from a technical incident into practical guidance for employees.

## Skills Demonstrated

- Confluence knowledge base administration
- Jira Service Management integration
- Knowledge base permission troubleshooting
- Customer-facing technical writing
- Self-service support documentation
- Technical communication
- Security awareness
- Troubleshooting procedure development
- IT service management
- End-user support enablement

## Supporting Evidence

Screenshot captured during the lab:

- `jira-knowledge-base-article.png` — Published Confluence article containing the account-lockout troubleshooting guidance.

This screenshot will be added to the repository's documentation assets.

## Conclusion

This exercise demonstrated how to create and publish customer-facing IT support documentation using Confluence and Jira Service Management.

It also provided practical experience resolving an article-creation permission problem and translating technical troubleshooting knowledge into clear instructions for nontechnical employees.

The completed article complements the Jira ticketing and Active Directory troubleshooting exercises by demonstrating the documentation and communication responsibilities of a Help Desk technician.

---

**Lab note:** This knowledge base was configured for an educational IT support environment. The article contains general troubleshooting guidance and no production credentials or sensitive internal infrastructure information.
