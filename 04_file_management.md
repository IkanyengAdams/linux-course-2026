# File Management

# Navigating the filesystem

You already know these, but they are foundational.

- pwd

Shows where you currently are.

- pwd

Example:

/home/user

Think:

Print Working Directory.

# ls

Lists what's inside your current directory.

- ls

You can also use:

- ls -l

-l gives you a long listing with information such as permissions, owner, size, and modification time.

And:

- ls -a

Shows hidden files as well.

A very useful combination:

- ls -la

You'll use this a lot in real Linux environments.


# cd

Changes directories.

- cd /home/ika

Go up one directory:

- cd ..

Go to your home directory:

- cd ~


# Creating directories
mkdir

Creates a directory.

- mkdir projects

Now you have:

projects/

You can create multiple directories:

- mkdir linux python terraform

You can also create nested directories with:

- mkdir -p projects/linux/day4

The -p is useful because it creates the parent directories if they don't already exist.


# Removing directories
rmdir

Removes an empty directory.

- rmdir projects

But if projects contains files, it won't work.

That's where rm comes in.

 -rm

Deletes a file.

- rm file.txt

Be careful with this command because Linux generally doesn't give you a recycle bin experience like Windows.


- rm -r

Deletes a directory and everything inside it.

rm -r projects

-r means recursive.

You will also see:

rm -rf projects

-f means force.

This is powerful and potentially dangerous, so don't casually use rm -rf until you're very comfortable with what you're deleting.


# Copying files and directories
Copy a file
- cp file1.txt file2.txt

This means:

Take file1.txt and create a copy called file2.txt.

Copy a directory

Directories require -r:

- cp -r dir1 dir2

Why?

Because Linux needs to recursively copy the directory's contents.


# Moving and renaming
mv

This command does two jobs.

Move a file:

- mv file.txt documents/

Rename a file:

- mv old.txt new.txt

Interestingly, Linux doesn't have a separate rename command for normal file renaming.

You use mv.

Think:

mv = move OR rename


# Viewing files

Now we get into commands you'll use constantly when working with servers.

cat

Displays the entire file.

cat file.txt

For example, if file.txt contains:

Hello
Linux
World

cat displays all three lines.

It's great for small files.

- tac

tac is basically cat backwards.

tac file.txt

Output:

World
Linux
Hello

Not something you'll use every day, but it's good to know.


# less

This is much more useful for large files.

less file.txt

You can scroll through the file instead of dumping everything onto the terminal.

This becomes extremely useful when looking at:

logs
configuration files
large text files

Inside less:

↑ / ↓ → move
Space → page down
b → page up
q → quit

One thing to remember:

less lets you move around the file.

# more
more file.txt

Similar idea to less, but more limited.

For modern Linux usage, I'd focus more on:

less

than more.


# head

Shows the beginning of a file.

head file.txt

By default, it shows the first 10 lines.

You can specify the number:

head -n 5 file.txt

Meaning:

Show the first 5 lines.

# tail

The opposite of head.

tail file.txt

Shows the last 10 lines.

Or:

tail -n 5 file.txt

Shows the last 5 lines.

Very important real-world use

You'll often see:

tail -f application.log

-f means follow.

It continuously shows new lines being added to the file.

This is extremely useful for watching logs on servers.

For example:

tail -f /var/log/something.log

You'll learn this properly when we get into Linux administration/logs


# Editing files
nano

Simple terminal text editor.

nano file.txt

It's beginner-friendly.

You'll see shortcuts at the bottom such as:

^O Write Out
^X Exit

^ means the Ctrl key.

So:

Ctrl + O

saves the file.

Ctrl + X

exits.

vi
vi file.txt

vi is much more powerful but has a learning curve.

You don't need to master vi today.

For now, understand:

nano = simple editor
vi = powerful terminal editor

Later, if you're working seriously with Linux servers, knowing the basics of vi/vim is valuable.


# echo — writing to files

This one is very important.

>
echo 'Hello' > file.txt

This creates file.txt and puts:

Hello

inside it.

But here's the important part:

> OVERWRITES

If the file already contained:

Hello
Linux
Python

and you run:

echo 'AWS' > file.txt

the file becomes:

AWS

The previous content is gone.


# >> — append

Now:

echo 'AWS' >> file.txt

adds content to the end.

If the file contains:

Hello
Linux
Python

after:

echo 'AWS' >> file.txt

you get:

Hello
Linux
Python
AWS