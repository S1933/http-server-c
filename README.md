# Simple HTTP Server in C

A lightweight, single-threaded HTTP server implementation in C using the Berkeley sockets API.

## Features

- Listens on port **8080**
- Basic HTTP/1.1 support
- Serve a static HTML "Hello World" page
- Simple clean codebase

## Prerequisites

- GCC compiler
- Make (optional, for using the Makefile)

## Getting Started

1. **Compile the server:**
   ```bash
   make
   ```
   Or manually:
   ```bash
   gcc -Wall -Wextra -o server server.c
   ```

2. **Run the server:**
   ```bash
   ./server
   ```

3. **Test it:**
   Open your browser to `http://localhost:8080` or use curl:
   ```bash
   curl -v http://localhost:8080
   ```

## Cleaning up

To remove the compiled binary:
```bash
make clean
```
