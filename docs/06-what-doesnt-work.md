# What doesn't work — detailed dead paths

[فارسی — نسخه فارسی](06-what-doesnt-work.fa.md)

This page exists so you do not spend your nights walking paths already tested dead. "Dead" means tested on real filtered lines (Haraval firewall + Irancell firewall) and failed direct, unless noted. Your line may differ; demand evidence before retrying.

## ECH methods ❌

Encrypted Client Hello hides SNI in theory. In practice on the test lines, ECH-based configs were dead. Browser ECH traces can pass while VPN configs still die; do not confuse a browser test with a working config. Panel ECH helpers ([Cloudflare](https://www.cloudflare.com) dynamic ECH, local ECH keys) do not change this. Leave ECH fields empty.

## Fragment / F&F ❌

TLS ClientHello fragmentation with fingerprint tweaks was tested dead on the test lines. Community recipes (tlshello packets, unsafe fingerprint, custom cipher suites) did not survive. Do not build your main method on fragment.

## Cloudflare CDN fronts ❌

Proxied (orange-cloud) XHTTP/WS inbounds behind Cloudflare: verified working **in chain**, filtered **direct**. Visible SNI fronts burn fast, Cloudflare ranges are throttled on some ISP groups, and proxying VPN traffic risks the Cloudflare account under its terms. The working setup uses Cloudflare for DNS only, grey cloud.

## Cloudflare Pages / workers.dev fronts ❌

Pages front: abandoned after testing direction proved wrong for direct-to-VPS goals. workers.dev: filtered, SNI fronting impossible, donated egress relays unreliable. Do not build on workers.dev.

## Gcore / CloudFront fronts ⚠️

[Gcore](https://gcore.com): debug/edge reachability suspect-filtered in tests. [CloudFront](https://aws.amazon.com/cloudfront/): technically possible (WebSocket distribution, origin tricks), but viewer SNI is visible and blockable, free tier ends and billing begins, origin is plain HTTP unless you add encryption, and every IP rotation means editing the distribution and waiting for deployment. Parked, not recommended as main.

## Host automation for `dialMode` ❌

Idea: panel Host with `sockoptParams` containing `dialMode`, so subscriptions deliver it automatically. Tested and deleted. Why it fails:

- JSON subscriptions strip `sockopt` from stream settings, so `dialMode` never arrives.
- Excluding the Host from raw subscriptions means it appears in neither format.
- Subscription download itself was fine; only the parameter never landed.

Manual Patt append is the method. Do not recreate Host automation expecting a different result.

## Google/YouTube SNI lists on Reality ⚠️

Long lists of Google-family SNIs with a Google target look clever and classify easily: heavily abused face, YouTube names filtered in some regions, and a Google name on a cloud VPS IP is a story mismatch. One target, one matching SNI, consistent with your IP owner (Amazon family on AWS) tested cleaner. Also avoid spare targets whose certificate name does not match the hostname.

## Extra disguises on Reality ⚠️

- **VLESS encryption (MLKEM) on top of Reality:** Reality already encrypts/authenticates. Extra layer = bigger, more distinctive handshake, worse client compatibility, no anti-filter gain. Set `none`.
- **HTTP header obfuscation on RAW Reality:** fake plain-HTTP disguise conflicts with Reality's TLS disguise. Header `none`.
- **ML-DSA seed/verify:** extra distinctive material, cleared in cleanup with no loss.

Clean standard shapes survive better than stacked disguises.

## Server-side TCP/UDP masks ❌

Masks/fragment-style tricks belong on the client side, on cloned test configs. Putting masks on a server inbound breaks normal clients and does not change what DPI sees on the way in. Leave masks empty.

## MasterDnsVPN ⚠️ emergency only

DNS tunneling works when almost nothing else does, at emergency speed, TCP-only, easy to spot, and it needs NS delegation. Never put it on your main domain: a ban there kills your panel, subscription, and configs together. Throwaway domain only, last resort only, not a daily method.

## Panel switching for anti-DPI ❌

[Hiddify](https://github.com/hiddify/Hiddify-Manager), [PasarGuard](https://github.com/PasarGuard/panel), [S-UI](https://github.com/alireza0/s-ui), [Marzban](https://github.com/Gozargah/Marzban) and friends do not generate Patt-specific anti-DPI parameters. The resistant part lives client-side in Patt; your panel is the stable exit. Switching panels does not fix filtering and risks your working Reality port.

## Outside-Iran testers ⚠️

Sites like check-host.net test from outside your country. They cannot connect to your VPN, cannot relay traffic, and cannot find you a clean IP for your ISP. Never paste your VPS IP, panel link, or subscription link into them.

## The pattern

Every dead path above shares a flaw: visible/blockable name, mismatched story, extra distinctive bytes, dependence on a third party you do not control, or a parameter that never reaches the client. The working method is boring on purpose: your domain, your certificate, clean IP, standard WebSocket+TLS shape, one Patt decoy parameter, your VPS exit.

