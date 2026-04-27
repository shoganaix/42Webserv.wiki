## What are Sockets & Epoll?
Sockets are the interface that allow communication between client and server over the network.

- Server creates a socket → binds → listens → accepts connections
- Each client connection is also a socket

### Problem
**Handling multiple clients with blocking I/O is inefficient.**

### Solution → epoll
**'epoll' is a Linux mechanism for efficient I/O multiplexing**

It allows the server to:

* Monitor many file descriptors (sockets, pipes, CGI)
* React only when something happens (event-driven)
* Avoid blocking calls

### Flow
* 🔹 Create server socket
* 🔹 Set non-blocking mode
* 🔹 Register socket in epoll
* 🔹 epoll_wait() for events
* 🔹 Handle:
  * New connections
  * Incoming requests
  * Ready-to-write responses
  * CGI pipes

### Advantages
High performance with many clients
Single-threaded event loop
Scalable and efficient