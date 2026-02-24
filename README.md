# TCP Client-Server

A simple TCP echo server and client implemented in C using the POSIX socket API. The server listens on a specified port and echoes every message it receives back to the connected client. The client connects to the server, reads lines from stdin, sends them, and prints the server's response.

## Source Files

**tcp_server.c** — Creates a TCP socket, binds it to a port provided via command-line argument, and enters an accept loop. For each connected client it reads incoming messages and sends them back verbatim. Supports up to 5 queued connections (`MAX_CLIENTS`). Uses `socket`, `bind`, `listen`, `accept`, `recv`, and `send`.

**tcp_client.c** — Resolves a hostname with `gethostbyname`, connects to the server at the given host and port, then loops over stdin input. Each line is sent to the server with `send` and the echoed response is printed to stdout. Connection and socket errors are reported before exit.
