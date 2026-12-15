
# 10 - AD Security Scenarios & Detection

## Objective

The objective of this stage was to simulate security-related activities within the Active Directory environment and analyze the generated events using Splunk SIEM.

The scenarios focused on authentication failures, account lockouts, privileged group membership changes, user account management, directory object modifications, and PowerShell activity.

## Failed Authentication Detection

Multiple unsuccessful authentication attempts were performed using the recoverytest domain account.

| Event ID | Description |
|---|---|
| 4625 | Failed logon |
| 4771 | Kerberos pre-authentication failed |

The following SPL query was used to identify failed authentication events:

```spl
index=windows (EventCode=4625 OR EventCode=4771) "recoverytest"
| stats count by host, EventCode
```

The search returned four failed logon events and four Kerberos pre-authentication failure events from DC01.

Repeated authentication failures may indicate password guessing attempts or incorrect credentials entered by a legitimate user.

![Failed Authentication Detection](../screenshots/10-ad-security-scenarios-detection/01-failed-authentication-detection.png)

## Account Lockout Detection

Repeated unsuccessful authentication attempts triggered the configured domain account lockout policy.

The recoverytest account was unlocked by the domain administrator.

| Event ID | Description |
|---|---|
| 4740 | User account locked out |
| 4767 | User account unlocked |

```spl
index=windows host=DC01 (EventCode=4740 OR EventCode=4767)
| table _time EventCode name SubjectUserName TargetUserName
```

The results confirmed that the account was locked and unlocked by the Administrator account.

![Account Lockout Detection](../screenshots/10-ad-security-scenarios-detection/02-account-lockout-detection.png)

## Privileged Group Membership Changes

A dedicated test account was temporarily added to the Domain Admins security group and removed.

| Event ID | Description |
|---|---|
| 4728 | Member added to a security-enabled global group |
| 4729 | Member removed from a security-enabled global group |

```spl
index=windows host=DC01 (EventCode=4728 OR EventCode=4729)
| table _time EventCode name TargetUserName member_user_name
```

The results confirmed both the addition and removal of the Security-Test user from the Domain Admins group.

Unauthorized changes to privileged group membership may indicate privilege escalation or an attempt to maintain administrative access.

![Privileged Group Membership Changes](../screenshots/10-ad-security-scenarios-detection/03-privileged-group-membership.png)

## User Account Creation and Deletion

The creation and deletion of the securitytest domain account were monitored to verify user account management auditing.

| Event ID | Description |
|---|---|
| 4720 | User account created |
| 4726 | User account deleted |

```spl
index=windows host=DC01 (EventCode=4720 OR EventCode=4726)
| table _time name SubjectUserName TargetUserName
```

Both operations were successfully identified in Splunk. The results showed the affected account and the administrator responsible for the changes.

Monitoring account creation is important for identifying unauthorized accounts and potential persistence mechanisms.

![User Account Creation and Deletion](../screenshots/10-ad-security-scenarios-detection/04-user-account-creation-deletion.png)

## Active Directory Object Modification

The Description attribute of an existing domain user was modified to verify directory service change auditing.

The attribute was changed to `Security logs test` and revoke to its previous value.

| Event ID | Description |
|---|---|
| 5136 | Directory service object modified |

```spl
index=windows host=DC01 EventCode=5136
| table _time signature AttributeValue
```

The search returned the attribute values associated with the test and additional directory object modification events.

Monitoring directory object changes provides visibility into modifications of Active Directory configuration and object attributes.

![Active Directory Object Modification](../screenshots/10-ad-security-scenarios-detection/05-ad-object-modification.png)

## PowerShell Activity Detection

Several PowerShell commands were executed to simulate Active Directory discovery activities.

```powershell
Get-ADUser -Filter * | Select-Object Name
Get-ADComputer -Filter * | Select-Object Name
Get-ADGroupMember -Identity "Domain Admins"
```

| Command | Purpose |
|---|---|
| Get-ADUser | Domain user discovery |
| Get-ADComputer | Domain computer discovery |
| Get-ADGroupMember | Security group membership discovery |

Event ID 4104 was used to analyze the executed PowerShell commands.

```spl
index=windows EventCode=4104 host="DC01"
| table _time ScriptBlockText
```

All three discovery commands were successfully recorded and identified in Splunk.

Although these commands are commonly used during legitimate administrative activities, they may also be used by attackers to discover domain resources and privileged accounts.

![PowerShell Activity Detection](../screenshots/10-ad-security-scenarios-detection/06-powershell-activity-detection.png)

## Detection Verification

| Security Scenario | Event IDs | Result |
|---|---|---|
| Failed authentication | 4625, 4771 | Verified |
| Account lockout and unlock | 4740, 4767 | Verified |
| Privileged group membership changes | 4728, 4729 | Verified |
| User account creation and deletion | 4720, 4726 | Verified |
| Directory object modification | 5136 | Verified |
| PowerShell activity | 4104 | Verified |

## Module Reflections

Effective security monitoring depends on properly configured audit policies, centralized log collection, and the ability to interpret security events.

The simulated activities demonstrated that potentially suspicious events may also result from legitimate administrative operations. Event context, affected accounts, and related activities should therefore be considered before classifying an event as malicious.

The scenarios were analyzed manually using SPL queries without automated alerting.

## Summary

Six Active Directory security scenarios were successfully simulated and analyzed using Splunk SIEM. The results demonstrated the ability to identify and investigate security-related activities within a monitored domain environment.
