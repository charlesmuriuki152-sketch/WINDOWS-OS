
## Objective
To understand how Windows controls access to files and folders using NTFS permissions and how to inspect those permissions through File Explorer and Command Prompt.

## Tools Used
- Windows 10
- File Explorer
- File Properties
- Advanced Security Settings
- Command Prompt
- `icacls` command

## Practical Activities

### 1. Creating a Practice Folder

1. Opened File Explorer.
2. Navigated to the Documents folder.
3. Created a folder named `Windows-Lab-09`.
4. Created a text file named `Private-Notes.txt` inside the folder.
5. Added sample text to the file and saved it.

### 2. Viewing File Permissions

1. Right-clicked `Private-Notes.txt`.
2. Selected **Properties**.
3. Opened the **Security** tab.
4. Examined the groups and user accounts listed.
5. Observed the permissions assigned to the selected accounts.

The Security tab displays which users and groups can access a file and what actions they are permitted to perform.

### 3. Understanding Windows Permissions

The following permissions were studied:

| Permission | Description |
|---|---|
| Read | Allows viewing file contents. |
| Write | Allows creating or changing file contents. |
| Read & execute | Allows reading files and running programs. |
| Modify | Allows reading, writing and deleting files. |
| Full control | Provides complete control, including changing permissions. |

### 4. Exploring Advanced Security Settings

1. Opened the file's Properties window.
2. Navigated to the Security tab.
3. Selected **Advanced**.
4. Examined the file owner and permission entries.
5. Observed whether permissions were inherited.
6. Exited without making changes.

Advanced Security Settings provides more detailed information about ownership, permission entries and inheritance.

### 5. Viewing Permissions Using Command Prompt

Opened Command Prompt and entered:

```cmd
icacls "%USERPROFILE%\Documents\Windows-Lab-09\Private-Notes.txt"
```

The `icacls` command displays the access control entries assigned to a file or folder.

## Key Concepts Learned

- Windows uses permissions to control access to files and folders.
- Permissions can be assigned to individual users and groups.
- Read, Write, Modify and Full Control provide different levels of access.
- Permission inheritance allows folders to pass permissions to their contents.
- Advanced Security Settings provides detailed permission information.
- The `icacls` command can be used to inspect NTFS permissions through Command Prompt.

## Conclusion

This lab introduces Windows file and folder permissions. It demonstrates how to inspect access rights through the graphical interface and Command Prompt.

Understanding file permissions is an important foundation for cybersecurity because permissions help protect information from unauthorized access or modification.

## Lab Status

**In Progress** — Update this section after completing the practical activities and capturing the required screenshots.
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/c3063887-9e80-4a98-a553-5c8d04fcf6bd" />
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/0ebd03c9-a367-418f-b29a-e6e8243c980a" />
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/9c9bc98c-e872-4452-8ba0-f671872698f5" />

