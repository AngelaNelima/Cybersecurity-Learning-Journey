
# TCP/IP Model

## 1. Introduction

TCP/IP stands for Transmission Control Protocol/Internet Protocol. It is a suite of communication protocols that enables devices to communicate and exchange data across interconnected networks, including the internet.

The TCP/IP model describes how data is prepared, transmitted, routed, and received between devices.

It consists of four layers:

1. Application Layer
2. Transport Layer
3. Internet Layer
4. Network Access Layer

## 2. The Four Layers of the TCP/IP Model

### 2.1 Application Layer

The Application Layer provides network services that applications use to communicate.

This is where users interact with network services

Examples of protocols:

- HTTP – Transfers web pages and other web resources.
- HTTPS – Secures HTTP communication using encryption.
- DNS – Translates domain names into IP addresses.
- DHCP – Automatically assigns IP configuration to devices.
- SSH – Enables secure remote access to systems.

Example:
When a user visits a website, the browser uses HTTP or HTTPS to request information from the web server.

### 2.2 Transport Layer

The Transport Layer manages communication between applications running on different devices.

Ensures reliable data delivery between devices

Its two main protocols are:

**TCP (Transmission Control Protocol)**

- Connection-oriented.
- Provides reliable data delivery.
- Uses acknowledgements and retransmissions.
- Ensures data arrives in the correct order.

**UDP (User Datagram Protocol)**

- Connectionless.
- Does not guarantee delivery or ordering.
- Has lower communication overhead.
- Commonly used in real-time applications such as voice and video communication.

### 2.3 Internet Layer

The Internet Layer handles logical addressing and routing packets between networks.

Determines the best path through the network.

Examples of protocols:

- IP – Provides logical addressing and packet delivery.
- ICMP – Used for network diagnostics and error reporting.

Example:
When a computer sends data to a server on another network, IP addressing helps identify the destination, while routers forward packets towards that destination.

### 2.4 Network Access Layer

The Network Access Layer handles communication over the local network and the physical transmission of data.

Comtrols the hardware devices and media that makes up the network.

Examples include:

- Ethernet
- Wi-Fi

It handles framing and the transmission of data over the network medium.

Example:
A laptop connected to Wi-Fi uses the Network Access Layer to transmit data to the local network.

## 3. Encapsulation and De-encapsulation

### Encapsulation

Encapsulation happens when data moves down the TCP/IP layers before transmission.

Each layer adds information required for communication.

The general process is:

1. Application Layer – Data is created.
2. Transport Layer – Data is organised into TCP segments or UDP datagrams.
3. Internet Layer – IP addressing information is added, forming packets.
4. Network Access Layer – Frames are created for transmission over the local network.

### De-encapsulation

De-encapsulation happens when the receiving device processes incoming data.

Each layer examines and removes the relevant information before passing the remaining data to the next layer.

The process moves from the Network Access Layer up to the Application Layer.

## 4. Practical Example: Visiting a Website

When a user enters `https://example.com` into a browser:

1. **Application Layer:** The browser uses HTTPS to request the website. DNS may be used to resolve the domain name into an IP address.
2. **Transport Layer:** TCP establishes a connection where applicable and manages reliable delivery.
3. **Internet Layer:** IP addresses identify the source and destination, and packets are routed across networks.
4. **Network Access Layer:** Data is transmitted over the local connection, such as Wi-Fi or Ethernet.

The receiving server processes the incoming data through de-encapsulation and responds to the request.

The response travels back to the user's device, where the browser processes and displays the website.

## 5. Cybersecurity Relevance

Understanding TCP/IP is important in cybersecurity because network communication is a major part of system security.

Some applications include:

- **Packet Analysis:** Inspecting network traffic to understand communication patterns.
- **Network Monitoring:** Identifying unusual or suspicious traffic.
- **Port Scanning:** Identifying exposed network services.
- **Firewall Configuration:** Controlling incoming and outgoing network traffic.
- **Intrusion Detection:** Identifying potentially malicious network activity.
- **Traffic Analysis:** Understanding how devices communicate across networks.

## 6. Key Takeaways

- TCP/IP enables communication between devices across networks.
- The model consists of four layers.
- TCP provides reliable, connection-oriented communication, while UDP is connectionless.
- IP handles logical addressing and routing.
- Encapsulation prepares data for transmission.
- De-encapsulation processes received data.
- Understanding TCP/IP provides a foundation for network security and troubleshooting.


- TLS

