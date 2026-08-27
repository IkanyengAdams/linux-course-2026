# File Permission Management

# Why Linux has permissions

Linux is a multi-user operating system.

Imagine you have a Linux server with:

user: ika
user: john
user: admin

- There are three permission categories:

User (u)     → Owner
Group (g)    → Members of the file's group
Others (o)   → Everyone else

- And there are three basic permissions:

r → read
w → write
x → execute


# Understanding ls -l

This is where everything starts.

Run:

ls -l

You might see something like:

-rwxr--r-- 1 luser luser 1234 Aug 27 10:00 script.sh

Let's break this down.

-rwxr--r--

The first character:

-

means it's a file.

If it were:

d

it would be a directory.


# What do r, w, and x actually mean?

For a file:

r — Read

You can view the contents.

For example:

cat file.txt

requires read permission.

w — Write

You can modify the file.

For example, using:

nano file.txt

requires write access.

x — Execute

You can execute the file as a program/script.

For example:

./script.sh

requires execute permission.


# The numbers: 4, 2, 1

This is extremely important.

Linux assigns a numerical value to each permission:

r = 4
w = 2
x = 1

You add them together.

rwx
4 + 2 + 1 = 7

Therefore:

rwx = 7
rw-
4 + 2 = 6

Therefore:

rw- = 6
r-x
4 + 1 = 5

Therefore:

r-x = 5
r--
4 = 4

Therefore:

r-- = 4

So you get:

Permission	Number
---	0
--x	1
-w-	2
-wx	3
r--	4
r-x	5
rw-	6
rwx	7

This is the foundation of numeric chmod.


# Understanding chmod 755

You've probably seen this command everywhere:

chmod 755 script.sh

Now you know what it means.

Break 755 into three numbers:

7   5   5
│   │   │
│   │   └── Others
│   └────── Group
└────────── Owner

7:

4 + 2 + 1
rwx

5:

4 + 1
r-x

Another 5:

r-x

Therefore:

755 = rwxr-xr-x

Meaning:

Owner can read, write and execute.
Group can read and execute.
Others can read and execute.


# Symbolic permissions

Instead of numbers, you can directly tell Linux what to change.

For example:

chmod u+x script.sh

Break it down:

u → user/owner
+ → add
x → execute

So:

Add execute permission for the owner.

Remove write permission from the group:

chmod g-w file.txt
g → group
- → remove
w → write

Set others to read-only:

chmod o=r file.txt

Notice the difference between:

+
-
=
+

Add permission.

-

Remove permission.

=

Set exactly what you specify.


# chown — changing ownership

Permissions answer:

What can they do?

Ownership answers:

Who owns this file?

Suppose:

file.txt
owner: luser
group: developers

You can change the owner:

sudo chown john file.txt

Now:

owner: john

You can change owner and group:

sudo chown john:developers file.txt


# chown -R

The -R means recursive.

For example:

sudo chown -R john:developers project/

This changes ownership of:

project/
├── file1
├── file2
└── src/
    ├── app.py
    └── config.py

and everything underneath it.

Be careful with recursive ownership changes on system directories.


# chgrp

This specifically changes the group.

sudo chgrp developers file.txt

And recursively:

sudo chgrp -R developers project/

In practice, you'll probably encounter chown more frequently.


# Special permissions

This is where Linux permissions get more advanced.

You have:

SetUID
SetGID
Sticky Bit

Don't worry if these feel confusing initially.

SetUID
chmod u+s filename

When an executable has SetUID, it runs with the file owner's privileges rather than the privileges of the user running it.

A classic example is:

/usr/bin/passwd

This needs elevated privileges because changing a password modifies protected system files.