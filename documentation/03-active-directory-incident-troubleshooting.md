# 03 — Active Directory Incident Troubleshooting

## Objective

Investigate and resolve a simulated Active Directory account-lockout incident while documenting technical findings in Jira Service Management.

This exercise combines Tier 1 Help Desk incident management with hands-on Windows Server administration, PowerShell troubleshooting, and Windows Security event analysis.

## Lab Environment

| Component | Configuration |
|---|---|
| Ticketing platform | Jira Service Management |
| Incident ticket | IT-1 |
| Domain controller | DC01 |
| Operating system | Windows Server 2025 |
| Client workstation | CLIENT01 |
| Domain | ad.lab.test |
| Test user | John Smith |
| Username | jsmith |
| Virtualization | Oracle VirtualBox |

## Incident Summary

A simulated employee, John Smith, reported being unable to sign in to his Windows workstation.

**Reported error:**

> The referenced account is currently locked out and may not be logged on to.

**Business impact:** A single employee could not access their workstation or required applications.

**Ticket priority:** Medium

**Initial status:** Work in Progress

The objective was to verify the reported issue, investigate potential causes, reproduce a lockout in the isolated lab, and confirm that account access could be restored.

## Step 1: Verify Active Directory Account Status

Opened PowerShell on DC01 and executed:

```powershell
Get-ADUser -Identity jsmith -Properties LockedOut |
Select-Object Name,SamAccountName,Enabled,LockedOut
```

### Findings

| Property | Result |
|---|---|
| Name | John Smith |
| SamAccountName | jsmith |
| Enabled | True |
| LockedOut | False |

**Interpretation:**

The account existed and was enabled but was not locked at the time of the initial investigation.

This did not establish that the employee's reported issue was incorrect. The account might have unlocked automatically, or the reported error might have occurred earlier.

No account modifications were performed during this initial verification.

## Step 2: Investigate Account Lockout Events

Reviewed the DC01 Windows Security event log for Event ID 4740.

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4740
    StartTime=(Get-Date).AddDays(-2)
} -ErrorAction SilentlyContinue |
Where-Object {$_.Message -match 'jsmith'} |
Select-Object TimeCreated,Id,Message |
Format-List
```

### Findings

The initial query returned no matching account-lockout events for `jsmith` within the available 48-hour search window.

**Interpretation:**

There was no matching lockout evidence in the queried logs at that point. This did not prove that a lockout had never occurred.

Further investigation was required before making account changes.

## Step 3: Review the Domain Password Policy

Checked the default Active Directory password policy:

```powershell
Get-ADDefaultDomainPasswordPolicy |
Select-Object LockoutThreshold,LockoutDuration,LockoutObservationWindow
```

### Findings

| Policy Setting | Result |
|---|---|
| LockoutThreshold | 0 |
| LockoutDuration | 10 minutes |
| LockoutObservationWindow | 10 minutes |

**Interpretation:**

A lockout threshold of 0 indicated that automatic account lockouts were disabled under the default domain policy.

Therefore, repeated incorrect passwords would not trigger automatic lockouts under that policy.

## Step 4: Check for Fine-Grained Password Policies

Executed:

```powershell
Get-ADUserResultantPasswordPolicy -Identity jsmith
```

### Finding

The command returned no policy object.

**Interpretation:**

No applicable fine-grained password policy was identified for John Smith, so the default domain password policy applied.

Because the default policy had a lockout threshold of 0, a controlled test policy was needed to reproduce the reported lockout.

## Step 5: Configure a Temporary Lockout Policy

Created a temporary fine-grained password policy named:

`LAB-jsmith-Lockout`

The policy preserved the domain's existing password requirements while configuring:

| Setting | Test Configuration |
|---|---|
| Lockout threshold | 3 failed attempts |
| Lockout duration | 10 minutes |
| Lockout observation window | 10 minutes |

Assigned the temporary policy specifically to `jsmith` using:

```powershell
Add-ADFineGrainedPasswordPolicySubject `
-Identity "LAB-jsmith-Lockout" `
-Subjects "jsmith"
```

Verified the effective policy:

```powershell
Get-ADUserResultantPasswordPolicy -Identity jsmith |
Select-Object Name,LockoutThreshold,LockoutDuration,LockoutObservationWindow
```

### Result

The account was configured to lock after three failed authentication attempts.

**Security consideration:** This policy was created only for the isolated test environment. The default domain password policy was not changed.

## Step 6: Reproduce the Account Lockout

Opened CLIENT01 and attempted to authenticate using John's domain account:

`jsmith@ad.lab.test`

Entered an intentionally incorrect password three times.

Returned to DC01 and checked the account:

```powershell
Get-ADUser -Identity jsmith -Properties LockedOut |
Select-Object Name,Enabled,LockedOut
```

### Findings

| Property | Result |
|---|---|
| Enabled | True |
| LockedOut | True |

**Interpretation:**

The account was successfully locked after three incorrect sign-in attempts, confirming that the temporary lockout policy was functioning.

This was a deliberately reproduced event rather than evidence establishing the cause of the original fictional report.

## Step 7: Investigate Windows Security Event ID 4740

Queried the Windows Security log for recent account-lockout events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4740
    StartTime=(Get-Date).AddHours(-1)
} |
Select-Object TimeCreated,Id,Message |
Format-List
```

### Findings

A matching Event ID 4740 was recorded on DC01.

**Important event details:**

| Field | Value |
|---|---|
| Event ID | 4740 |
| Locked account | jsmith |
| Domain controller | DC01 |
| Caller Computer Name | CLIENT01 |

### Interpretation

The event identified CLIENT01 as the computer associated with the account lockout.

Since the failed authentication attempts were intentionally performed on CLIENT01, the event was consistent with the controlled test.

In a production environment, additional authentication events and workstation investigation would be required to determine whether the cause involved incorrect passwords, stored credentials, scheduled tasks, services, or another authentication issue.

**Skills demonstrated:**

- Windows Security event analysis
- Account lockout investigation
- Event ID interpretation
- Identifying the computer associated with an authentication problem

## Step 8: Restore and Verify Account Access

After the configured lockout period, checked the account status again.

```powershell
Get-ADUser -Identity jsmith -Properties LockedOut |
Select-Object Name,Enabled,LockedOut
```

### Finding

`LockedOut : False`

The account was no longer locked, consistent with the configured 10-minute automatic unlock period.

Next, signed in to CLIENT01 using John's correct domain credentials.

Opened Command Prompt and executed:

```powershell
whoami
```

### Result

```text
ad\jsmith
```

**Interpretation:**

Successful domain authentication confirmed that John could access the workstation after the lockout.

No administrative account unlock was necessary because the lockout had already expired.

## Step 9: Remove Temporary Test Configuration

After completing the controlled investigation, removed the temporary policy assignment:

```powershell
Remove-ADFineGrainedPasswordPolicySubject `
-Identity "LAB-jsmith-Lockout" `
-Subjects "jsmith"
```

Removed the temporary policy:

```powershell
Remove-ADFineGrainedPasswordPolicy `
-Identity "LAB-jsmith-Lockout"
```

Used the following command to check for an applicable fine-grained password policy:

```powershell
Get-ADUserResultantPasswordPolicy -Identity jsmith
```

The objective was to return the test user to the original domain policy configuration.

## Step 10: Document Resolution in Jira

Recorded the investigation in Jira ticket IT-1 using internal notes.

Documentation included:

- Initial account-status findings.
- Account lockout policy analysis.
- Controlled reproduction steps.
- Windows Security Event ID 4740 findings.
- Identification of CLIENT01 as the caller computer.
- Successful authentication verification.
- Temporary policy cleanup.

Customer-facing updates were used to communicate the investigation and resolution without unnecessarily exposing internal technical details.

The simulated employee confirmed that workstation access had been restored.

### Final Ticket Outcome

| Field | Result |
|---|---|
| Ticket | IT-1 |
| Priority | Medium |
| Resolution | Fixed |
| Final status | Completed |
| Domain authentication | Verified successful |
| Incident documentation | Completed |

## Root Cause Analysis

**Controlled test root cause:** Three intentionally incorrect password attempts caused Active Directory to lock the test account under the temporary fine-grained password policy.

**Original simulated report:** The investigation did not independently establish what caused the initial fictional employee report.

This distinction is important because a technician must separate verified evidence from assumptions.

## Key Skills Demonstrated

- Active Directory user administration
- PowerShell troubleshooting
- Windows authentication troubleshooting
- Password and account-lockout policy analysis
- Fine-grained password policy configuration
- Windows Security Event ID 4740 analysis
- Authentication verification
- Controlled incident reproduction
- Jira technical documentation
- Incident resolution and validation

## Supporting Evidence

**Initial Active Directory status:** Account was enabled and not locked at the initial check.

![Initial Active Directory status](../screenshots/ad-account-status-check.png)

**Reproduced lockout:** Active Directory shows LockedOut = True.

![Reproduced lockout](../screenshots/ad-account-lockout-confirmed.png)

**Security Event 4740:** DC01 recorded the locked account and caller CLIENT01.

![Security Event 4740](../screenshots/ad-event-4740-lockout.png)

**Authentication restored:** CLIENT01 whoami output confirms ad\jsmith.

![Authentication restored](../screenshots/ad-account-access-restored.png)

## Conclusion

This lab demonstrated a structured approach to investigating Windows account-lockout incidents, including verifying reported symptoms, evaluating security policies, examining event logs, reproducing the issue in a controlled environment, and validating restored access.

The investigation was documented through Jira Service Management to demonstrate both technical troubleshooting and professional incident management skills.

---

**Lab note:** The account-lockout reproduction took place in an isolated virtual environment; the employee report was simulated.
