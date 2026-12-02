# Lab 11: Windows Services Management

## Objective

To understand Windows services, how they operate in the background, and how to inspect their status and configuration using Services Manager and Command Prompt.

## Tools Used

- Windows 10
- Services Manager (`services.msc`)
- Command Prompt
- Service Control (`sc`) command

## Practical Activities

### 1. Opening Services Manager

1. Pressed `Windows + R`.
2. Entered the following command:

   ```cmd
   services.msc
   ```

3. Pressed Enter to open the Services management console.

### 2. Exploring the Services List

Examined the services displayed in the Services Manager.

The following columns were studied:

| Column | Description |
|---|---|
| Name | Displays the service identifier. |
| Description | Explains the purpose of the service. |
| Status | Shows whether a service is running or stopped. |
| Startup Type | Indicates when a service is configured to start. |
| Log On As | Shows the account used to run the service. |

Identified Windows services and examined their statuses.

### 3. Understanding Service Startup Types

The following startup types were studied:

| Startup Type | Description |
|---|---|
| Automatic | Starts automatically during system startup. |
| Automatic (Delayed Start) | Starts automatically after other startup activities. |
| Manual | Starts when requested by Windows or another application. |
| Disabled | Prevents the service from starting until its configuration is changed. |

### 4. Examining Windows Update Service

1. Located **Windows Update** in Services Manager.
2. Opened its Properties window.
3. Examined the service name and description.
4. Observed its current status.
5. Examined its startup type and Log On As information.
6. Closed the window without making changes.

Windows Update is responsible for supporting Windows update operations.

### 5. Querying Services Using Command Prompt

Opened Command Prompt and executed:

**Display information about Windows services:**

```cmd
sc query
```

**Inspect the Windows Update service:**

```cmd
sc query wuauserv
```

The `sc` command is used to communicate with the Windows Service Control Manager.

The `sc query` command displays service information, including its current state.

## Key Concepts Learned

- Windows services are programs that operate in the background.
- Services support Windows features and installed applications.
- A service can be running or stopped.
- Startup types determine when services are allowed to start.
- Services Manager provides a graphical interface for inspecting services.
- The `sc query` command allows service information to be inspected through Command Prompt.
- Understanding services is useful for system administration, troubleshooting and cybersecurity investigations.


## Conclusion

This lab introduces Windows services and their role in operating system management.

It demonstrates how to inspect background services, understand startup configurations and query service information using Command Prompt.

Knowledge of Windows services provides a foundation for understanding background system activity and investigating unexpected service behaviour in cybersecurity.

## Lab Status

**In Progress** — Update this section after completing the practical activities and adding the required screenshots.
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/9c0da552-30a7-4836-bf09-853d0d4dcb44" />
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/c18953b5-e2a6-4b2e-aa49-b767b1fa1842" />
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/c341b730-b850-4cc3-bd4f-d57d9df38e24" />
