# ADR: Greenfield isolated SOC and cyber range

Status: Proposed; deployment and isolation not verified.

## Context
The lab is being rebuilt with replacement hardware and a planned independent network. Prior synthetic demonstrations and old machine-specific runbooks are historical, not the deployment baseline. Preserve repository history and existing tested MON components; do not treat them as live deployment evidence. Education is a downstream use of the operational lab, not a constraint that substitutes simulation for telemetry.

## Decision
Build a self-contained enterprise-style range and independent defensive SOC before deploying MON. Use dedicated physical switching without campus uplinks during exercises; prohibit dual-homing and uncontrolled IPv4/IPv6 routes, wireless bridges and external egress. Import verified packages through an approved offline process. Require institutional authorization, documented scope, independent management access, emergency stop and verified restoration. No live malware in the initial range.

Proposed zones: infrastructure management, corporate workstations, identity/internal servers, DMZ, SOC, simulated external/red team, backup/recovery; separate future detonation environment. Use default-deny routing with scoped approved exceptions. Monitor inter-zone and intra-zone traffic via appropriate physical/virtual mirroring; capture interface has no routed IP. Maintain an explicit visibility coverage map. Use synthetic identities and business data but actual systems, traffic and sensor events.

Candidate stack (subject to inventory and offline licensing/update feasibility): Proxmox VE, OPNsense or suitable existing managed firewall, Security Onion with integrated Zeek and Suricata, Windows Server AD/DNS, Windows and Linux endpoints, Sysmon, Wazuh if endpoint coverage and resources warrant, later Velociraptor. Avoid duplicate indexing and sensors without a measured requirement. Keep SOC management and backup outside exercise reach. Start with a small baseline and expand based on measured capacity.

## Delivery gates
1. Inventory CPU/RAM/storage/NICs, switches/SPAN, physical topology, OS licenses, power and backup capacity. No allocation is final until verified.
2. Verify physical separation, routing and egress (IPv4/IPv6), management access and fail-closed behavior without touching campus systems. Record signed scope and evidence.
3. Deploy virtual networks, clean images, identity/DNS/NTP, service workloads and known-good recovery checkpoints. Verify normal service functionality.
4. Establish genuine network and endpoint telemetry; verify timestamps, source identity, packet visibility, loss and retention, and observable sensor failure. No fabricated healthy metrics.
5. Run bounded authorized validation scenarios: ordinary service flows, lab-only discovery signals, authentication failures with disposable identities, harmless file integrity events, network policy changes and recovery drills. Record expected vs observed evidence, detection latency, gaps and impact. No uncontrolled floods or live malware. Use MITRE ATT&CK mappings when supported by observations.
6. Integrate MON read-only on a separate node with tenant/site scoped sources, source-event provenance and evidence-backed correlation. Compare with independent SOC observations. Enable scoped reversible enforcement only after adapter and packet-flow tests, policy approval, TTL, blast radius, audit and recovery evidence. Local autonomy and offline behavior must be exercised.
7. Package versioned scenarios and reset procedures for supervised teaching after operational gates pass.

## Acceptance and limitations
Require real source evidence, no unexplained visibility gaps in declared scope, negative-control tests, independent validation of containment and recovery, and restored healthy services. Store lab-specific addresses, credentials, raw telemetry and topology details in restricted local records, not this public repo. Only sanitized test reports belong here. Historical demo remains clearly synthetic, not a dependency. This ADR does not authorize live testing, claim isolation, certify MON, or select final hardware. Existing main remains unchanged until reviewed.

## References
- https://docs.securityonion.net/en/2.4/hardware.html
- https://documentation.wazuh.com/current/getting-started/architecture.html
- https://attack.mitre.org/resources/adversary-emulation-plans/
