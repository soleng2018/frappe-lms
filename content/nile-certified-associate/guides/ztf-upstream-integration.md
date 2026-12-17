### About this video

Learn how the Nile **Zero Trust Fabric (ZTF)** integrates with your existing upstream router or firewall. This technical guide covers reference topologies, gateway provisioning using the **Nile mobile app**, network addressing, OSPF dynamic routing, security policy enforcement models, and required firewall configurations.

**Key Topics Covered**

- **Deployment Options & ZTF Gateways:** Understand active-active ZTF gateway pairs operating at the Layer 3 boundary, as well as direct WAN circuit connections via the Nile Edge service.
- **Mobile App Activation:** Provision ZTF gateways over Bluetooth using the Nile mobile app by scanning device QR codes to eliminate manual serial number entry errors.
- **IP Addressing & Subnetting:** Configure /30 point-to-point uplink subnets, ZTF infrastructure subnets, and dedicated sensor subnets.
- **Dynamic & Static Routing:** Learn how ZTF automatically listens for OSPF hello messages to learn area parameters, timers, and authentication without ZTF-side configuration, or fall back to static routes with Equal-Cost Multi-Path (ECMP).
- **Segment Management & Security Enforcement:** Explore the three security models: enforcing policy entirely via the Nile Trust Engine, funneling all traffic to an upstream firewall, or using a hybrid model.
- **Outbound Firewall Requirements:** Review the three required outbound-only services (HTTPS on TCP 443, DNS on UDP 53, and NTP on UDP 123) with zero inbound ports required.
