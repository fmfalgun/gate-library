---
slug: socket-programming
kind: topic
title: Socket programming for TCP and UDP
summary: A socket is the end point of a connection in a program; servers call bind, listen and accept, and clients call connect.
syllabus:
- cs:computer-networks/tcp-flow-control-and-congestion-control-socket-api
prerequisites:
- tcp-connections
- udp
status: learning
confidence: 1
tags:
- networks
show_on:
- portfolio
created: 2026-12-27
updated: 2026-12-27
---

## Summary

The socket interface is how programs use TCP and UDP. A TCP server creates a socket, binds it to a port, listens and accepts connections. A client connects. After that, both sides read and write.

## Intuition

The server rents a phone number (bind), switches the phone on (listen) and picks up when it rings (accept). Each accepted call gets its own line, and the main number stays free for the next caller.

## Definitions and theorems

| Step | TCP server | TCP client | UDP |
| --- | --- | --- | --- |
| 1 | `socket` | `socket` | `socket` |
| 2 | `bind` | | `bind` (receiver) |
| 3 | `listen` | | |
| 4 | `accept` (waits) | `connect` | |
| 5 | `recv`, `send` | `send`, `recv` | `sendto`, `recvfrom` |
| 6 | `close` | `close` | `close` |

- `accept` returns a **new** socket for this client. The listening socket stays open.
- The three-way handshake happens in the system during `connect`, even before the server calls `accept`. Finished connections wait in the **backlog**.
- `recv` returns 0 bytes when the other side has closed.
- **Network byte order** is big-endian. In C, convert with `htons`, `htonl`, `ntohs` and `ntohl`.
- **Serving many clients:** one thread per client, or one thread that watches many sockets (`epoll`, `kqueue`, event loops).

### Industry and security view

- TCP has no message borders. Put the length in front of each message, or use a separator such as a line end, and read until the message is complete.
- **Never trust a received length.** Set an upper limit first. Missing checks here lead to buffer overflows and to memory exhaustion.
- Set time limits, so that silent clients cannot block the server.
- Bind internal services to 127.0.0.1, not to 0.0.0.0, which means all interfaces.
- "Address already in use" after a restart comes from TIME_WAIT. Servers set `SO_REUSEADDR`.
- Use TLS for everything that leaves the machine.

## Formulas

```text
sockets of a server with n clients = n + 1   (one listens, n talk)
message on the wire = 4-byte length (big-endian) + data
```

## Worked examples

Each program opens a server and a client on the local machine, sends one text and returns it in capital letters. A single thread is enough here, because the system completes the connection before `accept` is called.

### Python

```python
"""A TCP exchange with a length in front of each message."""
import socket
import struct

MAX_MESSAGE = 1024


def send_message(connection, data):
    """Send the length and then the data."""
    connection.sendall(struct.pack("!I", len(data)) + data)


def read_exactly(connection, size):
    """Read exactly size bytes; raise ConnectionError if the other side closes earlier."""
    received = b""
    while len(received) < size:
        part = connection.recv(size - len(received))
        if not part:
            raise ConnectionError("closed too early")
        received += part
    return received


def read_message(connection):
    """Read one message; refuse lengths above the limit."""
    size, = struct.unpack("!I", read_exactly(connection, 4))
    if size > MAX_MESSAGE:
        raise ValueError("message too long")
    return read_exactly(connection, size)


with socket.create_server(("127.0.0.1", 0)) as server, socket.create_connection(server.getsockname()) as client:
    connection, _ = server.accept()
    with connection:
        send_message(client, b"hello")
        send_message(connection, read_message(connection).upper())
        assert read_message(client) == b"HELLO"
```

### C

```c
#include <arpa/inet.h>
#include <assert.h>
#include <ctype.h>
#include <netinet/in.h>
#include <string.h>
#include <sys/socket.h>
#include <unistd.h>

/* Reads exactly size bytes; returns 0 on success and -1 on an error or early close. */
static int read_exactly(int socket_fd, char *buffer, size_t size) {
    for (size_t done = 0; done < size;) {
        ssize_t part = recv(socket_fd, buffer + done, size - done, 0);
        if (part <= 0) return -1;
        done += (size_t)part;
    }
    return 0;
}

int main(void) {
    struct sockaddr_in address = {.sin_family = AF_INET, .sin_addr.s_addr = htonl(INADDR_LOOPBACK), .sin_port = 0};
    socklen_t length = sizeof address;
    int server = socket(AF_INET, SOCK_STREAM, 0);
    assert(server >= 0 && bind(server, (struct sockaddr *)&address, length) == 0);
    assert(listen(server, 5) == 0);
    assert(getsockname(server, (struct sockaddr *)&address, &length) == 0); /* which port was chosen? */

    int client = socket(AF_INET, SOCK_STREAM, 0);
    assert(client >= 0 && connect(client, (struct sockaddr *)&address, sizeof address) == 0);
    int connection = accept(server, NULL, NULL);
    assert(connection >= 0);

    char text[6] = {0};
    assert(send(client, "hello", 5, 0) == 5 && read_exactly(connection, text, 5) == 0);
    for (char *letter = text; *letter; letter++) *letter = (char)toupper((unsigned char)*letter);
    assert(send(connection, text, 5, 0) == 5);
    memset(text, 0, sizeof text);
    assert(read_exactly(client, text, 5) == 0 && strcmp(text, "HELLO") == 0);
    close(connection);
    assert(recv(client, text, 5, 0) == 0); /* 0 means: the other side has closed */
    close(client);
    close(server);
}
```

### C++

```cpp
#include <arpa/inet.h>
#include <netinet/in.h>
#include <sys/socket.h>
#include <unistd.h>

#include <algorithm>
#include <cassert>
#include <cctype>
#include <stdexcept>
#include <string>
#include <utility>

/// Holds one socket and closes it automatically.
class Socket {
public:
    explicit Socket(int handle) : handle_(handle) {
        if (handle < 0) throw std::runtime_error("socket error");
    }
    ~Socket() {
        if (handle_ >= 0) close(handle_);
    }
    Socket(Socket&& other) noexcept : handle_(std::exchange(other.handle_, -1)) {}
    Socket(const Socket&) = delete;
    Socket& operator=(const Socket&) = delete;

    int handle() const { return handle_; }

    /// Sends the whole text.
    void send_text(const std::string& text) const {
        for (std::size_t done = 0; done < text.size();) {
            const ssize_t part = send(handle_, text.data() + done, text.size() - done, 0);
            if (part <= 0) throw std::runtime_error("send failed");
            done += static_cast<std::size_t>(part);
        }
    }

    /// Reads exactly size bytes.
    std::string read_text(std::size_t size) const {
        std::string text(size, '\0');
        for (std::size_t done = 0; done < size;) {
            const ssize_t part = recv(handle_, text.data() + done, size - done, 0);
            if (part <= 0) throw std::runtime_error("closed too early");
            done += static_cast<std::size_t>(part);
        }
        return text;
    }

private:
    int handle_;
};

int main() {
    sockaddr_in address{};
    address.sin_family = AF_INET;
    address.sin_addr.s_addr = htonl(INADDR_LOOPBACK);
    auto* generic = reinterpret_cast<sockaddr*>(&address);
    socklen_t length = sizeof address;

    const Socket server(socket(AF_INET, SOCK_STREAM, 0));
    assert(bind(server.handle(), generic, length) == 0 && listen(server.handle(), 5) == 0);
    assert(getsockname(server.handle(), generic, &length) == 0);
    const Socket client(socket(AF_INET, SOCK_STREAM, 0));
    assert(connect(client.handle(), generic, length) == 0);
    const Socket connection(accept(server.handle(), nullptr, nullptr));

    client.send_text("hello");
    std::string text = connection.read_text(5);
    std::ranges::transform(text, text.begin(), [](unsigned char letter) { return static_cast<char>(std::toupper(letter)); });
    connection.send_text(text);
    assert(client.read_text(5) == "HELLO");
}
```

### C# (.NET)

```csharp
using System.Net;
using System.Net.Sockets;

var server = new TcpListener(IPAddress.Loopback, 0);
server.Start();
using var client = new TcpClient();
await client.ConnectAsync((IPEndPoint)server.LocalEndpoint);
using var connection = await server.AcceptTcpClientAsync();

// StreamReader and StreamWriter use the line end as the border of a message.
using var clientReader = new StreamReader(client.GetStream());
using var clientWriter = new StreamWriter(client.GetStream()) { AutoFlush = true };
using var serverReader = new StreamReader(connection.GetStream());
using var serverWriter = new StreamWriter(connection.GetStream()) { AutoFlush = true };

await clientWriter.WriteLineAsync("hello");
var received = await serverReader.ReadLineAsync();
await serverWriter.WriteLineAsync(received?.ToUpperInvariant());
if (await clientReader.ReadLineAsync() != "HELLO") throw new Exception("wrong answer");
server.Stop();
```

### Go

```go
package main

import (
	"bufio"
	"fmt"
	"net"
	"strings"
)

// serve accepts clients for ever; each gets its own goroutine.
func serve(listener net.Listener) {
	for {
		connection, err := listener.Accept()
		if err != nil {
			return // the listener was closed
		}
		go answer(connection)
	}
}

// answer returns every line in capital letters.
func answer(connection net.Conn) {
	defer connection.Close()
	lines := bufio.NewScanner(connection)
	for lines.Scan() {
		fmt.Fprintln(connection, strings.ToUpper(lines.Text()))
	}
}

func main() {
	listener, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		panic(err)
	}
	defer listener.Close()
	go serve(listener)

	client, err := net.Dial("tcp", listener.Addr().String())
	if err != nil {
		panic(err)
	}
	defer client.Close()
	fmt.Fprintln(client, "hello")
	line, err := bufio.NewReader(client).ReadString('\n')
	if err != nil || line != "HELLO\n" {
		panic("wrong answer")
	}
}
```

### Java

```java
import java.io.IOException;
import java.net.InetAddress;
import java.net.ServerSocket;
import java.net.Socket;
import java.nio.charset.StandardCharsets;

public class Main {
    /** Sends a text and leaves the connection open. */
    static void send(Socket socket, String text) throws IOException {
        socket.getOutputStream().write(text.getBytes(StandardCharsets.UTF_8));
    }

    /** Reads exactly size bytes; fewer arrive only if the other side closes. */
    static String read(Socket socket, int size) throws IOException {
        return new String(socket.getInputStream().readNBytes(size), StandardCharsets.UTF_8);
    }

    public static void main(String[] args) throws IOException {
        try (ServerSocket server = new ServerSocket(0, 5, InetAddress.getLoopbackAddress());
                Socket client = new Socket(server.getInetAddress(), server.getLocalPort());
                Socket connection = server.accept()) {
            connection.setSoTimeout(5000); // do not wait for ever
            send(client, "hello");
            send(connection, read(connection, 5).toUpperCase());
            if (!read(client, 5).equals("HELLO")) throw new AssertionError("wrong answer");
        }
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';
import { once } from 'node:events';
import net from 'node:net';

// Node calls the function for every client; one thread serves them all.
const server = net.createServer((connection) => {
  connection.setEncoding('utf8');
  connection.on('data', (text) => connection.write(text.toUpperCase()));
});
server.listen(0, '127.0.0.1');
await once(server, 'listening');

const client = net.connect(server.address().port, '127.0.0.1');
client.setEncoding('utf8');
client.write('hello');
let answer = '';
for await (const part of client) { // parts can be shorter than what was sent
  answer += part;
  if (answer.length >= 5) break; // leaving the loop closes the connection
}
assert.equal(answer, 'HELLO');
server.close();
```

### Rust

```rust
use std::io::{Read, Result, Write};
use std::net::{TcpListener, TcpStream};

fn main() -> Result<()> {
    let server = TcpListener::bind("127.0.0.1:0")?;
    let mut client = TcpStream::connect(server.local_addr()?)?;
    let (mut connection, _address) = server.accept()?;

    client.write_all(b"hello")?;
    let mut text = [0; 5];
    connection.read_exact(&mut text)?;
    connection.write_all(&text.to_ascii_uppercase())?;

    client.read_exact(&mut text)?;
    assert_eq!(&text, b"HELLO");
    Ok(()) // the sockets are closed when their variables go out of scope
}
```

## Shortcuts

- Server: socket, bind, listen, accept. Client: socket, connect.
- Calls that can wait: `accept`, `connect`, `recv`, and `send` when the buffer is full.

## Traps

- `listen` does not wait. `accept` does.
- One `send` does not mean one `recv`. Read in a loop.
- `bind` is optional for a client: the system chooses a free port.
- A UDP server needs neither `listen` nor `accept`.
- Calling `accept` is not part of the handshake.

## Revision sheet

- TCP server: socket, bind, listen, accept, recv and send, close
- TCP client: socket, connect, send and recv, close
- UDP: socket, bind, recvfrom and sendto
- accept returns a new socket
- recv = 0 means closed
- htons for ports, htonl for addresses
- SOCK_STREAM = TCP, SOCK_DGRAM = UDP
- backlog = finished connections that wait for accept

## Connections

What happens on the wire is described in [tcp-connections](tcp-connections.md) and [udp](udp.md).

## Sources

All programs were run on the local machine.
