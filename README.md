
# Active Directory Security Lab

## Project Overview

This project focuses on designing, deploying, securing, and monitoring an Active Directory environment within a virtualized home lab.

It extends my previous [SOC Home Lab - Splunk SIEM](https://github.com/kjama01/soc-splunk-lab) project by introducing a Windows Server domain controller into the existing infrastructure.

The primary goal is to gain hands-on experience in Active Directory administration, security configuration, hardening, Windows event log analysis, and domain threat detection using Splunk SIEM.

## Lab Architecture

- **Hypervisor:** VMware Workstation Pro
- **Network:** VMnet8 - NAT
- **Domain Controller:** Windows Server 2025
- **Endpoint:** Windows 11
- **SIEM Server:** Ubuntu Server - Splunk Enterprise

## Project Objectives

- Active Directory Domain Services deployment
- Domain workstation integration
- Organizational Units, users, and security groups
- Group Policy configuration
- Identity and access management
- Centralized security and audit policies
- DNS and DHCP administration
- Administrative account separation and delegation of control
- Windows LAPS and local administrator management
- Active Directory security hardening
- AD CS, LDAP signing, and LDAPS
- Backup and recovery
- Splunk SIEM integration
- Active Directory security monitoring, event log analysis, and threat detection

## Project Documentation

| Stage | Documentation |
|---|---|
| 01 | [Active Directory Infrastructure Setup](docs/01-infrastructure-setup.md) |
| 02 | [Active Directory Deployment](docs/02-active-directory-deployment.md) |
| 03 | [Domain Join](docs/03-domain-join.md) |
| 04 | [Organizational Structure & Access Management](docs/04-organization-structure.md) |
| 05 | [Group Policy & Audit Configuration](docs/05-group-policy-configuration.md) |
| 06 | [DNS & DHCP Administration](docs/06-dns-dhcp-administration.md) |
| 07 | [Active Directory Security & Hardening](docs/07-active-directory-security-hardening.md) |
| 08 | [Backup & Recovery](docs/08-backup-recovery.md) |
| 09 | [Splunk SIEM Integration](docs/09-splunk-siem-integration.md) |
| 10 | [AD Security Scenarios & Detection](docs/10-ad-security-scenarios-detection.md) |

## Author

Kyjama
