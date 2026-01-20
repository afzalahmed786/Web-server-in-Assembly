# x86_64 Assembly Web Server

A high-performance, minimalist HTTP web server written in **x86_64 Assembly** using the **Flat Assembler (FASM)**. This project demonstrates direct interaction with the Linux kernel via system calls, bypasses the standard C library, and implements a manual TCP/IP socket lifecycle.

## Overview

The server operates by directly manipulating the Linux kernel's network stack. It listens on port **8080**, accepts incoming browser connections, reads an HTTP request, and serves a local HTML file (`index2.html`).

---

## Technical Architecture

### 1. System Call Interface

The server communicates with the kernel using the `syscall` instruction. Every operation—from opening a file to sending data over the internet—uses a specific ID:

* **Socket (41):** Creates the communication endpoint.
* **Bind (49):** Links the socket to port 8080.
* **Listen (50):** Sets the socket to "passive" mode to wait for connections.
* **Accept (43):** Pulls a new connection from the queue.
* **Open (2) / Read (0) / Write (1):** Handles the file I/O and network transmission.

### 2. Register Strategy

To ensure stability during the execution loop, the code utilizes **non-volatile registers** to store critical file descriptors (FDs):

* **`r12`**: Holds the **Server Socket FD** (the "Listener").
* **`r13`**: Holds the **Client Socket FD** (the active connection).
* **`r14`**: Holds the **File FD** (the handle for `index2.html`).

---

## 📂 Code Structure

### The Initialization

The server starts by creating a socket and binding it to an address structure.

```assembly
address:
    dw af_inet      ; IPv4
    dw 0x901f       ; Port 8080 (Network Byte Order)
    dd 0            ; Any IP (0.0.0.0)
    dq 0            ; Padding

```

### The Request Loop (`accept_loop`)

The server runs an infinite loop to handle requests one by one:

1. **Accept:** Blocks execution until a browser connects.
2. **Read Request:** Absorbs the incoming HTTP header (e.g., `GET / HTTP/1.1`).
3. **Open & Read File:** Accesses `index2.html` from the local disk.
4. **Write Response:** Streams the file contents back to the browser.
5. **Clean Up:** Closes both the client connection and the file handle to prevent memory leaks and "Too many open files" errors.

---

## Performance Features

* **Direct System Calls:** Zero dependency on `libc`, resulting in a tiny binary size and extremely fast execution.
* **Manual FD Management:** Explicitly handles the lifecycle of file descriptors to ensure the server can run indefinitely without crashing.
* **Null-Terminated Safety:** The file path is carefully terminated (`db 'index2.html', 0`) to comply with Linux kernel string requirements.

## Usage

### Compiling

You will need the **Flat Assembler (FASM)** installed.

```bash
fasm server.asm

```

### Running

```bash
chmod +x server
./server

```

### Testing

Open your browser and navigate to `http://localhost:8080` or use `curl`:

```bash
curl -i http://localhost:8080

```

---
