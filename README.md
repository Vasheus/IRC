# *This project has been created as part of the 42 curriculum.*

# IRC Server

## Description

This repository contains an implementation of an **IRC (Internet Relay Chat) server** in C++ 98, developed as part of the 42 curriculum.

The project simulates a real-time network communication system where multiple clients connect to a server, join channels, and exchange messages. It explores how networked applications manage concurrent users, real-time messaging, and event-driven I/O.

---

## Topics Covered

- Network programming (TCP/IP communication)  
- Socket-based server architecture  
- Event-driven programming  
- Non-blocking I/O  
- Multiplexing system calls (poll/select/epoll concepts)  
- Client-server architecture  
- Concurrent connection handling  
- Data buffering and partial message handling  
- Channel-based messaging systems  
- User authentication and session management  

---

## Concept Overview

This project is based on the design of a simplified **IRC (Internet Relay Chat) server**, a protocol used for real-time text communication over networks.

The server must handle multiple clients simultaneously, each acting independently while communicating through a shared infrastructure.

Key ideas behind the system:

- The server listens on a TCP port and accepts multiple client connections  
- Each client is managed without forking, using non-blocking I/O  
- A single multiplexing mechanism (such as `poll`) handles all communication events  
- Messages may arrive in fragments and must be correctly reassembled  
- Clients interact through commands similar to real IRC protocols  

---

### Core Communication Model

The system follows a **client-server event-driven architecture**:

- Clients send raw data over TCP streams  
- The server buffers incoming data until a full command is reconstructed  
- Commands are parsed and executed (JOIN, PRIVMSG, etc.)  
- Responses are broadcast to relevant clients (channels or private messages)  

This introduces the concept of **stream-based communication handling**, where message boundaries are not guaranteed by the transport layer.

---

### Concurrency Model

Unlike threaded systems, this project uses **non-blocking I/O with multiplexing**, meaning:

- All clients are handled within a single process  
- The server continuously monitors file descriptors  
- Read/write operations are only performed when ready  
- This avoids blocking and allows scalable multi-client handling  

This demonstrates a fundamental pattern in high-performance network servers.

---

### IRC Features (Conceptual)

The server replicates a simplified IRC behavior, including:

- Client authentication (password-based connection)  
- Nickname and username assignment  
- Channel creation and joining  
- Message broadcasting inside channels  
- Private messaging between clients  
- Role-based permissions (operators vs users)  

Channel operators can manage rooms through:

- KICK (remove users)  
- INVITE (grant access)  
- TOPIC (set channel topic)  
- MODE (configure channel rules such as invite-only, keys, limits, operator status)  

---

### Key Technical Challenges

This project explores several low-level networking problems:

- Handling partial TCP reads (message fragmentation)  
- Avoiding blocking system calls  
- Managing multiple simultaneous connections  
- Synchronizing shared state across clients  
- Designing a scalable event loop  
- Ensuring stable communication under unpredictable network conditions  

---

## Key Concept Summary

At its core, this project demonstrates how to build a **real-time multi-client network server** using low-level system calls.

It focuses on understanding:

- How operating systems manage sockets  
- How servers multiplex thousands of connections  
- How real-world messaging systems like IRC operate internally  
- How to design robust, non-blocking event-driven architectures  