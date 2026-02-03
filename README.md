<div align="center">

# From Static NAT to PAT Overload: Before and After, Proven with Debug

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-NAT-2ea44f)

</div>

---

## Overview

The same three-VLAN LAN is translated first with static NAT and then with PAT overload. The interesting part is the view from the ISP router: before PAT it sees private addresses, after PAT it sees only one public address.

| Item | Detail |
|---|---|
| **Lab date** | 4 February 2026 |
| **NAT router** | NAT-R1, inside Fa0/0.10, Fa0/0.20 and Fa0/0.30, outside S0/0 (1.1.1.1) |
| **ISP router** | 1.1.1.2 |
| **Inside hosts** | 192.168.0.2, 192.168.1.2, 192.168.3.2 |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Key Configuration

```cisco
access-list 1 permit 192.168.0.0 0.0.0.255
access-list 1 permit 192.168.1.0 0.0.0.255
access-list 1 permit 192.168.3.0 0.0.0.255
!
interface FastEthernet0/0.10
 ip nat inside
interface FastEthernet0/0.20
 ip nat inside
interface FastEthernet0/0.30
 ip nat inside
interface Serial0/0
 ip nat outside
!
ip nat inside source list 1 interface Serial0/0 overload
```

## Verification

### ISP debug before PAT

**Before:** the ISP replies to 192.168.0.2, 192.168.1.2 and 192.168.3.2. The private addresses leak out.

![ISP debug before PAT](01-isp-debug-before-pat.png)

### Static NAT translations

Two static entries: 192.168.1.2 to 1.1.1.13 and 192.168.0.2 to 2.1.1.20.

![Static NAT translations](02-static-nat-translations.png)

### Static NAT statistics

2 static translations, and only Fa0/0.10 marked as inside.

![Static NAT statistics](03-static-nat-statistics.png)

### ISP debug after PAT

**After PAT:** every reply goes to 1.1.1.1, the one public address.

![ISP debug after PAT](04-isp-debug-after-pat.png)

### NAT statistics all inside

All three subinterfaces are now inside, with 5 hits and 9 misses.

![NAT statistics all inside](05-nat-statistics-all-inside.png)

### Ping ISP first PC

Ping from a PC to the ISP: 0% loss.

![Ping ISP first PC](06-ping-isp-first-pc.png)

### Ping ISP second PC

The second PC.

![Ping ISP second PC](07-ping-isp-second-pc.png)

### Ping ISP third PC

The third PC.

![Ping ISP third PC](08-ping-isp-third-pc.png)

### SSH to NAT router

NAT-R1 is managed over SSH.

![SSH to NAT router](09-ssh-to-nat-router.png)

## Key Takeaways

- `debug ip icmp` on the far router is the most honest NAT test: it shows the address that really arrived.
- Static NAT needs one public address per host. PAT needs one address for everybody.
- A forgotten `ip nat inside` on a subinterface leaves that VLAN untranslated.

## Files

| File | Description |
|---|---|
| `Static-NAT-to-PAT-Overload-Before-and-After-Debug.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |
| `01-isp-debug-before-pat.png` to `09-ssh-to-nat-router.png` | Verification screenshots |

*Lab completed on 4 February 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
