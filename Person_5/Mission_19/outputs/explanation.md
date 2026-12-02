# Mission 19 – System Hardening

## 1. UFW Firewall
The UFW firewall was enabled with the default incoming policy set to deny and the outgoing policy set to allow.

This reduces the risk of unauthorized incoming network connections while allowing the system to make normal outgoing connections. The firewall status was checked after enabling it and confirmed as active.

Evidence: firewall-status.txt

## 2. Automatic Security Updates
Automatic package-list updates and unattended upgrades were enabled. The configuration contains:

- APT::Periodic::Update-Package-Lists "1";
- APT::Periodic::Unattended-Upgrade "1";

The unattended-upgrades service was also verified as enabled and running.

This helps the system receive applicable security updates without relying entirely on manual update checks.

Evidence: automatic-updates.txt

## 3. Kernel Address Protection
The kernel setting kernel.kptr_restrict was changed from 1 to 2 using a persistent configuration file:

/etc/sysctl.d/99-securelab-hardening.conf

The setting restricts exposure of kernel addresses, making it harder for unprivileged users to obtain information that could assist certain attacks. The new value was applied with sysctl --system and verified as 2.

Evidence: kptr-before.txt and kptr-after.txt

## Existing Security Protections
The following protections were already enabled before this hardening change and were recorded as part of the system baseline:

- kernel.dmesg_restrict = 1
- fs.protected_hardlinks = 1
- fs.protected_symlinks = 1
- AppArmor enabled

These were documented but are not counted as new changes.

## Verification and Reflection
The firewall status, automatic-update configuration, unattended-upgrades service, and final kernel setting were checked after configuration.

A VirtualBox snapshot named Before_Mission_19_Hardening was created before making changes, providing a rollback point.

The exercise showed that system hardening involves reducing unnecessary exposure, applying security updates, and strengthening kernel protections while checking that the system remains operational.
