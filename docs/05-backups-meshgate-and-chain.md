# Backups: MeshGate and proxy chain

[فارسی — نسخه فارسی](05-backups-meshgate-and-chain.fa.md)

Direct methods die. These two backups keep you connected while you fix the main method. Neither replaces it: MeshGate is an exit-node backup, the chain depends on a first hop you do not control.

![Backups: MeshGate Tailscale exit node and proxy chain with resistant first hop and VPS second hop](../images/backups.jpg)

## Backup 1 — MeshGate (Tailscale exit node)

MeshGate is documented in its own repository: [mrazoriginal/MeshGate-VPN](https://github.com/mrazoriginal/MeshGate-VPN). Follow it there; summary of the idea:

1. Install [Tailscale](https://tailscale.com) on your VPS.
2. Enable IP forwarding, open the needed firewall ports (including UDP 41641 where possible).
3. Advertise the VPS as an exit node (`tailscale set --advertise-exit-node`).
4. Approve the exit node in the Tailscale admin console (only the tailnet admin can do this).
5. On clients, select the VPS exit node.

Also use Tailscale for admin SSH to the VPS instead of exposing SSH publicly. Verify: with the exit node selected, your public IP is the VPS IP; with it off, it is not.

## Backup 2 — Normal proxy chain

A proxy chain means: your app connects to a resistant **first hop**, and through it to your VPS config as **second hop/exit**. You can make a normal proxy chain in **any V2Ray-compatible app**, for example [PattN](https://github.com/patterniha/PattN) or [PattNG](https://github.com/patterniha/PattNG).

Do it yourself:

1. Get or create a working first-hop config in your app (a config that connects direct on your line today).
2. Import your VPS Reality config (from your subscription) as the second config.
3. In the app's proxy chain settings, set: first hop = the resistant config, second hop = your VPS Reality config. Exact menu names differ per app; look for "proxy chain".
4. Connect. **Verify:** exit IP is your VPS IP, and turning the chain off (VPS config alone) fails or behaves as your direct tests showed.

Important limits:

- Subscription links cannot encode the chain. Chaining is a client-app feature; each user sets it in their own app.
- A panel outbound cannot be a first hop. Outbounds act after a client reaches your VPS, which is exactly the step filtering blocks.
- First hops are disposable. When one dies, replace the first hop only; your VPS second hop stays stable.

## Which backup when

| Situation | Use |
|---|---|
| Main SNI method dead, first hop alive | Proxy chain |
| No first hop, Tailscale reachable | MeshGate exit node |
| Admin access to VPS needed | Tailscale SSH, never public SSH if avoidable |
| Everything direct dead | Chain first, then fix clean IP/shape with time pressure off |

