# Mission 18: Compare Access-Control Models

## 1. Question

How do different access-control mechanisms determine whether a user or process should be allowed to access a resource or perform an operation?

## 2. Prediction

I expected different access-control mechanisms to make authorization decisions based on different criteria, such as file ownership, security policies, user roles, individual permissions and specific privileges.

I also expected AppArmor to be active on the Linux VM and to enforce security policies on applications.

## 3. Experiment

I compared the observations obtained from Missions 7, 8 and 9 to understand DAC, ACLs and capabilities.

To observe Mandatory Access Control, I inspected the existing AppArmor configuration using the following commands:

```bash
sudo aa-status
sudo aa-status | grep -E 'module is loaded|profiles are|processes are|processes have'
```

I then compared these observations with the concept of Role-Based Access Control.

No AppArmor profiles or system security settings were modified during this experiment.

## 4. Observation

### Discretionary Access Control (DAC)

In Mission 7, I created a file owned by Alice. Initially, the file had permissions of 644, which allowed Bob to read its contents.

After changing the permissions to 600, Bob received a permission-denied message, while Alice could still read the file.

This demonstrated that access to a resource can be controlled through ownership and file permissions.

### Access Control Lists (ACLs)

In Mission 8, Bob initially could not read Alice's file because its permissions were set to 600.

After executing:

```bash
sudo setfacl -m u:bob:r /tmp/acl_secret.txt
```

Bob was able to read the file.

The ACL contained the following additional entries:

```text
user:bob:r--
mask::r--
```

This demonstrated that specific permissions can be granted to an individual user without granting the same permissions to all other users.

### Capabilities

In Mission 9, I inspected the existing file capabilities and obtained the following output:

```text
/usr/bin/mtr-packet cap_net_raw=ep
/usr/bin/ping cap_net_raw=ep
```

Both programs had the specific capability required for raw network socket operations.

This demonstrated how Linux can grant specific privileges instead of providing full root access.

### Mandatory Access Control (MAC)

The AppArmor inspection produced the following output:

```text
apparmor module is loaded.
228 profiles are loaded.
150 profiles are in enforce mode.
3 profiles are in complain mode.
0 profiles are in prompt mode.
0 profiles are in kill mode.
75 profiles are in unconfined mode.
19 processes have profiles defined.
18 processes are in enforce mode.
0 processes are in complain mode.
0 processes are in prompt mode.
0 processes are in kill mode.
1 processes are unconfined but have a profile defined.
0 processes are in mixed mode.
```

The output confirmed that AppArmor was active on the VM.

Out of 228 loaded profiles, 150 were in enforce mode. Additionally, 18 running processes were in enforce mode.

The complete AppArmor output also showed enforced profiles for applications and services such as `/usr/bin/man`, `/usr/sbin/cupsd` and `/usr/sbin/chronyd`.

This demonstrated that Linux supports mandatory security policies in addition to ordinary file permissions.

### Role-Based Access Control (RBAC)

RBAC determines access based on the roles assigned to users.

For example, a database administrator can be assigned a role that provides permissions to manage databases, while an ordinary employee may only have permission to view selected records.

RBAC was studied conceptually in this mission rather than through a separate practical experiment.

## 5. Concept

### Access-Control Mechanisms – Comparison Table

| Mechanism | Decision Basis | Example | Limitation |
|---|---|---|---|
| DAC | Resource ownership and permissions | Alice controls access to her file using chmod. | Owners may accidentally grant excessive permissions. |
| MAC | Centrally defined security policies enforced by the operating system | AppArmor restricts an application according to its security profile. | Security policies can be complex to configure and maintain. |
| RBAC | Roles assigned to users and permissions associated with those roles | A database administrator role provides database management permissions. | Poorly designed roles may grant unnecessary privileges. |
| ACLs | Explicit permissions assigned to individual users or groups | Bob receives read permission through setfacl. | Managing many individual ACL entries can become complicated. |
| Capabilities | Specific privileges assigned to a process or executable | Ping has the cap_net_raw capability. | Incorrectly assigned capabilities can introduce security vulnerabilities. |

### Authorization

Authorization determines whether an authenticated user or process is permitted to access a resource or perform a particular operation.

DAC, MAC, RBAC, ACLs and capabilities provide different mechanisms for making or enforcing authorization decisions.

### Realistic Scenarios

**1. DAC**

An employee creates a confidential personal document and changes its permissions so that only the employee can read and modify it.

The file owner controls access to the document.

**2. MAC**

An organization uses AppArmor to restrict a web server so that it cannot access confidential system files outside its permitted policy, even when ordinary file permissions would otherwise allow access.

This provides an additional layer of security.

**3. RBAC**

In a hospital database system, doctors are assigned a role that allows them to view and update patient medical records. Receptionists are assigned a different role that allows them to manage appointments without accessing confidential medical information.

Permissions are assigned according to job responsibilities.

**4. ACLs**

An employee wants to share a confidential document with one colleague without allowing other employees to access it.

An ACL can grant read permission specifically to that colleague while maintaining restrictions for other users.

**5. Capabilities**

A network diagnostic program requires raw network socket access but does not require complete administrative privileges.

The program can be granted the `cap_net_raw` capability instead of full root access, reducing unnecessary privileges.

## 6. Defense

Different access-control mechanisms protect resources in different ways.

DAC protects files through ownership and permissions. MAC provides additional protection through mandatory security policies. RBAC organizes permissions according to user responsibilities. ACLs provide fine-grained access permissions, while capabilities reduce the need for full root privileges.

These mechanisms support the principle of least privilege by restricting users and processes to the access and privileges they require.

Using multiple access-control mechanisms together also supports defense in depth.

## 7. Verification

I verified the access-control mechanisms using observations from the previous missions and the AppArmor inspection.

- DAC was verified by observing Bob's allowed and denied access before and after changing file permissions.
- ACLs were verified by granting Bob specific read permission and successfully accessing the file.
- Capabilities were inspected using `capsh` and `getcap`, which showed the current capability configuration and existing file capabilities.
- MAC was inspected using `aa-status`, which confirmed that AppArmor was active and enforcing security profiles.
- RBAC was explained using realistic role-based authorization scenarios.

The following evidence supports the comparison:

- mission07_before_permissions.png
- mission07_after_permissions.png
- mission08_before_acl.png
- mission08_after_acl.png
- mission09_user_privileges.png
- mission09_current_capabilities.png
- mission09_file_capabilities.png
- mission18_apparmor_status.png

The AppArmor inspection confirmed the presence of enforced security policies. A separate controlled access-denial experiment was not performed.

## 8. Reflection

### Q53. For DAC, who normally controls the access decision?

In Discretionary Access Control, the resource owner normally controls access by assigning permissions to users and groups. The operating system enforces these permissions.

### Q54. For MAC, who defines the policy?

In Mandatory Access Control, the security policy is defined by a system administrator or central security authority and enforced by the operating system. Ordinary users cannot override the policy simply by changing file permissions.

### Q55. How would RBAC express a role such as 'database administrator'?

RBAC would define a database administrator role and assign the permissions required for database management, such as creating, modifying, maintaining and backing up databases.

Users assigned to this role would receive the associated permissions without requiring each permission to be assigned individually.

### Q56. What is the security idea behind a capability?

The security idea behind a capability is to divide full root privileges into smaller, specific privileges. This allows programs to perform required privileged operations without receiving unnecessary administrative access.

### Q57. How do ACLs complement traditional permissions?

Traditional Linux permissions define access for the owner, group and others. ACLs extend these permissions by allowing specific access rights to be assigned to additional individual users and groups.

This provides more flexible and fine-grained authorization.

Without these access-control mechanisms, users and applications could receive unnecessary privileges, increasing the risk of unauthorized access, information disclosure and system damage.

This mission helped me understand how different access-control mechanisms work together to protect system resources and implement least privilege.
