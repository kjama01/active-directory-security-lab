# 03 – Domain Join

## Objective

The objective of this stage was to join with existing Windows 11 endpoint into the Active Directory domain established in the previous stage.

## DNS Configuration

The Windows 11 endpoint was configured to use the domain controller as its primary DNS server.

| Parameter | Configuration |
|---|---|
| Hostname | SOC-WIN11-01 |
| IP Assignment | DHCP |
| Preferred DNS Server | 192.168.100.20 |

This configuration allows the endpoint to resolve internal domain names and locate Active Directory services.

## Domain Join

The Windows 11 endpoint was joined to the Active Directory domain using the System Properties.

## Domain Membership Verification

Domain membership was verified through the Computer Name tab in System Properties.

![Domain Membership](../screenshots/03-domain-join/01-domain-membership.png)

## Active Directory Verification

Active Directory Users and Computers was used to verify that the endpoint was succesfully registered in the domain.

![Domain Computer Object](../screenshots/03-domain-join/02-domain-computer-object.png)

## Outcome

The existing Windows 11 endpoint successfully joined the Active Directory domain.
