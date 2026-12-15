# 01 — Jira Service Desk Setup

## Objective

Configure a simulated enterprise IT Help Desk using Jira Service Management Cloud to manage employee support requests, technical incidents, and customer communication.

## Environment

| Component | Configuration |
|---|---|
| Platform | Jira Service Management Cloud |
| Service project | IT Service Project |
| Project key | IT |
| Customer portal | IT Help Desk |
| Environment | Educational lab |

## Customer Portal Configuration

Configured the customer-facing service portal with the title **IT Help Desk**.

Added a welcome message instructing employees to:

- Submit technical support requests.
- Describe the problem and provide relevant error messages.
- Explain how the issue affects their work.
- Avoid including passwords in support requests.

## Portal Organization

The customer portal contained the following request categories:

- Common Requests
- Computers
- Logins and Accounts
- Applications
- Servers and Infrastructure

These categories help employees select the appropriate support request.

## Custom Request Type

Created a custom request type named **Report an account login problem**.

**Classification:** Incident

**Portal category:** Logins and Accounts

Configured the request form with:

- Required Summary field
- Required Description field
- Instructions requesting relevant troubleshooting information
- Security reminder not to include passwords or sensitive authentication information

## Validation

Opened the customer portal and verified that:

1. The portal displayed the correct title and welcome message.
2. Request categories were available.
3. The custom account login request appeared in the appropriate category.
4. The request form displayed the required fields and instructions.
5. The form was ready to accept customer submissions.

## Skills Demonstrated

- Jira Service Management configuration
- Customer portal administration
- Incident request classification
- Support request form customization
- Security-conscious information gathering
- IT service desk organization

## Supporting Evidence

**Customer portal:** Welcome message and five request categories.

![Customer portal](../screenshots/jira-customer-portal.jpg)

**Custom login request form:** Required Summary and Description fields and security guidance.

![Custom login request form](../screenshots/jira-login-request-form.jpg)
