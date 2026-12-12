 
# Java FTP Client-Server Application

## 📌 Project Overview

The **Java FTP Client-Server Application** is a file transfer system developed using Java Socket Programming. It allows multiple clients to connect to a central server and perform file management operations remotely.

The application uses TCP communication to transfer files and exchange commands between the client and server.

## 🚀 Features

- **LIST** – Display all files available on the server.
- **GET** – Download files from the server.
- **PUT** – Upload files to the server.
- **INFO** – Display file information.
- **SIZE** – Check the size of a file.
- **EXISTS** – Check whether a file exists.
- **RENAME** – Rename files on the server.
- **DELETE** – Delete files from the server.
- **QUIT** – Disconnect from the server.
- **Multithreading** – Handle multiple client connections simultaneously.

## 🛠️ Technologies Used

- Java
- Core Java
- Socket Programming
- TCP/IP Networking
- Multithreading
- File Handling
- DataInputStream
- DataOutputStream

## 📂 Project Structure

```text
Java-FTP-Client-Server/
│
├── Server934.java
├── Client935.java
└── README.md
```

## ⚙️ How to Run the Project

### Step 1: Compile the Server

```bash
javac Server934.java
```

### Step 2: Start the Server

```bash
java Server934
```

### Step 3: Compile the Client

```bash
javac Client935.java
```

### Step 4: Start the Client

```bash
java Client935
```

## 💻 Available Commands

| Command | Description |
|---|---|
| LIST | Display server files |
| GET filename | Download a file |
| PUT filename | Upload a file |
| INFO filename | Get file information |
| SIZE filename | Get file size |
| EXISTS filename | Check file existence |
| RENAME old new | Rename a file |
| DELETE filename | Delete a file |
| QUIT | Exit the application |

## 🎯 Learning Outcomes

- Understanding Java Socket Programming.
- Implementing client-server architecture.
- Working with TCP/IP communication.
- Understanding multithreading.
- Performing file upload and download operations.
- Managing files using Java I/O classes.

## 👨‍💻 Author

**Sohel Pathan**

## ⭐ Conclusion

This project demonstrates the practical implementation of Java networking concepts, file handling, and multithreading. It provides a simple FTP-like environment for managing and transferring files between clients and a server.
