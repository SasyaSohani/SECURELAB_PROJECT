# Mission 7: Alice vs Bob

## 1. Question

How does Linux use Discretionary Access Control (DAC) to control access to files through ownership and permissions?

## 2. Prediction

With the initial file permissions set to 644, Bob should be able to read Alice's secret file because others have read permission. After changing the permissions to 600, only Alice should have read and write access, and Bob's access should be denied.

## 3. Experiment

I created two test users, Alice and Bob, and created a secret file owned by Alice. I then tested Bob's access before and after changing the file permissions.

Commands used:

```bash
sudo adduser alice
sudo adduser bob

id alice
id bob

sudo -u alice bash -c 'echo "Alice secret" > /tmp/alice_secret.txt'
sudo chown alice:alice /tmp/alice_secret.txt

ls -l /tmp/alice_secret.txt
sudo -u bob cat /tmp/alice_secret.txt || true

sudo chmod 600 /tmp/alice_secret.txt

ls -l /tmp/alice_secret.txt
sudo -u bob cat /tmp/alice_secret.txt || true
sudo -u alice cat /tmp/alice_secret.txt
```

## 4. Observation

Initially, the file had permissions `-rw-r--r--` (644). Alice had read and write permissions, while the group and others had read permission. Bob was therefore able to read Alice's secret file.

After changing the permissions to 600, the file permissions became `-rw-------`.

When Bob tried to read the file again, the following message was displayed:

`cat: /tmp/alice_secret.txt: Permission denied`

Alice was still able to read the file, and the output was:

`Alice secret`

## 5. Concept

Discretionary Access Control (DAC) allows the owner of a file to control its access permissions.

Linux file permissions are divided into three categories:

- Owner: The user who owns the file.
- Group: Users belonging to the group associated with the file.
- Others: Users who are neither the owner nor members of the file's group.

Each category can have read (r), write (w) and execute (x) permissions.

This experiment demonstrates DAC, authorization and the principle of least privilege by controlling which users can access the file.

## 6. Defense

I secured the file using the following command:

```bash
sudo chmod 600 /tmp/alice_secret.txt
```

This removed all permissions for the group and others while retaining read and write permissions for Alice. This prevented Bob from accessing Alice's secret file.

## 7. Verification

I verified the defense by checking the file permissions and testing access as both users.

| Test | Before (644) | After (600) |
|---|---|---|
| Owner permissions | Read and write | Read and write |
| Group permissions | Read | No access |
| Others permissions | Read | No access |
| Bob's read access | Allowed | Denied |

Alice's read access was also successfully verified after changing the permissions.

Evidence:

- mission07_before_permissions.png
- mission07_after_permissions.png

## 8. Reflection

### Q19. Why did Bob's access change after chmod 600?

Initially, Bob had read access through the others permission category. After executing chmod 600, all permissions for the group and others were removed. Therefore, Bob could no longer read the file.

### Q20. Who controls discretionary permission on this file?

Alice, being the owner of the file, normally controls its discretionary permissions. A privileged administrator can also modify them.

### Q21. How does this experiment demonstrate least privilege?

The experiment demonstrates least privilege by allowing Alice to retain the permissions she needs while removing unnecessary access permissions from other users. This prevents unauthorized access to confidential information.


Without this access control, unauthorized users such as Bob could read Alice's confidential file, resulting in a loss of confidentiality.
