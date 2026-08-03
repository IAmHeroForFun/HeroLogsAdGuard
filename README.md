# AdGuard Home + Unbound DNS Stack

This repository contains the configuration for a privacy-focused, high-performance local DNS resolution stack featuring **AdGuard Home** and **Unbound**.

## Architecture Overview

```mermaid
graph TD
    Client[Local Client Device] -->|DNS Query: Port 53 / 853 / 784| AdGuard[AdGuard Home: 172.20.0.11]
    AdGuard -->|Ad/Tracker Filtering| Filter{Blocked?}
    Filter -->|Yes| Block[Null IP / Block Page]
    Filter -->|No| Unbound[Unbound Resolver: 172.20.0.10]
    Unbound -->|Recursive Query| RootDNS[Root & TLD DNS Servers]
```

1. **AdGuard Home** acts as the front-end DNS resolver. It receives DNS queries, filters out ads, tracking domains, and malware, and manages client statistics and query logs.
2. **Unbound** acts as the back-end recursive resolver. When AdGuard Home needs to resolve a non-blocked domain, it forwards the query internally to Unbound, which recursively resolves the domain directly from the authoritative TLD/Root DNS servers, enhancing privacy by bypassing upstream ISP/third-party resolvers.

---

## Network & Port Configuration

The stack runs on a dedicated internal Docker bridge network (`dnsnet`, subnet `172.20.0.0/24`).

### Service Port Map

| Service | Port | Protocol | Purpose | Exposed on Host? |
| :--- | :--- | :--- | :--- | :--- |
| **AdGuard** | `53` | UDP/TCP | Standard DNS Queries | Yes (`0.0.0.0`) |
| **AdGuard** | `853` | TCP | DNS-over-TLS (DoT) | Yes (`0.0.0.0`) |
| **AdGuard** | `784` | UDP | DNS-over-QUIC (DoQ) | Yes (`0.0.0.0`) |
| **AdGuard** | `3000` | TCP | Setup Wizard / Web Admin Panel | Yes (`0.0.0.0`) |
| **Unbound** | `53` | UDP/TCP | Upstream Recursion | Internal Only (`172.20.0.10`) |

---

## Operations & Commands

Use the following commands from the root repository directory to manage the stack:

### Start the Stack
```bash
docker compose up -d
```

### Stop the Stack
```bash
docker compose down
```

### View Live Logs
```bash
docker compose logs -f
```

### Check Container Status
```bash
docker compose ps
```

---

## Security & System Hardening

This stack is configured with security and host stability best practices:

- **No Privilege Escalation:** Both services are configured with `security_opt: - no-new-privileges:true` to prevent containerized processes from gaining elevated permissions.
- **Resource Constraints:** Containers have memory limits (512MB for AdGuard Home, 256MB for Unbound) to prevent resource exhaustion/Denial of Service (DoS) on the host machine.
- **Log Rotation Limits:** Logging is constrained to a maximum of 3 rotated files of 10MB each per container to prevent host disk-space exhaustion.
- **Isolated Backend:** Unbound is kept strictly internal. It is only accessible via the bridge network to the AdGuard container, preventing direct access from the host or network.

> [!WARNING]
> **AdGuard Web Admin Panel (Port 3000):**
> Since this configuration is deployed on a **local system**, port `3000` is bound to all network interfaces (`0.0.0.0`). Ensure you set a strong admin username and password during the initial setup to prevent unauthorized users on your local network from editing your DNS rules.

---

## Kubernetes Deployment
For deploying this stack on a Kubernetes (K8s) cluster instead of Docker Compose, please refer to the dedicated guide in the [`kubernetes/` directory](kubernetes/README.md).
