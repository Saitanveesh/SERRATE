# Institutional cyber range coexistence and precommissioning

Status: proposed. Project owner reports college cyber range is guided by Cyberbit and staff training/commissioning is pending. Product, deployment model, vendor support boundaries, licensing, and infrastructure allocation are not verified. This note supersedes earlier assumptions that the entire 40-seat range and central server can be assigned to SERRATE. No affiliation or endorsement by the vendor is implied.

## Decisions
SERRATE is an independent security engineering research initiative, not a replacement for the institutional range. Vendor/institutional infrastructure remains unchanged. Forty seats are physical inventory, not an approved research allocation. Existing master plan is a target reference, not a deployment authorization. Preserve vendor images, network config, licences, management agents, reserved compute and commissioning schedules. Do not connect to or instrument vendor systems without explicit approval and supported interfaces. Keep the research cell independently isolated, including no shared routing or external forwarding; verify isolation before any exercise. If the institution approves no resources, use an independently authorized development environment instead; do not use the main laptop as first test of native enforcement.

## Interim work
1. Request faculty/infrastructure approval and vendor deployment constraints: cloud/on-prem/hybrid, workstation imaging, server and networking reservations, supported virtualization, administrative permissions, allowed tools, change windows, restore requirements, data handling, independent network and any supported exports/APIs.
2. Work in repository or approved disposable dev environment: inventory template, versioned VM manifests, offline package list, safe telemetry and detection regression tests, evidence schema, read-only MON adapters, acceptance/rollback checklist.
3. If explicitly approved, use 2–4 designated desktops with non-destructive disposable guests; start with an internal-only single-host exercise cell and independent telemetry. No physical network changes, vendor system testing or persistent agents. Verify resource limits, stop and reset. Expand only after review and commissioning handoff.
4. After vendor handoff, map actual capabilities; reuse existing authorized tools and avoid duplicating orchestration or SIEM. Consider approved read-only data export or a separate research environment; no implied integration. No live malware or uncontrolled disruption.

References: https://www.cyberbit.com/product/cyber-range/ ; https://www.cyberbit.com/product/live-fire-exercises/ . Public product descriptions do not establish local entitlements.
