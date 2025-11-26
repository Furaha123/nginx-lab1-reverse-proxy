# Nginx Reverse Proxy Lab (LAB 1)

This lab explains how I set up **Nginx as a Reverse Proxy** on an AWS EC2 instance.  
The reverse proxy listens on port 80 and forwards traffic to two backend applications running internally on ports 3000 and 4000.

---

## EC2 Instance Setup

### Instance Details
- Instance Type: t3.micro
- Operating System: Amazon Linux 2023
- Architecture: x86_64
- Public IPv4: Enabled
- Storage: gp3 (8GB)
- SSH Key Pair: Created and used to connect

---

## Security Group Configuration

I configured the EC2 Security Group with the following inbound rules:

1. Port 22 – Allowed only from **my IP** (SSH access)
2. Port 80 – Allowed from **anywhere** (for Nginx reverse proxy)
3. Port 3000 – **Not exposed publicly** (internal backend app)
4. Port 4000 – **Not exposed publicly** (internal backend app)

Ports 3000 and 4000 were intentionally kept private because Nginx forwards requests to them internally using `127.0.0.1`.

---

## Reverse Proxy Overview

The reverse proxy performs the following tasks:

- Routes `/app1/` to the backend application running on port 3000
- Routes `/app2/` to the backend application running on port 4000
- Uses internal communication through `127.0.0.1`
- Runs on a single EC2 instance
- Uses an Nginx configuration file placed under `/etc/nginx/conf.d/`

### Architecture Diagram

![Reverse Proxy Architecture](assets/reverse-proxy-architecture.png)

The diagram above illustrates the complete reverse proxy architecture:
- **Multiple users** send requests from different devices through the internet
- **Reverse proxy server** acts as the single entry point, receiving all incoming requests
- The reverse proxy provides key benefits:
  - **Server Anonymity**: Backend servers are hidden from direct access
  - **Caching**: Frequently accessed content can be cached
  - **Load Balancing**: Requests are distributed across multiple backend servers
  - **DDoS Protection**: The proxy can filter and protect against malicious traffic
- **Backend servers** (Server-1 and Server-2) handle the actual application logic
- All communication between the reverse proxy and backend servers happens internally

---

## Services Management

To operate the Nginx service during the lab, I used:

- Start service: `systemctl start nginx`
- Stop service: `systemctl stop nginx`
- Restart service: `systemctl restart nginx`
- Reload configuration: `systemctl reload nginx`
- Check service status: `systemctl status nginx`

### Nginx Service Running

![Nginx Running Status](assets/nginx-running.jpeg)

This screenshot shows the successful deployment and operation:
- **Background processes**: Both Python applications (`app1.py` and `app2.py`) are running in the background using `nohup`, with process IDs 26829 and 26830
- **Nginx service status**: The `systemctl status nginx` command confirms that:
  - Nginx is **active (running)** since November 06, 2025
  - The main process ID is 25964
  - There are 3 worker processes handling requests
  - Memory usage is 3.9M with CPU time of 154ms
- **System logs**: The bottom section shows nginx service events including:
  - Configuration file tests passing
  - Service starts and reloads
  - Warning messages about conflicting server names (which are expected in this setup)

---

## Testing

To verify that the reverse proxy worked correctly:

1. I started two simple backend applications:
   - One on port 3000
   - Another on port 4000

2. I accessed the applications through the reverse proxy:
   - `http://<EC2_PUBLIC_IP>/app1/`
   - `http://<EC2_PUBLIC_IP>/app2/`

3. I confirmed the expected output appeared for each backend service.

### Application 1 - Running on Port 3000

![App1 Response](assets/app1.jpeg)

This screenshot demonstrates:
- **URL accessed**: `http://54.210.114.220/app1/` (note the `/app1/` path routing)
- **Response**: "Hello from app1 on 3000"
- **What this proves**: The Nginx reverse proxy successfully received the request on port 80, identified the `/app1/` path, and forwarded it internally to `127.0.0.1:3000`
- The backend application on port 3000 is **not directly accessible** from the internet, only through the reverse proxy

### Application 2 - Running on Port 4000

![App2 Response](assets/app2.jpeg)

This screenshot demonstrates:
- **URL accessed**: `http://54.210.114.220/app2/` (note the `/app2/` path routing)
- **Response**: "Hello from app2 on 4000"
- **What this proves**: The Nginx reverse proxy correctly routed the `/app2/` request to the second backend application running on port 4000
- Again, port 4000 is **internal only** and not exposed through the security group
- Both applications can coexist on the same server, accessible through different URL paths via the reverse proxy

---

## Logging & Troubleshooting

During testing, I used the following log files to check Nginx activity:

- Access logs: `/var/log/nginx/access.log`
- Error logs: `/var/log/nginx/error.log`

These logs helped verify that incoming requests were routed correctly.

---

## Summary

This lab successfully demonstrates:

- Hosting Nginx on an AWS EC2 instance  
- Using Nginx as a reverse proxy  
- Routing traffic internally to backend applications  
- Applying correct security groups  
- Managing system services  
- Validating the setup using browser and curl testing  

This completes the reverse proxy implementation on EC2.
