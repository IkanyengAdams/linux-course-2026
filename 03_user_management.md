# User Management in Linux

Linux is a multi-user operating system, meaning multiple users can have accounts on the same machine with different permissions and access.

# Important user-management files

# /etc/passwd

Contains information about user accounts.

You can view it with:

- cat /etc/passwd

You'll see entries representing users on the system.

It doesn't store the actual passwords.

- /etc/shadow

Contains password-related information, including password hashes and password-aging information.

Because this is sensitive, normal users generally cannot read it directly.

- /etc/group

Contains information about groups.

For example, a user might belong to:

developers
sudo
docker

Groups make it easier to give permissions to multiple users.

- /etc/gshadow

Contains secure information related to groups. It's generally less important for everyday administration than /etc/group.

# Creating users

The two commands you have here are:

- useradd

and:

- adduser

useradd

A basic example:

- sudo useradd username

To create the user's home directory:

- sudo useradd -m username

You can also specify their shell:

- sudo useradd -m -s /bin/bash username

adduser

On Debian/Ubuntu systems, you can use:

sudo adduser username

It's more interactive and will guide you through creating the account, including setting a password.


# Password management

To set or change a user's password:

- sudo passwd username

Password expiration

- sudo chage -M 90 username

This sets the maximum password age to 90 days.

Locking an account

- sudo passwd -l username

This locks the user's password, preventing normal password-based login.

Unlock it with:

- sudo passwd -u username


# Modifying users

usermod allows you to change an existing user's configuration.

For example:

- sudo usermod -l newname oldname

changes the username.

This:

- sudo usermod -s /bin/zsh username

changes the user's default shell.

And:

- sudo usermod -d /new/home -m username

changes the home directory and moves the user's existing home contents there.


# Deleting users

To delete the account:

- sudo userdel username

To delete the account and its home directory:

- sudo userdel -r username

Be careful with -r because you're also removing the user's home directory and its contents.


# Groups

Groups are one of the most important concepts in Linux permissions.

Instead of giving permissions individually to every user, you can put users into a group and give the group the required permissions.

Create a group:

- sudo groupadd developers

Add a user to it:

- sudo usermod -aG developers username

The -aG is important:

-a = append
-G = supplementary groups

You can check membership with:

groups username
Primary group

A user also has a primary group.

You can change it with:

- sudo usermod -g developers username

The distinction is:

Primary group
    ↓
User's main group


Supplementary groups
    ↓
Additional groups the user belongs to


# Sudo and privilege escalation

This is a very important concept.

A normal user doesn't have unrestricted administrative privileges.

When they need to perform an administrative operation, they can use:

- sudo

For example:

- sudo apt update

You're essentially saying:

"Run this command with elevated privileges."

On Debian/Ubuntu, users in the sudo group can generally use sudo:

- sudo usermod -aG sudo username

On RHEL-based systems, the equivalent group is commonly:

- wheel


# Giving very specific sudo permissions

You can use:

- sudo visudo

to safely edit the sudoers configuration.

For example:

username ALL=(ALL) NOPASSWD: /path/to/command

This can allow a particular user to run a specific command with elevated privileges without giving them unrestricted sudo access.

This is an example of the principle of least privilege:

Give a user only the permissions they actually need.

The main thing to remember

Think about Linux user management in four areas:

Users
  ↓
Groups
  ↓
Permissions
  ↓
Privileges (sudo)