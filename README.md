# Spring Boot Demo Application

This project is a simple Spring Boot application deploying a "Hello World" endpoint to an AWS EC2 instance.

---

# Master Spring Boot to EC2 Deployment Guide

This document captures the complete, step-by-step workflow used to create, build, and deploy your Spring Boot application to AWS EC2. It includes every command executed and detailed explanations of why each step is necessary.

## Phase 1: Local Development & Build
**Goal**: Create a working Spring Boot application and package it into a deployable file.

### 1. Initialize Project Structure
We started by creating the standard Maven directory structure.
```bash
mkdir -p src/main/java/com/example/demo src/main/resources
```
*   **Why?**: Maven expects code in `src/main/java` and resources (config) in `src/main/resources`.

### 2. Configure Dependencies (`pom.xml`)
We created the `pom.xml` file to define the project.
*   **Key Dependency**: `spring-boot-starter-web` (Enables the web server).
*   **Build Plugin**: `spring-boot-maven-plugin` (Packages the app as an executable JAR).

### 3. Create Application Code
We created two Java files:
1.  `DemoApplication.java`: The entry point (`@SpringBootApplication`).
2.  `HelloController.java`: A simple REST controller.
    ```java
    @GetMapping("/")
    public String hello() { return "Hello from EC2!"; }
    ```

### 4. Build the Artifact
We compiled the code and packaged it into a JAR file.
```bash
mvn package
```
*   **Command Breakdown**:
    *   `mvn`: Invokes Maven.
    *   `package`: compiles code, runs tests, and packages it into `target/demo-0.0.1-SNAPSHOT.jar`.
*   **Why?**: This JAR contains your code + all dependencies + a Tomcat server, making it ready to run anywhere.

---

## Phase 2: AWS Preparation
**Goal**: Prepare the server (Security & Access) to receive the application.

### 1. Key Pair Setup
You obtained a `.pem` file (e.g., `SpringMaven.pem`).
*   **Action**: Set correct permissions.
    ```bash
    chmod 400 /path/to/SpringMaven.pem
    ```
*   **Why?**: SSH will **reject** any key file that is too open (readable by others). `400` means "only I can read this".

### 2. Security Group (Firewall)
We configured the AWS Security Group to allow traffic.
*   **Port 22 (SSH)**: Allows you to connect to the server (default).
*   **Port 8080 (TCP)**: Allows the internet to access your website.
    *   *Troubleshooting*: Initially, the site didn't open because this port was closed. We fixed it by adding an **Inbound Rule** for Port 8080 from `0.0.0.0/0`.

---

## Phase 3: Deployment
**Goal**: Move the JAR to the server and run it.

### 1. Content Transfer (SCP)
We used `scp` (Secure Copy) to upload the file.
```bash
scp -i /path/to/SpringMaven.pem target/demo-0.0.1-SNAPSHOT.jar ec2-user@<IP>:/home/ec2-user/
```
*   **Command Breakdown**:
    *   `-i ...key.pem`: Use this key for authentication.
    *   `target/...jar`: The source file on your Mac.
    *   `ec2-user@<IP>:/home/ec2-user/`: destination (User `@` Server `:` Path).

### 2. Connect to Server (SSH)
We logged into the remote server.
```bash
ssh -i /path/to/SpringMaven.pem ec2-user@<IP>
```

### 3. Install Java (Server-Side)
The EC2 instance didn't have Java installed.
```bash
sudo yum install java-17-amazon-corretto -y
```
*   **Why?**: Spring Boot 3 requires Java 17+. `yum` is the package manager for Amazon Linux.

### 4. Run the Application
We started the app so it keeps running even after we disconnect.
```bash
nohup java -jar demo-0.0.1-SNAPSHOT.jar > app.log 2>&1 &
```
*   **Command Breakdown**:
    *   `nohup`: "No Hang Up" - prevents the app from dying when you close the terminal.
    *   `java -jar ...`: Runs the application.
    *   `> app.log`: Redirects standard output (logs) to a file named `app.log`.
    *   `2>&1`: Redirects error logs (2) to the same place as standard logs (1).
    *   `&`: Runs the process in the **background**, so you get your terminal prompt back.

---

## Phase 4: Verification
**Goal**: Confirm it works.

### 1. Server-Side Check
Inside SSH, we checked if the app responds locally.
```bash
curl localhost:8080
```
*   **Result**: `Hello from EC2!` (Confirmed app is running).

### 2. Browser Check
Typically done by visiting `http://<IP>:8080`.
*   **Note**: If this fails while `curl localhost` works, it is **always** a Firewall/Security Group issue.
