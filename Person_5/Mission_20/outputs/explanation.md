# Mission 20 – SSH Security

## 1. SSH Server Installation
The OpenSSH Server package was initially not installed. It was installed using:

sudo apt install openssh-server

## 2. SSH Service and Port
The SSH socket was verified as active and listening on port 22.
Ubuntu uses socket activation, so the SSH service can remain inactive until a connection arrives.

## 3. Local SSH Connection Test
The command:

ssh localhost

was executed successfully. The host key was accepted, password authentication succeeded, and the Ubuntu login welcome message appeared.

This confirms that the SSH server can accept a local SSH connection.

## 4. Authentication vs Authorization
Authentication verifies the identity of a user. In this experiment, the SSH server requested the securelab account password to verify the user's identity.

Authorization determines what an authenticated user is allowed to access or do. Linux permissions, group membership, and sudo privileges control these permissions.

## 5. Security Precaution
The UFW firewall remains configured to deny incoming connections by default and allow outgoing connections. SSH was tested locally through localhost. No public SSH firewall rule was added.

## 6. Reflection
This experiment demonstrated how SSH provides secure remote-login functionality and how authentication and authorization work together to protect a Linux system.
