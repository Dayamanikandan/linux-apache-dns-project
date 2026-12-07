# Project Architecture

```mermaid
flowchart TD
    A[Laptop Browser]
    B[Android Phone]
    C[Windows Host]
    D[Windows Port Forwarding]
    E[Ubuntu WSL]
    F[Apache Web Server :8081]
    G[Linux Educational Website]
    H[dnsmasq DNS Server]

    A -->|localhost:8081| C
    B -->|Windows Wi-Fi IP:8081| C
    C --> D
    D -->|Forward to WSL port 8081| E
    E --> F
    F --> G
    E -->|DNS query| H
    H -->|linuxacademy.test| E
