

## 1. Introduction

This lab focuses on understanding how Windows user groups work and how they are used to organize user accounts and manage permissions.

A user group is a collection of accounts that share common access rights and permissions. Groups make user administration easier because permissions can be assigned to groups instead of configuring every account individually.

## 2. Objectives

The objectives of this lab were to:

- Open the Local Users and Groups management console.
- Explore existing Windows user groups.
- Understand the purpose of built-in groups.
- Create a new local user group.
- Add a user account to a group.
- Remove a practice group.

## 3. Tools and Technologies

- Windows 10 Operating System
- Local Users and Groups management console
- Run dialog box
- Local user accounts

## 4. Practical Exercises

### Task 1: Open Local Users and Groups

1. Pressed `Windows + R` to open the Run dialog box.
2. Typed `lusrmgr.msc`.
3. Pressed Enter.
4. Opened the Local Users and Groups management console.
5. Explored the two main sections:
   - Users
   - Groups

**Observation:** The console provides tools for managing local user accounts and groups. Availability depends on the Windows edition.

### Task 2: Explore Existing Groups

1. Selected **Groups** on the left side of the console.
2. Examined the groups listed.
3. Identified groups such as:
   - Administrators
   - Users
   - Guests
   - Remote Desktop Users
4. Opened group properties to examine their descriptions and membership.

**Observation:** Windows uses groups to organize users according to their permissions and responsibilities.

### Task 3: Create a New Local Group

1. Right-clicked **Groups**.
2. Selected **New Group**.
3. Entered the group name:

   `CybersecurityLabGroup`

4. Added the description:

   `Practice group for Windows administration labs.`

5. Clicked **Create**.
6. Clicked **Close**.

**Expected result:** A new group named `CybersecurityLabGroup` should appear in the Groups list.

### Task 4: Add a User to the Group

1. Opened the properties of `CybersecurityLabGroup`.
2. Clicked **Add**.
3. Entered the username created in Lab 07, if available.
4. Clicked **Check Names**.
5. Clicked OK.
6. Confirmed that the username appeared in the group membership list.

**Observation:** Users can be added to groups to organize their access permissions.

### Task 5: Explore Built-in Groups

Examined the following built-in groups:

| Group | General Purpose |
|---|---|
| Administrators | Users with administrative privileges. |
| Users | Standard users of the computer. |
| Guests | Provides limited guest access. |
| Remote Desktop Users | Users permitted to connect through Remote Desktop, subject to other settings. |

**Observation:** Built-in groups provide different levels of access and permissions.

### Task 6: Remove the Practice Group

1. Located `CybersecurityLabGroup`.
2. Right-clicked the group.
3. Selected **Delete**.
4. Confirmed the deletion.

**Observation:** Windows allows administrators to remove local groups that are no longer required.

## 5. Observations

- Windows supports local user groups.
- Groups help organize user accounts.
- Different groups have different purposes and permissions.
- Users can belong to multiple groups.
- Group membership influences access to system resources.
- The Local Users and Groups console is not available in every Windows edition.

## 6. Important Concepts

| Concept | Description |
|---|---|
| User | An individual account used to access Windows. |
| Group | A collection of user accounts. |
| Group Membership | The association between a user and a group. |
| Administrators Group | A group whose members have administrative privileges. |
| Standard User | An account with limited system permissions. |
| Access Control | Managing who can access computer resources. |

## 7. Results

The Local Users and Groups management console was explored.

The practical exercises introduced built-in groups, group creation, user membership management, and group removal.

## 8. Skills Acquired

- Navigating local account management tools.
- Identifying built-in Windows groups.
- Understanding group membership.
- Creating local groups.
- Adding users to groups.
- Managing group membership and removal.

## 9. Cybersecurity Connection

User groups are important in cybersecurity because:

- They help organize user permissions.
- They simplify access management.
- They allow administrators to control access to resources.
- Incorrect group membership can give users excessive privileges.
- Proper group management supports the principle of least privilege.


## 11. Conclusion

This practical lab introduced local user group management in Windows 10. It demonstrated how groups organize user accounts and how group membership is used to manage access privileges.

These skills provide an important foundation for Windows administration, access control, and cybersecurity.

---

**Lab Status:** In Progress — mark as completed after performing and verifying all practical exercises.
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/477c8d35-a6ca-4a43-8942-167aa190d953" />



