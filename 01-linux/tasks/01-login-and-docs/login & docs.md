Task 01: Logging in and system documentation
Practice on your own laptop. You need only an Ubuntu terminal (installed, VM or WSL) and your
normal user. Each question creates any files that it needs.
Use only man, apropos and Tab. No Google and no AI.
Write your command and its output in the box, then check the solutions at the bottom.
Set up once:
sudo apt update
sudo apt install -y man-db manpages openssh-client
mkdir -p ~/practice
Man pages
1. ssh has an option that displays its version number. Find it with man, then run it.
2. mkdir a/b/c fails if a does not exist. Find the mkdir option that creates the missing
parent directories, then create ~/practice/a/b/c.
3. Find the touch option that does not create a file if it is missing. Prove that it works.
4. Which man section covers system administration commands? Which covers file formats, such as
configuration files?
5. passwd has pages in two sections. List both, then open the one about the file.
6. In a man page, which keys search for a word, go to the next match and quit?
Finding things with apropos
7. You forgot which command creates a new user. Find it, searching only section 8.
8. Find the configuration file for the SSH client. Save only its name in ~/practice/sshconf,
then prove that this is a regular file and not a directory.
9. Find the file that holds static information about filesystems.
Save only its name in ~/practice/fs.
10. Which option makes man do the same job as apropos?
11. Break the man page index, then fix it. Run the command below, check that apropos ssh fails,
then repair the index for the whole system.
sudo mv /var/cache/man/index.db /tmp/
12. Why does the fix in question 11 need sudo?
Hostname
13. Which command changes the static hostname? Find it with apropos.
14. Display your current static hostname, and the file that stores it.
15. Change your hostname to linux-practice, check it, then change it back to the old name.
Write down the old name first. Skip this one on a work laptop.
Tab completion
16. Type host and press Tab twice. What do you see?
17. Type hostnamec and press Tab once. Why does it complete the word this time instead of
showing a list?
Hidden files
18. Create the files below. How many hidden files are in ~/practice/data?
Do not count hidden directories.
mkdir -p ~/practice/data
cd ~/practice/data
touch .env .cache-list .secret notes.txt report.txt
mkdir .config logs
19. Create a hidden file called .mine in the same directory. Show that plain ls does not list
it, then list it.
SSH
20. Run ssh -p 2222 localhost. The connection should be refused. Find the option that shows
verbose output, run the command again with it, and copy the line that shows the reason.
21. Install the SSH server, then log in to your own laptop over SSH with your own username.
sudo apt install -y openssh-server
sudo systemctl start ssh
22. While logged in over SSH, create a blank file ~/practice/from-ssh, then log out.
Check from your normal terminal that the file exists.
23. Find the configuration file for the SSH server (daemon) with apropos.
Save only its name in ~/practice/sshserver.
Clean up
Run these when you finish. Skip the last line if you already used an SSH server on this laptop.
cd ~
rm -r ~/practice
sudo systemctl disable --now ssh.socket ssh.service
What I learned


<details>
<summary>Solutions (try first!)</summary>
ssh -V
mkdir -p ~/practice/a/b/c
touch -c ~/practice/nofile, then ls ~/practice/nofile says "No such file or directory"
Section 8 is administration commands. Section 5 is file formats. Both are listed in man man.
whatis passwd, then man 5 passwd
/word then Enter, n, q
apropos -s 8 user lists useradd and adduser
apropos ssh shows ssh_config (5). Then:
echo "ssh_config" > ~/practice/sshconf and ls -l ~/practice/sshconf (the line starts with -)
apropos filesystems shows fstab (5). Then: echo "fstab" > ~/practice/fs
man -k, for example man -k ssh
apropos ssh prints ssh: nothing appropriate. Fix it with sudo mandb.
The index for the whole system is in /var/cache/man, which normal users cannot write to.
apropos hostname shows hostnamectl
hostnamectl --static and cat /etc/hostname
sudo hostnamectl set-hostname linux-practice, hostnamectl --static,
then sudo hostnamectl set-hostname OLD-NAME
A list of commands that start with host, such as hostname and hostnamectl
Only one command starts with hostnamec, so there is nothing to choose from
3: find ~/practice/data -maxdepth 1 -type f -name '.*' | wc -l
(.config is hidden, but it is a directory)
touch ~/practice/data/.mine, ls ~/practice/data, ls -A ~/practice/data
ssh -v -p 2222 localhost. The line ends with Connection refused, because nothing is
listening on port 2222.
ssh $USER@localhost, then type yes and your own password
touch ~/practice/from-ssh, exit, ls -l ~/practice/from-ssh
apropos sshd shows sshd_config (5). Then: echo "sshd_config" > ~/practice/sshserver
</details>
