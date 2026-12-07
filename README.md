# 🌐 Computer Networks Lab Using Python

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![TCP](https://img.shields.io/badge/Protocol-TCP-2563EB)
![UDP](https://img.shields.io/badge/Protocol-UDP-0891B2)
![DNS](https://img.shields.io/badge/Networking-DNS-7C3AED)
![Status](https://img.shields.io/badge/Lab%20Tests-Successful-15803D)

**Practical implementation of computer networking concepts using Python socket programming.**

## 📌 Project Overview

This repository contains Computer Networks laboratory experiments that demonstrate client-server communication, domain name resolution, and connectionless message exchange. Both experiments use Python's built-in `socket` module and were tested locally using Visual Studio Code on macOS.

The project is intended for academic learning and practical understanding of TCP, UDP, and DNS concepts. The DNS experiment is an educational request-response application over TCP, not a full implementation of the standard DNS wire protocol.

## 🎯 Objectives

- Understand client-server architecture and network communication.
- Implement TCP and UDP sockets using Python.
- Demonstrate domain name resolution and IP address retrieval.
- Understand the difference between connection-oriented and connectionless communication.
- Test network programs and document their execution results.

## 🧪 Lab Experiments

| No. | Experiment | Protocol | Port | Execution |
|---|---|---|---|---|
| 01 | DNS Client-Server Simulation | TCP | 5000 | Tested successfully |
| 02 | UDP Client-Server Communication | UDP | 5001 | Tested successfully |

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Programming language |
| `socket` module | Network socket creation and communication |
| TCP | Connection-oriented transport |
| UDP | Connectionless datagram transport |
| DNS | Domain name resolution |
| Visual Studio Code | Development environment |
| macOS | Development and testing platform |
| GitHub | Source code hosting and documentation |

## 📂 Repository Structure

```text
Computer-Networks-Lab-Python/
├── client.py          # DNS client
├── server.py          # DNS server
├── udp_client.py      # UDP client
├── udp_server.py      # UDP server
├── CLIENT-OUTPUT.png  # DNS client execution
├── SERVER-OUTPUT.png  # DNS server execution
├── UDP_CLIENT.png     # UDP client execution
├── UDP_SERVER.png     # UDP server execution
└── README.md          # Project documentation
```

## 🏗️ System Architecture

### Experiment 01 — DNS Client-Server (TCP)

```text
                  TCP | 127.0.0.1:5000

+----------------+   Domain name    +----------------+
|  Python Client | ----------------> |  Python Server |
|   client.py    | <---------------- |   server.py    |
+----------------+   IP address(es) +----------------+
        ^                              |        ^
        |                   DNS lookup |        | Results
        |                              v        |
+----------------+                  +----------------+
|      User      |                  |   System DNS   |
| Input / Output |                  |    Resolver    |
+----------------+                  +----------------+
```

1. The user enters a domain name in the client.
2. The client establishes a TCP connection and sends the domain name.
3. The server obtains the corresponding IP addresses through system name resolution.
4. The server returns the result to the client, which displays it.

### Experiment 02 — UDP Client-Server

```text
                  UDP | 127.0.0.1:5001

+----------------+   Text datagram  +----------------+
|   UDP Client   | ----------------> |   UDP Server   |
| udp_client.py  | <---------------- | udp_server.py  |
+----------------+   Reply datagram +----------------+
        ^                                    |
        |                                    v
+----------------+                  +----------------+
|      User      |                  | Display client |
| Input / Output |                  |    message     |
+----------------+                  +----------------+
```

1. The user enters a text message in the UDP client.
2. The client sends a datagram to the server without establishing a TCP-style connection.
3. The server receives and displays the message.
4. The server sends an application-level acknowledgment to the client.
5. Sending `exit` causes the server to end its receive loop and close its socket.

## ⚙️ Network Configuration

| Parameter | DNS Experiment | UDP Experiment |
|---|---|---|
| Host address | `127.0.0.1` | `127.0.0.1` |
| Port | `5000` | `5001` |
| Transport | TCP | UDP |
| Address family | `AF_INET` | `AF_INET` |
| Socket type | `SOCK_STREAM` | `SOCK_DGRAM` |
| Communication | Connection-oriented | Connectionless |

## 🚀 How to Run

### Prerequisites

- Python 3 installed on your computer.
- A terminal or an IDE such as Visual Studio Code.
- Working system name resolution for the DNS experiment.

Download the repository using **Code → Download ZIP**, extract it, and open the project folder in VS Code. The examples below use macOS/Linux commands. Keep two separate terminals open in the project folder.

### Experiment 01 — DNS Client-Server

**Terminal 1: Start the server.**

```bash
python3 server.py
```

**Terminal 2: Start the client.**

```bash
python3 client.py
```

When prompted, enter a domain name:

```text
Enter domain name: google.com
```

The client displays the IP addresses returned by the server. The exact addresses may vary depending on the DNS resolver, network, and time of the request.

Keep the server running while testing the client. To stop the server after testing, press `Ctrl+C` in its terminal.

### Experiment 02 — UDP Client-Server

**Terminal 1: Start the UDP server.**

```bash
python3 udp_server.py
```

**Terminal 2: Start the UDP client.**

```bash
python3 udp_client.py
```

Enter a message when prompted:

```text
UDP Client Started
Enter message: Hello Server
Server: Message received by server
```

To stop the server normally, enter `exit` in the client terminal.

## 📸 Execution Screenshots

### Experiment 01 — DNS Client Output

The client displays the IP addresses resolved for `google.com`.

![DNS client execution output](./CLIENT-OUTPUT.png)

### Experiment 01 — DNS Server Output

The server accepts a TCP connection, receives the domain name, and sends the response.

![DNS server execution output](./SERVER-OUTPUT.png)

### Experiment 02 — UDP Client Output

The client sends `Hello Server` and receives the server's acknowledgment.

![UDP client execution output](./UDP_CLIENT.png)

### Experiment 02 — UDP Server Output

The server receives and displays the message sent by the UDP client.

![UDP server execution output](./UDP_SERVER.png)

## 🔍 TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Data format | Byte stream | Datagrams |
| Delivery | Reliable, ordered byte stream while the connection remains functional | No delivery or ordering guarantee |
| Overhead | Generally higher | Generally lower |
| Example uses | Web traffic, file transfer | Real-time media, DNS queries |

Standard DNS can use UDP or TCP. This repository's DNS simulation uses a custom TCP application, while its separate UDP experiment demonstrates text message exchange.

## 📚 Learning Outcomes

- Practical knowledge of Python socket programming.
- Understanding of TCP and UDP transport protocols.
- Experience with client-server request and response patterns.
- Understanding of localhost, port numbers, and IP addressing.
- Familiarity with domain name resolution and network troubleshooting.
- Experience documenting programming experiments on GitHub.

## 🔮 Future Enhancements

- Add more Computer Networks laboratory experiments.
- Introduce socket timeouts and additional exception handling.
- Support concurrent TCP clients.
- Explore IPv6 and standard DNS message formats.
- Add automated tests and structured logging.

## 👨‍💻 Author

**AMPELLY SRI CHARAN**  
STUDENT ROLL NUMBER : 25MVCSDR0183
B.Tech — Computer Science and Engineering (Data Science)  
Aspiring Software Developer

[GitHub Profile](https://github.com/ampellisreecharangoud)

---

⭐ If you find this repository useful, consider giving it a star.

**Learning | Building | Improving**
