# Inbounds — do it yourself

[فارسی — نسخه فارسی](03-inbounds.fa.md)

Create three VLESS inbounds in [3X-UI](https://github.com/MHSanaei/3x-ui). Values below are exact; replace examples (`t.example.dpdns.org`, `<secret-path>`, `<clean-ip>`) with your own. Generate all keys, UUIDs, and Short IDs fresh in your panel. Never copy keys from screenshots or documents.

Common to all three: encryption/decryption `none`, address blank (listen all IPs), share address strategy `Inbound listen`, exclude from subscriptions OFF, total flow 0, traffic reset Never, sniffing enabled (`http, tls, quic, fakedns`, routeOnly true), sockopt OFF, no TCP/UDP masks.

## Inbound 1 — `Vless-WS-TLS`, port 2053 (main SNI method)

1. Panel → Inbounds → Add Inbound. Remark `Vless-WS-TLS`, protocol VLESS, port `2053`, enable ON.
2. **Basics:** Disable XTLS flow ON (WebSocket does not use Vision).
3. **Protocol:** Decryption `none`, Encryption `none`. Never press Generate here; TLS already encrypts.
4. **Stream:** Transmission `WebSocket`, Proxy Protocol OFF, Host `t.<your-domain>`, Path `/<secret-path>` (long random), Heartbeat Period `30`, Headers none, Sockopt OFF, TCP Masks none.
5. **Security:** `TLS`, SNI `t.<your-domain>`, Cipher Suites `Auto`, Min/Max Version `1.2` / `1.3`, uTLS `chrome`, ALPN `http/1.1` only, Curve Preferences empty, Reject Unknown SNI OFF, Disable System Root OFF, Session Resumption OFF, certificate file paths = fullchain + privkey for the `t` domain, OCSP Stapling `0`, One Time Loading OFF, Usage `encipherment`, ECH fields empty, Pinned/Verify fields empty.
6. **Sniffing:** enabled, http/tls/quic/fakedns, routeOnly ON.
7. Add your client. Save.

**Verify:** inbound enabled, [Xray](https://github.com/XTLS/Xray-core) running, a plain subscription config for this inbound connects in chain mode first (proves server correctness before direct tests).

## Inbound 2 — `VLESS-TCP-REALITY`, port 443 (stable exit)

1. Add Inbound. Remark `VLESS-TCP-REALITY`, VLESS, port `443`, enable ON.
2. **Basics:** Disable XTLS flow OFF.
3. **Protocol:** Decryption/Encryption `none`, no fallbacks. Clients use flow `xtls-rprx-vision`.
4. **Stream:** Transmission `RAW`, Proxy Protocol OFF, HTTP Obfuscation OFF (header `none`), Sockopt OFF, TCP Masks none.
5. **Security:** `Reality`, Show OFF, Xver `0`, uTLS `chrome`, Target `aws.amazon.com:443`, SNI single `aws.amazon.com`, Max Time Diff `0`, Min/Max Client Ver empty, generate key pair + Short IDs in panel, ML-DSA fields empty, Limit Fallback all `0`.
   - Why Amazon: if your VPS is on AWS, AWS IP + Amazon SNI is a consistent story. On another provider, pick a feasible target with an exact certificate that matches your IP owner's story; use the panel's Find Targets scan and prefer exact-certificate, TLS 1.3, h2 targets.
6. **Keep REALITY working (RealityWatch):** Replace automatically ON, spares in order `www.amazon.com:443`, `www.microsoft.com:443`, `www.samsung.com:443` (adjust family to your provider story). Avoid targets whose certificate name does not match.
7. **Sniffing:** standard ON, routeOnly true. Save.

**Verify:** RealityWatch status healthy, target reachable, client connects on Irancell firewall or in chain.

## Inbound 3 — `Vless-XHTTP-REALITY`, port 8443 (test)

1. Add Inbound. Remark `Vless-XHTTP-REALITY`, VLESS, port `8443`, enable ON.
2. **Basics:** Disable XTLS flow ON.
3. **Protocol:** `none` / `none`, clients empty flow.
4. **Stream:** Transmission `XHTTP`, Host empty, Path `/<secret-path>`, Mode `stream-up`, Stream-Up Server `20-80`, Padding Bytes `100-1000`, everything else default/OFF (XMUX OFF, separate download OFF, masks none).
5. **Security:** Reality, same target/SNI/spare order as Inbound 2, ML-DSA empty, uTLS `chrome`.
6. **Sniffing:** standard ON. Save.

**Verify:** connects in chain. Direct survival is a separate test; XHTTP settings live inside Reality encryption, so stream tweaks cannot fix a killed handshake.

## Subscription and clients

1. Enable the subscription server (raw + JSON + Clash) on its own port.
2. Create clients, attach to inbounds, set per-client IP/traffic limits if you share.
3. Give each client only their own subscription link.
4. After any change to encryption, header type, SNI, or target, every client must update subscription once; old configs break by design.

## If it fails

| Symptom | Cause → fix |
|---|---|
| Xray will not start | Port conflict or bad cert path; read panel Xray log |
| WS connects in chain, dead direct | Shape/IP filtering; continue to SNI setup, do not randomly tweak stream settings |
| Reality target check fails | Target blocked/down; RealityWatch spare or manual Find Targets |
| Clients broken after cleanup | They did not update subscription |

Next: [SNI method setup](04-sni-method-setup.md).

