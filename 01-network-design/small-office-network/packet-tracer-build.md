# Packet Tracer Build Sheet

## Build objective

Create and test the 10-user small-office network described in the project README. The target design uses VLANs, router-on-a-stick inter-VLAN routing, DHCP, guest isolation, and a management network.

## Devices to place

| Quantity | Device | Name |
|---:|---|---|
| 1 | Cisco 2911 router | R1-OFFICE |
| 1 | Cisco 2960 switch | SW1-OFFICE |
| 10 | PC-PT | PC01-PC10 |
| 2 | Access point | AP1-STAFF, AP2-GUEST |
| 1 | Server-PT | SRV1-OFFICE |
| 1 | Printer | PRN1-OFFICE |
| 1 | Optional ISP router | ISP-ROUTER |

## Recommended layout

~~~text
                         [ISP-ROUTER]
                              |
                         Gi0/1 WAN
                         [R1-OFFICE]
                         Gi0/0 trunk
                              |
                         Gi0/1 trunk
                         [SW1-OFFICE]
          _____________________|____________________
         /          /          |          \
     PC01-PC10   SRV1       PRN1     AP1-STAFF   AP2-GUEST
     VLAN 10     VLAN 30    VLAN 30   VLAN 10     VLAN 20
~~~

## Cable the topology

1. Connect R1-OFFICE Gi0/0 to SW1-OFFICE Gi0/1 with copper straight-through.
2. Connect PC01-PC10 to SW1-OFFICE Fa0/1-Fa0/10.
3. Connect SRV1-OFFICE to SW1-OFFICE Fa0/11.
4. Connect PRN1-OFFICE to SW1-OFFICE Fa0/12.
5. Connect AP1-STAFF to SW1-OFFICE Fa0/13.
6. Connect AP2-GUEST to SW1-OFFICE Fa0/14.
7. If using the simulated ISP, connect R1-OFFICE Gi0/1 to ISP-ROUTER.

## Configuration order

1. Configure switch VLANs and access ports.
2. Configure the switch Gi0/1 trunk.
3. Configure the switch management interface in VLAN 99.
4. Configure router subinterfaces for VLANs 10, 20, 30, and 99.
5. Configure DHCP for staff and guest clients.
6. Configure the guest isolation access-control list.
7. Configure static addresses on the server and printer.
8. Configure staff and guest wireless networks.
9. Configure the simulated ISP route if internet testing is required.
10. Test every VLAN and record the results below.

## Addressing reference

| Segment | Network | Gateway | Expected clients |
|---|---|---|---|
| Staff VLAN 10 | 192.168.10.0/24 | 192.168.10.1 | PC01-PC10, AP1 |
| Guest VLAN 20 | 192.168.20.0/24 | 192.168.20.1 | AP2 and guest clients |
| Services VLAN 30 | 192.168.30.0/24 | 192.168.30.1 | Server .10, printer .20 |
| Management VLAN 99 | 192.168.99.0/24 | 192.168.99.1 | Switch .2, network administration |
| Simulated WAN | 203.0.113.0/30 | 203.0.113.1 | R1 Gi0/1 = .2 |

## Test-results template

Record the result after completing each test. Use PASS or FAIL and add notes when a test fails.

| Test | Expected result | Result | Notes |
|---:|---|---|---|
| 1 | PC01 receives a 192.168.10.x DHCP address | TODO | |
| 2 | PC01 can ping 192.168.10.1 | TODO | |
| 3 | PC01 can ping SRV1 at 192.168.30.10 | TODO | |
| 4 | Guest client receives a 192.168.20.x address | TODO | |
| 5 | Guest client cannot reach 192.168.10.0/24 | TODO | |
| 6 | Guest client cannot reach 192.168.30.0/24 | TODO | |
| 7 | Guest client cannot reach 192.168.99.0/24 | TODO | |
| 8 | Staff client can reach the printer at 192.168.30.20 | TODO | |
| 9 | Management host can SSH to SW1 at 192.168.99.2 | TODO | |
| 10 | Staff and guest clients reach the simulated WAN | TODO | |

## Useful verification commands

On SW1-OFFICE:

~~~cisco
show vlan brief
show interfaces trunk
show ip interface brief
show mac address-table
~~~

On R1-OFFICE:

~~~cisco
show ip interface brief
show ip route
show ip dhcp binding
show access-lists
~~~

## Completion criteria

- [ ] All devices are named correctly.
- [ ] Every cable is connected to the planned interface.
- [ ] VLANs 10, 20, 30, and 99 exist.
- [ ] Staff and guest DHCP scopes work.
- [ ] Guest isolation works.
- [ ] Services are reachable by staff.
- [ ] Management access is restricted to VLAN 99.
- [ ] Test results are recorded.
- [ ] The Packet Tracer .pkt file is saved with the project.

## Safety note

Do not place real passwords, wireless passphrases, public IP addresses, or private credentials in this repository. Use lab-only values and replace the placeholders when working in a real environment.
