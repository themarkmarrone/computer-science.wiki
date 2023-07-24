# UDP (User Datagram Protocol)

UDP (User Datagram Protocol) is a connectionless transport protocol within the TCP/IP suite. It is an alternative to TCP (Transmission Control Protocol) and provides a simpler, low-overhead, and less reliable communication mechanism

Here are some key characteristics of UDP:

- **_Connectionless_**: UDP is a connectionless protocol, which means that it does not establish a dedicated connection between the sender and receiver before transmitting data. Each UDP datagram is treated as an independent unit and can be sent and received without any prior setup.

- **_Unreliable_**: UDP does not guarantee reliable delivery of data. It does not employ mechanisms for error detection, retransmission of lost packets, or flow control. Once a UDP datagram is sent, it is up to the application to handle any potential errors or data loss.

- **_Low Overhead_**: UDP has a lower overhead compared to TCP. It does not include the features for reliable transmission, acknowledgment, and congestion control that are present in TCP. This makes UDP more lightweight and suitable for scenarios where low latency and minimal processing overhead are important.

- **_Packet-oriented_**: UDP uses datagrams as the basic unit of data transmission. Each datagram is an independent entity with its own header containing source and destination port numbers. It allows applications to send and receive discrete packets of data without the need for maintaining a continuous stream of data.

- **_Broadcast and Multicast Support_**: UDP supports both broadcast and multicast communication. Broadcast allows a UDP datagram to be sent to all devices on a network, while multicast enables data to be sent to a specific group of devices interested in receiving the data.

- **_Suitable for Real-Time Applications_**: The lightweight and low-latency nature of UDP make it suitable for real-time applications where timely delivery of data is more critical than guaranteed reliability. Examples include video streaming, online gaming, VoIP (Voice over IP), and IoT (Internet of Things) applications.

Despite its lack of reliability, UDP is widely used in various scenarios where low overhead and speed are more important than error-free data transmission. It is often used for applications that can tolerate some data loss or where reliability is handled at the application level. Developers have more control and flexibility with UDP, allowing them to optimize data transmission based on the specific requirements of their applications.

| Property | TCP | UPD |
|---|---|---|
| Connection | Transmission Control Protocol is a connection-oriented protocol. | User Datagram Protocol is a connectionless protocol. |                                                        |                                                                                                                          | Function | As a message makes its way across the internet from one computer to another. This is connection based. | UDP is also a protocol used in message transport or transfer. This is not connection-based which means that one program can send a load of packets to another and that would be the end of the relationship. |
| Usage | TCP is suited for applications that require high reliability, and transmission time is relatively less critical. | UDP is suitable for applications that need a fast, efficient transmission, such as games. UDP's stateless nature is also useful for servers that answer small queries from huge numbers of clients. |
| Use by other protocols | HTTP, HTTPS, FTP, SMTP, Telnet | DNS, DHCP, TFTP, SNMP, RIP, VOIP. |
| Ordering of data packets | TCP rearranges data packets in the order specified. | UDP has no inherent order as all packets are independent of each other. If ordering is required, it has to be managed by the application layer. |
| Speed of transfer | The speed for TCP is slower than UDP. | UDP is faster because error recovery is not attempted. It is a "best-effort" protocol. |
| Reliability | There is absolute guarantee that the data transferred remains intact and arrives in the same order in which it was sent. | There is no guarantee that the messages or packets sent would reach at all. |
| Header | TCP header size is 20 bytes | UDP Header size is 8 bytes. |
| Common Header Fields | Source port, Destination port, CheckSum | Source port, Destination port, CheckSum |
| Streaming of data | Data is read as a byte stream, no distinguishing indications are transmitted to signal message (segment) boundaries. | Packets are sent individually and are checked for integrity only if they arrive. Packets have definite boundaries which are honored upon receipt, meaning a read operation at the receiver socket will yield an entire message as it was originally sent. |
| Weight | TCP is heavy-weight. TCP requires three packets to set up a socket connection before any user data can be sent. TCP handles reliability and congestion control. | UDP is lightweight. There is no ordering of messages, no tracking connections, etc. It is a small transport layer designed on top of IP. |
| Data Flow Control | TCP does Flow Control. TCP requires three packets to set up a socket connection before any user data can be sent. TCP handles reliability and congestion control. | UDP does not have an option for flow control |
| Error Checking | TCP does error checking and error recovery. Erroneous packets are retransmitted from the source to the destination. | UDP does error checking but simply discards erroneous packets. Error recovery is not attempted. |
| Header Fields | 1. Sequence Number, 2. AcK number, 3. Data offset 4. Reserved, 5. Control bit, 6. Window, 7. Urgent Pointer 8. Options, 9. Padding, 10. CheckSum, 11. Source port, 12. Destination port | 1. Length, 2. Source port, 3. Destination port, 4. CheckSum |
| Acknowledgement | Acknowledgement segments | No Acknowledgment |
| Handshake | SYN, SYN-ACK, ACK | No handshake (connectionless protocol) |

## Differences in Data Transfer Features
TCP ensures a reliable and ordered delivery of a stream of bytes from user to server or vice versa. UDP is not dedicated to end to end connections and communication does not check readiness of receiver.

- Reliability
TCP is more reliable since it manages message acknowledgment and retransmissions in case of lost parts. Thus there is absolutely no missing data. UDP does not ensure that communication has reached receiver since concepts of acknowledgment, time out and retransmission are not present.

- Ordering
TCP transmissions are sent in a sequence and they are received in the same sequence. In the event of data segments arriving in wrong order, TCP reorders and delivers application. In the case of UDP, sent message sequence may not be maintained when it reaches receiving application. There is absolutely no way of predicting the order in which message will be received.

- Connection
TCP is a heavy weight connection requiring three packets for a socket connection and handles congestion control and reliability. UDP is a lightweight transport layer designed atop an IP. There are no tracking connections or ordering of messages.

- Method of transfer
TCP reads data as a byte stream and message is transmitted to segment boundaries. UDP messages are packets which are sent individually and on arrival are checked for their integrity. Packets have defined boundaries while data stream has none.

- Error Detection
UDP works on a "best-effort" basis. The protocol supports error detection via checksum but when an error is detected, the packet is discarded. Retransmission of the packet for recovery from that error is not attempted. This is because UDP is usually for time-sensitive applications like gaming or voice transmission. Recovery from the error would be pointless because by the time the retransmitted packet is received, it won't be of any use.

TCP uses both error detection and error recovery. Errors are detected via checksum and if a packet is erroneous, it is not acknowledged by the receiver, which triggers a retransmission by the sender. This operating mechanism is called Positive Acknowledgement with Retransmission (PAR).


