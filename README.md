# Experiment-4-To-implement-Socket-Programming-Using-TCP-UDP-

## Aim
To implement socket programming using TCP and UDP protocols for communication between a client and a server.

## Algorithm

### TCP Socket Programming

**Server Side:**
1. Start the program.
2. Create a TCP socket using `SOCK_STREAM`.
3. Bind the socket to an IP address and port number.
4. Listen for incoming client connections.
5. Accept the client connection.
6. Receive data from the client.
7. Send a response to the client.
8. Close the connection and socket.
9. Stop the program.

**Client Side:**
1. Start the program.
2. Create a TCP socket.
3. Connect to the server using its IP address and port number.
4. Send data to the server.
5. Receive the server's response.
6. Display the received message.
7. Close the socket.
8. Stop the program.

### UDP Socket Programming

**Server Side:**
1. Start the program.
2. Create a UDP socket using `SOCK_DGRAM`.
3. Bind the socket to an IP address and port number.
4. Receive data from the client using `recvfrom()`.
5. Send a response using `sendto()`.
6. Close the socket.
7. Stop the program.

**Client Side:**
1. Start the program.
2. Create a UDP socket.
3. Send data to the server using `sendto()`.
4. Receive the server's response using `recvfrom()`.
5. Display the received message.
6. Close the socket.
7. Stop the program.

## Procedure for Executing the Program
1. Open a Python programming environment (VS Code or IDLE).
2. Create separate Python files for TCP Server, TCP Client, UDP Server, and UDP Client.
3. Import Python's `socket` module.
4. Create a TCP stream socket using `SOCK_STREAM`.
5. Create a UDP datagram socket using `SOCK_DGRAM`.
6. Bind the server socket to an IP address and port number.
7. Run the server program first.
8. Run the corresponding client program.
9. Send a message from the client and receive the server response.
10. Observe the communication output and close the sockets.

## TCP Socket Programming

### TCP Server

**File name:** `tcp_server.py`

```python
import socket

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.bind(("localhost", 5000))
server.listen(1)

print("Waiting for connection...")

conn, addr = server.accept()
print("Connected:", addr)

data = conn.recv(1024).decode()
print("Client:", data)

conn.send("Hello from TCP Server".encode())

conn.close()
server.close()
```

### TCP Client

**File name:** `tcp_client.py`

```python
import socket

client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client.connect(("localhost", 5000))

client.send("Hello from TCP Client".encode())

data = client.recv(1024).decode()
print("Server:", data)

client.close()
```

### TCP Output

**TCP Server:**

<img width="690" height="141" alt="image" src="https://github.com/user-attachments/assets/db2a9f69-9afb-455c-9c1c-663c7d63d891" />

**TCP Client:**

<img width="665" height="65" alt="image" src="https://github.com/user-attachments/assets/4a7f0225-98ed-4e33-8d53-d06b0c60ba18" />

## UDP Socket Programming

### UDP Server

**File name:** `udp_server.py`

```python
import socket

server = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
server.bind(("localhost", 5001))

print("Waiting for message...")

data, addr = server.recvfrom(1024)
print("Client:", data.decode())

server.sendto("Hello from UDP Server".encode(), addr)

server.close()
```

### UDP Client

**File name:** `udp_client.py`

```python
import socket

client = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

client.sendto("Hello from UDP Client".encode(), ("localhost", 5001))

data, addr = client.recvfrom(1024)
print("Server:", data.decode())

client.close()
```

### UDP Output

**UDP Server:**

<img width="676" height="103" alt="image" src="https://github.com/user-attachments/assets/c1d795c8-4400-4523-a0e1-31d02af7a6b6" />

**UDP Client:**

<img width="663" height="65" alt="image" src="https://github.com/user-attachments/assets/7373891e-2abd-4a8d-b995-fd02ece77e35" />


## Result

Thus, socket programming using TCP and UDP protocols was successfully implemented, and communication between the client and server was established.
