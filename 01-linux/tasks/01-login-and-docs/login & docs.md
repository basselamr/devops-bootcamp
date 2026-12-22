Task 01: Logging in and system documentation
Part 1: Lab recap (solved)
1. Which ssh option displays its version number?
ssh -V (found with man ssh, then /version)
2. Which command changes the static hostname?
hostnamectl, for example sudo hostnamectl set-hostname NAME
3. apropos does not work because the man pages are not indexed. How do you refresh the index?
sudo mandb
4. ssh alex@localhost is refused. Which option shows verbose output?
ssh -v alex@localhost
5. You typed host. Which keys show suggestions?
Tab twice
6. Which man section covers system administration commands?
Section 8 (listed in man man)
7. How many hidden files are in /home/bob/data/?
ls -A /home/bob/data/                                        # hidden names start with a dot
find /home/bob/data/ -maxdepth 1 -type f -name '.*' | wc -l  # count only hidden files
8. Create a blank file /home/bob/myfile on node01.
ssh bob@node01
touch /home/bob/myfile
exit                      # back to ubuntu-host
9. apropos ssh fails on ubuntu-host. Fix it system-wide.
sudo mandb
apropos ssh
10. Find the NFS mounts configuration file and save its name in /home/bob/nfs.
apropos nfs               # nfsmount.conf (5) - Configuration file for NFS mounts
echo "nfsmount.conf" > /home/bob/nfs
cat /home/bob/nfs
Part 2: More practice
Use only man, apropos and Tab. No Google and no AI.
Write each command and its output under the question, then check the solutions at the bottom.
Do not paste passwords here.
Setup:
mkdir -p ~/practice/data
cd ~/practice/data
touch .env .cache-list .secret notes.txt report.txt
mkdir .config logs
SSH options
11. Which option connects to a port other than 22? Write the command for port 2222 on node01.
12. Log in as bob on node01 without using the @ sign.
13. Which option chooses the private key file to log in with?
14. What is the difference between ssh -v and ssh -V? How do you get even more debug output?
15. Which option does the opposite of verbose and hides most warnings?
Man pages and sections
16. Which section covers file formats, such as configuration files? Which covers library calls?
17. passwd has pages in two sections. List both, then open the one about the file.
18. While reading a man page, how do you search forward for a word, go to the next match,
go to the previous match, and quit?
Finding things with apropos
19. List only the section 8 pages related to ssh.
20. Find the configuration file of the SSH daemon (server), not the client.
Save only its name in ~/practice/sshd, then prove that it is a regular file.
21. Find the page for the local timezone configuration file. Which section is it in?
22. Which man command option does the same job as apropos?
23. Break it, then fix it (practice machine only). Move the index away, confirm that
apropos ssh fails, then repair it.
sudo mv /var/cache/man/index.db /tmp/
24. Why does the fix need sudo? What happens when a normal user runs mandb?
Hostname
25. Print only the static hostname with hostnamectl.
26. Use apropos to find which file stores the static hostname, then display it.
Tab completion
27. Type hostnamec and press Tab once. Then type ssh- and press Tab twice.
Why does the first complete the word while the second shows a list?
Hidden files
28. How many hidden files are in ~/practice/data? Do not count hidden directories.
29. What does ls -a show that ls -A does not?
Working on a remote host
30. Create /home/bob/file2 on node01 with one command, without opening a remote shell.
31. You have several terminals open. Which command proves which machine you are on
before you type exit?
Challenge
32. Without notes: find the configuration file of the SSH client with apropos, log in to
node01, save only the file's name in /home/bob/sshclient there, log out,
then display that remote file from ubuntu-host.
What I learned


<details>
<summary>Part 2 solutions (try first!)</summary>
-p: ssh -p 2222 bob@node01
ssh -l bob node01
-i: ssh -i ~/.ssh/mykey bob@node01
-v shows debug messages while connecting. -V prints the version and exits.
Repeat -v for more detail, up to -vvv.
-q (quiet)
Section 5 is file formats. Section 3 is library calls.
whatis passwd lists passwd (1) and passwd (5). Open the file's page with man 5 passwd.
/word, n, N, q
apropos -s 8 ssh
apropos sshd shows sshd_config (5). Then:
echo "sshd_config" > ~/practice/sshd and ls -l ~/practice/sshd (the line starts with -)
apropos timezone shows localtime (5), so section 5
man -k, for example man -k ssh
apropos ssh prints ssh: nothing appropriate. Fix it with sudo mandb.
The system-wide index is in /var/cache/man, which normal users cannot write to.
Without sudo, mandb does not update that system-wide index.
hostnamectl --static
apropos hostname shows hostname (5), and man 5 hostname names the file: cat /etc/hostname
Only one command starts with hostnamec, so Tab completes it. Many start with ssh-,
so the shell lists the choices.
3: find ~/practice/data -maxdepth 1 -type f -name '.*' | wc -l
(.config is hidden, but it is a directory)
. (this directory) and .. (the parent directory)
ssh bob@node01 touch /home/bob/file2
hostname
apropos ssh shows ssh_config (5). Then:
ssh bob@node01
echo "ssh_config" > /home/bob/sshclient
exit
ssh bob@node01 cat /home/bob/sshclient
</details>
