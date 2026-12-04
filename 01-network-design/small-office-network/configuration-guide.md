# Small Office Network Configuration Guide

This guide implements the 10-user design in Cisco Packet Tracer using router-on-a-stick inter-VLAN routing.

## Packet Tracer device list

- 1 Cisco 2911 router: R1-OFFICE
- 1 Cisco 2960 switch: SW1-OFFICE
- 10 PCs: PC01-PC10
- 2 access points: AP1-STAFF and AP2-GUEST
- 1 server: SRV1-OFFICE
- 1 printer: PRN1-OFFICE

## Cabling plan

| Connection | Suggested interface |
|---|---|
| R1-OFFICE to SW1-OFFICE | R1 Gi0/0 to SW1 Gi0/1 |
| PC01-PC10 to SW1-OFFICE | SW1 Fa0/1-Fa0/10 |
| Server to SW1-OFFICE | SW1 Fa0/11 |
| Printer to SW1-OFFICE | SW1 Fa0/12 |
| Staff AP to SW1-OFFICE | SW1 Fa0/13 |
| Guest AP to SW1-OFFICE | SW1 Fa0/14 |

The router-to-switch link carries VLANs 10, 20, 30, and 99. In Packet Tracer, the two single-purpose access points use access ports: the staff AP is placed in VLAN 10 and the guest AP is placed in VLAN 20. A VLAN-aware wireless controller can use trunk ports instead.

## 1. Switch configuration

Apply this configuration on SW1-OFFICE.

~~~cisco
hostname SW1-OFFICE
no ip domain-lookup
!
vtp mode transparent
!
vlan 10
 name STAFF
vlan 20
 name GUEST
vlan 30
 name SERVICES
vlan 99
 name MANAGEMENT
!
interface range fa0/1 - 10
 description STAFF-PCs
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface fa0/11
 description SRV1-OFFICE
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
!
interface fa0/12
 description PRN1-OFFICE
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
!
interface fa0/13
 description AP1-STAFF
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
!
interface fa0/14
 description AP2-GUEST
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
!
interface gigabitEthernet0/1
 description TRUNK-TO-R1-OFFICE
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,99
!
interface vlan 99
 description SWITCH-MANAGEMENT
 ip address 192.168.99.2 255.255.255.0
 no shutdown
!
interface range fa0/15 - 24
 description UNUSED-PORT
 shutdown
!
no ip http server
no ip http secure-server
ip default-gateway 192.168.99.1
!
end
write memory
~~~

## 2. Router configuration

Apply this configuration on R1-OFFICE. The WAN section is intentionally a placeholder because the ISP addressing is not yet defined.

~~~cisco
hostname R1-OFFICE
no ip domain-lookup
!
interface gigabitEthernet0/0
 description TRUNK-TO-SW1-OFFICE
 no shutdown
!
interface gigabitEthernet0/0.10
 description STAFF-GATEWAY
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
!
interface gigabitEthernet0/0.20
 description GUEST-GATEWAY
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 ip access-group GUEST-IN in
!
interface gigabitEthernet0/0.30
 description SERVICES-GATEWAY
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
!
interface gigabitEthernet0/0.99
 description MANAGEMENT-GATEWAY
 encapsulation dot1Q 99
 ip address 192.168.99.1 255.255.255.0
!
interface gigabitEthernet0/1
 description WAN-TO-ISP
 ip address 203.0.113.2 255.255.255.252
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 203.0.113.1
!
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp excluded-address 192.168.20.1 192.168.20.20
!
ip dhcp pool STAFF
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
 domain-name office.local
!
ip dhcp pool GUEST
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 8.8.8.8
 domain-name guest.office.local
!
ip access-list extended GUEST-IN
 remark Block guest access to internal networks
 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
 deny ip 192.168.20.0 0.0.0.255 192.168.99.0 0.0.0.255
 permit ip 192.168.20.0 0.0.0.255 any
!
ip access-list standard MGMT-ONLY
 permit 192.168.99.0 0.0.0.255
!
ip domain-name office.local
username netadmin privilege 15 secret CHANGE_THIS_SECRET
crypto key generate rsa modulus 1024
ip ssh version 2
!
line console 0
 logging synchronous
!
line vty 0 4
 login local
 transport input ssh
 access-class MGMT-ONLY in
!
end
write memory
~~~

Do not use CHANGE_THIS_SECRET in a real network. Replace it with a secret known only to the administrator, and do not commit real credentials to GitHub.

## 3. End-device addressing

| Device | VLAN | Address | Gateway |
|---|---:|---|---|
| SRV1-OFFICE | 30 | 192.168.30.10/24 | 192.168.30.1 |
| PRN1-OFFICE | 30 | 192.168.30.20/24 | 192.168.30.1 |
| SW1-OFFICE | 99 | 192.168.99.2/24 | 192.168.99.1 |
| AP1-STAFF | 10 | DHCP or 192.168.10.2/24 | 192.168.10.1 |
| AP2-GUEST | 20 | DHCP or 192.168.20.2/24 | 192.168.20.1 |
| PC01-PC10 | 10 | DHCP | 192.168.10.1 |

Configure the server and printer with static addresses. Configure PCs to obtain their addresses automatically.

## 4. Wireless settings

- AP1-STAFF: SSID STAFF-WIFI, security WPA2-PSK, VLAN 10.
- AP2-GUEST: SSID GUEST-WIFI, security WPA2-PSK, VLAN 20.
- Use different strong passphrases for the two networks.
- Do not commit the real wireless passphrases to this repository.

## 5. Verification commands

Run these commands on the switch:

~~~cisco
show vlan brief
show interfaces trunk
show ip interface brief
show running-config
~~~

Run these commands on the router:

~~~cisco
show ip interface brief
show ip route
show ip dhcp binding
show access-lists
show running-config | section interface GigabitEthernet0/0
~~~

## 6. Test plan

1. Confirm that PC01 receives a 192.168.10.x address.
2. Ping 192.168.10.1 from PC01.
3. Ping SRV1-OFFICE at 192.168.30.10 from PC01.
4. Confirm that a guest client receives a 192.168.20.x address.
5. Confirm that a guest client cannot ping 192.168.10.1, 192.168.30.10, or 192.168.99.2.
6. Confirm that the guest client can reach the simulated WAN when the ISP side is configured.
7. From a management host in VLAN 99, test SSH access to 192.168.99.1 and 192.168.99.2.
8. Record each result in the project README or a future test-results file.

## Troubleshooting guide

- If PCs do not receive DHCP addresses, check VLAN assignment, trunk status, and router subinterfaces.
- If inter-VLAN pings fail, check encapsulation dot1Q numbers and gateway addresses.
- If guests reach internal networks, check the GUEST-IN ACL direction and access-list entries.
- If SSH fails, verify the domain name, RSA keys, local user, VTY settings, and management source network.
- If the WAN test fails, verify the ISP-side router, default route, and return route.
