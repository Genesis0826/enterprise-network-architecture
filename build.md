# Rebuild the two-site network

This example assigns new host addresses and interface numbers for a fresh simulation. The original diagram supplies the devices and LANs.

1. Place two 2911 routers. Power each off, install a serial module in slot 0 and power it back on. Connect the serial ports with HQ as the DCE side. Match the interface names below to the ports Packet Tracer shows.
2. Connect each router's G0/0 to its local 2960 switch. Attach the admin PC and server at HQ, and the cashier and access point at the branch.
3. Configure the routers with the matching [HQ](hq.txt) and [branch](branch.txt) examples from privileged EXEC mode.

| Endpoint | Address | Gateway | DNS |
| --- | --- | --- | --- |
| WEB-SRV | 192.168.10.10 | 192.168.10.1 | 192.168.10.10 |
| ADMIN-PC | 192.168.10.20 | 192.168.10.1 | 192.168.10.10 |
| CASHIER-PC | 192.168.20.20 | 192.168.20.1 | 192.168.10.10 |

Use 255.255.255.0 on each LAN. Turn on HTTP and DNS at WEB-SRV and add an A record mapping shop.test to 192.168.10.10. From the cashier browser open http://shop.test.

The wired example does not implement guest isolation. Leave the phone disconnected until you have a separate guest VLAN and a policy limiting its access.
