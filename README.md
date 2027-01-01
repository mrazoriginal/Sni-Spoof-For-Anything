# VPS SNI Method — Documentation

[فارسی — نسخه فارسی](README.fa.md)

## فارسی

نسخه فارسی این مستندات در فایل [README.fa.md](README.fa.md) قرار می‌گیرد. ترجمه فارسی هر سند از بالای همان سند لینک شده است.

A documentation project for **VPS owners** who want a hard-to-filter VPN setup on their own server, tested against real DPI (deep packet inspection) filtering.

> **Who is this for?** People who own a VPS and run a panel such as [3X-UI](https://github.com/MHSanaei/3x-ui) on it. The normal SNI method works too, but running it on your own VPS is the catch that increases speed and control: your own exit, your own domain and certificate, no shared donated relays. If you do not own a VPS, other methods exist for normal users; this repository is not for you.

## What works now

Three VLESS inbounds on one VPS:

| Inbound | Port | Shape | Role |
|---|---|---|---|
| `Vless-WS-TLS` | 2053 | VLESS + WebSocket + TLS, clean-IP address, Patt `dialMode` decoy | **Main method: the SNI method** |
| `VLESS-TCP-REALITY` | 443 | VLESS + RAW TCP + Reality + Vision flow | Stable exit, chain second hop |
| `Vless-XHTTP-REALITY` | 8443 | VLESS + XHTTP + Reality, stream-up | Test inbound |

Tested line results (Haraval firewall vs Irancell firewall):

| Inbound | Haraval firewall direct | Irancell firewall direct | In proxy chain |
|---|---|---|---|
| WS-TLS SNI method | ✅ Works | ✅ Works | ✅ Works |
| TCP Reality | ❌ Filtered | ✅ Works | ✅ Works |
| XHTTP Reality | ❌ Dead in tests | ✅ Works | ✅ Works |

Backups when direct dies: [MeshGate](https://github.com/mrazoriginal/MeshGate-VPN) ([Tailscale](https://tailscale.com) exit node) and a normal proxy chain. See [Backups](docs/05-backups-meshgate-and-chain.md).

## Read in this order

1. [How the SNI method works](docs/01-sni-method-how-it-works.md) — understand before building
2. [Free domain and certificate](docs/02-free-domain-and-cert.md) — do it yourself, step by step
3. [Inbounds](docs/03-inbounds.md) — create the three inbounds, tab by tab
4. [SNI method setup](docs/04-sni-method-setup.md) — clean IP, Patt steps, survival test
5. [Backups: MeshGate and proxy chain](docs/05-backups-meshgate-and-chain.md)
6. [What doesn't work](docs/06-what-doesnt-work.md) — detailed dead paths, save yourself the time

## Honest limits

- Nothing is unfilterable. A working config can die within ~48 hours; the 48-hour survival test is the real pass mark.
- Results depend on your ISP and line. Haraval firewall and Irancell firewall behave differently; test on your own line.
- A free domain can be paused or revoked. Keep backups ready.
- This is documentation only. It does not operate a VPN service and contains no servers, accounts, or client configs.
- Check your local laws and your provider's terms before use.

## Safety

Never share screenshots of panel Security/Advanced tabs, private keys, UUIDs, secret paths, panel links, or subscription links. All values in this repo are generic examples (`t.example.dpdns.org`, `<clean-ip>`, `<secret-path>`) that you replace with your own. See [SECURITY.md](SECURITY.md).

## Contributing / License

See [CONTRIBUTING.md](CONTRIBUTING.md) and [LICENSE](LICENSE).

