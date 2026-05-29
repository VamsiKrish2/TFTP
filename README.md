📡 TFTP Project using C & Linux Socket Programming

A simple and efficient implementation of the Trivial File Transfer Protocol (TFTP) using C programming and UDP socket programming in Linux.
This project demonstrates client-server communication for transferring files over a network using the TFTP protocol.

🚀 Features
📂 File Upload (PUT)
📥 File Download (GET)
🌐 UDP Socket Communication
⚡ Lightweight File Transfer
🔄 DATA & ACK Packet Handling
⏳ Timeout Handling using setsockopt()
🖥️ Linux System Call Implementation
📡 Client-Server Architecture
🛠️ Technologies Used
C Programming
Linux OS
Socket Programming
UDP Protocol
GCC Compiler
📁 Project Structure
TFTP/
│
├── client.c        # TFTP Client Implementation
├── server.c        # TFTP Server Implementation
├── tftp.c          # File Transfer Functions
├── tftp.h          # TFTP Packet Structures & Constants
├── client.h        # Client Function Declarations
├── documentation.txt
📌 TFTP Operations
📥 Read Request (RRQ)

Client requests a file from the server.

Client  ----RRQ---->  Server
Client  <---DATA----  Server
Client  ----ACK---->  Server
📤 Write Request (WRQ)

Client uploads a file to the server.

Client  ----WRQ---->  Server
Client  <---ACK-----  Server
Client  ----DATA----> Server
⚙️ Compilation
Compile Server
gcc server.c tftp.c -o server
Compile Client
gcc client.c tftp.c -o client
▶️ Execution
Step 1: Run Server
./server

Output:

TFTP Server listening on port 6969...
Step 2: Run Client
./client
💻 Client Commands
Connect to Server
connect 127.0.0.1 6969
Download File
get test.txt
Upload File
put sample.txt
Exit
quit
📦 TFTP Packet Structure
Field	Size
Opcode	2 Bytes
Block Number	2 Bytes
Data	512 Bytes

✅ Maximum Packet Size = 516 Bytes

📖 Concepts Covered
UDP Socket Programming
Client-Server Architecture
Network Byte Ordering
File Handling in Linux
TFTP Protocol Implementation
System Calls (socket, bind, sendto, recvfrom)
🔥 Advantages
Simple and lightweight protocol
Easy to implement
Fast file transfer
Useful for embedded systems
⚠️ Limitations
No authentication
No encryption
Less reliable than TCP
No directory listing support
📌 Applications
Network Booting
Router Firmware Updates
Embedded Systems
Diskless Workstations
👨‍💻 Author

N Vamsi Krishna
