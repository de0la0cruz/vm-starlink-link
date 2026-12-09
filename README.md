# vm-starlink-link

Status: **IN PROGRESS** (not complete). Date: December 9, 2026.

Goal: give the GbotAR0 VM effective access to Edgar's Starlink home network in Novi, Michigan, without stranding the VM's current outbound connectivity.

## Facts verified Dec 9, 2026 about 10:17 AM ET

- The GbotAR0 VM is a remote Linux container, hostname `grok-bot-vm-399293833`. It is not a guest on the Mac Studio and not on the home LAN.
- VM interface `enp0s3`, address 172.30.0.2/24, default gateway 172.30.0.1. An egress proxy is present.
- VM public IPv4 at the latest check: 73.161.26.193, Comcast, Ann Arbor. Earlier checks the same day: AT&T 108.240.54.147 (Canton) and Comcast 107.5.4.142 (Clinton Township). None were Starlink. The egress IP changes between checks.
- Mac Studio: default gateway 192.168.1.1 on en1, LAN address 192.168.1.21, public IP 153.66.179.159, AS14593 Space Exploration Technologies Corporation, Detroit, hostname customer.chcoilx1.isp.starlink.com.
- From the VM, TCP to 192.168.1.1:80, 192.168.1.21:22, and Tailscale 100.82.160.85 ports 22 and 41641 all timed out.
- The Studio's Tailscale shows node `gbotar0-box` (100.118.177.82) offline, last seen 78 days ago.
- Tailscale client 1.106.4 is now installed on the VM and `tailscaled` is running with `--tun=userspace-networking`. Status: Logged out. A login URL exists (not stored here; no secrets in files).
- VM default route unchanged: `default via 172.30.0.1 dev enp0s3`.

## Root cause (RCA)

1. The VM and the Studio are on different networks that never meet. The VM sits in a remote container behind a provider NAT and egress proxy (172.30.0.0/24). The Studio sits behind the Starlink home router (192.168.1.0/24). 192.168.1.x is a private address range and is not routable from the VM, so TCP to 192.168.1.1 and 192.168.1.21 times out by design.
2. The VM's public IP is the provider's egress pool (Comcast/AT&T, rotating), not Starlink. The VM's traffic never touches Starlink, so its public IP can never resolve to Starlink in Detroit unless its outbound traffic is deliberately exited through the Studio.
3. The VM was not on the tailnet. The old node `gbotar0-box` has been offline 78 days and the VM had no Tailscale client, so the Studio's Tailscale address 100.82.160.85 was unreachable (no overlay path).
4. Bridging or re-routing the VM's default gateway to 192.168.1.1 is not possible and would strand the VM: that gateway is unreachable from it.

## Options evaluated

1. **Tailscale client on the VM (chosen, safest).** Adds an overlay path to the Studio over the internet without changing the default route. Works in userspace networking mode (no TUN, no route changes). Needs one human approval of the login.
2. Reverse tunnel/relay through the Studio (for example an SSH reverse tunnel). Needs inbound access or credentials on the Studio from the VM, which is unreachable today. Fallback only after option 1.
3. Make the VM exit through the Studio (Tailscale exit node on the Studio, used per-process or via SOCKS in userspace mode). This is what is needed for the public IP to show Starlink. It requires option 1 first and Edgar enabling the Studio as an exit node. Not done.

## Fix attempt and result

- Installed Tailscale 1.106.4 on the VM and started `tailscaled --tun=userspace-networking`. Default route untouched.
- The node is **Logged out**. Joining the tailnet needs Edgar to approve the Tailscale login (URL held in the VM session only).
- No reachability test against a Starlink-only service has passed yet, and no Studio exit node is configured.

## What remains

1. Edgar approves the Tailscale login for the VM (node replaces or supersedes `gbotar0-box`).
2. Verify the VM can reach the Studio's Tailscale address 100.82.160.85 (for example port 22).
3. Optional, for the Starlink public IP: advertise/enable the Studio as an exit node and route chosen VM traffic through it with `tailscale` userspace SOCKS/HTTP proxy.
4. Verify the VM's proxied public IP resolves to AS14593, Starlink, Detroit. Only then set `starlink_public_ip` to true in status.json.

## Completion rule

The status page (index.html) shows the completed state only when `starlink_public_ip` is true in status.json. It is currently false, so the project is **not complete**.

## Files

- `README.md` this RCA
- `status.json` current status data
- `index.html` status page (reads status.json when served over http, with an embedded fallback for file:// viewing)

Linked to the AG-NG-2 network by pointer files named `VM-STARLINK-LINK.md`. No network routes were changed.
