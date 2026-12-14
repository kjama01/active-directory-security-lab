# 06 – DNS & DHCP Administration

## Objective

The objective of this stage was to extend the existing Active Directory infrastructure by configuring and administering DNS and DHCP services.

The configuration focused on internal and external DNS resolution, DNS record management, centralized IP address allocation, DHCP reservations, and secure dynamic DNS updates.

## DNS Infrastructure Verification

The DNS Server role was previously installed during the Active Directory Domain Services deployment.

The existing DNS infrastructure was reviewed before introducing additional configuration changes.

| Parameter | Value |
|---|---|
| DNS Server | dc01 |
| IP Address | 192.168.100.20 |
| Active Directory Domain | lab.local |
| Network | 192.168.100.0/24 |

The existing forward lookup zones included:

- lab.local
- _msdcs.lab.local

These zones contain DNS records required for domain name resolution and Active Directory service discovery.

![DNS Infrastructure](../screenshots/06-dns-dhcp-administration/01-dns-infrastructure.png)


## DNS Forwarders

The existing DNS forwarder configuration was reviewed in DNS Manager under the Forwarders tab.

| Parameter | Value |
|---|---|
| DNS Forwarder | 192.168.100.2 |

The VMware NAT gateway was already configured as the DNS forwarder.

The existing configuration was kept without introducing unnecessary changes.

![DNS Forwarders](../screenshots/06-dns-dhcp-administration/02-dns-forwarders.png)

## DNS Resolution Verification

Internal and external DNS resolution was tested from the Windows 11 domain workstation using PowerShell.

External DNS resolution:

```powershell
Resolve-DnsName -Name google.com -Server 192.168.100.20 -DnsOnly
```

Internal DNS resolution:

```powershell
Resolve-DnsName -Name dc01.lab.local -Server 192.168.100.20 -DnsOnly
```

| DNS Query | Result |
|---|---|
| google.com | Successfully rewolwer IPv4 and IPv6 addresses |
| dc01.lab.local | Successfully resolved to 192.168.100.20 |

Both queries were successfully resolved by the internal DNS server.

The results confirmed that the domain workstation could resolve both internal and external DNS names using DC01.

![DNS Resolution Verification](../screenshots/06-dns-dhcp-administration/03-dns-resolution-verifiaction.png)

## Reverse Lookup Zone

An IPv4 reverse lookup zone was created to support reverse DNS resolution within the laboratory network.

Unlike forward lookup zones, reverse lookup zones allow IP addresses to be resolved to DNS hostnames using PTR records.

| Parameter | Configuration |
|---|---|
| Zone Name | 100.168.192.in-addr.arpa |
| Network ID | 192.168.100 |
| Zone Type | Active Directory-Integrated |
| Replication Scope | All DNS servers in this domain |
| Dynamic Updates | Secure only |

A PTR record was created for the domain controller:

| IP Address | Hostname |
|---|---|
| 192.168.100.20 | dc01.lab.local |

![Reverse Lookup Zone Configuration](../screenshots/06-dns-dhcp-administration/04-reverse-lookup-zone-configuration.png)

## Reverse DNS Verification

Reverse DNS resolution was verified from the Windows 11 workstation.

```powershell
Resolve-DnsName -Name 192.168.100.20 -Type PTR -Server 192.168.100.20
```

```cmd
nslookup 192.168.100.20
```

The IP address was successfully resolved to the domain controller hostname.

![Reverse DNS Verification](../screenshots/06-dns-dhcp-administration/05-reverse-dns-verification.png)

## DNS Record Administration

Additional DNS records were configured for the Ubuntu Server hosting Splunk SIEM, deployed during the previous SOC Home Lab project.

| Record Type | Name | Value |
|---|---|---|
| A | soc-splunk.lab.local | 192.168.100.10 |
| PTR | 192.168.100.10 | soc-splunk.lab.local |
| CNAME | splunk | soc-splunk.lab.local |

The CNAME record provides a service alias independent of the underlying server hostname.

This allows the Splunk service to retain a consistent DNS name if its hosting server changes in the future.

![DNS Records Configuration](../screenshots/06-dns-dhcp-administration/06-dns-records-configuration.png)

## DHCP Server Deployment

Initially, IP addresses were assigned to virtual machines by the VMware DHCP service.

To introduce centralized network configuration management, the DHCP Server role was installed on DC01 and authorized in Active Directory.

The existing VMware NAT infrastructure was kept.

DHCP authorization was verified using PowerShell:

```powershell
Get-DhcpServerInDC
```

![DHCP Server Authorization](../screenshots/06-dns-dhcp-administration/07-dhcp-server.png)

## Network Addressing Plan

The existing network addressing scheme was preserved during the DHCP migration.

| Device or Service | IP Address |
|---|---|
| VMware NAT Gateway | 192.168.100.2 |
| SOC-SPLUNK | 192.168.100.10 |
| DC01 | 192.168.100.20 |
| DHCP Address Pool | 192.168.100.100–199 |
| Network Address | 192.168.100.0/24 |
| Subnet Mask | 255.255.255.0 |

## DHCP Scope Configuration

A dedicated DHCP scope was created for domain computers.

| Parameter | Value |
|---|---|
| Scope Name | LAB-Computers |
| Start IP Address | 192.168.100.100 |
| End IP Address | 192.168.100.199 |
| Subnet Mask | 255.255.255.0 |

![DHCP Scope Configuration](../screenshots/06-dns-dhcp-administration/08-dhcp-scope-configuration.png)

## DHCP Scope Options

The DHCP scope was configured to automatically provide clients with the required network parameters.

| DHCP Option | Description | Value |
|---|---|---|
| 003 | Router | 192.168.100.2 |
| 006 | DNS Servers | 192.168.100.20 |
| 015 | DNS Domain Name | lab.local |

![DHCP Scope Options](../screenshots/06-dns-dhcp-administration/09-dhcp-scope-options.png)

## DHCP Migration

The DHCP service was migrated from VMware to Windows Server.

The migration was performed in the following order:

1. Installed and authorized Windows DHCP Server.
2. Created an inactive DHCP scope.
3. Configured DHCP scope options.
4. Disabled the VMware DHCP service on VMnet8.
5. Activated the Windows DHCP scope.
6. Configured the Windows 11 workstation to obtain IP and DNS settings automatically.

The VMware NAT gateway and existing network configuration remained unchanged.

## DHCP Client Verification

The Windows 11 workstation was configured to automatically obtain its IP address and DNS server settings.

The existing DHCP lease was released and renewed:

The workstation received the following network configuration:

| Parameter | Value |
|---|---|
| Computer Name | SOC-WIN11-01 |
| IPv4 Address | 192.168.100.100 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.100.2 |
| DHCP Server | 192.168.100.20 |
| DNS Server | 192.168.100.20 |
| DNS Domain | lab.local |

![DHCP Client Verification](../screenshots/06-dns-dhcp-administration/10-dhcp-client-verification.png)

The configuration confirmed that the Windows DHCP Server was responsible for providing network settings to the domain workstation.

## DHCP Address Leases

The assigned IP address was verified directly in DHCP Manager under Address Leases.

The DHCP server maintains information about allocated addresses, client identifiers, hostnames, and lease expiration times.

![DHCP Address Leases](../screenshots/06-dns-dhcp-administration/11-dhcp-address-leases.png)

## DHCP Reservation

A DHCP reservation was created for the Windows 11 workstation by converting its existing DHCP lease into a reservation.

| Parameter | Value |
|---|---|
| Computer Name | SOC-WIN11-01 |
| Reserved IP Address | 192.168.100.100 |
| Client Identification | MAC Address |

![DHCP Reservation](../screenshots/06-dns-dhcp-administration/12-dhcp-reservation.png)

The reservation ensures that the workstation receives the same IP address from the DHCP server while keeping automatic network configuration.

## DHCP and Dynamic DNS Integration

Dynamic DNS updates were configured to allow the DHCP server to register and maintain DNS records associated with DHCP clients.

The following settings were enabled:

- Enable DNS dynamic updates.
- Always dynamically update DNS A and PTR records.
- Discard A and PTR records when the lease is deleted.
- Dynamically update DNS records for clients that do not request updates.

![DHCP DNS Integration](../screenshots/06-dns-dhcp-administration/13-dhcp-dns-integration.png)

This configuration reduces the need for manual DNS record administration when devices receive or change their IP addresses.

## Dedicated DNS Update Service Account

Since the DHCP Server role was deployed directly on the domain controller, a dedicated domain account was created for secure dynamic DNS updates.

A separate Organizational Unit named Service Accounts was created under the Company OU.

| Parameter | Value |
|---|---|
| Account Name | svc-dhcp-dns |
| Organizational Unit | Company / Service Accounts |
| Account Type | Standard domain user |
| Purpose | Secure DHCP DNS updates |

The account credentials were configured in the DHCP IPv4 advanced properties.

The account was not granted membership in privileged administrative groups.

## Dynamic DNS Registration Verification

The reverse lookup zone was reviewed after configuring DHCP and DNS integration.

A dynamically registered PTR record was present for the Windows 11 workstation.

| IP Address | Hostname | Record Registration |
|---|---|---|
| 192.168.100.10 | soc-splunk.lab.local | Static |
| 192.168.100.20 | dc01.lab.local | Static |
| 192.168.100.100 | SOC-WIN11-01.lab.local | Dynamic |

![Dynamic DNS Registration](../screenshots/06-dns-dhcp-administration/14-dhcp-dns-update.png)

The timestamp associated with the workstation PTR record distinguishes it from the manually configured static records.

## Infrastructure Overview

The updated laboratory infrastructure consists of the following services:

| Component | Role |
|---|---|
| VMware NAT Gateway | Network routing and internet connectivity |
| DC01 | Active Directory, DNS and DHCP |
| SOC-WIN11-01 | Domain workstation and DHCP client |
| SOC-SPLUNK | Centralized security monitoring and log analysis |

## Summary

The Active Directory laboratory was extended with centralized DNS and DHCP administration.

The DNS infrastructure was reviewed and expanded with a secure reverse lookup zone and additional A, PTR, and CNAME records.

IP address allocation was successfully migrated from VMware DHCP to Windows DHCP Server without changing the existing network topology.

DHCP scope options, address leases, and reservations were configured to support centralized workstation network management.

Secure dynamic DNS updates were configured using a dedicated non-administrative service account.
