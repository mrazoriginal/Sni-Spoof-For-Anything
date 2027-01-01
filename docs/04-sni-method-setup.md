# SNI method setup — do it yourself

[فارسی — نسخه فارسی](04-sni-method-setup.fa.md)

Prerequisites: [domain + certificate](02-free-domain-and-cert.md) done, [WS-TLS inbound](03-inbounds.md) created and proven in chain mode, [PattN](https://github.com/patterniha/PattN) or [PattNG](https://github.com/patterniha/PattNG) installed on your phone.

## Step 1 — Find a clean IP

A clean IP is an address your ISP does not block for this shape. Rules:

- Test from your own line. Haraval firewall and Irancell firewall differ; an IP clean on one can be dead on the other.
- Ping-clean does not prove TLS/WebSocket usable. The real test is the full config connecting and passing traffic.
- Expect clean IPs to die. Keep a short list of tested spares.


### Clean IP we found — and how to find yours

The clean IP used in testing was found by scanning candidate CDN anycast addresses from the test line itself and keeping only addresses that completed the full TLS + WebSocket + traffic test, not just ping. A working clean IP is per-ISP: one found on Haraval firewall may be dead on Irancell firewall and the reverse.

Tested clean IP / range:

```text
188.114.99.0
dialMode=Decoy222.auto.chatgpt.com
```

Use `188.114.99.0` as the clean-IP starting point / scan range for your line, with the decoy value above. Clean IPs die and are per-ISP, so if this one is dead on your line, find yours like this:

1. Take candidate clean-IP ranges from community clean-IP scanners/tools for your ISP, or addresses your existing resistant configs already use.
2. Test each candidate as the `SNI-WS` address with your `t` domain SNI/Host and the `dialMode` decoy appended.
3. Keep only candidates that connect, pass upload + download, and stay stable 10 minutes at peak hour.
4. Save 3-5 spares privately. When the active one dies, swap `dest` (Step 5) instead of rebuilding.

## Step 2 — Set the clean IP as External Proxy

![External Proxy example: remark, dest clean IP, port 2053, forceTls tls](../images/external-proxy.jpg)

In current [3X-UI](https://github.com/MHSanaei/3x-ui) versions this has no UI field; it lives in the Advanced tab JSON.

1. Panel → Inbounds → `Vless-WS-TLS` → Edit → **Advanced** tab.
2. Scroll to the bottom, find `externalProxy`.
3. Set exactly one entry:

```json
"externalProxy": [
  {
    "remark": "SNI-WS",
    "dest": "<clean-ip>",
    "port": 2053,
    "forceTls": "tls"
  }
]
```

4. Keep quotes and commas exact. Save Changes.

This only changes the address written into generated config links. It does not proxy traffic and does not change server routing.

**Verify:** update subscription in Patt; a config named with `SNI-WS` appears, addressed to the clean IP, SNI/Host still your `t` domain.

## Step 3 — Append the Patt decoy parameter

![Patt steps: update subscription, append dialMode decoy, connect direct with chain off](../images/patt-steps.jpg)

1. In Patt, clone/edit the `SNI-WS` config.
2. Append exactly, capital D:

```text
dialMode=Decoy222.auto.chatgpt.com
```

3. Connect direct, chain off, on Haraval firewall first.

**Verify:** connects, exit IP is your VPS, speed usable, session stable at least 10 minutes including upload.

## Step 4 — The 48-hour survival test

A same-hour success proves little; shapes get classified. Use the config normally and retest at 24h and 48h, peak hour included, Haraval firewall and Irancell firewall separately. Surviving 48h on your line is the pass mark. If it dies, change one variable at a time: clean IP first, then decoy name class, then path. Do not rebuild everything at once.


## Clean combos — tested address + dialMode pairs

Add all of these as External Proxy entries on the WS-TLS inbound (port 2053, Force TLS `tls`). Use the remark exactly: it tells you which `dialMode` to append manually in Patt after updating subscription. Test each direct on your line and keep the survivors; clean combos die and are per-ISP.

| Address | dialMode | Remark |
|---|---|---|
| `188.114.99.0` | `Decoy222.auto.chatgpt.com` | `SNI-188-dialMode-chatgpt` |
| `188.114.99.0` | `Decoy222.auto.hcaptcha.com` | `SNI-188-dialMode-hcaptcha` |
| `images.chesscomfiles.com` | `Decoy222.auto.images.chesscomfiles.com` | `SNI-chesscom-dialMode-chesscomfiles` |
| `grok.com` | `Decoy222.auto.grok.com` | `SNI-grok-dialMode-grok` |
| `chatgpt.com` | `Decoy222.auto.chatgpt.com` | `SNI-chatgpt-dialMode-chatgpt` |
| `162.159.229.194` | `Decoy222.auto.hcaptcha.com` | `SNI-162-229-dialMode-hcaptcha` |
| `103.21.244.78` | `Decoy222.auto.hcaptcha.com` | `SNI-103-244-dialMode-hcaptcha` |
| `198.41.211.129` | `Decoy222.auto.hcaptcha.com` | `SNI-198-41-dialMode-hcaptcha` |
| `162.159.0.83` | `Decoy222.auto.hcaptcha.com` | `SNI-162-0-dialMode-hcaptcha` |
| `108.162.195.120` | `Decoy222.auto.hcaptcha.com` | `SNI-108-162-dialMode-hcaptcha` |

Template link shape (replace UUID, domain, and path with your own):

```text
vless://<uuid>@<address>:2053?encryption=none&security=tls&sni=t.example.dpdns.org&fp=chrome&alpn=http%2F1.1&dialMode=Decoy222.auto.<decoy>&type=ws&host=t.example.dpdns.org&path=%2F<secret-path>#<remark>
```

## Step 5 — When the clean IP dies

1. Test a spare clean IP from your line.
2. Panel → `Vless-WS-TLS` → Edit → Advanced → change only `dest` in `externalProxy` → Save.
3. Update subscription in Patt, re-append `dialMode`, retest direct.

## If it fails

| Symptom | Cause → fix |
|---|---|
| `SNI-WS` config missing | External Proxy JSON invalid or subscription not updated |
| Connects in chain only | Clean IP or shape filtered direct; new clean IP, check `dialMode` spelling |
| TLS error | SNI/Host/cert mismatch; recheck Step 2 values against certificate name |
| Works Irancell firewall, dead Haraval firewall | Normal line difference; Haraval firewall needs clean IP + decoy exactly right, or use backups |

Backups: [MeshGate and proxy chain](05-backups-meshgate-and-chain.md). Dead paths to avoid: [What doesn't work](06-what-doesnt-work.md).

