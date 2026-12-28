# Shoe Shop | A two-site retail network

How does a cashier at a branch store reach a website hosted at headquarters? This Cisco Packet Tracer project follows that request across two local networks and a serial WAN link.

[Build the network](build.md) · [View the full topology](topology.png)

![The branch cashier and wireless access point connect through a switch and two 2911 routers to the headquarters server.](topology.png)

## From sketch to simulation

My first sketch connected the cashier to a database through a cloud labelled Internet. Building the simulation made me specify where the service runs, which devices forward the request and how the reply gets back.

| Site | Network in the design | Devices and responsibilities |
| --- | --- | --- |
| Headquarters | `192.168.10.0` | HQ-RTR and HQ-SW connect the administrator and WEB-SRV. The server provides DNS and HTTP. |
| Branch store | 192.168.20.0 | BRANCH-RTR and BRANCH-SW connect CASHIER-PC and STORE-AP. CUSTOMER-PHONE joins over Wi-Fi. |

The design uses Cisco 2911 routers and 2960 switches. OSPF exchanges routes between sites. The single WAN link is a point of failure. A second independent path would be necessary to demonstrate failover.

## Follow a request in Packet Tracer

1. Build the network using the [address plan](build.md) and wait for the links to settle. In WEB-SRV, inspect **Desktop → IP Configuration** and **Services → DNS**. Record the address and the configured host name.
2. On CASHIER-PC, run `ipconfig` and check the gateway and DNS settings. Ping the local gateway, then the server address.
3. On each router, compare `show ip route` and `show ip ospf neighbor`. Look for the opposite LAN and a neighbor in FULL state. Check both directions so the server can reply.
4. In Simulation mode, filter for DNS, TCP and HTTP. Open the host name in the cashier's browser. Compare the result with browsing directly to the IP address to distinguish a name lookup issue from a routing issue.

## Design review

The phone and cashier use different access methods. Confirm VLAN membership and access rules before claiming guest isolation. A useful acceptance test is that the phone can reach the intended website while access to the cashier is blocked.

The topology image comes from my original coursework. The steps above are a walkthrough for the example build. No new connectivity test results are claimed.
