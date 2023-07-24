# OSI (Open Systems Interconnection model)

The OSI (Open Systems Interconnection) model describes seven layers that computer systems use to communicate over a network. It was the first standard model for network communications, adopted by all major computer and telecommunication companies in the early 1980s

The modern Internet is not based on OSI, but on the simpler TCP/IP model. However, the OSI 7-layer model is still widely used, as it helps visualize and communicate how networks operate, and helps isolate and troubleshoot networking problems.

## Layers

1. **Physical**: 
The physical layer is the lowest layer of the OSI model. It deals with the **transmission and reception of raw bit streams over physical media**, such as cables or wireless signals. It defines electrical, mechanical, and procedural specifications for transmitting data (the connector, the electrical cable or wireless technology connecting the devices).The physical layer is responsible for the physical cable or wireless connection between network nodes.

2. **Data Link**: 
The data link layer establishes and terminates a connection between two physically-connected nodes on a network. It breaks up packets into **frames** and sends them from source to destination. This layer is composed of two parts—Logical Link Control (LLC), which identifies network protocols, performs error checking and synchronizes frames, and Media Access Control (MAC) which uses MAC addresses to connect devices and define permissions to transmit and receive data.

3. **Network**: 
The network layer is responsible for the routing and forwarding of data **packets** across different networks. It establishes logical connections between source and destination systems and determines the best path for data transmission. It also handles addressing, packet fragmentation, and congestion control. The network layer has two main functions. One is breaking up segments into network packets, and reassembling the packets on the receiving end. The other is routing packets by discovering the best path across a physical network. The network layer uses network addresses (typically Internet Protocol addresses) to route packets to a destination node.

4. **Transport**: 
The transport layer ensures reliable and error-free delivery of data between end systems. It provides mechanisms for segmenting and reassembling data, end-to-end error recovery, flow control, and congestion control. It establishes logical connections between applications running on different hosts.

5. **Session**: 
The session layer manages the communication sessions between applications. It establishes, maintains, and terminates connections between applications, allowing them to exchange data. It also provides services such as synchronization, checkpointing, and recovery.

6. **Presentation**: 
The presentation layer handles the syntax and semantics of the data exchanged between applications. It translates, encrypts, and compresses data to ensure that it is in a format understood by the receiving application. It deals with data compression, encryption, and data format conversion. The presentation layer prepares data for the application layer

7. **Application**: 
The application layer is the topmost layer of the OSI model. It provides a platform for user applications to access network services. It includes protocols for specific applications such as [HTTP (Hypertext Transfer Protocol)](https://github.com/themarkmarrone/computer-science/wiki/HTTP) for web browsing, [FTP (File Transfer Protocol)](https://github.com/themarkmarrone/computer-science/wiki/FTP) for file transfer, [SMTP (Simple Mail Transfer Protocol)](https://github.com/themarkmarrone/computer-science/wiki/SMTP) for email, Domain Name System (DNS) and many others.

## Advantages of OSI Model

The OSI model helps users and operators of computer networks:

- Determine the required hardware and software to build their network.
- Understand and communicate the process followed by components communicating across a network. 
- Perform troubleshooting, by identifying which network layer is causing an issue and focusing efforts on that layer.

The OSI model helps network device manufacturers and networking software vendors:

- Create devices and software that can communicate with products from any other vendor, allowing open interoperability
- Define which parts of the network their products should work with.
- Communicate to users at which network layers their product operates – for example, only at the application layer, or across the stack.

## OSI vs [TCP/IP](https://github.com/themarkmarrone/computer-science/wiki/TCP-IP):

- OSI layers 5, 6, 7 are combined into one Application Layer in TCP/IP
- OSI layers 1, 2 are combined into one Network Access Layer in TCP/IP – however TCP/IP does not take responsibility for sequencing and acknowledgement functions, leaving these to the underlying transport layer.

- TCP/IP is a functional model designed to solve specific communication problems, and which is based on specific, standard protocols. OSI is a generic, protocol-independent model intended to describe all forms of network communication.

- In TCP/IP, most applications use all the layers, while in OSI simple applications do not use all seven layers. Only layers 1, 2 and 3 are mandatory to enable any data communication.

## _Links_

- [OSI Model](https://www.imperva.com/learn/application-security/osi-model/)