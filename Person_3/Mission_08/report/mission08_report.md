# Mission 8: The Permission Maze

## 1. Question

How can Access Control Lists (ACLs) grant access to a specific user without granting access to the entire group or other users?

## 2. Prediction

With the file permissions set to 600, Bob should not be able to read Alice's file. After adding an ACL that grants read permission specifically to Bob, he should be able to read the file while other users remain restricted.

## 3. Experiment

I used the test accounts Alice and Bob created in Mission 7. I created a new file owned by Alice, restricted its permissions and added an ACL to grant Bob read access.

Commands used:

```bash
sudo apt install -y acl

sudo -u alice bash -c 'echo "ACL test" > /tmp/acl_secret.txt'
sudo chown alice:alice /tmp/acl_secret.txt
sudo chmod 600 /tmp/acl_secret.txt

getfacl /tmp/acl_secret.txt
sudo -u bob cat /tmp/acl_secret.txt || true

sudo setfacl -m u:bob:r /tmp/acl_secret.txt
getfacl /tmp/acl_secret.txt

sudo -u bob cat /tmp/acl_secret.txt
```

## 4. Observation

Before adding the ACL, the permissions displayed by getfacl were:

```text
# owner: alice
# group: alice
user::rw-
group::---
other::---
```

Only Alice had read and write permissions. When Bob attempted to read the file, the following message was displayed:

```text
cat: /tmp/acl_secret.txt: Permission denied
```

After adding the ACL, the permissions became:

```text
# owner: alice
# group: alice
user::rw-
user:bob:r--
group::---
mask::r--
other::---
```

The new ACL entry granted read permission specifically to Bob. The mask limited the effective permissions of named users and group entries to read-only.

When Bob attempted to read the file again, the output was:

```text
ACL test
```

## 5. Concept

An Access Control List (ACL) provides fine-grained authorization by allowing specific permissions to be assigned to individual users or groups.

- getfacl displays the access control entries of a file.
- setfacl adds or modifies access control entries.

### Comparison of Traditional Permissions and ACLs

Traditional Linux permissions control access through three categories: owner, group and others. However, these categories may not be sufficient when a particular user requires different permissions. ACLs extend traditional permissions by allowing access to be granted to specific users or groups without changing file ownership or group membership. In this experiment, Bob received read permission while the owning group and other users remained restricted.

## 6. Defense

I used the following command to grant only the required permission to Bob:

```bash
sudo setfacl -m u:bob:r /tmp/acl_secret.txt
```

This allowed Bob to read the file without granting him write or execute permissions. Alice retained her read and write permissions, while the owning group and other users continued to have no access.

## 7. Verification

I verified the ACL by comparing the getfacl output before and after adding Bob's permission and testing his access.

| Permission | Before ACL | After ACL |
|---|---|---|
| Alice | Read and write | Read and write |
| Bob | No access | Read only |
| Owning group | No access | No access |
| Others | No access | No access |
| Bob's read attempt | Denied | Allowed |

Evidence:

- mission08_before_acl.png
- mission08_after_acl.png

## 8. Reflection

### Q22. What changed when the ACL was added?

A new ACL entry, user:bob:r--, was added to grant Bob read permission. An ACL mask was also created with read permission. Bob could now read the file while Alice's permissions and the owning group and others entries remained unchanged.

Q23. Why is an ACL useful when owner/group/other is insufficient?

An ACL allows permissions to be assigned to specific users or groups without granting the same permissions to everyone in a traditional permission category. This provides more flexible and precise access control.

Q24. What security principle is being exercised?

The principle of least privilege is being exercised because Bob is granted only the read permission he requires, without receiving unnecessary write or execute permissions.

Without ACLs, granting Bob access using traditional permissions could require changing group membership or granting broader access than necessary.
