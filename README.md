# Network Labs

Practical lab notes by **Wahid Pasha**, Network Engineer based in Riyadh, Saudi Arabia.

These notes document core networking concepts, configuration steps and troubleshooting methods used in lab practice. No client configurations or confidential information are included.

## Labs

### 1. VLAN Configuration
- Create VLANs for departments (e.g. IT, HR, CCTV, Guest)
- Assign access ports to VLANs
- Configure trunk ports between switches
- Verify with `show vlan brief` and `show interfaces trunk`

```text
vlan 10
 name IT
vlan 20
 name CCTV
interface gigabitEthernet0/1
 switchport mode access
 switchport access vlan 10
```

### 2. DHCP & DNS
- DHCP scope, gateway and DNS server options
- Address reservation for printers and servers
- DNS forward lookup zones and records (A, CNAME)
- Verify client lease with `ipconfig /all`, test DNS with `nslookup`

### 3. VPN Basics
- Site-to-site VPN concept and tunnel phases
- Remote-access VPN for users
- Common checks: Phase 1/Phase 2 status, pre-shared key, interesting traffic, NAT rules

### 4. Firewall Basics
- Security zones and policies
- NAT and port forwarding concepts
- Rule order and logging
- Verify traffic flow before and after policy changes

### 5. Troubleshooting Method
1. Check physical link and port status
2. Check IP address, gateway and DNS
3. Ping gateway, then DNS, then external host
4. Check VLAN and trunk configuration
5. Check DHCP scope and lease
6. Review firewall/VPN logs
7. Document root cause and fix

## Skills Practised
VLANs · DHCP · DNS · VPN · Firewalls · Switching · Network troubleshooting

## Author
Wahid Pasha — Network Engineer, Riyadh, Saudi Arabia  
GitHub: [@wahidpasha-network](https://github.com/wahidpasha-network)
