# Important system directories

# /boot

Contains files needed when the system boots, such as the Linux kernel and bootloader-related files.

For your WSL environment, this isn't something you'll normally interact with because WSL doesn't boot like a traditional physical Linux machine.

# /usr

Contains a large amount of the system's user-space software, programs, libraries, and other resources.

For example, on modern Linux distributions you may find commands under:

- /usr/bin/

This connects to your symbolic link:

- /bin -> /usr/bin

# /var

/var contains data that changes frequently.

For example:

/var/log
/var/cache

Logs are particularly important when you're troubleshooting Linux servers.

# /etc

This is a very important directory.

/etc contains system configuration files.

For example, you'll encounter things like:

- /etc/ssh/
- /etc/hosts
- /etc/passwd

A useful way to remember it:

/etc = system configuration


# User & application directories

# /home

This is where normal users typically have their home directories.

For example:

/home/name

When you're working in your WSL terminal as your normal user, this is likely the directory you'll spend a lot of time around.

You can check your home directory with:

- echo $HOME

# /root

This is the home directory of the root user.

Don't confuse:

/root

with:

/

/ is the filesystem root.

/root is the root user's home directory.

# /opt

Generally used for optional or third-party software that isn't managed as part of the normal system software.

Think:

"Additional software installed outside the standard locations."

# /srv

Can contain data provided by services.

For example, a web or FTP service could potentially store service-related data here.

It's less commonly encountered in modern setups.


# Temporary & virtual directories

# /tmp

Used for temporary files.

For example, an application might create temporary data here while it's running.

Your notes say these are cleared on reboot. That's a useful general rule, although the exact cleanup behavior can depend on the Linux distribution and configuration.

# /run

Contains runtime information created while the system is running.

For example, information associated with running services and processes.

Unlike /var, think of /run as information relevant to the current running system.

# /proc

This one is important.

/proc is a virtual filesystem that exposes information about processes and the running kernel.

For example:

- ls /proc

You'll see directories with numbers such as:

1
123
456
...

Those numbers can correspond to process IDs (PIDs).

So /proc isn't simply a directory containing ordinary files stored on your disk. Linux creates this information dynamically.

# /sys

Another virtual filesystem.

/sys exposes information about the kernel, devices, and hardware.

So a simple distinction is:

- /proc → processes + system/kernel information
- /sys  → devices + hardware/kernel information

# /dev

Contains device files.

For example:

/dev/null
/dev/sda

Linux represents many devices through files under /dev.

/dev/null is a particularly famous one. Anything written to it is essentially discarded.

For example:

- echo "hello" > /dev/null

You won't see hello anywhere because /dev/null throws it away.


# Mount points

# /mnt

Traditionally used as a place to temporarily mount another filesystem.

For example, you might mount another disk somewhere under:

/mnt

# /media

Commonly used for automatically mounted removable media, such as USB drives.

# /data

This one is different from directories like /etc or /var.

/data is not a standard Linux directory with a universal meaning.

It is simply a directory that an administrator or environment can create and use for data.

In your WSL environment, if you have something mounted there from Windows, then /data could represent that mounted data.

Symbolic links

Your notes show:

- /bin  -> /usr/bin
- /sbin -> /usr/sbin
- /lib  -> /usr/lib

The -> means these are symbolic links.

A symbolic link is essentially a reference/shortcut pointing to another location.

So:

- /bin

points to:

/usr/bin

This is why running:

- ls /bin

can show the contents associated with /usr/bin.

# Summary

/etc   → configuration
/home  → normal users
/root  → root user's home
/var   → changing data, logs, caches
/usr   → applications and libraries
/tmp   → temporary files
/proc  → processes/system information
/sys   → hardware/kernel information
/dev   → devices
/boot  → boot-related files