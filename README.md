# Network Labs

Networking practice and troubleshooting notes by **Wahid Pasha**, Network Engineer / IT Support Engineer based in Riyadh, Saudi Arabia.

## Topics
- VLAN configuration and trunk/access ports
- DHCP and DNS troubleshooting
- VPN connectivity checks
- Firewall rule basics
- Routing and gateway checks
- CCTV and access control network support

## Basic Troubleshooting Checklist
1. Check physical link, cable and switch port status.
2. Confirm IP address, subnet mask, gateway and DNS.
3. Ping gateway, then DNS server, then external host.
4. Check VLAN assignment and trunk allowed VLANs.
5. Verify DHCP scope, lease and relay/helper address.
6. Check firewall/VPN status and recent changes.
7. Document the issue, root cause and solution.

## Useful Commands
```bash
ipconfig /all
ping <gateway>
nslookup <hostname>
tracert <destination>
arp -a
```

> Lab notes only. No company, client, password or production network details are shared here.
