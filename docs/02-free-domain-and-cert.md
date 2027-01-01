# Free domain and certificate — do it yourself

[فارسی — نسخه فارسی](02-free-domain-and-cert.fa.md)

Goal: your own domain, DNS you control, and a real certificate for the `t` subdomain used by the WS-TLS inbound.

![Domain and certificate: DigitalPlat free dpdns.org domain, Cloudflare DNS only, Let's Encrypt certificate on VPS](../images/domain-certificate.jpg)

## Prerequisites

- A VPS with a public IPv4 address and root/sudo SSH access.
- Ports open in the VPS firewall: 80 (certificate issuance), 443, 8443, 2053, your panel port, subscription port.
- A [3X-UI](https://github.com/MHSanaei/3x-ui) panel installed (or install it first from its official project; set a panel port and secret base path, keep them private).

## Step 1 — Register a free domain at DigitalPlat

1. Go to [DigitalPlat](https://domain.digitalplat.org) FreeDomain: `domain.digitalplat.org`.
2. Create an account. Real contact details and possibly GitHub verification may be asked.
3. Register a free delegated subdomain. Prefer **`dpdns.org`** because it is on the Public Suffix List, so [Cloudflare](https://www.cloudflare.com) accepts it as a real zone.
4. Choose a short random label, not your name or identity. Example shape: `example.dpdns.org` (yours will differ).
5. Note the term: free domains have an expiry and a renewal window. Put the renewal date in your calendar; a lapsed domain kills the method.

## Step 2 — Put DNS on Cloudflare

1. Create a free Cloudflare account.
2. Add your domain as a zone (Free plan). Cloudflare shows two nameservers.
3. In DigitalPlat, set those two nameservers as the external nameservers for your domain.
4. Wait until the Cloudflare zone status is **Active**.
5. In Cloudflare DNS, create exactly one record for this method:
   - Type: `A`
   - Name: `t`
   - IPv4 address: your VPS IP
   - Proxy status: **DNS only (grey cloud)** — never proxied/orange for this method
6. Do not add origin rules or cache rules. They are not needed and CDN-fronted variants tested dead direct.

**Verify:** from any network, `t.<your-domain>` resolves to your VPS IP, and only that IP.

## Step 3 — Issue the certificate on the VPS

Issue a [Let's Encrypt](https://letsencrypt.org) certificate for the `t` subdomain on the VPS itself. Example with [certbot](https://certbot.eff.org) standalone (stop anything on port 80 first, or use your panel's ACME flow):

```bash
sudo apt update && sudo apt install -y certbot
sudo certbot certonly --standalone -d t.<your-domain>
```

Certificate files land under `/etc/letsencrypt/live/t.<your-domain>/` (`fullchain.pem` and `privkey.pem`). If your panel manages certificates in its own directory, copy or issue them there; what matters is the WS-TLS inbound points at the fullchain and privkey files for the `t` name.

Set up renewal so [Xray](https://github.com/XTLS/Xray-core) reloads after renewal, for example a certbot deploy hook that restarts x-ui/Xray:

```bash
sudo certbot renew --dry-run
```

**Verify:** dry-run succeeds, and you know which command reloads Xray on your system.

## ⚠️ Critical rule: do NOT set this certificate for the panel

The `t` domain certificate is **only for the WS-TLS inbound**. Do not set it as the panel certificate and do not set it as the subscription certificate. Panel/subscription keep their own setup. Mixing them exposes your panel behind a name that must stay clean and breaks the separation this method relies on.

## If it fails

| Symptom | Cause → fix |
|---|---|
| Cloudflare zone stuck Pending | Nameservers not set at DigitalPlat, or propagation wait |
| `t` record resolves to Cloudflare IPs | Record is proxied; switch to DNS only |
| Certbot challenge fails | Port 80 blocked, or DNS not pointing at VPS yet |
| Browser TLS error on `t` name | Certificate name mismatch; reissue for exact `t` subdomain |

Next: [Inbounds](03-inbounds.md).

