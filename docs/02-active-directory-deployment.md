
# 02 – Active Directory Deployment

## Objective

The objective of this stage was to deploy Active Directory Domain Services and establish a new Active Directory forest and domain

## AD DS Installation

The Active Directory Domain Services role was installed using the Add Roles and Features in Server Manager.

After installation, the server was promoted to a domain controller by creating a new Active Directory forest.

## Domain Configuration

| Parameter | Configuration |
|---|---|
| Domain Name | lab.local |
| NetBIOS Name | lab |
| Domain Controller | DC01 |
| IP Address | 192.168.100.20 |
| DNS Server | Enabled |
| Deployment Type | New Forest |

## DNS Configuration

The domain controller was configured to use its own DNS server to support internal domain name resolution.

| Parameter | Value |
|---|---|
| Preferred DNS Server | 192.168.100.20 |

## Active Directory Verification

Active Directory Users and Computers was used to verify the deployment and inspect the default domain structure.

![Active Directory Users and Computers](../screenshots/02-active-directory-deployment/02-active-directory-deployment.png)

The domain controller configuration was additionally verified using PowerShell:

```powershell
Get-ADDomainController
```

![Domain Controller Verification](../screenshots/02-active-directory-deployment/03-domain-controller-verification.png)

## Outcome

Active Directory domain controller was succesfully deployed.

The environment is now prepared for domain workstation integration, organizational structure configuration, centralized security policies, and domain security monitoring.
