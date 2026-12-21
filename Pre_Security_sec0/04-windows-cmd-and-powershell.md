# Windows CMD and PowerShell

Command Prompt (CMD) is the classic Windows shell. PowerShell is the newer, more powerful one.

## Command Prompt

### System

| Command | Description |
|---------|-------------|
| `set` | Show environment variables |
| `ver` | Show the Windows version |
| `systeminfo` | Show detailed system information |

### Network

| Command | Description |
|---------|-------------|
| `ipconfig` | Show IP settings |
| `ipconfig /all` | Show full network adapter details |
| `ping example.com` | Check whether a host is reachable |
| `tracert example.com` | Show the route to a host |
| `nslookup example.com` | Look up DNS records |
| `netstat` | Show active connections |
| `netstat -abon` | Show connections and ports with the program and PID (run as administrator) |

### Files and processes

| Command | Description |
|---------|-------------|
| `cd` | Show or change folder |
| `dir` | List files |
| `dir /a` | Include hidden files |
| `dir /s` | Include subfolders |
| `tree` | Show the folder structure |
| `mkdir` | Create a folder |
| `tasklist` | List running processes |
| `tasklist /FI "imagename eq sshd.exe"` | Show only the `sshd.exe` process |

## PowerShell

PowerShell commands (**cmdlets**) follow a `Verb-Noun` pattern. Type `powershell` in CMD to start it.

### Help and modules

| Command | Description |
|---------|-------------|
| `Get-Command` | List available commands |
| `Get-Command -CommandType "Function"` | List only functions |
| `Get-Help Get-Date` | Show help for a command |
| `Get-Help Invoke-Command -Examples` | Show usage examples |
| `Get-Alias` | List shortcuts for commands |
| `Find-Module -Name "PowerShell*"` | Search online for modules |
| `Install-Module -Name "PowerShellGet"` | Install a module |

### Files and folders

| Command | Description |
|---------|-------------|
| `Get-ChildItem` | List files and folders |
| `Set-Location -Path ".\Documents"` | Change folder |
| `Get-Content -Path ".\captain-hat.txt"` | Read a file |
| `Get-FileHash -Path .\ship-flag.txt` | Calculate a file's hash to verify integrity |
| `Get-Item -Path "C:\House\house_log.txt" -Stream *` | Show alternate data streams, where data can be hidden |

### System and network

| Command | Description |
|---------|-------------|
| `Get-ComputerInfo` | Show system information |
| `Get-LocalUser` | List local user accounts |
| `Get-NetIPConfiguration` | Show network configuration |
| `Get-NetIPAddress` | List IP addresses |
| `Get-NetTCPConnection` | Show TCP connections |
| `Get-Process` | List running processes |
| `Get-Service` | List services and their status |
