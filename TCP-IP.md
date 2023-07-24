# Transfer Control Protocol/Internet Protocol (TCP/IP)

The transmission control protocol (TCP) is the internet standard ensuring the successful exchange of data packets between devices over a network. TCP is the underlying communication protocol for a wide variety of applications, including web servers and websites, email applications, FTP and peer-to-peer apps.

TCP operates with the [internet protocol (IP)](#internet-protocol) to specify how data is exchanged online. IP is responsible for sending each packet to its destination, while TCP guarantees that bytes are transmitted in the order in which they were sent with no errors or omissions. Together, the two protocols are referred to as TCP/IP.

The four layers of the TCP/IP model are as follows:

- ***Network Interface Layer*** (also known as the Link Layer): This layer deals with the physical connection between the network devices and the transmission of data over the physical media, such as Ethernet or Wi-Fi. It handles functions like framing, error detection, and media access control. Examples of protocols at this layer include Ethernet, Wi-Fi, and PPP (Point-to-Point Protocol). OSI layers 1, 2 are combined into one Network Access Layer in TCP/IP – however TCP/IP does not take responsibility for sequencing and acknowledgement functions, leaving these to the underlying transport layer.

- ***Internet Layer***: The Internet Layer is responsible for routing packets across different networks. It uses IP (Internet Protocol) to provide logical addressing and forwarding of packets. It also handles fragmentation and reassembly of packets when necessary. The primary protocol at this layer is IP, which enables the identification and addressing of devices on the network.

- ***Transport Layer***: The Transport Layer provides end-to-end communication between hosts. It ensures reliable and ordered delivery of data by segmenting, reassembling, and managing data flow. The most commonly used protocols at this layer are TCP (Transmission Control Protocol) and [UDP (User Datagram Protocol)](https://github.com/themarkmarrone/computer-science/wiki/TCP-vs-UDP). TCP provides reliable, connection-oriented communication, while UDP provides connectionless, unreliable communication.

- ***Application Layer***: The Application Layer is the topmost layer of the TCP/IP model. It includes protocols and services that directly interact with user applications. Examples of protocols at this layer include [HTTP (Hypertext Transfer Protocol)](https://github.com/themarkmarrone/computer-science/wiki/HTTP) for web browsing, [FTP (File Transfer Protocol)](https://github.com/themarkmarrone/computer-science/wiki/FTP) for file transfer, [SMTP (Simple Mail Transfer Protocol)](https://github.com/themarkmarrone/computer-science/wiki/SMTP) for email, DNS (Domain Name System) for domain name resolution, and many others.

The TCP/IP model is widely used in modern computer networks, including the Internet. It provides a scalable and flexible framework for communication and data transmission. The protocols and concepts defined in the TCP/IP model are the foundation for internet-based services and applications that we use every day.

## [OSI](https://github.com/themarkmarrone/computer-science/wiki/OSI-Model) vs TCP/IP:

- OSI layers 5, 6, 7 are combined into one Application Layer in TCP/IP
- OSI layers 1, 2 are combined into one Network Access Layer in TCP/IP – however TCP/IP does not take responsibility for sequencing and acknowledgement functions, leaving these to the underlying transport layer.

- TCP/IP is a functional model designed to solve specific communication problems, and which is based on specific, standard protocols. OSI is a generic, protocol-independent model intended to describe all forms of network communication.

- In TCP/IP, most applications use all the layers, while in OSI simple applications do not use all seven layers. Only layers 1, 2 and 3 are mandatory to enable any data communication.

## Establishing a TCP connection: the three-way handshake

Establishing a TCP connection requires that both the client and server participate in what is known as a three-way handshake.

The process can be broken down as follows:

1. A client sends the server a SYN packet—a connection request from its source port to a server’s destination port.
2. The server responds with a SYN/ACK packet, acknowledging the receipt of the connection request.
3. The client receives the SYN/ACK packet and responds with an ACK packet of its own.

After the connection is established, TCP works by breaking down transmitted data into segments, each of which is packaged into a datagram and sent to its destination.

## Internet Protocol

IP implements packet-switched networking. It has a concept of hosts, which are machines. The IP protocol specifies how datagrams (packets) are sent between these hosts.

A packet is a chunk of binary data that has a source host and a destination host. An IP network will then simply transmit the packet from the source to the destination. One important aspect of IP is that packets are delivered using the best effort. A packet may be lost along the way and never reach the destination. Or it may get duplicated and arrive multiple times at the destination.

Each host in an IP network has an address -- the so-called IP address. Each packet contains the source and destination hosts' addresses. The IP is responsible for routing datagrams -- as the IP packet travels through the network, each node (host) that it travels through looks at the destination address in the packet to figure out in which direction the packet should be forwarded.

Today, most packages are still IPv4 (Internet Protocol version 4), where each IPv4 address is 32 bits long. They're most often written in dotted-decimal notation, like so: 198.51.100.42

The newer IPv6 standard is slowly gaining traction. It has a larger address space: its addresses are 128 bits long. This allows for easier routing as the packets travel through the network. And since there are more available addresses, tricks such as network address translation are no longer necessary. IPv6 addresses are represented in the hexadecimal system and divided into eight groups separated by colons, e.g., 2001:0db8:85a3:0042:1000:8a2e:0370:7334

### Structure

An IP packet consists of a header and a payload.

The header is 20 bytes long (without options, which are rarely used).

The IPv6 header has a fixed length of 40 bytes. It's a lot simpler than IPv4 - a few lessons were learned in the years that have passed since IPv4.

### Fragmentation

In IPv4, packets (datagrams) can get fragmented. The underlying transport layer will have an upper limit to the length of a packet it can support. In IPv4, a router may fragment a packet if it gets routed onto an underlying data link for which the packet would otherwise be too big. These packets will then get reassembled at the destination host. The sender can decide to disallow routers to fragment packets, in which case they'll send a Packet Too Big ICMP back to the sender.

In IPv6, a router will always drop the packet and send back a Packet Too Big ICMP6 message to the sender. The endpoints use this to make a path MTU discovery to figure out what the optimal so-called maximum transfer unit (MTU) along the path between the two hosts is. Only when the upper layer has a minimum payload size that is too big for this MTU will IPv6 use fragmentation. With TCP over IPv6, this is not the case.