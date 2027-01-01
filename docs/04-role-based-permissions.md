# Role-based permissions

**Goal:** give the IT Manager the rights the job needs without making the account a Domain Admin.

## Structure

I started from the existing directory and added separate OUs for groups and workstations.

![Active Directory before the new OUs were added](../images/07-aduc-tree.png)

| Object | Purpose |
|---|---|
| `Departments` OU | Staff accounts and department groups |
| `Groups` OU | Admin groups, kept outside the area IT can manage |
| `Workstation` OU | Domain PCs, so that policy can target them |
| `IT Admins` group | Holds the IT Manager's admin rights |

Rights are given to the **group**, not directly to the user.

![IT Manager is a member of IT Admins](../images/08-it-admins-membership.png)

## Local admin rights through Group Policy

The `IT Admin (local)` GPO adds `IT Admins` to the PC's local **Administrators** group. It's linked only to the `Workstation` OU. Linking it to the whole domain would also apply it to the domain controllers.

![The GPO linked only to the Workstation OU](../images/09-gpo-linked-to-workstation.png)

## Delegated user management

I used **Delegate Control** on the `Departments` OU to let `IT Admins`:

- create, delete and manage user accounts
- reset passwords
- create, delete and manage groups, and change their members
- manage Group Policy links

The last right is more than the role needs, so removing it is a good least-privilege improvement.

## Problem: PowerShell wouldn't run as administrator

`whoami /groups` didn't list `IT Admins` or `BUILTIN\Administrators`, even though the group membership was correct in Active Directory.

**Cause:** Windows builds a user's group list at sign-in, so a new membership doesn't apply to a session that's already open.

**Fix:** I refreshed the policy with `gpupdate /force`, restarted the PC and signed in again.

---

[← DNS and the first websites](03-dns-and-web-server.md) | [All parts](../README.md#parts) | [A second domain controller →](05-second-domain-controller.md)
