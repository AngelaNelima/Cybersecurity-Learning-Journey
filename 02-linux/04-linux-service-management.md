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
















  






























