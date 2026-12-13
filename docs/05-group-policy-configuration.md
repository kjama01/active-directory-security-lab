
# 05 – Group Policy & Audit Configuration

## Objective

The objective of this stage was to implement centralized security, administrative, and audit policies using Group Policy within the Active Directory domain.

The configuration focused on domain account security, workstation security settings, automated resource access, PowerShell logging, and security event generation for future SIEM integration.

## Group Policy Structure

Group Policy Objects (GPOs) were configured according to their purpose and linked to the appropriate Organizational Units.

| GPO | Scope | Purpose |
|---|---|---|
| Default Domain Policy | lab.local | Domain password and account lockout policies |
| Computers - Security Baseline | Company / Computers | Firewall and workstation security |
| Share Mapping | Company / Users | Automated network share mapping |
| Computers - PowerShell Logs | Company / Computers | PowerShell activity logging |
| Computers - Audit Policy | Company / Computers | Workstation security auditing |
| DC - Audit Policy | Domain Controllers | Domain controller security auditing |

## Domain Password Policy

The Default Domain Policy was configured to enforce password security requirements for domain accounts.

| Policy | Configuration |
|---|---|
| Enforce password history | 24 passwords |
| Minimum password age | 1 day |
| Maximum password age | 30 day |
| Minimum password length | 14 characters |
| Password complexity requirements | Enabled |
| Reversible password encryption | Disabled |

![Domain Password Policy](../screenshots/05-group-policy-configuration/01-domain-password-policy.png)

## Account Lockout Policy

Account lockout settings were configured to limit repeated unsuccessful authentication attempts.

| Policy | Configuration |
|---|---|
| Account lockout threshold | 10 invalid logon attempts |
| Account lockout duration | 10 minutes |
| Reset account lockout counter after | 10 minutes |

![Account Lockout Policy](../screenshots/05-group-policy-configuration/02-account-lockout-policy.png)

The effective domain password and account lockout policies were verified using PowerShell:

```powershell
Get-ADDefaultDomainPasswordPolicy
```

![Domain Policy Verification](../screenshots/05-group-policy-configuration/03-domain-policy-verification.png)

## Workstation Security Baseline

A dedicated GPO named Computers - Security Baseline was created and linked to the Computers OU.

### Windows Defender Firewall

Windows Defender Firewall was centrally configured for all three network profiles.

| Setting | Domain | Private | Public |
|---|---|---|---|
| Firewall State | Enabled | Enabled | Enabled |
| Default Inbound Action | Block | Block | Block |
| Default Outbound Action | Allow | Allow | Allow |

![Firewall Configuration](../screenshots/05-group-policy-configuration/04-firewall-configuration.png)

### Machine Inactivity Policy

The Interactive logon: Machine inactivity limit policy was configured to automatically lock inactive workstation sessions.

The inactivity timeout was set to 300 seconds (5 minutes).

![Machine Inactivity Policy](../screenshots/05-group-policy-configuration/05-inactivity-policy.png)

### Policy Verification

Group Policy settings were refreshed on the workstation:

```cmd
gpupdate /force
```

The effective firewall configuration was verified using PowerShell:

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore |
    Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

![Firewall Policy Verification](../screenshots/05-group-policy-configuration/06-firewall-policy-verification.png)

Applied computer policies were verified using:

```cmd
gpresult /r /scope computer
```

![Applied Group Policies](../screenshots/05-group-policy-configuration/07-applied-group-policies.png)

## Automated Network Drive Mapping

Group Policy Preferences were used to automatically map the network share created during the previous stage.

| Parameter | Configuration |
|---|---|
| Network Share | \\DC01\Sharedata_IT |
| Drive Letter | G: |
| Label | IT Files |
| Target | IT department security group |

![Share Mapping Configuration](../screenshots/05-group-policy-configuration/08-share-mapping-configuration.png)

### Item-Level Targeting

The mapped drive is automatically assigned only to members of the IT department.

![Share Mapping Targeting](../screenshots/05-group-policy-configuration/09-share-mapping-target.png)

### Network Drive Mapping Verification

The policy was verified by signing in to the domain workstation using an IT department user account.

The network drive was automatically mapped and made available through File Explorer.

![Network Share Mapping](../screenshots/05-group-policy-configuration/10-network-share-mapping.png)

## PowerShell Logging

A dedicated GPO named Computers - PowerShell Logs was configured to provide additional visibility into PowerShell activity on domain workstations.

| Policy | Configuration |
|---|---|
| PowerShell Script Block Logging | Enabled |
| PowerShell Module Logging | Enabled |
| Module Names | * |

![PowerShell Logging Configuration](../screenshots/05-group-policy-configuration/11-powershell-logs-configuration.png)

![Computer PowerShell Audit Configuration](../screenshots/05-group-policy-configuration/12-computers-powershell-audit-configuration.png)

The configuration supports the generation of the following security-relevant events:

| Event ID | Description |
|---|---|
| 4103 | PowerShell Module Logging |
| 4104 | PowerShell Script Block Logging |

These events are recorded in the Microsoft-Windows-PowerShell/Operational EventViewer log.

## Advanced Audit Policy

Separate advanced audit policies were configured for domain controllers and workstations to provide security telemetry appropriate to their respective roles.

### Domain Controller Audit Policy

The DC - Audit Policy GPO was linked to the Domain Controllers OU.

The configuration focused on:

- Kerberos authentication and service ticket requests
- Credential validation
- Domain user account management
- Security group membership changes
- Computer account management
- Successful and unsuccessful logons
- Directory service changes
- Audit and authentication policy changes

![Domain Controller Audit Configuration](../screenshots/05-group-policy-configuration/13-domain-controller-audit-configuration.png)

### Workstation Audit Policy

The Computers - Audit Policy GPO was linked to the Computers OU.

The configuration focused on:

- Successful and unsuccessful logons
- Logoff events
- Special logon events
- User account management
- Security group management
- Process creation
- Other object access events
- Audit policy changes

![Computers Audit Configuration](../screenshots/05-group-policy-configuration/14-computers-audit-configuration.png)

### Advanced Audit Policy Enforcement

The following security option was enabled in both audit GPOs:

Audit: Force audit policy subcategory settings (Windows Vista or later) to override audit policy category settings.

This setting makes sure the advanced audit settings are used instead of the old, general ones.

### Effective Audit Policy Verification

The effective audit configuration was verified locally on both systems using:

```cmd
auditpol /get /category:*
```

**Domain Controller:**

![Domain Controller Audit Verification](../screenshots/05-group-policy-configuration/15-domain-controller-audit-verification.png)

**Windows 11 Workstation:**

![Computers Audit Verification](../screenshots/05-group-policy-configuration/16-computers-audit-verification.png)

## Active Directory Object Auditing

To validate directory service change auditing, a System Access Control List was configured on a selected domain user object.

| Parameter | Configuration |
|---|---|
| Object | Jan Nowak |
| Principal | Everyone |
| Audit Type | Success |
| Applies To | This object only |
| Audited Operation | Write all properties |

![SACL Auditing](../screenshots/05-group-policy-configuration/17-sacl-auditing.png)

The System Access Control List defines which operations are audited.

## Directory Service Change Verification

The description attribute of the selected domain user was modified to generate a directory service change event.

The operation was successfully recorded in the Security event log on the domain controller.

| Parameter | Value |
|---|---|
| Event ID | 5136 |
| Event Description | A directory service object was modified |
| Event Log | Security |
| Source Host | DC01 |

![Directory Service Changes Event Viewer](../screenshots/05-group-policy-configuration/18-directory-service-changes-eventviewer.png)

## PowerShell Logging Verification

A PowerShell command was executed on the Windows 11 workstation to validate Script Block Logging.

The generated event was verified in Event Viewer.

| Parameter | Value |
|---|---|
| Event ID | 4104 |
| Event Type | Script Block Logging |
| Event Log | Microsoft-Windows-PowerShell/Operational |
| Source Host | Domain workstation |

![PowerShell Logs Verification](../screenshots/05-group-policy-configuration/19-powershell-logs-verification.png)

## Outcome

Centralized security, administrative, and audit policies were implemented within the Active Directory environment.

Domain account security settings, workstation firewall configuration, automatic session locking, and group-based network drive mapping were configured through Group Policy.

Advanced audit policies and PowerShell logging were configured, with directory service change auditing and Script Block Logging validated through local security events.

The environment is now prepared for further infrastructure administration, security assessment, hardening, and centralized log collection using Splunk SIEM.
