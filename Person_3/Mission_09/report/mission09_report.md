# Mission 9: Too Much Power

## 1. Question

How can Linux provide specific privileges to programs without granting them full root access?

## 2. Prediction

I expected that a normal user would have limited privileges compared to the root user. I also expected that some programs would have specific Linux capabilities that allow them to perform privileged operations without requiring full root access.

## 3. Experiment

I used the following commands to inspect the current user identity, sudo privileges and existing Linux capabilities.

```bash
sudo apt install -y libcap2-bin
id
sudo -l
capsh --print | head -40
getcap -r /usr/bin 2>/dev/null | head -20
```

The experiment was performed without modifying any system binaries or their capabilities.

## 4. Observation

### User Identity

The `id` command displayed the following output:

```text
uid=1000(sreeja) gid=1000(sreeja) groups=1000(sreeja),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users),111(lpadmin),114(lxd)
```

The UID of 1000 indicates that the current user is not root. However, the user belongs to the sudo group.

### Sudo Privileges

The `sudo -l` command displayed:

```text
User sreeja may run the following commands on securelab:
    (ALL : ALL) ALL
```

This indicates that the user is authorized to execute commands as any user and group through sudo.

### Current Capabilities

Selected output from the `capsh` command:

```text
Current: cap_wake_alarm=i
Ambient set =
Current IAB: cap_wake_alarm
uid=1000(sreeja) euid=1000(sreeja)
gid=1000(sreeja)
Guessed mode: HYBRID (4)
```

The capability `cap_wake_alarm` was present in the inheritable set but was not effective. The ambient capability set was empty.

The bounding set contained several capabilities, including `cap_chown`, `cap_net_raw` and `cap_sys_admin`. However, their presence in the bounding set does not mean that the current process actively possesses these privileges.

Both the real and effective user IDs were 1000, confirming that the process was running as a non-root user.

### Existing File Capabilities

The `getcap` command displayed:

```text
/usr/bin/mtr-packet cap_net_raw=ep
/usr/bin/ping cap_net_raw=ep
```

Both programs had the `cap_net_raw` capability, which allows raw and packet socket operations.

The letters `e` and `p` represent the effective flag and permitted capability respectively.

This shows that programs can be granted specific privileges instead of full root access.

## 5. Concept

### Root

Root is the privileged user in Linux with broad administrative control over the system.

### Sudo

Sudo allows authorized users to execute commands with the privileges of another user, commonly root.

### Linux Capabilities

Linux capabilities divide traditional root privileges into smaller, independent privileges. A program can be granted only the capabilities required to perform its intended task.

For example, the ping program has the `cap_net_raw` capability for raw network socket operations.

Privilege Separation

Privilege separation divides a system into components with different levels of privileges. Only components that require privileged operations are given the necessary privileges.

Principle of Least Privilege

The principle of least privilege states that a user, process or program should receive only the minimum privileges necessary to perform its intended task.

Diagram: Broad Privilege vs Narrow Privilege

       BROAD PRIVILEGE
       ----------------

            Program
               |
               v
        Full Root Access
               |
       +-------+-------+
       |       |       |
       v       v       v
     File   Network  System
    Access   Access  Control

    Greater security risk


       NARROW PRIVILEGE
       ----------------

         Ping Program
               |
               v
          cap_net_raw
               |
               v
       Raw Network Socket
           Operations

    Only the required
    additional privilege

    Reduced security risk

Broad privileges provide a program with extensive administrative power, whereas narrow privileges provide only the specific additional privileges required for its operation.

6. Defense

Linux capabilities and privilege separation reduce the security risks associated with granting full root privileges.

Instead of running every program as root, individual capabilities can be assigned according to the program's requirements. This limits unnecessary privileges and reduces the potential damage caused by a compromised program.

7. Verification

I verified the privilege configuration using the id, sudo -l, capsh and getcap commands.

The results confirmed that:

The current user was a non-root user with UID 1000.

The user was authorized to execute administrative commands through sudo.

The current process did not have all the capabilities listed in its bounding set as effective privileges.

The ping and mtr-packet programs had the specific file capability cap_net_raw.

The following screenshots were collected as evidence:

mission09_user_privileges.png

mission09_current_capabilities.png

mission09_file_capabilities.png

No system binaries or capability settings were modified during the experiment.

8. Reflection

Q25. Why is giving every program root privileges dangerous?

Giving every program root privileges is dangerous because it provides unnecessary administrative access. If a program contains a vulnerability or becomes compromised, an attacker could misuse its privileges to access sensitive information, modify system files or damage the system.

Q26. What is the idea behind a capability?

The idea behind a capability is to divide full root privileges into smaller, specific privileges. This allows a program to perform only the privileged operations it requires without granting it complete root access.

Q27. How can privilege separation reduce the impact of a compromised component?

Privilege separation assigns different privileges to different components based on their requirements. If one component is compromised, the attacker is limited by the privileges available to that component, reducing the potential impact on the entire system.

Without capabilities and privilege separation, programs requiring privileged operations might need broader administrative access, increasing the risk of unauthorized access and system damage.

This experiment helped me understand how Linux capabilities and privilege separation support the principle of least privilege.
