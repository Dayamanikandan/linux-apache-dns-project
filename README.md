# Linux Web Server Hosting with Apache and Local DNS

## Project Overview
Built and hosted a Linux educational website using Apache on Ubuntu WSL. Configured Windows port forwarding to access the website from Android devices through a mobile hotspot and configured local DNS using dnsmasq.

## Technologies Used
- Ubuntu Linux (WSL)
- Apache HTTP Server
- DNSmasq
- Windows Port Forwarding
- Android Mobile Hotspot
- DNS and TCP/IP Networking

## Project Implementation

### 1. Apache Web Server
- Installed and configured Apache.
- Created a Linux learning website.
- Hosted the website on port 8081.

### 2. Windows Port Forwarding
- Configured Windows port forwarding to forward traffic to the WSL Apache server.
- Verified website access using localhost.

### 3. Mobile Access
- Connected Android devices through a mobile hotspot.
- Accessed the website using the laptop's Wi-Fi IP address.

### 4. Local DNS Configuration
- Installed and configured dnsmasq.
- Created a DNS record for `linuxacademy.test`.
- Verified DNS resolution using `nslookup`.

## Testing

Website URL:
`http://localhost:8081/daya-website/`

Mobile access:
`http://LAPTOP-IP:8081/daya-website/`

DNS test:
```bash
nslookup -type=A linuxacademy.test 127.0.0.1
```

## Learning Outcomes
- Understanding Apache web server hosting.
- Understanding DNS name resolution.
- Learning Windows-to-WSL networking.
- Configuring port forwarding.
- Testing website connectivity from mobile devices.

## Note
This is a local networking and web-hosting lab. The website and DNS configuration are not publicly accessible by default.
## Project Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md) for the project architecture diagram.
