# Linux Privilege Escalation: From Foothold to Root

This note explains **privilege escalation** on Linux, in plain language, using the TryHackMe Advent of Cyber 2026 room **"Top of the Stairs"**. It covers a real vulnerability (`sudo` CVE-2025-32463) step by step, so a beginner can follow the whole idea from start to finish.

> Only do this on machines you own or are allowed to test, such as TryHackMe labs.

## Contents

1. [What is privilege escalation?](#1-what-is-privilege-escalation)
2. [Foothold vs. ownership](#2-foothold-vs-ownership)
3. [The SUID bit: how a program can "borrow" power](#3-the-suid-bit-how-a-program-can-borrow-power)
4. [Real-world examples: PwnKit and Baron Samedit](#4-real-world-examples-pwnkit-and-baron-samedit)
5. [Step 1: Enumerate before you exploit](#5-step-1-enumerate-before-you-exploit)
6. [Step 2: Understanding the sudo vulnerability (CVE-2025-32463)](#6-step-2-understanding-the-sudo-vulnerability-cve-2025-32463)
7. [Step 3: Running the exploit and reaching root](#7-step-3-running-the-exploit-and-reaching-root)
8. [The pattern to remember](#8-the-pattern-to-remember)
9. [Defense: how this is fixed and prevented](#9-defense-how-this-is-fixed-and-prevented)
10. [Quick reference](#10-quick-reference)

---

## 1. What is privilege escalation?

**Privilege escalation** means moving from a lower-permission account to a higher-permission one, by abusing a bug or a leftover misconfiguration. On Linux, this usually means climbing from an ordinary user up to **root**, the account that can read, change, or run anything on the machine.

There are two directions this climb can take:

| Type | What it means |
|------|---------------|
| **Vertical** privilege escalation | Moving straight up, from an ordinary account to the admin (root) account on the same machine |
| **Horizontal** privilege escalation | Moving sideways, from one ordinary user's account into a different ordinary account, to reach files only that second account can see |

This note is about **vertical** escalation: going from a normal user all the way to root.

### Why root matters

Root carries **user ID 0** (written as `UID 0`). It has no restrictions: it can read, write, or execute anything on the system. Getting a shell as root is the end goal of this whole process.

---

## 2. Foothold vs. ownership

Before escalating, you usually start with a **foothold**: a working login for an ordinary, low-privilege account. In the room's story, the attacker already has SSH access as a user called `bandit-hunter`.

A foothold is a real win, but it is **not** the same as owning the machine:

| | What you can do |
|---|------------------|
| **Foothold** | Run commands as one ordinary user |
| **Ownership (root)** | Read, change, or destroy anything on the system |

Privilege escalation is the bridge between these two states.

---

## 3. The SUID bit: how a program can "borrow" power

Most routes to root are not fancy hacking tricks — they are **somebody's forgotten shortcut**. A common example is a Linux feature called the **SUID bit** (set user ID).

Normally, when you run a program, it runs with **your own** permissions. The SUID bit changes that: when it is set on a program, the program runs with the permissions of the program's **owner** instead, no matter who launched it.

You can spot it in a file listing:

```bash
ls -l /usr/bin/passwd
```

```
-rwsr-xr-x 1 root root 68208 Mar 23 2024 /usr/bin/passwd
```

Look at the `s` where you would normally expect an `x`. That single letter means the **SUID bit is set**. Because `/usr/bin/passwd` is owned by `root`, any user who runs it briefly gains root's power — just long enough to update their own password. This is deliberate and safe here.

It becomes **dangerous** when a program with the SUID bit can be tricked into running arbitrary commands, because then anyone who runs it becomes root.

> **Note on permission letters:** a lowercase `s` means the SUID bit is set **and** the file is executable. An uppercase `S` in that same spot would mean the SUID bit is set but the file is **not** executable, so it could not actually be used this way.

---

## 4. Real-world examples: PwnKit and Baron Samedit

Two real vulnerabilities show the same pattern: a **trusted, everyday tool** turns out to have a hidden flaw.

### PwnKit (CVE-2021-4034)

- Found in **2022**, in a tool called `pkexec`, part of the **polkit** toolkit that ships by default on every major Linux distribution.
- `pkexec` quietly runs with full administrator power.
- The flaw let **any ordinary user** turn it into complete control of the machine.
- It had been sitting there, in default installs, since **2009** — over a decade before anyone noticed.

### Baron Samedit (CVE-2021-3156)

- Disclosed in **2021**.
- Abused the very command people trust to safely run things as an administrator: **`sudo`**.
- A flaw in how `sudo` parsed its arguments let almost any local user — even accounts with **no special rights at all** — become root **without a password**.
- Like PwnKit, it had been hiding for years inside a default, trusted component.

### The pattern

In both cases, the route to root was **not** an exotic kernel exploit. It was a trusted, everyday tool with a hidden flaw. Attackers rarely break down walls — they find the door someone left unlocked.

This is exactly the mindset used in the rest of this note: the target machine runs a specific, critically flawed version of `sudo`, the same trusted tool Baron Samedit abused.

---

## 5. Step 1: Enumerate before you exploit

**Enumeration** means gathering facts about the machine **before** touching anything. You cannot pick the right key until you know the shape of the lock. Experienced attackers always enumerate first; jumping straight to exploits is a beginner mistake.

### Who am I?

The first question any attacker asks is "who am I right now?" The `id` command answers it:

```bash
id
```

```
uid=1001(bandit-hunter) gid=1001(bandit-hunter) groups=1001(bandit-hunter)
```

This shows:

- We are user ID **1001**, an ordinary account.
- No special groups.
- Critically: **no `sudo` group membership**.

### Check the sudo version

The version number of `sudo` is the fact this entire exploit turns on:

```bash
sudo --version
```

```
Sudo version 1.9.15p5
```

This version, `1.9.15p5`, sits inside the vulnerable range for **CVE-2025-32463**, a flaw affecting `sudo` releases **1.9.14 through 1.9.17**. A single version number is the difference between a hardened box and a wide-open one.

### Check what you're allowed to run as root

```bash
sudo -l
```

```
[sudo] password for bandit-hunter:
Sorry, user bandit-hunter may not run sudo on techo-relay.
```

This says `bandit-hunter` is **not permitted to run anything through `sudo`**. On an ordinary machine, this line would mean `sudo` abuse is a dead end. Here, it isn't — and understanding **why** is the heart of this vulnerability.

---

## 6. Step 2: Understanding the sudo vulnerability (CVE-2025-32463)

### The analogy

Picture `sudo` as a security guard checking ID at a restricted door. This particular guard has a bad habit: **he starts reading your paperwork while you are still walking through the doorway**, before he has actually confirmed you are allowed in.

Hand him a stack of paperwork you wrote yourself, with an instruction buried inside that reads "give this person the master key" — and because he is still holding that key while he reads, he follows the instruction **before** he ever reaches the part where he should have turned you away.

That ordering mistake — checking too late — is exactly what CVE-2025-32463 abuses.

### Why sudo itself can hand out root

Here is something worth noticing: `sudo` is itself a **SUID-root binary**. It is owned by root and carries the SUID bit, which is exactly why a flaw in `sudo`'s own logic can hand out root access. The bug is in `sudo`'s own decision-making, not in some unrelated file left lying around.

### The abused option: `--chroot`

The abused option is `--chroot` (short form `-R`). Normally, `--chroot` tells `sudo` to treat a directory **you choose** as the fake root of the filesystem — useful for testing software in an isolated environment.

The flaw is one of **ordering**: `sudo` resolves file paths inside that user-controlled fake root **before** it checks the sudoers policy that should authorize the request in the first place.

### How the exploit actually works

1. The attacker builds a **fake root directory** that they fully control.
2. Inside it, they plant a malicious `nsswitch.conf` file. This file normally lives in `/etc` and tells the system where to look up users, groups, and hosts.
3. The rogue copy points those lookups at an **attacker-supplied shared library**.
4. When `sudo` resolves paths against the fake root, it loads that library **as root** — and runs the attacker's code.
5. No sudoers entry is ever needed, which is why the earlier `sudo -l` refusal was irrelevant: the policy check never gets a chance to run.

### Who is affected

- **CVE assigner's severity score:** critical, 9.3 out of 10.
- **NVD's own analysts:** 7.8 (High), because they judge that an attacker needs a local account first — which is exactly the foothold position described in section 2.

---

## 7. Step 3: Running the exploit and reaching root

### Meet the exploit files

Rather than typing a dozen fragile commands by hand, two files were prepared in the home directory:

| File | Purpose |
|------|---------|
| `library.c` | Source code for a rogue shared library |
| `exploit.sh` | The driver script that builds the trap and pulls the trigger |

You can look inside either file with a text editor such as `nano`:

```bash
nano library.c
nano exploit.sh
```

(Exit `nano` by pressing `Ctrl` + `X`.)

### What `library.c` does

`library.c` is short on purpose. Its only job is **one function marked as a constructor**, meaning it runs automatically the instant the library is loaded — before any other code gets a chance to run. That function:

1. Calls `setreuid(0,0)` and `setregid(0,0)` to become root.
2. Launches `/bin/bash`.

### What `exploit.sh` does

`exploit.sh` stages the whole trap:

1. Creates a scratch directory and builds a **fake root** inside it, copying `/etc/group` in so group lookups keep resolving normally.
2. Plants a malicious `nsswitch.conf` in that fake root, telling the system to look up passwords from a directory the attacker controls.
3. Compiles `library.c` into a rogue shared object, named to match that lookup.
4. Fires the trigger: `sudo -R <fake-root> woot`, pointing `sudo`'s chroot resolution at the fake root, so it loads the rogue library — and its constructor runs, with root's privileges.

In technical terms, the script turns the "path-resolution-before-policy-check" flaw into a working exploit: `sudo` reads the attacker's config, loads the attacker's code, and never once checks whether the user was allowed to run anything.

### Running it

Make sure you are connected over SSH as `bandit-hunter`. From the home directory:

```bash
cd ~
./exploit.sh
```

```
root@techo-relay:/#
```

Watch the prompt. It changed: the `$` that marks an ordinary user became a `#`, and the username in front of it is now `root`. That single character is the whole point of privilege escalation — walking onto the box as a low-privilege user, and standing at a root shell moments later.

### Confirming root and capturing proof

Never trust a changed prompt alone — confirm it. Run the same enumeration command from Step 1:

```bash
id
```

```
uid=0(root) gid=0(root) groups=0(root),1001(bandit-hunter)
```

Compare this to the earlier result (`uid=1001(bandit-hunter)`). Now it reads `uid=0(root)`, with the old account trailing along as a supplementary group. UID 0 is the all-powerful account — and this confirms we are it.

With root access, you can now read files that were previously off-limits:

```bash
cat /root/flag.txt
```

---

## 8. The pattern to remember

Across every example in this note, the same four-step pattern repeats:

1. **Enumerate** — gather facts about the machine (who am I, what's installed, what version, what am I allowed to run) before touching anything.
2. **Identify** a trusted, privileged component running a vulnerable version.
3. **Understand** exactly why the flaw hands out root — not just "run this script," but what it actually does and why it works.
4. **Exploit and verify** — trigger it, then confirm the win with a command like `id`, never trusting a changed prompt alone.

The specific vulnerability changes from machine to machine, but this order never does. Understanding the flaw before running it is what separates someone who actually knows what they're doing from someone blindly pasting a script.

---

## 9. Defense: how this is fixed and prevented

- **CVE-2025-32463** was fixed in `sudo` release **1.9.17p1**. Upgrading past the vulnerable range (1.9.14 – 1.9.17) closes the flaw outright.
- **Least privilege** is the standing defense alongside patching: keep accounts and options trimmed to only what is genuinely needed, so a single logic bug has less to grab onto.
- If the machine had been patched and hardened, this entire climb would have stopped at the foothold stage.

---

## 10. Quick reference

| Concept | Meaning |
|---------|---------|
| **Privilege escalation** | Moving from a lower-permission account to a higher one by abusing a flaw or misconfiguration |
| **Vertical escalation** | Climbing from ordinary user straight up to admin/root on the same machine |
| **Horizontal escalation** | Moving sideways into a different account at the same permission level |
| **Foothold** | A working login for one ordinary account — not the same as owning the machine |
| **root / UID 0** | The all-powerful Linux account; can read, write, or run anything |
| **SUID bit** | Makes a program run with its **owner's** permissions instead of the user who launched it; shown as `s` in `ls -l` |
| **Enumeration** | Gathering facts about a system before attempting any exploit |

| Command | What it does |
|---------|--------------|
| `id` | Shows who you are (UID, GID, groups) |
| `ls -l <file>` | Shows permissions, including whether SUID is set |
| `sudo --version` | Shows the installed `sudo` version |
| `sudo -l` | Lists what the current user is allowed to run via `sudo` |
| `sudo -R <dir> <command>` (or `--chroot`) | Runs a command with `<dir>` treated as a fake filesystem root |

### Named vulnerabilities covered here

| Name | CVE | Component | Year disclosed |
|------|-----|-----------|-----------------|
| **PwnKit** | CVE-2021-4034 | `pkexec` (polkit) | 2022 |
| **Baron Samedit** | CVE-2021-3156 | `sudo` | 2021 |
| *(unnamed, used in this room)* | CVE-2025-32463 | `sudo` `--chroot` | 2025 |
