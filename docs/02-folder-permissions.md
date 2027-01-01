# Department folders and NTFS permissions

I created a `C:\Company Shares` folder on DC1 with a folder for each department and one for managers.

| Folder | Who has access |
|---|---|
| Each department's folder | That department's staff and manager (Modify) |
| `Managers` | Managers from every department (Modify) |

To set up each restricted folder, I:

1. **Disabled inheritance**, so that it stopped copying permissions from the parent folder.
2. **Removed broad access** such as `Everyone`, and kept `SYSTEM` and the administrators.
3. **Gave Modify to a security group**, not to individual users. Modify lets people work with files, but not change the permissions.
4. **Checked the result** in the **Effective Access** tab.

Permissions can't be given to an OU. Windows only accepts users, computers and groups, which is why each department needs a security group as well as an OU.

---

[← Active Directory and joining a PC](01-active-directory.md) | [All parts](../README.md#parts) | [DNS and the first websites →](03-dns-and-web-server.md)
