# Zero-budget desktop range reference design

Proposed, not deployed. Keep actual inventory, switch configs, addresses and institution-specific details in restricted local records.

## Allocation
Reserve desktop roles for gateway, network sensor, SOC manager, endpoint analytics, two VM hosts, analyst stations, corporate endpoints, red-team operator stations, MON development, DFIR, backup and spares. Existing shared server remains unchanged until ownership, services, load and authorization are confirmed. Start with a single disposable VM range and scale only after acceptance. No bare-metal installation or repartitioning on dual-boot desktops; use approved VM images within existing free space. Check OS licensing and offline installation feasibility.

## Network branches
If existing switching supports managed VLANs, trunks and SPAN, and administrator approval is obtained, create management, SOC, corporate, server, DMZ, simulated external and recovery zones with default-deny inter-zone routing, allowlisted telemetry, independent admin access and no campus uplink. Validate IPv4/IPv6, wireless, forwarding and isolation locally. A server is not evidence of a managed switch. Sensor capture NIC must be unnumbered; do not assume ordinary switch ports see other hosts' unicast traffic. Validate mirror coverage and loss, including east-west paths. If VLAN/SPAN is unavailable, keep exercise guests entirely on internal virtual switches on a single approved host, no NAT/bridge/uplink, use virtual mirroring or sensor at the virtual gateway. No disruptive exercises on the flat physical LAN; no live malware.

## Capacity and sequencing
Inventory CPU model, RAM, free space per partition, virtualization support, NIC count/speed, OS versions, available administrator access, switch model/ports/VLAN/SPAN support, existing server responsibilities and backup capacity. Do not publish identifying inventory. Wazuh all-in-one initially for a few approved guests; use official offline packages. Security Onion standalone only if its release-specific minimum resources and separate capture interface are available; otherwise lightweight Zeek/Suricata and bounded capture on the virtual range. Do not add duplicate indexing or a distributed deployment until measured capacity requires it. Retain short rolling packet captures, monitor loss and disk consumption. Preserve known-good VM images and test restore. MON remains read-only until independent evidence and reversible enforcement gates pass.

## Acceptance
Verify permissions, no external paths, guest and host separation, baseline service traffic, real endpoint and network evidence, sensor failure visibility, scoped safe test signals and independent recovery. Stop on unexpected paths, resource exhaustion or loss of management access. No deployment claim until evidence recorded.

References: https://docs.securityonion.net/en/2.4/hardware.html ; https://documentation.wazuh.com/current/deployment-options/offline-installation/index.html ; https://libvirt.org/formatnetwork.html
