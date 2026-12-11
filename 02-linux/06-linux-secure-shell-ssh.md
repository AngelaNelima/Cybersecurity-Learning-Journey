## Secure Shell (SSH) and Secure File Transfer (SCP)

### 1. Introduction to SSH

Secure Shell (SSH) is a network protocol that allows users to securely access and manage another computer over a network.

It encrypts communication between the client and the remote computer, helping protect login credentials and transmitted data.

### Why SSH matters in cybersecurity

- Enables secure remote administration.

- Provides encrypted communication.

- Supports secure authentication using passwords or SSH keys.

- Allows administrators to manage remote servers.

- Provides the foundation for secure file transfers using SCP.

### 2. Checking the SSH client version

Command : ssh -V

Purpose: 

Displays the installed SSH client version.

My terminal output confirmed that OpenSSH was installed.

### 3.  Installing the OpenSSH server

Initially, running:

systemctl status ssh

returned: Unit ssh.service could not be found

This indicated that the SSH server service was not available on the system.

I installed the OpenSSH server using:

sudo apt install openssh-server

This installed the server components needed to accept incoming SSH connections.

### 4. Checking SSH service status

Command: systemctl status ssh

After installation, the output showed:

- SSH service was loaded.

- The service was initially inactive.

- It was disabled, meaning it was not configured to start automatically in the usual way.

- It was triggered by ssh.socket.

I then checked the socket:

systemctl status ssh.socket

The output showed that the socket was active and listening.

#### Understanding the difference:

- ssh.service runs the SSH server process.

- ssh.socket listens for incoming SSH connections and can activate the service when a connection arrives.

### 5. Checking whether SSH is listening on port 22

Command: sudo ss -tlnp | grep ':22'

Purpose:

- ss displays socket information.

- -t displays TCP connections.

- -l displays listening sockets.

- -n displays numerical addresses and port numbers.

- -p displays associated processes.

- grep ':22' filters the results to show entries involving port 22.

My output showed that SSH-related listening sockets were available on port 22 for IPv4 and IPv6.

Port 22 is the default SSH port.

### 6. Testing a local SSH connection

Command: ssh angie@localhost

Explanation:
- ssh starts an SSH connection.

- angie is the account being accessed.

- localhost refers to the same computer.

During the first connection, SSH asked me to verify the host's authenticity.

After accepting the host key and providing the account password, I successfully logged in.

I verified the session using: whoami

Output: angie

I also used: hostname

This displayed the computer's hostname.

To close the SSH session: exit

### 7. Generating an SSH key pair

SSH supports key-based authentication, which uses a pair of cryptographic keys.

- **Private key:** Kept secret on the user's computer.

-  **Public key:** Can be shared with the remote computer.

Command: ssh-keygen -t ed25519

Purpose: enerates an Ed25519 SSH public/private key pair.

The keys were saved in:

/home/angie/.ssh/id_ed25519

/home/angie/.ssh/id_ed25519.pub

The private key is id_ed25519.

The public key is id_ed25519.pub.

**Note:** -  Never upload or share your private SSH key. Only the public key should be copied to a remote system.

          - Ed25519 is a modern, high-security public-key cryptographic algorithm used to create digital signatures and SSH keys

          
          







































