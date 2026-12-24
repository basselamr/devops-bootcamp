Task 03: File permissions, special permissions and searching for files
Practice on your own laptop in an Ubuntu terminal, with your normal user.
Some questions need sudo, and they say so. Do them in order.
Write your commands and output in the box, then check the solutions at the bottom.
Set up once. Every question starts from ~/perm-lab unless it says otherwise:
mkdir ~/perm-lab
cd ~/perm-lab
echo "my data" > data.txt
printf '#!/bin/bash\necho "It works"\n' > hello.sh
mkdir docs
echo "inside" > docs/a.txt
On WSL, stay in your Linux home directory. Permissions work differently under /mnt/c.
List permissions
1. Display the permissions, owner and group of data.txt.
Which part of the output is for the owner, which for the group, and which for others?
2. Display the permissions of the docs directory itself, not of the files in it.
3. Display the permissions of data.txt as a number, using stat.
4. Without the computer: what does -rwxr-x--x mean, and what is its number?
Change permissions with letters
5. Run ./hello.sh. Why does it fail? Give execute permission to the owner only, and run it again.
6. Remove all permissions for others from data.txt, without touching the owner and group.
7. With one command, set data.txt to: owner read and write, group read, others nothing.
Use =, not + or -.
Change permissions with numbers
8. Write the number for each, then test the first one on data.txt:
rw-r--r--
rwxr-xr-x
rw-------
rwxrwx---
9. Set data.txt to 077, then try to read it. You are the owner, and others have full access.
Why does it fail? Set it back to 644.
10. Remove execute from the docs directory with chmod u-x docs. Try ls docs and
cat docs/a.txt. What does execute mean on a directory? Put it back.
11. Set docs and everything in it so that others have no access, using one command.
Change owner and group (needs sudo)
12. Create a group called devs with sudo groupadd devs.
Change the group of data.txt to devs, and check.
13. Change the owner of data.txt to root and the group to root with one command.
Then give both back to yourself.
14. Try question 13 without sudo. Why does Linux not let you give your file to another user?
SUID (needs sudo)
15. Display the permissions of /usr/bin/passwd. What is unusual?
Why does this program need it?
16. See SUID working on a harmless program:
Copy it with cp /usr/bin/whoami ./whoami, then run ./whoami.
Change its owner to root, set SUID on it, and run ./whoami again.
What changed, and why?
17. Remove the owner's execute permission from ./whoami and look at the permissions.
What is the difference between s and S? Delete the file when you finish.
SGID (needs sudo)
18. Create a directory called shared, change its group to devs, and create shared/before.txt.
Now set SGID on shared and create shared/after.txt. Compare the groups of the two files.
19. Which number sets SGID together with rwxrwx---? What are the numbers for SUID, SGID and
the sticky bit?
Sticky bit (needs sudo)
20. Display the permissions of /tmp. Which character is the sticky bit?
21. Test it with a second user. nobody is a user that already exists on Ubuntu.
mkdir /tmp/drop
chmod 777 /tmp/drop
touch /tmp/drop/one.txt /tmp/drop/two.txt
sudo -u nobody rm -f /tmp/drop/one.txt
Was one.txt deleted? Now set the sticky bit on /tmp/drop and try to delete two.txt in the
same way. What happens?
Search for files
Create the files first:
mkdir -p ~/perm-lab/search/logs ~/perm-lab/search/old
cd ~/perm-lab/search
touch app.conf App.conf notes.txt logs/web.log logs/db.log
touch -d "10 days ago" old/backup.log
truncate -s 5M logs/big.log
truncate -s 200K old/image.png
chmod 644 app.conf notes.txt
chmod 600 App.conf
chmod 777 logs/web.log
Every search below starts from ~/perm-lab/search.
22. Find all files whose names end in .log. Why do you need quotes around the pattern?
23. Find app.conf and App.conf with one search that ignores upper and lower case.
24. Find only the directories.
25. Find files larger than 1 MB. Then find files between 100 KB and 1 MB.
26. Find files changed more than 7 days ago. Then find files changed in the last 60 minutes.
27. Find files with permissions of exactly 600.
28. Find files that others can write to, whatever their other permissions are.
29. What is the difference between -perm 644, -perm -644 and -perm /644?
Run all three with -type f and compare the results.
30. Find .log files that are not larger than 1 MB.
31. Find files that end in .conf or .txt.
Challenge
32. Find every file with SUID under /usr. Save the list in ~/perm-lab/suid.txt, and hide the
error messages. How many are there? Why would a security team run this search?
33. Find every file in ~/perm-lab/search with permissions 777 and change them to 644, using
one command.
34. Build a team directory, ~/perm-lab/team, with one chmod command:
owner and group can do everything, and others can do nothing
new files get the directory's group, which is devs
users can delete only their own files
Clean up
cd ~
rm -rf ~/perm-lab /tmp/drop
sudo groupdel devs
What I learned


<details>
<summary>Solutions (try first!)</summary>

1. `ls -l data.txt`. After the first character (the file type), there are three groups of three: owner, group, others.
2. `ls -ld docs`
3. `stat -c %a data.txt`
4. A regular file. Owner: read, write, execute. Group: read, execute. Others: execute only. The number is `751`.
5. Permission denied, because the file has no execute permission. `chmod u+x hello.sh`, `./hello.sh`
6. `chmod o= data.txt` or `chmod o-rwx data.txt`
7. `chmod u=rw,g=r,o= data.txt`
8. `644`, `755`, `600`, `770`. Test: `chmod 644 data.txt`, `stat -c %A data.txt`
9. `chmod 077 data.txt`, `cat data.txt`. Linux checks the owner first. You are the owner, so only the owner's permissions (none) apply, and it never looks at the others.
10. `cat docs/a.txt` fails. `ls docs` can show names but not details, so it may print errors. On a directory, read means "list the names" and execute means "enter it and reach the files". Put it back with `chmod u+x docs`.
11. `chmod -R o= docs`
12. `sudo chgrp devs data.txt`, `ls -l data.txt`
13. `sudo chown root:root data.txt`, then `sudo chown $USER:$(id -gn) data.txt`
14. Operation not permitted. Otherwise users could get around disk limits, or make someone else look responsible for a file.
15. `ls -l /usr/bin/passwd` shows `-rwsr-xr-x`. The `s` is SUID: the program runs as the file's owner (root), because it must update `/etc/shadow`, which normal users cannot write to.
16. The first run prints your name. Then: `sudo chown root whoami`, `sudo chmod u+s whoami`, `./whoami` prints `root`. Change the owner first, because `chown` removes SUID.
17. `sudo chmod u-x whoami`, `ls -l whoami` shows `-rwS`. Small `s` means SUID and execute. Capital `S` means SUID without execute, which is usually a mistake. Delete: `rm -f whoami`
18. Use `sudo` for `chmod` too. You are not a member of `devs`, so without it Linux silently ignores SGID.
    ```bash
    mkdir shared
    sudo chgrp devs shared
    touch shared/before.txt
    sudo chmod g+s shared
    touch shared/after.txt
    ls -l shared
    ```
    `before.txt` has your own group. `after.txt` has `devs`.
19. `2770`. SUID is `4`, SGID is `2` and the sticky bit is `1`.
20. `ls -ld /tmp` shows `drwxrwxrwt`. The sticky bit is the `t` at the end.
21. `one.txt` was deleted, because anyone who can write to a directory can delete files in it. After `chmod +t /tmp/drop` (or `chmod 1777 /tmp/drop`), `sudo -u nobody rm -f /tmp/drop/two.txt` fails with `Operation not permitted`.
22. `find . -name "*.log"`. Without quotes, the shell may replace `*.log` with matching file names before `find` sees it.
23. `find . -iname "app.conf"`
24. `find . -type d`
25. `find . -type f -size +1M`, then `find . -type f -size +100k -size -1024k`. Do not use `-size -1M`: `find` rounds sizes up to whole units, so it matches only empty files.
26. `find . -type f -mtime +7`, then `find . -type f -mmin -60`
27. `find . -type f -perm 600`
28. `find . -type f -perm -o=w` or `find . -type f -perm -002`
29. `644`: exactly these permissions. `-644`: at least all of these, so `777` matches too. `/644`: any one of these, so `600` matches too.
30. `find . -name "*.log" -not -size +1M`
31. `find . -name "*.conf" -o -name "*.txt"`
32. `find /usr -type f -perm -4000 2>/dev/null > ~/perm-lab/suid.txt`, `wc -l ~/perm-lab/suid.txt`. These programs run as their owner, usually root, so an unexpected one can be a way to take over the system.
33. `find ~/perm-lab/search -type f -perm 777 -exec chmod 644 {} \;`
34. `2` (SGID) + `1` (sticky) = `3`, so the number is `3770`:
    ```bash
    mkdir ~/perm-lab/team
    sudo chgrp devs ~/perm-lab/team
    sudo chmod 3770 ~/perm-lab/team
    ls -ld ~/perm-lab/team
    ```
    It shows `drwxrws--T`. The `T` is a capital because others have no execute permission.

</details>
