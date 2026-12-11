
# 04 – Organizational Structure & Access Management

## Objective

The objective of this stage was to establish a structured Active Directory environment representing a small organization and implement group-based access control.

## Organizational Units

Organizational Units were created to organize domain objects, separate departments, and prepare the environment for centralized Group Policy management.

The following organizational structure was implemented:

![Organizational Structure](../screenshots/04-organizational-structure/01-organization-structure.png)

The existing SOC-WIN11-01 workstation was moved from the default Computers container to the Computers OU inside Company OU.

## Domain User Accounts

Six standard domain user accounts were created and assigned to their departmental OUs.

| User | Username | Department |
|---|---|---|
| Johnny Davis | jdavis | HR |
| Britney Anders | banders | HR |
| Jan Nowak | jnowak | IT |
| Michael Jacky  | mjacky | IT |
| Michał Kowalczyk | mkowalczyk | Finance |
| Ala Kot | akot | Marketing |

![Domain User Accounts](../screenshots/04-organizational-structure/02-domain-users.png)

## Security Groups

Global security groups were created to manage departmental membership.

| Group | Scope | Type |
|---|---|---|
| Global_IT | Global | Security |
| Global_HR | Global | Security |
| Global_Finance | Global | Security |
| Global_Marketing | Global | Security |

Users were assigned to the appropriate security groups based on their departments.

![Security Group Membership](../screenshots/04-organizational-structure/03-security-group-membership.png)

## Domain User Verification

Domain authentication and security group membership were verified on the Windows 11 workstation using the following commands:

```cmd
whoami
whoami /groups
```

![Domain User Verification](../screenshots/04-organizational-structure/04-domain-user-verification.png)

## AGDLP Access Control Model

The AGDLP model was implemented to separate user accounts, organizational groups, resource access groups, and permissions.

A domain local security group named IT_Files was created, and the Global_IT global security group was added as a member.

![Security Groups](../screenshots/04-organizational-structure/05-security-groups.png)

## Resource and Permission Configuration

A temporary network share was created to validate group-based access control.

| Parameter | Configuration |
|---|---|
| Folder Path | C:\Sharedata_IT |
| Network Share | \\DC01\Sharedata_IT |
| Access Group | IT_Files |
| NTFS Permission | Modify |
| Share Permission | Change and Read |

Inherited NTFS permissions were adjusted to restrict access to authorized users while retaining administrative and system permissions.

![NTFS Permissions](../screenshots/04-organizational-structure/06-it-files-ntfs-permissions.png)
![Share Permissions](../screenshots/04-organizational-structure/06-it-files-share-permissions.png)

The network share was hosted on the domain controller for laboratory testing purposes. In a production environment, a dedicated file server would be preferable.

## Access Control Validation

### Authorized Access

The jnowak account, a member of Global_IT, was used to verify access to the shared resource.

The user successfully accessed the network share and created a test file.

![Authorized Access](../screenshots/04-organizational-structure/07-authorized-access.png)

### Unauthorized Access

The akot account, a member of Global_HR, was used to verify access restrictions.

The user attempted to access the same network share and was denied access.

![Unauthorized Access](../screenshots/04-organizational-structure/08-unauthorized-access.png)

The results confirmed that access to the shared resource was controlled through security group membership.

## Outcome

A structured Active Directory environment was established, including Organizational Units, domain users, and departmental security groups.

The AGDLP model was implemented and validated through authorized and unauthorized access tests, demonstrating group-based access control and the principle of least privilege.

The environment is now prepared for centralized Group Policy configuration, security auditing, hardening, and domain security monitoring.
