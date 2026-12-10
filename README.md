# Dual Hospital Network Infrastructure

A two-site hospital network designed and verified in **Cisco Packet Tracer 9.0**. Hospital 1 (3 floors) and Hospital 2 (2 floors) are connected by a **site-to-site IPsec VPN** over dual ISPs. Each site has its own ASA firewall, services server, VoIP PBX, NVR and backup server.

![Topology](images/topology.jpg)

## Highlights
- **Segmentation:** VLANs 10 Admin, 20 Medical, 30 VoIP, 40 CCTV, 50 Servers, 60 WiFi, 70 Printers
- **Inter-VLAN routing:** L3 core switch with SVIs and `ip helper-address` to a central DHCP server
- **Access control:** inbound extended ACLs on every SVI (for example Medical cannot reach the NVR; Admin can)
- **Perimeter:** Cisco ASA per site (security levels, OUT-IN ACL); NAT overload on the edge router
- **Internet redundancy:** dual ISPs per site, primary default route plus floating static route (AD 250)
- **Site-to-site VPN:** IPsec (IKE AES-256/SHA/DH2, ESP AES-256 + SHA-HMAC) between the edge routers, with NAT exemption for inter-site traffic
- **Services per site:** DHCP, DNS, HTTP, Syslog, AAA (RADIUS), NTP; NVR; backup server
- **Voice:** Cisco CME, phones auto-register with extensions 101-103
- **Cross-site rules:** ASA permits only ICMP, Syslog (UDP 514) and DNS (UDP 53) between server VLANs

## Addressing
| Item | Hospital 1 | Hospital 2 |
|---|---|---|
| LAN block | 192.168.N.0/24 | 172.16.N.0/24 |
| Servers VLAN 50 | server .10, PBX .5, NVR .20, backup .30 | same host IDs |
| Edge router | R1 (VPN peer 203.0.113.2) | R2 (VPN peer 203.0.113.6) |
| ISP-A / ISP-B links | 203.0.113.0/30, 198.51.100.0/30 | 203.0.113.4/30, 198.51.100.4/30 |
| Router to ASA / ASA to core | 10.10.1.0/30, 10.10.2.0/30 | 10.10.3.0/30, 10.10.4.0/30 |
| Simulated internet (ISP-A to ISP-A2) | 100.64.0.0/30 | |

## Verification
- IKE phase 1 `QM_IDLE / ACTIVE`; IPsec counters increase with traffic (encapsulated = decapsulated)
- H2 server reaches the H1 server (and the reverse) through the tunnel, 0% loss once established
- H2 clients receive DHCP leases and reach the simulated internet through NAT overload
- ACL tests: Medical to NVR blocked, Admin to NVR allowed; core NTP synchronized to the site server
- IP phones register on both CME routers (ext 101-103 on H2)
- Medical VLAN cannot reach the NVR; Admin can (re-verified after the VPN change)

## Design notes
- In production the VPN would terminate on the firewalls. Packet Tracer's ASA has very limited VPN support, so the tunnel terminates on the edge routers (Cisco 2911 with the `securityk9` package).
- Failover to ISP-B is a floating route. A second tunnel over ISP-B would give full link redundancy.

## Usage notes
- After opening the project, the first pings across the tunnel can time out while IKE negotiates; start a ping from a Hospital 1 host and the tunnel comes up within a few seconds.
- The inter-VLAN ACLs are bound to the SVIs on both core switches (`ip access-group <ACL> in`); if you edit them, save with `write memory`.

## Files
- `dual-hospital-network.pkt` - the Packet Tracer project (open with 9.0 or later)
- `docs/hospital-network-design.html` - full design documentation
- `images/topology.jpg` - topology screenshot

All credentials, keys and passwords in the project are lab values for demonstration only; replace them in any real deployment.

## Skills demonstrated
VLANs, inter-VLAN routing, IPsec VPN, NAT, ACLs, ASA firewalling, DHCP/DNS/AAA/Syslog/NTP, VoIP (CME), redundancy design, network documentation.
