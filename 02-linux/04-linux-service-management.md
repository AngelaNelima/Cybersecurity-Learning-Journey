## Linux Class 04: Managing Services in Linux

### 1. Introduction

A Linux service is a program that runs in the background and provides specific functionality to the operating system or other applications.

Unlike applications that require direct user interaction, services can operate without the user opening or controlling them manually.

Examples of Linux services include:

NetworkManager : Manages network connections such as Wi-Fi and Ethernet

cron : Executes scheduled tasks

ssh : Provides secure remote access

rsyslog : Handles system logging

cups : Manages printing services

Understanding services is important in Linux administration and cybersecurity because services can affect system availability, security and network communication.

### 2. Undersstanding systemd and systemctl

#### systemd

systemd is a system and service manager used by many Linux distributions.

It is responsible for starting and managing services and other system components during boot and while the computer is running.

#### systemctl

systemctl is the command-line utility used to interact with systemd.

It allows administrators to inspect, start, stop, restart, enable and disable services.

In simple terms:

- systemd manages the services.

- systemctl is the command used to communicate with the manager.

### 3. Listing Running Services

#### Command

systemctl list-units --type=service --state=running

#### Explanation

- systemctl communicates with systemd
  
- list -units displays loaded units
  
- --type=service filters the results to services.

--state=running displays services currently running.

#### Practical Observation

On my Linux Mint system, the command displayed 30 loaded service units, all showing active and running states.

Some services observed included:

accounts-daemon.service

cron.service

NetworkManager.service

rsyslog.service

systemd-resolved.service

udisks2.service

The services running on a Linux system depend on its configuration, installed software and hardware.

#### Understang the output

UNIT : Name of the service

LOAD : Whether the unit definition has been loaded

ACTIVE : High-level activation state

SUB : More specific state of the unit

DESCRIPTION: Brief explanation of the service

### 4. Checking the Status of a Service

#### Command

systemctl status NetworkManager

This command displays detailed information about the NetworkManager service.

#### Actual observation from my Linux Mint system

The service status showed:
Loaded: loaded
Active: active (running)
Main PID: 756 (NetworkManager)
Tasks: 4
Memory: 3.4M

#### Understanding the output

**Loaded:** Indicates that systemd has loaded the service definition.

**Active: active (running):** Indicates that NetworkManager was running when the command was executed.

**Main PID: 756:** The process ID of the main NetworkManager process.

**Tasks: 4:** The number of tasks associated with the service.

**Memory: 3.4M:** The memory currently reported as being used by the service.

The output also showed that NetworkManager had successfully established a network connection.

### 5. Understanding Active and Enabled

These two terms describe different aspects of a service.

Active describes whether the service is currently running.

Enabled describes whether the service is configured to start automatically during system boot.

#### Checking whether a service is active

systemctl is-active NetworkManager

My terminal returned: active

This confirmed that NetworkManager was running.

#### Checking whether a service is enabled

systemctl is-enabled NetworkManager

My terminal returned: enabled

This confirmed that NetworkManager was configured to start automatically during boot.

#### Key distinction

A service can be:

- Active and enabled: running now and configured to start at boot.

- Active but disabled: running now but not configured to start automatically.

- Inactive but enabled: not running now but configured to start at boot.

- Inactive and disabled: not running and not configured to start automatically.

### 6. Controlling Linux Services

The systemctl command also allows administrators to control services.

The following examples use cron as a real service name.

Start a service

sudo systemctl start cron

Starts the cron service if it is not already running.












































  






























