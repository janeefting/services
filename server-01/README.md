# server-01 (Home Server)

This server runs at home, sitting between the WireGuard VPN and the home LAN. It acts as both a
**subnet router** (for transparent access to all LAN devices) and an **HTTP reverse proxy** (for
nice URLs to NAS and other web services).

---

## Architecture

```
VPN Client
    │  connects to privatevpn.eefting.io
    ▼
vpc-01  (wg-easy — WireGuard server)
    │  WireGuard tunnel  10.8.0.0/24
    ▼
server-01  10.8.0.4  (this machine)
    │  ┌──────────────────────────────────────────┐
    │  │ IP forwarding + iptables MASQUERADE       │  ← routes 192.168.1.0/24 for all VPN peers
    │  └──────────────────────────────────────────┘
    │  ┌──────────────────────────────────────────┐
    │  │ Traefik (HTTP proxy)                      │  ← web UIs over VPN
    │  └──────────────────────────────────────────┘
    │  ┌──────────────────────────────────────────┐
    │  │ AdGuard Home (DNS)                        │  ← resolves *.home.eefting.io for VPN clients
    │  └──────────────────────────────────────────┘
    │
    ├──► NAS  192.168.1.50:5001  (Synology DSM — HTTPS)
    └──► Any other 192.168.1.x device
```

---

## Services

| Service      | Purpose                            | Config folder             |
|--------------|------------------------------------|---------------------------|
| Traefik      | HTTP reverse proxy to LAN services | `docker/traefik/`         |
| AdGuard Home | DNS server for VPN clients         | `docker/adguard/`         |

---

## Part 1 — WireGuard Subnet Routing

This is the most important step. It lets **any** VPN client reach **any** device on the home
LAN (192.168.1.0/24), including NAS file shares (SMB/NFS), not just web UIs.

### 1.1 — Enable IP forwarding on server-01

```bash
# Add to /etc/sysctl.conf
echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

### 1.2 — Add iptables MASQUERADE rule on server-01

Replace `eth0` with the name of the NIC connected to the home LAN (check with `ip link`).

```bash
sudo iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE
```

Make the rule persistent:

```bash
sudo apt install iptables-persistent -y
sudo netfilter-persistent save
```

Without MASQUERADE the NAS would receive packets from a `10.8.0.x` source address it cannot
route back to, so responses would be dropped.

### 1.3 — Update the peer config in wg-easy (vpc-01)

Open the wg-easy web UI at `https://wg-easy.eefting.io`, edit the **server-01 peer**, and
change its `AllowedIPs` from:

```
10.8.0.4/32
```

to:

```
10.8.0.4/32, 192.168.1.0/24
```

This tells wg-easy to route `192.168.1.0/24` traffic through server-01. Every VPN client that
reconnects will automatically receive this route.

> ⚠️ After saving in wg-easy, the server-01 WireGuard peer **must reconnect** (or have its
> WireGuard service restarted) so it picks up the new AllowedIPs:
> ```bash
> sudo systemctl restart wg-quick@wg0
> ```

---

## Part 2 — HTTP Reverse Proxy (Traefik)

Provides friendly URLs for the NAS web UI and any other HTTP/HTTPS services on the LAN.

Access via VPN is at `https://nas.home.eefting.io` → proxied to `https://192.168.1.50:5001`.

Traefik obtains a **real Let's Encrypt certificate** for each `*.home.eefting.io` domain using the
**DNS-01 challenge**. This challenge works without server-01 being publicly reachable — Traefik
creates a temporary TXT record in your DNS zone via your provider's API, Let's Encrypt validates
it, and the cert is issued. No port forwarding needed.

### Setup

```bash
# 1 — Create the shared Docker network (only once)
docker network create traefik

# 2 — Create the acme.json file with strict permissions (required by Traefik)
sudo mkdir -p /etc/docker/volumes/traefik
sudo touch /etc/docker/volumes/traefik/acme.json
sudo chmod 600 /etc/docker/volumes/traefik/acme.json

# 3 — Copy config files to their expected paths
sudo cp docker/traefik/traefik.yml          /etc/docker/volumes/traefik/traefik.yml
sudo cp docker/traefik/traefik_dynamic.yml  /etc/docker/volumes/traefik/traefik_dynamic.yml

# 4 — Set your DNS provider credentials
cp docker/traefik/.env.example docker/traefik/.env
#   Edit docker/traefik/.env with your actual API token/key.
#   Find your provider's variable names at:
#   https://doc.traefik.io/traefik/https/acme/#providers

# 5 — Update traefik.yml: set provider name and your email
#   certificatesResolvers.letsencrypt.acme.email
#   certificatesResolvers.letsencrypt.acme.dnsChallenge.provider

# 6 — Start Traefik
cd docker/traefik
docker compose up -d
```

### DNS

VPN clients need `nas.home.eefting.io` (and other `*.home.eefting.io` names) to resolve to
`10.8.0.4` (server-01's WireGuard IP).

**Option A — Public wildcard DNS record** *(simplest)*
Add an `A` record in your DNS provider:
```
*.home.eefting.io  →  10.8.0.4
```
This is publicly visible but only reachable when on the VPN.

**Option B — AdGuard Home on server-01** *(no public DNS exposure)*
See [Part 3](#part-3--dns-adguard-home) below.

---

## Part 3 — DNS (AdGuard Home)

Runs a DNS resolver on server-01 (`10.8.0.4:53`). VPN clients use it as their DNS server so
`*.home.eefting.io` resolves privately without any public DNS records.

### Setup

```bash
sudo mkdir -p /etc/docker/volumes/adguard/work
sudo mkdir -p /etc/docker/volumes/adguard/conf

cd docker/adguard
docker compose up -d
```

Open the first-run setup wizard at `http://10.8.0.4:3000` from a VPN-connected client.
After completing setup, the admin UI moves to port 80 (exposed via Traefik at
`http://adguard.home.eefting.io`).

### Add custom DNS rewrite in AdGuard

In AdGuard Home → **Filters → DNS rewrites**, add:

| Domain                 | Answer   |
|------------------------|----------|
| `*.home.eefting.io`    | `10.8.0.4` |

### Point VPN clients to this DNS server

In the wg-easy web UI (or in `wg-easy`'s environment config), set the DNS for VPN peers to:

```
10.8.0.4
```

Every VPN client will now automatically use AdGuard as its DNS resolver.

---

## Adding More Home Services

To expose another LAN service (e.g., a router admin UI at `192.168.1.1:80`), add a router and
service block to `traefik_dynamic.yml`:

```yaml
http:
  routers:
    router:
      rule: "Host(`router.home.eefting.io`)"
      service: router
      entryPoints:
        - websecure
      tls:
        certResolver: letsencrypt

  services:
    router:
      loadBalancer:
        servers:
          - url: "http://192.168.1.1:80"
```

Then add the DNS rewrite `router.home.eefting.io → 10.8.0.4` in AdGuard (or add a DNS record
if using the public DNS option). No container restart needed — Traefik watches the file.
