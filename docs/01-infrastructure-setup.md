
# 01 – Active Directory Infrastructure Setup

## Objective

The objective of this stage was to prepare a Windows Server virtual machine for Active Directory deployment within the existing SOC home lab infrastructure.

## Existing Infrastructure

This project extends the infrastructure established in my previous [SOC Home Lab – Splunk SIEM](https://github.com/kjama01/soc-splunk-lab) project.

The existing VMware NAT network, Windows 11 endpoint, and Splunk SIEM server will be reused.

## Virtual Machine Configuration

| Parameter | Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Operating System | Windows Server 2025 |
| Hostname | DC01 |
| RAM | 4 GB |
| CPU | 2 vCPU |
| Disk | 50 GB |
| Network Adapter | VMnet8 – NAT |

## Network Configuration

| Parameter | Value |
|---|---|
| IP Address | 192.168.100.20 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.100.2 |

## Configuration Verification

The network configuration was verified using the following command:

```cmd
ipconfig /all
```

![Network Configuration](../screenshots/01-infrastructure-setup/01-network-configuration.png)

## Outcome

The Windows Server virtual machine was prepared for Active Directory Domain Services deployment within the existing laboratory network.
