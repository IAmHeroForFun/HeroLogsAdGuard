# Kubernetes Deployment Guide

This guide details how to deploy the AdGuard Home + Unbound DNS stack onto a Kubernetes cluster.

## Deployment Steps

### 1. Apply Manifests
Deploy the resource configurations to your cluster using `kubectl`:

```bash
# 1. Create the dedicated namespace
kubectl apply -f namespace.yaml

# 2. Setup the persistent volume claims
kubectl apply -f pvc.yaml

# 3. Launch Unbound recursive resolver
kubectl apply -f unbound.yaml

# 4. Launch AdGuard Home service
kubectl apply -f adguard.yaml
```

*Alternatively, you can apply them all at once:*
```bash
kubectl apply -f .
```

### 2. Verify Status
Ensure the pods are running correctly:
```bash
kubectl get pods -n dns-stack -o wide
```

### 3. Retrieve DNS Server External IP
Identify the External IP assigned to the AdGuard LoadBalancer service:
```bash
kubectl get svc -n dns-stack
```

### 4. Configuration (Post-Install)
1. Navigate to the AdGuard Web Setup interface at `http://<LoadBalancer-IP>:3000` on your browser.
2. Complete the initial setup wizard (setting up username, password, etc.).
3. Once logged into the dashboard, go to **Settings -> DNS settings**.
4. In the **Upstream DNS servers** box, point to the internal Unbound service IP:
   ```
   unbound-service.dns-stack.svc.cluster.local:53
   ```
5. Click **Save** and test the upstream connection.

---

## Technical Notes

- **Preserving Client IPs:** The AdGuard Service is configured with `externalTrafficPolicy: Local`. This ensures Kubernetes routes traffic directly to the node hosting the AdGuard pod without performing Source NAT (SNAT), allowing AdGuard Home logs to display the real client IPs instead of node IPs.
- **Port 53 Security (AWS/Firewalls):** Keep standard DNS port `53` closed in external host firewalls (e.g. AWS Lightsail firewall) to prevent acting as a public open DNS resolver. You should only expose:
  - DNS-over-TLS (DoT): Port `853`
  - DNS-over-QUIC (DoQ): Port `784`
  - AdGuard Web Admin Interface: Port `3000` (or behind a secure reverse proxy/VPN).
- **Persistence:** Volume claims mapped in `pvc.yaml` ensure statistics, logs, and filtering rule databases remain intact when pods are recreated or rescheduled.
