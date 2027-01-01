# How the SNI method works

[فارسی — نسخه فارسی](01-sni-method-how-it-works.fa.md)

## The problem in simple words

DPI (deep packet inspection) does not only block IP addresses. It also kills connections by **shape**: how the handshake looks, which SNI (server name) is sent, which port, which protocol fingerprint. A clean VPS IP can still fail direct because the connection shape is recognized and dropped.

That is why a standard Reality config can be dead on Haraval firewall, alive on Irancell firewall, and alive in a chain — same server, same IP, different shape and path.

## The pieces

1. **Clean IP address** — the client dials an IP that your ISP does not block. In the panel this is set as an External Proxy destination, so generated configs carry the clean IP as their address. It only changes the address written into config links; it does not proxy traffic on the server.
2. **Your own domain + real certificate** — TLS SNI and WebSocket Host are your `t` subdomain (example: `t.example.dpdns.org`), with a real [Let's Encrypt](https://letsencrypt.org) certificate for that name. The server can prove it owns the name.
3. **WebSocket transport with secret path** — inside TLS, the client opens a WebSocket to a secret path. Outside observers see a TLS session; the path is encrypted.
4. **Patt `dialMode` decoy** — in [PattN](https://github.com/patterniha/PattN)/PattNG, appending `dialMode=Decoy222.auto.chatgpt.com` to the config shapes how the client dials, using a whitelisted decoy name class. This parameter is Patt-specific; panels cannot generate it for you, so it is appended manually.
5. **Your VPS as exit** — traffic exits from your own server. That is the speed/control catch versus the normal shared SNI method.

## What DPI sees

- A TLS connection to an IP, SNI = your domain, ALPN `http/1.1`, browser-like fingerprint (`chrome` uTLS).
- Encrypted WebSocket traffic after the handshake.
- It does **not** see: VLESS UUID, WebSocket path, inner destinations (with sniffing/route rules on the server side only).

Compare Reality: the handshake impersonates a big site's TLS, but the destination IP, SNI, and shape together can still be classified, especially when the SNI does not match the IP owner (for example a Google name on a cloud VPS IP). Consistency matters: name, certificate, IP owner, and shape should tell one plausible story.

## Why each piece must match

| Piece | If it mismatches |
|---|---|
| Clean IP blocked on your ISP | Connection never starts; test per ISP, Haraval firewall ≠ Irancell firewall |
| SNI ≠ certificate name | TLS errors or easy classification |
| Host header ≠ SNI/domain | WebSocket upgrade rejected or suspicious |
| ALPN includes `h2` | WebSocket upgrade breaks; use `http/1.1` only |
| No `dialMode` decoy | Plain WS-TLS shape, easier to kill on strict lines |
| Secret path leaked | Anyone can probe your inbound; rotate the path |

## What this method is not

- Not a CDN front: no [Cloudflare](https://www.cloudflare.com) proxying in the path; DNS record is DNS-only.
- Not ECH: ECH methods were tested dead on the test lines.
- Not fragment: fragment methods were tested dead on the test lines.
- Not permanent: clean IPs die, shapes get classified. Keep [backups](05-backups-meshgate-and-chain.md) ready and read [what doesn't work](06-what-doesnt-work.md) before improvising.

Next: [Free domain and certificate](02-free-domain-and-cert.md).

