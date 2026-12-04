# Small Office Network

## Project overview

Design and simulate a secure small-office network for 10 users using Cisco Packet Tracer. The design supports staff access, guest internet access, shared services, and basic network management.

## Scope and assumptions

- 10 staff users
- 10 user computers or laptops
- 1 router/firewall connected to the ISP
- 1 managed 24-port switch
- 2 wireless access points
- 1 network printer
- 1 small server or NAS
- IPv4 addressing with DHCP for end-user devices
- VLAN separation between staff, guests, services, and management
- Room for future growth

## Logical topology

~~~text
                         Internet / ISP
                               |
                        Router / Firewall
                               |
                         802.1Q trunk
                               |
                         Managed Switch
                   _________|_____|_________
                  /          |              \
             Staff PCs   Server/Printer   Access Points
                                             |       |
                                         Staff Wi-Fi Guest Wi-Fi
~~~

## VLAN and IP addressing plan

| VLAN | Name | Purpose | Network | Default gateway | Addressing |
|---:|---|---|---|---|---|
| 10 | STAFF | Staff computers and staff Wi-Fi | 192.168.10.0/24 | 192.168.10.1 | DHCP |
| 20 | GUEST | Guest wireless internet access | 192.168.20.0/24 | 192.168.20.1 | DHCP |
| 30 | SERVICES | Server, NAS, and network printer | 192.168.30.0/24 | 192.168.30.1 | Static or reservation |
| 99 | MANAGEMENT | Switch, access point, and network management | 192.168.99.0/24 | 192.168.99.1 | Static |

The /24 networks are intentionally larger than the current 10-user requirement so the office can grow without changing the addressing plan.

## Suggested device names

- Router: R1-OFFICE
- Switch: SW1-OFFICE
- Access points: AP1-STAFF and AP2-GUEST
- Server: SRV1-OFFICE
- Printer: PRN1-OFFICE
- Staff computers: PC01 through PC10

## Switch port plan

| Ports | Assignment | Mode |
|---|---|---|
| Fa0/1-Fa0/10 | Staff computers | Access VLAN 10 |
| Fa0/11 | Server | Access VLAN 30 |
| Fa0/12 | Printer | Access VLAN 30 |
| Fa0/13 | Staff access point | Trunk, VLANs 10 and 99 |
| Fa0/14 | Guest access point | Trunk, VLANs 20 and 99 |
| Gi0/1 | Router connection | Trunk, VLANs 10, 20, 30, and 99 |

## Security requirements

1. Guest devices may reach the internet but must not reach staff, services, or management VLANs.
2. Staff devices may access approved services and the internet.
3. Only an administrator on the management VLAN may manage the switch, router, or access points.
4. Unused switch ports should be disabled.
5. Default credentials should not be used in the final design.
6. Configuration files must not contain real passwords or secret keys.

## Build sequence in Packet Tracer

1. Place the router, managed switch, access points, server, printer, and 10 PCs.
2. Connect the devices according to the logical topology.
3. Create VLANs 10, 20, 30, and 99 on the switch.
4. Assign access ports and configure the router-facing trunk.
5. Configure router subinterfaces and gateway addresses.
6. Configure DHCP scopes for the staff and guest VLANs.
7. Assign static addresses or reservations to the server and printer.
8. Configure wireless networks for staff and guests.
9. Apply inter-VLAN access-control rules.
10. Test connectivity and document the results.

## Validation checklist

- [ ] Staff PCs receive addresses in 192.168.10.0/24.
- [ ] Guest devices receive addresses in 192.168.20.0/24.
- [ ] The server and printer use the services VLAN.
- [ ] Staff devices can reach approved services and the internet.
- [ ] Guest devices cannot reach staff, services, or management VLANs.
- [ ] The administrator can manage network devices from VLAN 99.
- [ ] Inter-VLAN routing works only where explicitly allowed.
- [ ] Configuration and connectivity tests are recorded.

## Future improvements

- Add centralized DNS, logging, monitoring, and backups.
- Add IPv6 addressing.
- Add redundant switching or internet connectivity.
- Replace the flat /24 VLANs with smaller subnets after usage is measured.
