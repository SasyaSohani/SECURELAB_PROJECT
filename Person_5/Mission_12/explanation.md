# Mission 12 - Linux File Permissions

## Security Question
How can Linux file permissions restrict access to sensitive files?

## Permission Design

| Path | Owner | Group | Permissions | Purpose |
|---|---|---|---|---|
| /opt/securelab | root | securelab | 755 | Allows users to access the main directory |
| /opt/securelab/public | root | securelab | 755 | Allows everyone to read and access public files |
| /opt/securelab/employees | root | securelab | 750 | Restricts access to the owner and group |
| /opt/securelab/secrets | root | securelab | 750 | Restricts access to the owner and group |
| incident.txt | root | securelab | 640 | Allows the owner to write and the group to read |

## Access Test Results
- Alice: Successfully read incident.txt because she belongs to the securelab group.
- Bob: Successfully read incident.txt because he belongs to the securelab group.
- nobody: Access was denied.

## Least Privilege
The permissions limit access to files according to ownership and group membership. Users who do not belong to the permitted group cannot access the secrets directory.

## Conclusion
Linux Discretionary Access Control (DAC) uses file ownership, groups, and permission bits to control access to resources.
