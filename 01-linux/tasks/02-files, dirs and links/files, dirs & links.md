# Task 02: Files, Directories and Links

Practice on your own laptop in an Ubuntu terminal, with your normal user. No sudo is needed.

Do the questions in order, because later ones use files from earlier ones.

Write your commands and output in the box, then check the solutions at the bottom.

## Set up once

Every question starts from `~/files-lab`:

```bash
mkdir ~/files-lab
cd ~/files-lab
```

> **Careful:** `rm` has no recycle bin. Run `pwd` before every `rm -r`.

---

## Create

**1.** Create an empty file called `notes.txt`, and three more files, `file1.txt`, `file2.txt` and `file3.txt`, with one command.

**2.** Create a file called `hello.txt` that contains the line `Hello Linux`, then display it.

**3.** Create the directory `project/src/app` with one command. `project` does not exist yet.

**4.** Create a file called `my report.txt`, with the space in its name.

How many files do you get if you forget the quotes?

---

## Copy

**5.** Copy `hello.txt` to `hello-backup.txt`.

**6.** Copy `file1.txt`, `file2.txt` and `file3.txt` into `project/src` with one command.

**7.** Try to copy the `project` directory to `project-copy` with plain `cp`.

What is the error? Fix it.

**8.** Run your working command from question 7 a second time.

Look inside `project-copy`.

What happened, and why?

**9.** Copy `hello.txt` to `hello-old.txt` so that the copy keeps the original modification time.

Prove it with `ls -l --full-time`.

---

## Move and Rename

**10.** Rename `notes.txt` to `linux-notes.txt`.

**11.** Move `linux-notes.txt` into `project`, then move it back to the current directory.

**12.** Rename the directory `project-copy` to `project-old`.

Does `mv` need `-r` like `cp` does?

**13.** Try to move `file1.txt` onto `file2.txt`, but make `mv` ask before it overwrites.

Answer `n`.

---

## Delete

**14.** Delete `file3.txt`, then delete `my report.txt`.

**15.** Create an empty directory called `empty`, then delete it with the command that works only on empty directories.

Try the same command on `project-old`.

What happens?

**16.** Delete `project-old` and everything in it.

---

## Hard Links

**17.** Create a file called `original.txt` that contains `version 1`.

Create a hard link to it called `hard.txt`.

**18.** Prove that both names point to the same file.

What is the link count?

**19.** Add the line `version 2` using `hard.txt`, then display `original.txt`.

What do you see?

**20.** Delete `original.txt`.

Can you still read `hard.txt`?

What is the link count now, and why?

**21.** Try to create a hard link to the directory `project`.

What happens?

---

## Soft Links

**22.** Create a file called `target.txt` that contains `I am the target`.

Create a soft link to it called `soft.txt`, then display the file through the link.

**23.** Run:

```bash
ls -li target.txt soft.txt
```

How can you tell that one is a soft link?

Are the inode numbers the same?

**24.** Create a soft link called `app` that points to the directory `project/src/app`.

Create a file `main.txt` through the link, then prove that it is in the real directory.

**25.** Rename `target.txt` to `moved.txt`, then try to read `soft.txt`.

Why does it fail?

**26.** Fix `soft.txt` so that it points to `moved.txt`, using one command.

**27.** Delete the soft link `app` without deleting the real directory.

Prove that `main.txt` is still there.

**28.** Run the commands below:

```bash
mkdir links
ln -s hello.txt links/hello
cat links/hello
```

Why is the link broken?

Create it again so that it works.

---

## Challenge

**29.** A common pattern on servers: keep each release in its own directory, and use a soft link to choose the live one.

- Create `releases/v1/version.txt` containing `v1`.
- Create `releases/v2/version.txt` containing `v2`.
- Create a soft link called `current` that points to `releases/v1`.
- Display `current/version.txt`.
- Switch `current` to `releases/v2` with one command.
- Display it again.

**30.** Fill in the table from what you saw.

Guess the last row, then check it:

| Question | Hard Link | Soft Link |
|---|---|---|
| Same inode as the original? | | |
| Works after the original is deleted? | | |
| Can point to a directory? | | |
| Can point to a file on another filesystem? | | |

---

## Clean Up

```bash
cd ~
pwd
rm -r ~/files-lab
```

---

## What I Learned

- 
- 
- 
- 
- 

---

# Solutions

<details>
<summary>Solutions (try first!)</summary>

## Create

### Solution 1

Create all four files with one command:

```bash
touch notes.txt file1.txt file2.txt file3.txt
```

Alternative using brace expansion:

```bash
touch notes.txt file{1..3}.txt
```

### Solution 2

Create the file:

```bash
echo "Hello Linux" > hello.txt
```

Display its contents:

```bash
cat hello.txt
```

Expected output:

```text
Hello Linux
```

### Solution 3

```bash
mkdir -p project/src/app
```

The `-p` option creates missing parent directories automatically.

### Solution 4

```bash
touch "my report.txt"
```

Without quotes:

```bash
touch my report.txt
```

You get two files:

- `my`
- `report.txt`

If you created them, delete them:

```bash
rm my report.txt
```

---

## Copy

### Solution 5

```bash
cp hello.txt hello-backup.txt
```

### Solution 6

```bash
cp file1.txt file2.txt file3.txt project/src/
```

### Solution 7

Try:

```bash
cp project project-copy
```

Expected error:

```text
cp: -r not specified; omitting directory 'project'
```

Fix:

```bash
cp -r project project-copy
```

The `-r` option copies directories recursively.

### Solution 8

Run the command again:

```bash
cp -r project project-copy
```

Inspect the directory:

```bash
ls project-copy
```

You will find a nested directory:

```text
project
src
```

The destination `project-copy` already exists, so `cp` copies the source directory into it.

The new structure includes:

```text
project-copy/
├── project/
│   └── src/
│       └── app/
└── src/
    └── app/
```

### Solution 9

```bash
cp -p hello.txt hello-old.txt
```

Verify:

```bash
ls -l --full-time hello.txt hello-old.txt
```

The modification timestamps should match.

The `-p` option preserves file attributes, including the modification time.

---

## Move and Rename

### Solution 10

```bash
mv notes.txt linux-notes.txt
```

### Solution 11

Move into `project`:

```bash
mv linux-notes.txt project/
```

Move back:

```bash
mv project/linux-notes.txt .
```

The dot (`.`) represents the current directory.

### Solution 12

```bash
mv project-copy project-old
```

No, `mv` does not need `-r`.

It can move or rename directories directly.

### Solution 13

```bash
mv -i file1.txt file2.txt
```

When prompted, answer:

```text
n
```

The `-i` option makes `mv` ask before overwriting an existing destination.

---

## Delete

### Solution 14

```bash
rm file3.txt
rm "my report.txt"
```

### Solution 15

Create an empty directory:

```bash
mkdir empty
```

Delete it:

```bash
rmdir empty
```

Try deleting a non-empty directory:

```bash
rmdir project-old
```

Expected error:

```text
rmdir: failed to remove 'project-old': Directory not empty
```

`rmdir` only removes empty directories.

### Solution 16

Check your location:

```bash
pwd
```

Delete recursively:

```bash
rm -r project-old
```

The `-r` option removes the directory and everything inside it.

---

## Hard Links

### Solution 17

Create the original file:

```bash
echo "version 1" > original.txt
```

Create a hard link:

```bash
ln original.txt hard.txt
```

### Solution 18

```bash
ls -li original.txt hard.txt
```

Both names have the same inode number.

The link count is:

```text
2
```

This means two directory entries refer to the same inode.

### Solution 19

Append a line through the hard link:

```bash
echo "version 2" >> hard.txt
```

Display the original:

```bash
cat original.txt
```

Expected output:

```text
version 1
version 2
```

Both names refer to the same underlying file.

**Remember:**

- `>` replaces the content.
- `>>` appends to the content.

### Solution 20

Delete the original name:

```bash
rm original.txt
```

Read through the remaining hard link:

```bash
cat hard.txt
```

Expected output:

```text
version 1
version 2
```

Check the link count:

```bash
ls -l hard.txt
```

The link count is now:

```text
1
```

Deleting `original.txt` removes one directory entry.

The file data remains accessible through `hard.txt`.

### Solution 21

```bash
ln project project-hard
```

The command fails because hard links to directories are not allowed.

---

## Soft Links

### Solution 22

Create the target:

```bash
echo "I am the target" > target.txt
```

Create the soft link:

```bash
ln -s target.txt soft.txt
```

Read through the link:

```bash
cat soft.txt
```

Expected output:

```text
I am the target
```

### Solution 23

```bash
ls -li target.txt soft.txt
```

The line for `soft.txt` starts with `l`.

It also shows:

```text
soft.txt -> target.txt
```

The inode numbers are different.

A soft link is a separate filesystem object that stores a path to its target.

### Solution 24

Create the soft link:

```bash
ln -s project/src/app app
```

Create a file through the link:

```bash
touch app/main.txt
```

Verify the real directory:

```bash
ls project/src/app
```

Expected output:

```text
main.txt
```

### Solution 25

Rename the target:

```bash
mv target.txt moved.txt
```

Try reading through the link:

```bash
cat soft.txt
```

The command fails because `soft.txt` still points to `target.txt`.

That path no longer exists.

### Solution 26

```bash
ln -sf moved.txt soft.txt
```

The `-f` option replaces the existing soft link.

Verify:

```bash
cat soft.txt
```

Expected output:

```text
I am the target
```

### Solution 27

Delete the soft link:

```bash
rm app
```

Do not 
