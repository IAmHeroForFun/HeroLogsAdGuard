# AdGuard Home + Unbound DNS Stack

This repository contains the configuration for a privacy-focused, hardened DNS resolution stack featuring **AdGuard Home** and **Unbound**, tuned for a 2 GB cloud VM (e.g., AWS Lightsail / EC2 `t3.small`).

## Architecture Overview

```mermaid
graph TD
    Client["Client Device (DoT / DoH / DoQ)"] -->|"Port 853 (DoT/DoQ) or 443 via Reverse Proxy (DoH)"| AdGuard["AdGuard Home: 172.20.0.11"]
    AdGuard -->|Ad/Tracker Filtering| Filter{Blocked?}
    Filter -->|Yes| Block[Null IP / Block Page]
    Filter -->|No| Unbound["Unbound Resolver: 172.20.0.10"]
    Unbound -->|Recursive Query| RootDNS[Root & TLD DNS Servers]
```

1. **AdGuard Home** acts as the front-end DNS resolver. It terminates encrypted DNS (DoT/DoQ directly, DoH via a host reverse proxy on `127.0.0.1:8081`), filters ads/trackers, and logs queries.
2. **Unbound** acts as the internal recursive resolver (`172.20.0.10:53`), resolving non-blocked domains directly from authoritative Root/TLD DNS servers.

---

## Network & Port Configuration

The stack runs on an isolated IPv4 Docker bridge network (`dnsnet`, subnet `172.20.0.0/24`).

### Service Port Map

| Service | Host Binding | Container Port | Protocol | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **AdGuard** | `127.0.0.1:53` | `53` | TCP/UDP | Local-only plain DNS (prevents open-resolver abuse) |
| **AdGuard** | `0.0.0.0:853` | `853` | TCP | DNS-over-TLS (DoT) |
| **AdGuard** | `0.0.0.0:853` | `853` | UDP | DNS-over-QUIC (DoQ) |
| **AdGuard** | `0.0.0.0:784` | `784` | UDP | Legacy DNS-over-QUIC (DoQ) |
| **AdGuard** | `127.0.0.1:8081` | `80` | TCP | Web Admin UI & DoH behind host reverse proxy |
| **AdGuard** | `127.0.0.1:3000` | `3000` | TCP | Initial Setup Wizard (localhost only) |
| **Unbound** | Internal only | `53` | TCP/UDP | Upstream recursion (`172.20.0.10:53`) |

---

## Setup & Lightsail Deployment

### 1. Initialize Unbound Config
`unbound/` is gitignored so your live records and keys stay local. Copy the tracked template before starting:
```bash
mkdir -p unbound
cp unbound.conf.example unbound/unbound.conf
touch unbound/a-records.conf unbound/srv-records.conf unbound/forward-records.conf
```

### 2. Configure AdGuard Home (`adguard/conf/AdGuardHome.yaml`)
When running behind a host reverse proxy (Nginx/Caddy) and Unbound on Lightsail, ensure these settings are applied in `adguard/conf/AdGuardHome.yaml`:

- **Enable reverse-proxied DoH** (safe since `8081` is bound to `127.0.0.1` behind TLS-terminating Nginx/Caddy):
  ```yaml
  http:
    doh:
      insecure_enabled: true
  ```
- **Trust the Docker bridge for DoH (`X-Forwarded-For`)**:
  ```yaml
  trusted_proxies:
    - 127.0.0.0/8
    - ::1/128
    - 172.20.0.0/24
  ```
- **Use Unbound as primary upstream (move public DoT/DoH to `fallback_dns`)**:
  ```yaml
  upstream_dns:
    - 172.20.0.10:53
  fallback_dns:
    - tls://dns.quad9.net
    - https://dns.cloudflare.com/dns-query
  upstream_mode: parallel
  ```
- **TLS / DoT / DoQ**:
  - Set `strict_sni_check: false` unless using a wildcard certificate (`*.dns.omvihub.in`) and all clients send SNI.
  - Set `port_dns_over_quic: 853` if using DoQ.
- **Allowed Clients**:
  - Keep ClientIDs (`redmi`, `moto`, etc.) for DoT/DoH; avoid listing dynamic ISP IPs since port `53` is bound to `127.0.0.1`.
- **Performance Tuning (2 GB / 2 vCPU host)**:
  - Set `dns.cache_optimistic: true` and `dns.cache_size: 33554432` (32 MB) for sub-millisecond cached responses.
  - Set `clients.runtime_sources.whois: false` to skip unnecessary WHOIS lookups.

### 3. Firewall Rules (AWS Lightsail / EC2)
- **Allow**: `853/tcp` (DoT), `853/udp` & `784/udp` (DoQ), `443/tcp` (DoH via reverse proxy).
- **Close**: TCP/UDP `53` and `3000` from `0.0.0.0/0`. If you ever need plain DNS on port `53` remotely, route it over **Tailscale** or **WireGuard** rather than opening port `53` to the internet.

---

## Operations & Troubleshooting

```bash
# Start / recreate the stack
docker compose up -d

# Check container status & Unbound healthcheck
docker compose ps

# View live logs (Unbound logs SERVFAILs to stderr)
docker compose logs -f unbound adguard

# Test Unbound directly
docker exec unbound drill @127.0.0.1 -p 53 example.com

# Test AdGuard locally
dig @127.0.0.1 example.com
```

---

## Security & System Hardening

- **No Privilege Escalation**: Both services run with `security_opt: [no-new-privileges:true]`.
- **Resource Constraints**: Memory limits (`512m` for AdGuard Home, `384m` for Unbound) and matching Unbound cache sizes (`64m` msg / `128m` rrset) prevent OOM kills on a 2 GB host.
- **Healthcheck Ordering**: `adguard` waits for `unbound` to pass its `drill` healthcheck (`condition: service_healthy`).
- **Log Rotation Limits**: `json-file` logging is capped at 3 rotated files of 10 MB each per container.
