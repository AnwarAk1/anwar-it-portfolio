# Sample Network Topology

Illustrative only. This is not a production configuration.

```mermaid
flowchart TB
    ISP["Internet / ISP"]
    EDGE["MikroTik Router / Firewall"]
    CORE["Core Switch"]
    SERVERS["Server & Virtualization Network"]
    USERS["User LAN"]
    WIFI["Wireless Access Points"]
    CCTV["CCTV / NVR Network"]

    ISP --> EDGE
    EDGE --> CORE
    CORE --> SERVERS
    CORE --> USERS
    CORE --> WIFI
    CORE --> CCTV
```

## Documentation Checklist
- [ ] Sanitized physical topology
- [ ] VLAN and subnet overview (no real public IPs or sensitive ranges)
- [ ] Routing and firewall design summary
- [ ] VPN purpose and access model
- [ ] Wireless coverage and AP placement
- [ ] Monitoring and troubleshooting approach

Never publish live credentials, full firewall exports, public IPs, VPN secrets, or customer-specific network details.
