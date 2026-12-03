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

#### Start a service

sudo systemctl start cron

Starts the cron service if it is not already running.

#### Stop a service

sudo systemctl stop cron

Stops the cron service.

#### Restart a service

sudo systemctl restart cron

Stops and starts the cron service again.

#### Reload a service

sudo systemctl reload service_name

Requests that a service reload its configuration without a full restart, provided that the service supports this operation.

#### Enable a service

sudo systemctl enable cron

Configures cron to start automatically during system boot.

#### Disable a service

sudo systemctl disable cron

Removes its automatic-start configuration.

#### Enable and start a service together

sudo systemctl enable --now cron

Configures the service to start automatically and starts it immediately.

**Important:** service_name in a command example is a placeholder. It must be replaced with an actual service name. For example, use cron instead of typing service_name.

Also, controlling a service can affect system functionality. Always identify a service and understand its purpose before stopping or disabling it.

### 7. Practical Learning and Observations

The following commands were used during this lesson:

systemctl list-units --type=service --state=running

systemctl status NetworkManager

systemctl is-active NetworkManager

systemctl is-enabled NetworkManager

#### Practical findings

1. My Linux Mint system displayed 30 loaded service units in the running-services listing.

2. NetworkManager was active and running.

3. NetworkManager was enabled to start automatically during boot.

4. Its main process ID was 756.

5. Its reported memory usage was approximately 3.4 MB.

The service-control commands were also studied using cron as an example.

### 8. Cybersecurity Relevance

Understanding Linux services is important in cybersecurity for several reasons.

**System monitoring:** Administrators inspect running services to understand what is operating on a computer.

**Attack surface management:** Unnecessary services can expose additional entry points that attackers may attempt to exploit.

**Persistence:** Attackers may attempt to configure malicious services to start automatically when a computer boots.

**Incident investigation:** Unexpected services or changes to service configurations may indicate suspicious activity.

**Availability:** Stopping essential services can interrupt network connectivity, logging, scheduled tasks or other system functions.

A security-conscious administrator should understand which services are necessary, monitor their status and avoid running unnecessary services.

### 9. Key Takeaways

systemctl list-units --type=service --state=running : Lists running services

systemctl status service_name : Displays service information

systemctl is-active service_name : Checks whether a service is active

systemctl is-enabled service_name : Checks whether it is enabled at boot

sudo systemctl start service_name : Starts a service

sudo systemctl stop service_name : Stops a service

sudo systemctl restart service_name : Restarts a service

sudo systemctl reload service_name : Reloads service configuration, if supported

sudo systemctl enable service_name : Enables automatic startup

sudo systemctl disable service_name : Disables automatic startup

### Conclusion

Linux services operate in the background to provide important system functions. Learning to inspect and manage them helps develop an understanding of Linux system administration, security monitoring and attack surface management.

This lesson introduced systemd, systemctl, service status, startup configuration and basic service-control operations.

**Learning environment:** Linux Mint




















































































  






























