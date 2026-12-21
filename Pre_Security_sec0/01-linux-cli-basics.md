# Linux CLI Basics

The command line lets you control Linux by typing commands. These are the ones used most often.

## Navigation and system information

| Command | Description |
|---------|-------------|
| `pwd` | Show the current folder |
| `ls` | List files |
| `ls -l` | List with details (permissions, owner, size) |
| `ls -a` | Include hidden files |
| `ls -al` | Detailed list including hidden files |
| `find ~ -name sakib.txt` | Search your home folder for a file |
| `uname` | Show the operating system name |
| `uname -a` | Show full system and kernel information |
| `df -h` | Show disk space in a readable format |

## Getting help

```bash
ls --help   # quick list of options
man ls      # full manual page
```

## Searching inside files

```bash
grep THM access.log   # show lines containing "THM"
```

## Shell operators

| Operator | Description |
|----------|-------------|
| `&` | Run a command in the background |
| `&&` | Run the second command only if the first succeeds |
| `>` | Save output to a file (**overwrites** it) |
| `>>` | Add output to the end of a file |

## Remote login

```bash
ssh tryhackme@MACHINE_IP
```

## Managing files and folders

| Command | Description |
|---------|-------------|
| `touch` | Create an empty file |
| `mkdir` | Create a folder |
| `cp` | Copy a file or folder |
| `mv` | Move or rename a file or folder |
| `rm` | Remove a file (`rm -r` for a folder) |

## Important directories

| Directory | Purpose |
|-----------|---------|
| `/etc` | System configuration files |
| `/var` | Data that changes often, such as logs |
| `/root` | Home folder of the `root` (administrator) user |
| `/tmp` | Temporary files, usually cleared on restart |

## Editing and transferring files

| Command | Description |
|---------|-------------|
| `nano file.txt` | Edit a file in the terminal |
| `python3 -m http.server` | Share the current folder over HTTP (port 8000) |
| `wget http://MACHINE_IP:8000/file` | Download a file |

## Processes

A process is a running program. Each one has an ID called a **PID**.

| Command | Description |
|---------|-------------|
| `ps` | List your running processes |
| `ps aux` | List processes from all users, including background ones |
| `top` | Live view of running processes |
| `kill 1337` | Stop the process with PID 1337 |
| `fg` | Bring a background process to the foreground |

| Signal | Meaning |
|--------|---------|
| `SIGTERM` | Stop the process and let it clean up first |
| `SIGKILL` | Force stop with no cleanup |
| `SIGSTOP` | Pause the process |

## Services

```bash
systemctl start apache2
```

Other actions: `stop`, `enable` (start at boot), `disable` and `status`.

## Cron jobs

Cron runs commands automatically on a schedule. Edit your schedule with `crontab -e`. Each line has six fields:

| Field | Meaning |
|-------|---------|
| `MIN` | Minute |
| `HOUR` | Hour |
| `DOM` | Day of the month |
| `MON` | Month |
| `DOW` | Day of the week |
| `CMD` | Command to run |

```bash
# Run a backup script every day at 02:30
30 2 * * * /home/user/backup.sh
```
