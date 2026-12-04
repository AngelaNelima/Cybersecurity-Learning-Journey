## Linux Class 05: Package Management

### 1. Introduction to Linux Package Management

Package management is the process of installing, updating, configuring and removing software on a Linux system.

A software package contains the files and information required to install and run an application.

Examples of software packages include web browsers, media players, security tools and system utilities.

Linux uses package managers to simplify software installation and maintenance.

Package management is important because it helps administrators keep software updated, manage dependencies and maintain system security.

### 2. Understanding APT

APT stands for Advanced Package Tool.

It is a package management tool used in Debian-based Linux distributions, including Ubuntu and Linux Mint.

APT allows users to:

- Install software.

- Update package information.

- Upgrade installed software.

- Remove applications.

- Search for available packages.

-View package information.

### Checking the APT version

#### Command:

apt --version

#### Practical output:

apt 2.8.3 (amd64)

#### Explanation:

This command displays the version of APT installed on the system.

My Linux Mint system was running APT version 2.8.3.

### 3. Listing Packages with Available Upgrades

#### Command:

apt list --upgradable

#### Explanation:

This command lists installed packages for which newer versions are available from the configured software repositories.

The output displays information such as:

- Package name.

- Repository or distribution source.

- Available version.

- Currently installed version.

#### Example from my terminal

apparmor/noble-updates
4.0.1really4.0.1-0ubuntu0.24.04.9
[upgradable from: 4.0.1really4.0.1-0ubuntu0.24.04.5] 

#### Interpretation:

- apparmor is the package name.

- noble-updates identifies the repository.

- The first version is the newer available version.

- upgradable from identifies the currently installed version.

This indicates that a newer version of AppArmor was available.

AppArmor is a Linux security mechanism that restricts the resources applications can access.

### 4. Updating Package Information

#### Command:

sudo apt update

#### Explanation:

This command refreshes the local package information using the configured software repositories.

It checks for information about available package versions and updates.

An important distinction:

- apt update refreshes package information.

- apt upgrade installs available upgrades.

Running apt update does not itself upgrade installed applications.

#### Understanding software repositories

A software repository is a server or collection of servers that provides software packages and package information.

During my practical exercise, APT contacted several repositories, including:

- Ubuntu repositories.

- Linux Mint repositories.

- Google Chrome repository.

- Spotify repository.

Most repositories responded successfully.

However, the Spotify repository returned a signature verification error.

### 5. Understanding the GPG Signature Error

During sudo apt update, my terminal displayed:

NO_PUBKEY 5384CE82BA52C83A

It also displayed:

The following signatures couldn't be verified
because the public key is not available.

#### What does this mean?

Software repositories use digital signatures to help verify the authenticity and integrity of package information.

APT uses trusted public keys to verify repository signatures.

In this case, the required public key for the Spotify repository was unavailable, so APT could not verify its signature.

APT therefore refused to trust that repository's information.

#### Why is this important?

This is a security protection.

It helps prevent package information from untrusted or potentially tampered sources from being accepted.

The error demonstrated the importance of digital signatures and public-key cryptography in Linux package management.

**Practical observation:* Other repositories responded successfully, but the Spotify repository verification error meant the overall update operation was not completely successful.














