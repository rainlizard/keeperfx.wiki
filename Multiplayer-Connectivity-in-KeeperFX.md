# Multiplayer Connectivity in KeeperFX

KeeperFX multiplayer uses peer-to-peer UDP networking with a matchmaking signalling server. The server only relays connection info, all game traffic flows directly between players.

---

## Multiplayer Options

| Option | Description |
|---|---|
| Online | Browse and join games via the matchmaking server, or host one. |
| LAN | Discover games on the same local network. No internet required. |
| Skirmish | Solo play against AI on a multiplayer map. No network needed. |

> Direct connect by IP: Launch KeeperFX with `-sessions <IP>` to add that address to the lobby list.

---

## Joining

When you join a lobby, KeeperFX tries up to three sequential connection methods:

| Stage | Method | Duration | Requirement |
|---|---|---|---|
| 1 | UDP Hole Punching | 5s | Matchmaking server |
| 2 | IPv6 Direct Connect | 5s | Both players have IPv6 + firewall exceptions* |
| 3 | IPv4 Direct Connect | 5s | Host has port 5556 forwarded |

If all three fail, an error is shown. The full process takes up to 15 seconds (IPv4+IPv6 host) or 10 seconds (single-stack host).

If the host's matchmaking connection drops mid-join, Stage 1 fails immediately with "Host not connected".

### Result by Host Configuration

| Host IPv6 | IPv6 Firewall | Port 5556 Forwarded | If hole punch fails |
|---|---|---|---|
| Disabled | | No | Connection fails |
| Disabled | | Yes | Stage 3 (IPv4) |
| Enabled | Blocking | No | Connection fails |
| Enabled | Blocking | Yes | Stage 3 (IPv4) |
| Enabled | Open | Any | Stage 2 (IPv6, if joiner also has IPv6) |

*Firewall exceptions required on the host side: Windows Defender Firewall and the router's IPv6 firewall.

---

## Hosting

KeeperFX tries automatic port forwarding via UPnP or NAT-PMP when hosting. If your router supports it, no configuration is needed. Otherwise, enable UPnP/NAT-PMP in your router settings or use manual port forwarding.

For joining players to reach you if hole punching fails, there are three potential blockages to address: IPv4 port forwarding (router), IPv6 firewall (router), and Windows Firewall. Any one of these being open is enough for a fallback to succeed.

If the matchmaking server becomes unreachable while hosting, your lobby disappears from the list. Return to the host menu to re-register it.

> CGNAT: If KeeperFX detects CGNAT, automatic port forwarding is skipped. Hole punching still works through CGNAT, direct connect fallbacks will not.

---

## Manual Port Forwarding

Forward UDP port 5556 to your PC's local IP in your router's settings. Search your router model + "port forwarding" for instructions.

Port forwarding only applies to IPv4. For IPv6, see below.

---

## LAN Discovery

KeeperFX automatically discovers LAN games via UDP broadcast on port 5557. Game traffic uses port 5556. If LAN games don't appear, ensure Windows Firewall allows UDP on both ports and both PCs are on the same subnet.

---

## IPv6 Firewall

IPv6 has no port forwarding, but has its own firewall. Two exceptions may be needed for the IPv6 fallback to work:

- Router firewall: add an exception for UDP port 5556
- Windows Firewall: add an inbound rule for `keeperfx.exe`:
  1. Open Windows Defender Firewall with Advanced Security
  2. Inbound Rules --> New Rule --> Program --> browse to `keeperfx.exe` --> allow

---

## Regional Connectivity Issues

Some players, particularly those behind strict state-level firewalls or ISPs with aggressive NAT policies, can see the game list but hole punching fails.

For these players, the direct connect fallbacks (Stages 2 and 3) are what actually work. Ask the host to forward port 5556, or add firewall exceptions for KeeperFX (both router and Windows Firewall) so that IPv6 direct connect is available.

---

## Troubleshooting

| Problem | Likely cause | Solution |
|---|---|---|
| Can see game list but can't connect | Hole punch failing | Host: forward port 5556 or add IPv6 firewall exception |
| "Host not connected" error | Host's matchmaking connection dropped | Host: return to host menu to re-register the lobby |
| Can't see game list | Matchmaking server unreachable | Check internet, server may be down |
| Connection fails immediately | Version mismatch or game already started | Ensure both players use the same KeeperFX version |
| LAN game not visible | Different subnet or firewall | Ensure both PCs are on the same network |
| Hosting fails with CGNAT | ISP uses shared IPv4 | Hole punching still works, direct connect fallbacks will not |
