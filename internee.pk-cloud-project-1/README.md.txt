# AWS EC2 Web Server Deployment Project

A hands-on infrastructure project that demonstrates the end-to-end deployment of a secure web server on AWS. This project focuses on cloud provisioning, Linux system administration, and web server security, resulting in a live, HTTPS-enabled website.

## 🌐 Live Demo

The result of this infrastructure setup is a live, secure website:
🔗 **Live Site:** [internee-pk-project.duckdns.org](https://internee-pk-project.duckdns.org/) 

## 🏗️ What This Project Demonstrates

This is an infrastructure and deployment project. I successfully:

*   Provisioned a virtual server on **AWS EC2** (Ubuntu, t3.micro).
*   Configured inbound security rules to allow **SSH, HTTP, and HTTPS** traffic.
*   Installed and configured the **Nginx** web server.
*   Secured the server by implementing **HTTPS** using a free certificate from **Let's Encrypt**.
*   Managed **DNS** settings with a custom domain from **DuckDNS**.

## 🛠️ Technologies & Services Used

*   **Cloud Provider:** Amazon Web Services (AWS)
*   **Compute:** EC2 (t3.micro Ubuntu Server)
*   **Web Server:** Nginx
*   **Security:** Let's Encrypt (SSL Certificates), Certbot
*   **DNS:** DuckDNS
*   **OS:** Ubuntu Linux

## 📖 Step-by-Step Implementation Guide

### 1. AWS EC2 Instance Provisioning
- Launched an Ubuntu Server 24.04 LTS instance on a `t3.micro` tier.
- Created a new key pair for secure SSH access.
- Configured the Security Group to allow inbound traffic on:
  - **SSH (22)** - for secure remote management
  - **HTTP (80)** - for web traffic
  - **HTTPS (443)** - for encrypted web traffic

### 2. Web Server Setup via SSH
- Connected to the instance using SSH and the downloaded `.pem` key.
- Updated the package lists: `sudo apt update`
- Installed the Nginx web server: `sudo apt install nginx -y`
- Verified the installation by visiting the EC2 instance's public IP address in a browser.

### 3. Enforcing HTTPS with Let's Encrypt
- Installed Certbot and the Nginx plugin: `sudo apt install certbot python3-certbot-nginx -y`
- Ran Certbot to automatically obtain and configure an SSL certificate: `sudo certbot --nginx -d your-domain.duckdns.org`
- Certbot automatically modified the Nginx configuration to redirect all HTTP traffic to HTTPS.

### 4. DNS Configuration with DuckDNS
- Acquired a free domain name from [duckdns.org](https://www.duckdns.org/).
- Updated the DuckDNS settings to point the domain to the public IPv4 address of my EC2 instance.

## 📁 Repository Contents

This repository contains:
*   **`nginx-config`:** A backup of the Nginx configuration file, showing the SSL setup done by Certbot.
*   **`commands.md`:** A list of the exact commands used to set up the server.
*   **Screenshots** of the live website, AWS console, and successful HTTPS handshake.

## 🧠 Key Learnings & Skills Demonstrated

*   **Cloud Computing:** Understanding of AWS EC2 core services.
*   **Linux Administration:** Proficiency in Ubuntu CLI, package management, and service control.
*   **Networking & Security:** Practical knowledge of HTTP/HTTPS, SSL/TLS, SSH, and firewall (Security Group) configuration.
*   **Web Server Management:** Experience installing, configuring, and securing Nginx.
*   **Problem-Solving:** Ability to follow a complex multi-step process and troubleshoot issues.
