# Task 01: Logging in and system documentation

**Rules:** type every command yourself, paste the command and its output under "Answer",
and open the solutions at the bottom only after trying.
Use a practice VM. Replace private IPs or usernames before pushing if the repo is public.

## Part 1: Logging in

**1.** Print your username, your user ID and groups, and the machine's hostname.

Answer:
```

```

**2.** Show who is logged in right now and which terminal you are using.

Answer:
```

```

**3.** Show the history of recent logins and reboots.

Answer:
```

```

**4.** Create a user called `student` with a home directory and the bash shell, and set a password.

Answer:
```

```

**5.** Switch to `student` with `su student`, run `pwd`, then exit. Repeat with `su - student`.
What is different, and why?

Answer:
```

```

**6.** Log in as `student` over SSH to `localhost`. Run `who` to see the new session, then log out.

Answer:
```

```

**7.** Run `hostname` as `student` over SSH in one command, without opening a shell.

Answer:
```

```

**8.** (Needs a VM console, not SSH.) Switch to a text console, log in, then switch back.
Which keys did you use?

Answer:
```

```

## Part 2: System documentation

Use only `man`, `apropos`, `--help`, `help` and `info`. No Google and no AI.

**9.** Find out what `ls`, `cd` and `passwd` do in one line each. One of them may have no man page
on your system. Why?

Answer:
```

```

**10.** Open the page about the `/etc/passwd` **file**, not the `passwd` command.
What does the last field on each line mean?

Answer:
```

```

**11.** You forgot the command that changes the system hostname. Find it by keyword.

Answer:
```

```

**12.** Inside `man ls`, search for "sort". Which option sorts by file size?
Write the command that lists `/etc` in long format, largest first, with readable sizes.

Answer:
```

```

**13.** Using `date --help`, print today's date as `YYYY-MM-DD`.

Answer:
```

```

**14.** Is `cd` a program or a shell builtin? Prove it, then show its documentation.

Answer:
```

```

**15.** What do man sections 1, 5 and 8 contain? Name one page from each.

Answer:
```

```

**16.** Find the folder where packages keep extra documentation, and list 5 entries.

Answer:
```

```

## Part 3: Challenge

**17.** Using only man pages, create a user `temp1` whose account expires on 2027-01-31,
then prove that the expiry date is set.

Answer:
```

```

**18.** Clean up: delete `student` and `temp1` together with their home directories.

Answer:
```

```

## What I learned

-
-
-

---

<details>
<summary>Solutions (try first!)</summary>

1. `whoami`, `id`, `hostname`
2. `who` (or `w`), and `tty`
3. `last`. If it is missing, try `journalctl --list-boots`
4. `sudo useradd -m -s /bin/bash student`, then `sudo passwd student`
5. `su` keeps your current folder and most of your environment. `su -` starts a login shell,
   so you land in `/home/student` with that user's environment.
6. `ssh student@localhost`, `who`, `exit`.
   "Connection refused" means that the SSH server is not running:
   - Ubuntu: `sudo apt install openssh-server`, then `sudo systemctl enable --now ssh`
   - RHEL family: `sudo systemctl enable --now sshd`
7. `ssh student@localhost hostname`
8. Usually `Ctrl+Alt+F3` to open a text console. `Ctrl+Alt+F1` or `F2` normally returns to the desktop.
9. `whatis ls cd passwd`. `cd` is part of the shell, so it often has no page of its own.
   If nothing is found at all, run `sudo mandb`.
10. `man 5 passwd`. The last field is the user's login shell.
11. `apropos hostname` (same as `man -k hostname`), which leads to `hostnamectl`:
    `sudo hostnamectl set-hostname NAME`
12. Type `/sort`, then `n` for the next match. `-S` sorts by size: `ls -lhS /etc`
13. `date +%F` or `date +%Y-%m-%d`
14. `type cd`, then `help cd`
15. 1 = user commands (`ls`), 5 = file formats (`passwd`), 8 = admin commands (`useradd`). See `man man`.
16. `ls /usr/share/doc | head -5`
17. `sudo useradd -m -e 2027-01-31 temp1`, then `sudo chage -l temp1`
18. `sudo userdel -r student` and `sudo userdel -r temp1`

</details>
