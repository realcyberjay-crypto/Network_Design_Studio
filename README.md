# Network Design Studio

**Network designer + firewall rule designer in one offline page.**
Live: https://realcyberjay-crypto.github.io/Network_Design_Studio/

Part of **CyberJay Field Notes**. A single HTML file, with no install, no server and no account. The design is saved in your browser.

## What it does

- **Draw the network** with real-device icons: firewalls, SD-WAN edges, PE / P / CE routers, spine and leaf switches, load balancers, WAF, API gateways, SSE clouds, cloud VPCs and more. Click a link to change its type (MPLS core, SD-WAN overlay, IPsec, tunnel to SSE, private cloud link and others).
- **Requirements wizard** builds a design while the customer talks: sites, WAN, SSE (Zscaler, Netskope, Prisma Access), remote access, cloud and security stack.
- **30 ready-made templates**, each with a "use it for" note:
  - *Firewall designs:* small office, HA pair + DMZ, two-tier firewall, 3-tier web app, firewall refresh
  - *SD-WAN & WAN:* SASE branch, hybrid SD-WAN, firewall SD-WAN with 3 continental hubs, global SD-WAN, retail
  - *Carrier & MPLS:* enterprise on carrier MPLS, global IP/MPLS backbone, MPLS provider backbone
  - *SASE & zero trust:* Zscaler, Netskope, Prisma Access
  - *App delivery & load balancing:* public website behind an F5, API platform with API security, one-arm load balancer
  - *Data centre & campus:* VXLAN EVPN spine-leaf, active / active dual DC, three-tier campus, campus + wireless, out-of-band management
  - *Cloud:* AWS inspection VPC, Azure hub-spoke, hybrid cloud, multi-cloud, colocation hub
  - *Industrial:* IT / OT plant
- **Traffic flows** animate how packets travel hop by hop.
- **Firewall policy**: pick a firewall and get least-privilege, zone-based rules built from the devices behind it (App-ID and ports). Click a rule to light up its path. Export as **PAN-OS set commands, FortiGate CLI, Check Point mgmt_cli or CSV**.
- **IP plan**, **design review** (single points of failure, missing pieces) and a **Word HLD** export with the diagram, flows, policy, IP plan and an appendix of the acronyms used.
- **Glossary** of 160+ networking and security acronyms (press G).

## Use it

Open the link, pick **Templates** or **Requirements wizard**, then edit. Keyboard: L connect, D duplicate, F fit, G glossary, Ctrl+Z undo.

Rules and designs are a starting point: review them with your solution consultant before they go to a customer.
