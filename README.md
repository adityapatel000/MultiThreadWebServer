# Multi-Threaded Web Server

A Java-based multi-threaded server implementation demonstrating concurrent client handling using thread pools and functional programming concepts.

## 📋 Overview

This project extends basic socket programming by implementing a multi-threaded server capable of handling multiple client connections simultaneously. It showcases advanced Java concepts, including lambda expressions, functional interfaces, and concurrent programming.

## ✨ Features

- **Multi-Threading**: Handles multiple client connections concurrently
- **Functional Programming**: Utilises Java's `Consumer` interface and lambda expressions
- **Scalable Architecture**: Spawns a new thread for each client connection
- **Try-with-Resources**: Automatic resource management for network streams
- **High Concurrency Testing**: Client creates 100 concurrent connections for stress testing
- **Non-Blocking**: Server continues accepting new connections while processing existing ones
