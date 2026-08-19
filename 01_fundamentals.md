# Why is Linux preferred over Windows for many servers?"

Linux is open source and cost-effective, uses system resources efficiently, provides strong permission and security controls, and is highly stable and scalable, making it well suited for servers and enterprise environments.

# Scalability

Linux can run on:

Raspberry Pi
      ↓
Web server
      ↓
EC2 instance
      ↓
Kubernetes node
      ↓
Database server
      ↓
Enterprise data center


# Core Components of a Linux Machine

User Applications
       ↓
     Shell
       ↓
System Libraries / Utilities
       ↓
     Kernel
       ↓
   Hardware


# Hardware Layer

This is the physical machine itself:

CPU
RAM
Disk
Network interface
Other peripherals

Linux needs a way to communicate with these physical components. This is where device drivers come in.

For example, when Linux needs to communicate with a network card, the appropriate driver allows the kernel to communicate with that hardware.

# Linux Kernel

The kernel is the core of the Linux operating system.

It's responsible for managing the machine's resources.

The important responsibilities from your notes are:

Process management
The kernel decides how CPU time is shared between running processes.

Memory management
The kernel manages RAM and determines how memory is allocated to processes.

Device drivers
The kernel uses drivers to communicate with hardware.

File system management
The kernel manages how data is stored and accessed on disks.

Network management
The kernel handles networking and communication between systems.

So, when you think "What is the kernel responsible for?", think:

CPU, memory, hardware, filesystems, and networking.

# Shell

The shell is the command-line interface through which you interact with the operating system.

Examples include:

Bash
Zsh
Fish
Dash
Ksh

For example, when you type:

ls

into Bash, you're asking the operating system to list the contents of a directory.

The shell interprets your command and interacts with the underlying operating system.

One important distinction:

Bash is not the Linux kernel.

Bash is a shell that allows you to interact with the Linux system.

# User Applications

These are the programs you actually use to perform tasks.

Examples from your notes:

Vim
Docker
Apache
Web browsers
DevOps tools

For example:

You
 ↓
Bash
 ↓
Linux system
 ↓
Kernel
 ↓
Hardware

# Summary

Hardware provides the resources → the kernel manages those resources → the shell provides a way to interact with the system → applications use those resources to perform useful work.


# Linux Distributions

A Linux distribution (distro) is essentially a complete operating system built around the Linux kernel.

The kernel alone isn't enough for a practical operating system. A distribution packages the kernel together with things like:

- System utilities
- Software
- Package managers
- Libraries
- Configuration tools

# Ubuntu

Canonical's Ubuntu is one of the most beginner-friendly distributions and is widely used for both desktops and servers.

You'll encounter Ubuntu frequently in cloud environments, tutorials, and development.


# Package Managers in Linux

A package manager is a tool that handles software installation, updating, configuration, and removal for you.

| Distribution    | Package manager |
| --------------- | --------------- |
| Ubuntu / Debian | `apt`           |
| Fedora / RHEL   | `dnf`           |
| Arch            | `pacman`        |
| OpenSUSE        | `zypper`        |

# apt update vs apt upgrade

This is probably the most important distinction in your notes.

apt update
sudo apt update

This doesn't actually upgrade your installed software.

It refreshes the package information from the repositories.

Think:

"Hey Ubuntu, tell me what packages and versions are currently available."

apt upgrade
sudo apt upgrade -y

This actually upgrades installed packages using the updated package information.

# For APT:

sudo apt install nginx

- Install software.

sudo apt remove nginx

- Remove software.

sudo apt search nginx

- Search for available packages.

sudo apt autoremove

- Remove packages that are no longer required.

# Summary

A package manager is Linux's software-management system. It gets software from repositories, handles dependencies, installs and removes packages, and keeps software updated.