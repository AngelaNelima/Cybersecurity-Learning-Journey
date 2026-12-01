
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






