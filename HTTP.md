# Hyper Text Transfer Protocol (HTTP)

- [Hyper Text Transfer Protocol (HTTP)](#hyper-text-transfer-protocol-http)
  - [Components of HTTP-based systems](#components-of-http-based-systems)
  - [What can be controlled by HTTP?](#what-can-be-controlled-by-http)
  - [HTTP flow](#http-flow)
  - [HTTP Request](#http-request)
  - [HTTP Response](#http-response)
- [HTTP Versions](#http-versions)
  - [HTTP 0.9](#http-09)
  - [HTTP/1.0](#http10)
  - [HTTP/1.1](#http11)
  - [HTTP/2](#http2)
  - [HTTP/3](#http3)
- [HTTPS](#https)
  - [HTTPS vs HTTP](#https-vs-http)

It is an application-layer protocol used for communication between web browsers and web servers. HTTP defines the rules and conventions for formatting and transmitting data over the internet, enabling the retrieval of resources such as HTML documents, images, videos, and other web content.

Designed in the early 1990s, HTTP is an extensible protocol which has evolved over time. It is an application layer protocol that is sent over TCP, or over a TLS-encrypted TCP connection, though any reliable transport protocol could theoretically be used. Due to its extensibility, it is used to not only fetch hypertext documents, but also images and videos or to post content to servers, like with HTML form results. HTTP can also be used to fetch parts of documents to update Web pages on demand.

## Components of HTTP-based systems

HTTP is a client-server protocol: requests are sent by one entity, the user-agent (or a proxy on behalf of it). Most of the time the user-agent is a Web browser, but it can be anything, for example, a robot that crawls the Web to populate and maintain a search engine index.

Each individual request is sent to a server, which handles it and provides an answer called the response. Between the client and the server there are numerous entities, collectively called proxies, which perform different operations and act as gateways or caches, for example.

In reality, there are more computers between a browser and the server handling the request: there are routers, modems, and more. Thanks to the layered design of the Web, these are hidden in the network and transport layers. HTTP is on top, at the application layer. Although important for diagnosing network problems, the underlying layers are mostly irrelevant to the description of HTTP.

## What can be controlled by HTTP?

- ***Caching***
How documents are cached can be controlled by HTTP. The server can instruct proxies and clients about what to cache and for how long. The client can instruct intermediate cache proxies to ignore the stored document.

- ***Relaxing the origin constraint***
To prevent snooping and other privacy invasions, Web browsers enforce strict separation between Web sites. Only pages from the same origin can access all the information of a Web page. Though such constraint is a burden to the server, HTTP headers can relax this strict separation on the server-side, allowing a document to become a patchwork of information sourced from different domains; there could even be security-related reasons to do so.

- ***Authentication***
Some pages may be protected so that only specific users can access them. Basic authentication may be provided by HTTP, either using the WWW-Authenticate and similar headers, or by setting a specific session using HTTP cookies.

- ***Proxy and tunneling***
Servers or clients are often located on intranets and hide their true IP addresses from other computers. HTTP requests then go through proxies to cross this network barrier. Not all proxies are HTTP proxies. The SOCKS protocol, for example, operates at a lower level. Other protocols, like FTP, can be handled by these proxies.

- ***Sessions***
Using HTTP cookies allows you to link requests with the state of the server. This creates sessions, despite basic HTTP being a stateless protocol. This is useful not only for e-commerce shopping baskets but also for any site allowing user configuration of the output.

## HTTP flow

When a client wants to communicate with a server, either the final server or an intermediate proxy, it performs the following steps:

1. Open a TCP connection: The TCP connection is used to send a request, or several, and receive an answer. The client may open a new connection, reuse an existing connection, or open several TCP connections to the servers.
2. Send an HTTP message: HTTP messages (before HTTP/2) are human-readable. With HTTP/2, these simple messages are encapsulated in frames, making them impossible to read directly, but the principle remains the same.
3. Read the response sent by the server
4. Close or reuse the connection for further requests.
If HTTP pipelining is activated, several requests can be sent without waiting for the first response to be fully received. HTTP pipelining has proven difficult to implement in existing networks, where old pieces of software coexist with modern versions. HTTP pipelining has been superseded in HTTP/2 with more robust multiplexing requests within a frame.


## HTTP Request
![http_request](https://github.com/themarkmarrone/computer-science/assets/18613713/8ccf146b-3ad8-4660-bce2-7fe2d31361ce)


Consists of the following:

- An HTTP ***method***, usually a verb like GET, POST or a noun like OPTIONS or HEAD that defines the operation the client wants to perform. Typically, a client wants to fetch a resource (using GET) or post the value of an HTML form (using POST), though more operations may be needed in other cases.
- The ***path*** of the resource to fetch; the URL of the resource stripped from elements that are obvious from the context, for example, without the protocol (HTTP://), the domain (here, developer.mozilla.org), or the TCP port (here, 80).
- The ***version of the HTTP protocol***.
- Optional ***headers*** that convey additional information for the servers. Or a body, for some methods like POST, similar to those in responses, which contain the resource sent.

## HTTP Response
![http_response](https://github.com/themarkmarrone/computer-science/assets/18613713/2a75b367-840e-49b9-848f-439d0f9101fe)


Consists of the following:
- The ***version*** of the HTTP protocol they follow.
- A ***status code***, indicating if the request was successful, or not, and why.
- A ***status message***, a non-authoritative short description of the status code.
- HTTP ***headers***, like those for requests.
- Optionally, a ***body*** containing the fetched resource.

# HTTP Versions

## HTTP 0.9
1991

- Client-server, request-response protocol.
- ASCII protocol, running over a TCP/IP link.
- Designed to transfer hypertext documents (HTML).
- The connection between server and client is closed after every request.

## HTTP/1.0
1995

- Versioning information (HTTP/1.0) is now sent within each request
- HTTP headers: both request and response may consist of multiple newline-separated header fields.
- Response object is prefixed with a response status code line.
- Response object is not limited to plain HTML (thanks to the Content-Type header).
- The connection between server and client is closed after every request.

## HTTP/1.1
1997

- A connection can be reused.
- Pipelining has been added, allowing to send a second request before the answer for the first one is fully transmitted.
- An average limitation (depends on browser) is a maximum of 6 simultaneously connections per server.
- Chunked responses (split into 256 bytes) are now also supported.
- Additional cache control mechanisms have been introduced.
- Content negotiation, including language, encoding, or type, has been introduced and allows a client and a server to agree on the most adequate content to exchange.
- Thanks to the Host header, the ability to host different domains at the same IP address now allows server colocation.

## HTTP/2
2015

- It is a binary protocol rather than text.
- It is a multiplexed protocol. Parallel requests can be handled over the same connection. Frames are part of streams, and streams are identified by a number. The stream number is present in each frame as a binary field. Streams allow matching requests to responses.
- Due to multiplexing only 1 connection per server is allowed.
- It compresses headers. As these are often similar among a set of requests.
- Server push: mechanism, allowing the server to send the required resources before they are requested by the client. So by the time the browser finishes parsing HTML, the transfer of CSS or js would have already started or even completed.
  
2016

- Support of Alt-Svc allows the dissociation of the identification and the location of a given resource, allowing for a smarter CDN caching mechanism.
- The introduction of Client-Hints allows the browser, or client, to proactively communicate information about its requirements, or hardware constraints, to the server.
- The introduction of security-related prefixes in the Cookie header now helps guarantee a secure cookie has not been altered.

## HTTP/3

2022

- It is built over QUIC (Quick UDP Internet Connections). On the surface, QUIC is very similar to TCP+TLS+HTTP/2 implemented on UDP
- Dramatically reduced connection establishment time
- Improved congestion control
- Multiplexing without a head of line blocking
- Forward error correction
- Connection migration

# HTTPS 

HTTPS is an extension of the HTTP protocol built not over HTTP but with a different underlying protocol. HTTP itself is built over TCP, HTTPS - over TLS (Transport Layer Security) protocol, which in its turn built over TCP. So despite its name, we can't say TLS is a Transport layer protocol because it's a TCP that works at this layer. Rather TLS works at layer 6 - Presentation Layer. So HTTPS in messages semantics is exactly the same as HTTP and can secure a connection thanks to the usage of TLS.

## HTTPS vs HTTP
- HTTP lacks a security mechanism to encrypt the data, whereas HTTPS provides TLS Digital Certificate to secure the communication between server and client.
- HTTP operates at an Application Layer, whereas HTTPS operates at Presentation Layer.
- HTTP by default operates on port 80, whereas HTTPS by default operates on port 443.
- HTTP transfers data in plain text while HTTPS transfers data in ciphertext (encrypt text).
- HTTP is fast as compared to HTTPS because HTTPS consumes computation power to encrypt the communication channel.

## _Links_
- [HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)