
# 09 – Splunk SIEM Integration

## Objective

The objective of this stage was to extend the existing Splunk SIEM infrastructure with centralized monitoring of the Active Directory environment.

The configuration focused on domain controller log collection, Windows security event analysis, and verification of Active Directory audit events.

## Existing SIEM Infrastructure

The Splunk infrastructure deployed during the previous [SOC Home Lab](https://github.com/kjama01/soc-splunk-lab) project was reused.

| Component | Configuration |
|---|---|
| SIEM Platform | Splunk Enterprise |
| Splunk Server | SOC-SPLUNK |
| Operating System | Ubuntu |
| IP Address | 192.168.100.10 |
| Receiving Port | TCP 9997 |
| Existing Forwarder | SOC-WIN11-01 |
| Event Index | windows |

The existing Windows workstation log collection was verified before extending the monitoring infrastructure.

![Existing Log Collection Verification](../screenshots/09-splunk-siem-integration/01-existing-logs-collection-verification.png)

## Universal Forwarder Deployment

Splunk Universal Forwarder was installed on the DC01 domain controller.

| Parameter | Value |
|---|---|
| Host | DC01 |
| Operating System | Windows Server 2025 |
| Receiving Indexer | 192.168.100.10 |
| Receiving Port | TCP 9997 |
| Deployment Server | Not configured |

The connection between the Universal Forwarder and the Splunk server was verified using the following command:

```cmd
splunk.exe list forward-server
```

![DC01 Forwarder Connection](../screenshots/09-splunk-siem-integration/02-dc-forwarder-connection.png)

## Windows Event Log Configuration

The inputs.conf configuration file was modified to define the monitored event logs and assign them to the existing windows index.

```ini
[WinEventLog://Application]
disabled = 0
index = windows
renderXml = true

[WinEventLog://Security]
disabled = 0
index = windows
renderXml = true

[WinEventLog://System]
disabled = 0
index = windows
renderXml = true

[WinEventLog://Microsoft-Windows-PowerShell/Operational]
disabled = 0
index = windows
renderXml = true
```

![DC01 Event Log Configuration](../screenshots/09-splunk-siem-integration/03-dc-event-log-configuration.png)

The SplunkForwarder service was restarted to apply the updated configuration.

## Log Collection Verification

The following SPL query was used to verify centralized log collection:

```spl
index=windows
| stats count by host, source
```

The results confirmed that events from both the domain controller and the domain workstation were collected within the same index.

![DC01 Log Collection Verification](../screenshots/09-splunk-siem-integration/04-dc-log-collection-verification.png)

## Active Directory Event Verification

The collected domain controller events were analyzed using the following SPL query:

```spl
index=windows host=DC01* EventCode=*
| stats count by EventCode
| sort - count
```

The following security events were identified:

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4662 | Operation performed on a directory service object |
| 4672 | Special privileges assigned to a new logon |
| 4688 | New process created |
| 4768 | Kerberos authentication ticket requested |
| 4769 | Kerberos service ticket requested |
| 4104 | PowerShell Script Block Logging |

The results confirmed that the audit policies configured in previous stages generated events that were successfully collected and indexed by Splunk.

![Active Directory Event Verification](../screenshots/09-splunk-siem-integration/05-active-directory-events-verification.png)

## Module Reflections

The existing SIEM infrastructure was extended without deploying an additional Splunk instance.

Windows Security Event Logs were used as the primary source of Active Directory security events. Dedicated Active Directory Monitoring (ADMon) was not enabled because directory inventory and attribute collection were outside the scope of this stage.

The Universal Forwarder was configured to run under the Local System account as a laboratory simplification.

## Summary

The existing Splunk SIEM infrastructure was successfully extended to collect and analyze domain controller events. Centralized monitoring of the Active Directory environment provides the foundation for security event analysis and threat detection.
