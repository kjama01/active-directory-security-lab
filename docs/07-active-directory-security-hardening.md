
# 07 – Active Directory Security & Hardening

## Objective

The objective of this stage was to improve the security of the existing Active Directory environment.

The configuration focused on administrative account separation, delegation of control, Windows LAPS, centralized local administrator management, LDAP signing, and LDAPS.

## Administrative Account Separation

A dedicated Helpdesk account was created to separate administrative tasks from daily user activities.

| Parameter | Value |
|---|---|
| Account | helpdesk-admin |
| Organizational Unit | Company / Administrators |
| Security Group | Global_Helpdesk |
| Group Scope | Global |
| Group Type | Security |

The account was not added to Domain Admins. Administrative permissions were assigned through security group membership following the principle of least privilege.

![Helpdesk Account Membership](../screenshots/07-active-directory-security-hardening/01-helpdesk-account-membership.png)

## Delegation of Control

The Global_Helpdesk security group was granted permission to reset user passwords within the HR organizational unit.

| Parameter | Value |
|---|---|
| Security Group | Global_Helpdesk |
| Delegation Scope | Company / Users / HR |
| Delegated Permission | Reset user passwords and force password change at next logon |

This configuration allows Helpdesk administrators to perform password resets without requiring domain administrator privileges.

![Helpdesk Delegation Configuration](../screenshots/07-active-directory-security-hardening/02-helpdesk-delegation-configuration.png)

## Delegated Permissions Verification

Remote Server Administration Tools were installed on the Windows 11 workstation to allow remote Active Directory administration.

The delegated permissions were tested using the helpdesk-admin account.

| Test | Result |
|---|---|
| Password reset within HR OU | Successful |
| Password reset within IT OU | Access denied |

The results confirmed that the delegated permissions were limited to the intended organizational unit.

### Successful Password Reset

![Successful Password Reset](../screenshots/07-active-directory-security-hardening/03-delegated-password-reset-success.png)

### Unauthorized Password Reset

![Unauthorized Password Reset](../screenshots/07-active-directory-security-hardening/04-delegated-password-reset-failed.png)

## Windows LAPS Deployment

Windows Local Administrator Password Solution (LAPS) was deployed to automatically manage local administrator passwords on domain workstations.

Before extending the Active Directory schema, a VMware snapshot was created as a laboratory recovery point.

The Active Directory schema was extended using PowerShell:

```powershell
Update-LapsADSchema -Verbose
```

This operation added the attributes required to store Windows LAPS password information in Active Directory.

![LAPS Schema Update](../screenshots/07-active-directory-security-hardening/05-laps-update.png)

## LAPS Computer Permissions

Domain computers were granted permission to update their own LAPS attributes in Active Directory.

```powershell
Set-LapsADComputerSelfPermission -Identity "OU=Computers,OU=Company,DC=lab,DC=local"
```

The permissions were configured at the organizational unit level to support centralized password management for domain workstations.

![LAPS Computer Permissions](../screenshots/07-active-directory-security-hardening/06-laps-computers-permissions.png)

## Windows LAPS Group Policy Configuration

A dedicated Group Policy Object was created and linked to the Company / Computers OU.

| Parameter | Value |
|---|---|
| GPO Name | Computers - Windows LAPS |
| Password Backup Directory | Active Directory |
| Password Length | 24 characters |
| Password Age | 30 days |
| Password Complexity | Large Letters, small letters, numbers and special characters |
| Password Encryption | Enabled |
| Automatic Account Management | Enabled |

### Password Backup Directory

Active Directory was configured as the password backup directory.

![LAPS Backup Directory](../screenshots/07-active-directory-security-hardening/07-laps-backup-directory.png)

### Password Settings

Password complexity, length, and automatic password rotation were configured.

![LAPS Password Settings](../screenshots/07-active-directory-security-hardening/08-laps-password-settings.png)

### Automatic Account Management

Automatic account management was enabled to allow Windows LAPS to create and manage a dedicated local administrator account.

![LAPS Automatic Account Management](../screenshots/07-active-directory-security-hardening/09-laps-automatic-account-management.png)

### LAPS GPO Configuration

![LAPS GPO Configuration](../screenshots/07-active-directory-security-hardening/10-laps-gpo-configuration.png)

## Windows LAPS Verification

The Group Policy configuration was applied on the Windows 11 workstation.

```powershell
gpupdate /force
Invoke-LapsPolicyProcessing
```

The local administrator account was successfully created and added to the local Administrators group.

![LAPS Local Account Verification](../screenshots/07-active-directory-security-hardening/11-laps-local-account-verification.png)

The Windows LAPS Operational event log was reviewed to verify successful password management.

| Event ID | Description |
|---|---|
| 10018 | Password successfully backed up to Active Directory |
| 10020 | Local administrator password successfully updated |

![LAPS Event Verification](../screenshots/07-active-directory-security-hardening/12-laps-event-verification.png)

## LAPS Access Control Verification

Access to the managed local administrator password was tested using the helpdesk-admin account.

The account was unable to retrieve the LAPS password, confirming that the delegated Helpdesk permissions did not provide access to local administrator credentials stored in Active Directory.

![LAPS Unauthorized Access](../screenshots/07-active-directory-security-hardening/13-laps-helpdesk-admin-unauthorized-access.png)

## Centralized Local Administrator Management

The workstation-admin account was created and added to the Global_Workstations_Admins security group to separate workstation administration from domain administration.

This allows IT administrators to install software, manage system settings, and troubleshoot domain workstations without requiring Domain Admin privileges.

Managing these permissions through a security group also allows administrators to grant or revoke access centrally, without manually configuring each workstation.

| Parameter | Value |
|---|---|
| Account | workstation-admin |
| Security Group | Global_Workstations_Admins |
| Group Scope | Global |
| Group Type | Security |

![Workstation Administrator Group](../screenshots/07-active-directory-security-hardening/14-workstation-admin-group.png)

A Group Policy Object was created to automatically add the domain security group to the local Administrators group on domain workstations.

| Parameter | Value |
|---|---|
| GPO Name | Computers - Local Administrators |
| GPO Scope | Company / Computers |
| Local Group | Administrators |
| Action | Update |
| Added Group | LAB\Global_Workstations_Admins |

Existing local administrator group members were preserved during the configuration.

![Local Administrators GPO](../screenshots/07-active-directory-security-hardening/15-local-administrators-gpo.png)

## Local Administrator Verification

The Group Policy configuration was applied and verified on the Windows 11 workstation.

```cmd
net localgroup Administrators
```

The domain security group was successfully added to the local Administrators group.

This configuration allows centralized workstation administration through Active Directory security group membership.

![Local Administrators Verification](../screenshots/07-active-directory-security-hardening/16-local-administrators-verification.png)

## LDAP Signing

LDAP signing was enforced through a dedicated Group Policy Object linked to the Domain Controllers OU.

| Parameter | Value |
|---|---|
| GPO Name | DC - LDAP Security |
| Policy | Domain controller: LDAP server signing requirements enforcement |
| Setting | Enabled |

LDAP signing protects LDAP communication against unauthorized modification and reduces the risk of certain on-path attack and relay attacks.

![LDAP Signing Enforcement](../screenshots/07-active-directory-security-hardening/17-ldap-signing-enforcement.png)

## Active Directory Certificate Services

The Active Directory Certificate Services (AD CS) role was installed on DC01 to provide an internal Public Key Infrastructure (PKI).

An Enterprise Root Certification Authority was configured to issue certificates within the Active Directory environment.

| Parameter | Value |
|---|---|
| CA Name | lab-root-ca |
| Setup Type | Enterprise CA |
| CA Type | Root CA |
| Key Algorithm | RSA |
| Key Length | 2048 bits |
| Hash Algorithm | SHA256 |
| Validity Period | 5 years |

![Root CA Configuration](../screenshots/07-active-directory-security-hardening/18-root-ca-configuration.png)

### PKI Design Considerations

Due to limited laboratory resources, a single-tier Enterprise Root CA was deployed directly on the domain controller.

In a production environment, a two-tier PKI with an offline Root CA and a separate Issuing CA would provide stronger isolation and better protection of the root CA private key.

## Domain Controller Certificate

A certificate issued by the internal certification authority was installed on the domain controller to support secure LDAP communication.

| Parameter | Value |
|---|---|
| Server | dc01.lab.local |
| Issuing CA | lab-root-ca |
| Certificate Purpose | Server Authentication |

The certificate allows clients to verify the identity of the domain controller when establishing a TLS connection.

![Domain Controller Certificate](../screenshots/07-active-directory-security-hardening/19-domain-controller-certification.png)

## LDAPS Verification

LDAPS connectivity was verified from the Windows 11 workstation using PowerShell.

```powershell
Test-NetConnection dc01.lab.local -Port 636
```

The result confirmed that the LDAPS port was reachable from the domain workstation.

![LDAPS Connectivity Verification](../screenshots/07-active-directory-security-hardening/20-ldaps-connectivity-verification.png)

## Additional Security Considerations

The security configuration could be further improved by enforcing SMB signing and restricting NTLM authentication in favor of Kerberos.

These measures would reduce the risk of relay attacks and insecure authentication. They were outside the scope of this stage.

## Summary

The Active Directory environment was hardened through administrative account separation, delegated permissions, Windows LAPS, and centralized local administrator management.

The principle of least privilege was applied to separate Helpdesk, workstation administration, and domain administration responsibilities.

An internal certification authority was deployed, LDAP signing was enforced, and encrypted LDAP communication was successfully verified.

These configurations improve the security of the domain environment and provide a foundation for further security monitoring and threat detection.
