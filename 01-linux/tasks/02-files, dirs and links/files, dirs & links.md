Task 02: Files, directories and links
Practice on your own laptop in an Ubuntu terminal, with your normal user. No sudo is needed.
Do the questions in order, because later ones use files from earlier ones.
Write your commands and output in the box, then check the solutions at the bottom.
Set up once. Every question starts from ~/files-lab:
mkdir ~/files-lab
cd ~/files-lab
Careful: rm has no recycle bin. Run pwd before every rm -r.
Create
1. Create an empty file called notes.txt, and three more files, file1.txt, file2.txt and
file3.txt, with one command.
2. Create a file called hello.txt that contains the line Hello Linux, then display it.
3. Create the directory project/src/app with one command. project does not exist yet.
4. Create a file called my report.txt, with the space in its name.
How many files do you get if you forget the quotes?
Copy
5. Copy hello.txt to hello-backup.txt.
6. Copy file1.txt, file2.txt and file3.txt into project/src with one command.
7. Try to copy the project directory to project-copy with plain cp. What is the error?
Fix it.
8. Run your working command from question 7 a second time. Look inside project-copy.
What happened, and why?
9. Copy hello.txt to hello-old.txt so that the copy keeps the original modification time.
Prove it with ls -l --full-time.
Move and rename
10. Rename notes.txt to linux-notes.txt.
11. Move linux-notes.txt into project, then move it back to the current directory.
12. Rename the directory project-copy to project-old. Does mv need -r like cp does?
13. Try to move file1.txt onto file2.txt, but make mv ask before it overwrites.
Answer n.
Delete
14. Delete file3.txt, then delete my report.txt.
15. Create an empty directory called empty, then delete it with the command that works only on
empty directories. Try the same command on project-old. What happens?
16. Delete project-old and everything in it.
Hard links
17. Create a file called original.txt that contains version 1.
Create a hard link to it called hard.txt.
18. Prove that both names point to the same file. What is the link count?
19. Add the line version 2 using hard.txt, then display original.txt. What do you see?
20. Delete original.txt. Can you still read hard.txt? What is the link count now, and why?
21. Try to create a hard link to the directory project. What happens?
Soft links
22. Create a file called target.txt that contains I am the target.
Create a soft link to it called soft.txt, then display the file through the link.
23. Run ls -li target.txt soft.txt. How can you tell that one is a soft link?
Are the inode numbers the same?
24. Create a soft link called app that points to the directory project/src/app.
Create a file main.txt through the link, then prove that it is in the real directory.
25. Rename target.txt to moved.txt, then try to read soft.txt. Why does it fail?
26. Fix soft.txt so that it points to moved.txt, using one command.
27. Delete the soft link app without deleting the real directory. Prove that main.txt is
still there.
28. Run the commands below. Why is the link broken? Create it again so that it works.
mkdir links
ln -s hello.txt links/hello
cat links/hello
Challenge
29. A common pattern on servers: keep each release in its own directory, and use a soft link to
choose the live one.
Create releases/v1/version.txt containing v1, and releases/v2/version.txt containing v2.
Create a soft link called current that points to releases/v1.
Display current/version.txt.
Switch current to releases/v2 with one command, and display it again.
30. Fill in the table from what you saw. Guess the last row, then check it:
Hard link
Soft link
Same inode as the original?

Works after the original is deleted?

Can point to a directory?

Can point to a file on another filesystem?

Clean up
cd ~
rm -r ~/files-lab
What I learned


<details>
<summary>Solutions (try first!)</summary>
touch notes.txt, then touch file1.txt file2.txt file3.txt or touch file{1..3}.txt
echo "Hello Linux" > hello.txt, cat hello.txt
mkdir -p project/src/app
touch "my report.txt". Without quotes you get two files: my and report.txt.
If you created them, delete them with rm my report.txt.
cp hello.txt hello-backup.txt
cp file1.txt file2.txt file3.txt project/src/
The error says -r not specified; omitting directory. Fix: cp -r project project-copy
You get project-copy/project. The destination already exists, so cp copies into it.
cp -p hello.txt hello-old.txt, then ls -l --full-time hello.txt hello-old.txt
mv notes.txt linux-notes.txt
mv linux-notes.txt project/, mv project/linux-notes.txt . (the dot is the current directory)
mv project-copy project-old. No, mv works on directories without -r.
mv -i file1.txt file2.txt
rm file3.txt, rm "my report.txt"
mkdir empty, rmdir empty. rmdir project-old fails with Directory not empty.
rm -r project-old
echo "version 1" > original.txt, ln original.txt hard.txt
ls -li original.txt hard.txt. The inode number (first column) is the same, and the link
count (after the permissions) is 2.
echo "version 2" >> hard.txt, cat original.txt. Both lines appear, because it is one file
with two names. (> would replace the content. >> adds to it.)
Yes. The count is 1. rm removes a name, and the data stays until the last name is gone.
ln project project-hard fails: hard link not allowed for directory
echo "I am the target" > target.txt, ln -s target.txt soft.txt, cat soft.txt
The line for soft.txt starts with l and shows soft.txt -> target.txt.
The inodes are different, because a soft link is a separate file that stores a path.
ln -s project/src/app app, touch app/main.txt, ls project/src/app
mv target.txt moved.txt, cat soft.txt. The link still points to the name target.txt,
which no longer exists.
ln -sf moved.txt soft.txt
rm app (no -r and no / at the end), then ls project/src/app
A relative path in a soft link starts from the directory that holds the link, so it looks for
links/hello.txt. Fix: ln -sf ../hello.txt links/hello
The -n matters in the last step. Without it, the new link is created inside releases/v1.
mkdir -p releases/v1 releases/v2
echo "v1" > releases/v1/version.txt
echo "v2" > releases/v2/version.txt
ln -s releases/v1 current
cat current/version.txt
ln -sfn releases/v2 current
cat current/version.txt
Hard link: yes, yes, no, no. Soft link: no, no, yes, yes.
Inode numbers belong to one filesystem, so a hard link cannot cross to another.
</details>
