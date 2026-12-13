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

Purpose: generates an Ed25519 SSH public/private key pair.

The keys were saved in:

/home/angie/.ssh/id_ed25519

/home/angie/.ssh/id_ed25519.pub

The private key is id_ed25519.

The public key is id_ed25519.pub.

**Note:** 

- Never upload or share your private SSH key. Only the public key should be copied to a remote system.

- Ed25519 is a modern, high-security public-key cryptographic algorithm used to create digital signatures and SSH keys

### 8. Configuring key-based authentication

Command: ssh-copy-id angie@localhost

Purpose: Copies the public SSH key to the destination account's authorized keys file.

The command reported: Number of key(s) added: 1

This confirmed that one public key was installed.

I then tested the connection again: ssh angie@localhost

The connection succeeded without requiring the account password, demonstrating that key-based authentication was working.

To leave the session: exit

### 9.  Introduction to SCP

Secure Copy Protocol (SCP) allows users to transfer files between computers securely using SSH.

It is useful for moving files to and from remote servers.

#### Creating a practice directory

mkdir -p ~/scp-practice

This creates a directory called scp-practice in the home directory.

#### Creating a test file

echo "This is my first SCP file transfer"> ~scp-practice/test-file.txt

This creates a text file containing a sample message.

#### Checking the file

ls -l ~/scp-practice/

This displays the file and its details.

### 10. Transferring a file using SCP

Command: scp ~/scp-practice/test-file.txt angie@localhost:~/scp-practice/

Explanation:

- scp initiates a secure file transfer.

- The first path identifies the source file.

- angie identifies the destination account.

- localhost identifies the destination computer.

- The final path identifies the destination directory.

The transfer completed successfully.

I verified the destination using: ls -l ~/scp-practice/

he file was present in the destination directory.

**Note:** This was a local practice exercise because both the source and destination were on the same computer. The same command structure can be used to transfer files between different computers.

### 11. Practical cybersecurity applications

SSH and SCP are important in cybersecurity because they support:

- Secure remote server administration.

- Encrypted communication between computers.

- Key-based authentication.

- Secure movement of files and logs.

- Remote troubleshooting and system maintenance.

SSH keys must be protected carefully. Exposed private keys can allow unauthorized access to systems where the corresponding public key is trusted.

### 12. Commands Covered

ssh -V : Checks SSH client version

sudo apt install openssh-server : Installs SSH server

systemctl status ssh : Checks SSH services

systemctl status ssh.socket : Checks SSH socket

sudo ss -tlnp | grep ':22' : Checks listeners on port 22

ssh angie@localhost : Connects to a local SSH server

whoami : I dentifies the current user

hostname : Displays computer host name

ssh-keygen -t ed25519 : Generates an SSH key pair

ssh-copy-id angie@localhost : Installs the public key

exit : Closes an SSH session

scp : Transfers files securely

ls -l : List files and their details

### 13. Learning outcome

I installed and explored the OpenSSH server, examined its service and socket status, tested a local SSH connection, generated an Ed25519 key pair, configured key-based authentication, and successfully transferred a file using SCP.

These exercises introduced me to secure remote access and file transfer, which are foundational skills for Linux administration and cybersecurity.
















































