
# 08 – Backup & Recovery

## Objective

The objective of this stage was to implement backup and recovery mechanisms for the Active Directory environment.

The configuration focused on System State Backup, automated backup scheduling, and recovery of deleted Active Directory objects.

## Backup Storage Configuration

A separate virtual disk was added to DC01 to provide dedicated backup storage.

| Parameter | Value |
|---|---|
| Server | DC01 |
| Disk Capacity | 60 GB |
| Partition Style | GPT |
| File System | NTFS |
| Drive Letter | E: |
| Volume Label | Backup |

![Backup Storage Configuration](../screenshots/08-backup-recovery/01-backup-storage-configuration.png)

## Windows Server Backup

The Windows Server Backup feature was installed on DC01 to provide native Windows Server backup and recovery capabilities.

A System State Backup was configured to protect critical system components, including the Active Directory database, SYSVOL, system registry, and Certificate Services.

| Parameter | Value |
|---|---|
| Backup Type | System State |
| Backup Destination | Local Volume (E:) |
| Backup Mode | Backup Once |

![System State Backup Configuration](../screenshots/08-backup-recovery/02-system-state-backup-configuration.png)

The initial System State Backup completed successfully.

![Successful System State Backup](../screenshots/08-backup-recovery/03-system-state-backup-success.png)

## Backup Schedule Configuration

An automated daily backup schedule was configured using Windows Server Backup.

| Parameter | Value |
|---|---|
| Backup Type | System State |
| Frequency | Daily |
| Scheduled Time | 02:00 AM |
| Destination | E: |

![Backup Schedule Configuration](../screenshots/08-backup-recovery/04-backup-schedule.png)

## Active Directory Recycle Bin

Active Directory Recycle Bin was enabled to allow recovery of accidentally deleted Active Directory objects.

![Active Directory Recycle Bin Enabled](../screenshots/08-backup-recovery/05-ad-recycle-bin-enabled.png)

## User Deletion and Recovery Test

A dedicated test user was created within the HR organizational unit and added to the existing HR security group.

| Parameter | Value |
|---|---|
| Account | Recovery |
| Organizational Unit | Company / Users / HR |
| Security Group | Global_HR |

### Group Membership Before Deletion

![Recovery User Group Membership](../screenshots/08-backup-recovery/06-recovery-user-group-membership.png)

### User Deletion

The test user was deleted and located within the Deleted Objects container in Active Directory Administrative Center.

![Deleted User Object](../screenshots/08-backup-recovery/07-deleted-user-object.png)

### User Recovery

The deleted user was restored to its original organizational unit using Active Directory Recycle Bin.

The restored account kept its original security group membership.

![Restored User Group Membership](../screenshots/08-backup-recovery/08-restored-user-group-membership.png)

## Recovery Verification

| Test | Result |
|---|---|
| System State Backup | Successful |
| Backup Schedule Configuration | Successful |
| Active Directory Recycle Bin | Enabled |
| User Deletion | Successful |
| User Recovery | Successful |
| Group Membership Preservation | Verified |

## Module Reflections

The backup was stored on a separate virtual disk within the same virtual machine as a laboratory simplification.

In a production environment, backups should be stored on isolated backup infrastructure, with additional offline or immutable copies to protect against ransomware and unauthorized deletion.

## Summary

System State Backup was successfully performed on the domain controller, and an automated backup schedule was configured. Active Directory Recycle Bin was enabled and tested by restoring a deleted user account while preserving its original group membership.
