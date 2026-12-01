
## Linux Class 03: User Identification in Linux

### 1. Introduction

Linux is a multi-user operating system. This means multiple users can have accounts on the same system, each with different levels of access and privileges.

Linux uses user accounts, numerical identifiers and groups to manage access to system resources.

Understanding user identification is an important foundation in Linux system administration and cybersecurity.

### Types of users in Linux

Regular users : Use the system for everyday activities and applications. 

Root user: The suoer user account with extensive adminstrative privileges

System Users: Accounts used to run background services and system processes.

### 2. Understanding UID and GID

Linux identifies users and groups using numerical identifiers.

UID (User ID): A numerical identifier assigned to a user account.

GID (Group ID): A numerical identifier assigned to a group.

For example:

uid=1000(angela) gid=1000(angela) groups=1000(angela),27(sudo)

It indicates:

The username is angela.

The UID is 1000.

The primary group has a GID of 1000.

The user also belongs to the sudo group.

Linux uses these numerical identifiers when managing file ownership and access permissions.

### 3. User Identification Commands

#### 3.1 whoami — Identify the current user

whoami

Displays the username associated with the current effective user identity.

Example output: angela

sudo whoami

The typical output is: root

This happens because the command is executed with elevated privileges.

**#### Cybersecurity relevance**: Identifying the current user helps establish which account is executing commands and what level of access may be available.

#### 3.2 id — Display user and group information

id: Displays the current user's UID, primary GID and supplementary group memberships.

Example output:

uid=1000(angela) gid=1000(angela) groups=1000(angela),27(sudo)

Useful variations:

id -u : Displays the current user's UID.

id -g : Displays the primary GID.

id -G : Displays all group IDs.

id -nG : Displays group names instead of numerical IDs.

id root : Displays the root account's identifiers.

 **#### Cybersecurity relevance:** User and group identifiers help when investigating account privileges, file ownership and access-control configurations.

 #### 3.3 groups — Display group memberships

groups : Displays the groups associated with the current user.

Example output: angela sudo adm cdrom plugdev

This is illustrative; actual group memberships depend on the system configuration.

Common Linux groups include:

sudo : Allows authorised users to execute administrative commands through sudo.

adm : Often provides access to certain system logs.

cdrom : Provides access to optical drive devices.

plugdev : Provides access to certain removable devices.

lpadmin : Printer administration.

**#### Cybersecurity relevance:** Excessive group membership can give users more access than they need. Reviewing group memberships helps identify unnecessary privileges.

#### 3.4 who — Display active login sessions

who : Displays information about users currently logged into the system.

Example output:

angela   tty2   2026-11-30 08:30
angela   pts/0  2026-11-30 09:15

Illustrative output only.

Username : Account associated with the session.

TTY : Terminal associated with the login.

Date and time : When the session started.

A user may appear more than once if they have multiple active sessions.

**#### Cybersecurity relevance:** Inspecting active login sessions can help with access monitoring and investigating unexpected logins.

Note: who displays current login sessions; it is not a complete historical login record.

#### 3.5 id root — Inspect the root account

id root : Displays the user and group identifiers associated with the root account.

Typical output: uid=0(root) gid=0(root) groups=0(root)

The important detail is:

#### UID 0 identifies the root superuser.

Root has extensive administrative privileges, including the ability to manage users, modify protected system files and change system configurations.

**#### Cybersecurity relevance:** Unauthorised access to root privileges can allow an attacker to gain extensive control over a Linux system.

### 4. Understanding sudo

sudo allows an authorised user to execute a command with elevated privileges.

Example:

sudo whoami

Typical output: root

Sudo is useful because it allows administrative tasks to be performed without requiring users to operate as root all the time.

However, sudo should be used carefully because commands executed with elevated privileges can affect critical system resources.

### 5. Practical Laboratory

The following commands were used to explore user identity and group information on a Linux Mint system.

whoami
id
groups
who
id root
sudo whoami
id -u
id -g
id -nG

#### Practical objectives

Identify the currently logged-in user.

Examine the user's UID and GID.

Inspect supplementary group memberships.

Observe active login sessions.

Examine the root account's identifiers.

Compare normal user execution with elevated execution.

Retrieve individual user and group identifiers.

#### Practical observations

The outputs of these commands provide insight into how Linux identifies users, organises group memberships and distinguishes ordinary user privileges from administrative privileges.

# Actual command outputs should be documented using screenshots from the Linux Mint terminal.!!!!

### 6. Cybersecurity Applications

Understanding Linux user identification is important in several areas:

**#### Access control:** Understanding which users can access particular resources.

**#### Privilege management:** Identifying accounts with administrative privileges.

**#### Security auditing:** Reviewing user and group memberships.

**#### Incident investigation:** Examining account identities and active login sessions.

**#### Privilege escalation analysis:** Understanding how excessive permissions can increase the impact of a compromised account.

#### Principle of Least Privilege

The principle of least privilege states that users should receive only the permissions necessary to perform their assigned responsibilities.

This reduces unnecessary access and limits the potential impact of compromised accounts.

whoami : Displays the current effective user name

id : Displays UID, GID and group information

groups : Displays group memberships

who : Displays active login sessions

id root : Displays root account identifiers.

sudo whoami : Demonstrates execution with elevated privileges. 

id -u : Displays the UID.

id -g : Displays the primary GID.

ID -nG : Displays groups names

Linux user identification provides the foundation for understanding authentication, authorisation and access control. These concepts are essential for managing Linux systems securely and developing practical cybersecurity skills.

_Learning environment: Linux Mint_















