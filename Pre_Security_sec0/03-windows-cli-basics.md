# Windows CLI Basics

Basic Command Prompt commands for exploring a Windows machine.

## Files and folders

| Command | Description |
|---------|-------------|
| `cd` | Show or change the current folder |
| `dir` | List files |
| `dir /a` | List all files, including hidden ones |
| `dir /s task_brief.txt` | Search this folder and its subfolders for a file |
| `type task_brief.txt` | Display the contents of a file |

## System and user information

| Command | Description |
|---------|-------------|
| `whoami` | Show the current user |
| `hostname` | Show the computer name |
| `systeminfo` | Show operating system and hardware details |
| `ipconfig` | Show network settings |

## Connecting to a Linux machine

```bash
ssh USERNAME@MACHINE_IP
```

After connecting, use Linux commands:

| Command | Description |
|---------|-------------|
| `ls` | List files |
| `cat FILENAME` | Read a file |
| `history` | Show previously run commands |

## Windows tools

| Command | Description |
|---------|-------------|
| `resmon` | Open Resource Monitor (CPU, memory, disk, network) |
| `netstat` | Show network connections |
| `net help` | Show help for `net` commands |
| `net user` | List user accounts |
| `net help user` | Show help for `net user` |
