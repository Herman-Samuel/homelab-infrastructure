# Home Lab: Network Segmentation & Hardening (OPNsense)
**Samuel Herman** · [LinkedIn](https://www.linkedin.com/in/herman-samuel/) · [Portfolio](https://samuelrherman.com/)

**Skills shown:** VLAN segmentation (802.1Q), firewall policy (OPNsense), DHCP and DNS, Wi-Fi security, Linux, Docker, troubleshooting, and change management.

**Go straight to:** [firewall rules](02-Hardened-Segmented-Design/firewall-rules.md) · [request for change](03-Change-Management/request-for-change-01.md) · [change log](03-Change-Management/change-log.md) · [work log](03-Change-Management/Work-Logs/initial-setup-actions-taken.md) · [outage guide](04-System-Operations/internet-outage-manual.pdf) · [plain-language version](#plain-language-version)

## Project overview

I replaced my flat home network, where every device could reach every other device, with a segmented, enterprise-style design built around a custom OPNsense router, a managed switch, and a UniFi access point. The router is a repurposed HP t620 Plus thin client. Its processor supports AES-NI hardware encryption, and an Intel i350 dual-port gigabit NIC provides stable routing.

The network is divided into six VLANs using 802.1Q tagging: Main (10), Guest (20), Server (30), IoT (40), Sandbox (50), and Management (60). A default-deny firewall policy with explicit allow rules limits lateral movement between segments, and the OPNsense web interface listens only on the Main VLAN. A dedicated Management VLAN holds the administrative interfaces of the switch and access point, and a separate physical admin port on the router provides emergency access if a misconfiguration locks me out.

![Segmented network design](02-Hardened-Segmented-Design/hardened-architecture-diagram.png)

## Status

| Component | Status |
| --- | --- |
| OPNsense router, VLANs, DHCP, and DNS | Complete |
| Managed switch (802.1Q trunk and access ports) and UniFi access point with SSID-to-VLAN mapping | Complete |
| Default-deny firewall rules, with ping tests between VLANs | Complete |
| Change-management documentation | Complete, updated as changes are made |
| Log monitoring (Grafana, Loki, Grafana Alloy) | In progress |
| Sandbox web proxy (Squid) | In progress |

## Governance and validation

The migration followed a structured change-management process: a baseline gap analysis of the original network, an implementation plan with a rollback procedure, a formal Request for Change (presented as a [video briefing](https://youtu.be/W24WhC4zqCA)), a change log, and before/during/after snapshots of device configurations. I also wrote a plain-language outage manual so the rest of my household can restore connectivity without me. It has since been used in a [real Wi-Fi outage](04-System-Operations/incident-2026-12-13-wifi-outage.md).

I checked isolation between VLANs with [recorded ping tests](https://youtu.be/UIDVXIaYgEY) from every VLAN, shown alongside the firewall's live logs. Pings do not test the port-specific rules. I list the weaknesses I know of under [Known gaps](02-Hardened-Segmented-Design/firewall-rules.md#known-gaps-to-be-fixed).

## Monitoring (in progress)

A Raspberry Pi on the Server VLAN runs the self-hosted UniFi controller. I am building a log-monitoring stack on it with Grafana, Loki, and Grafana Alloy in Docker. I originally planned to use Splunk, but Splunk Enterprise does not run on the Pi's ARM processor, so I switched to a lighter stack. My first log agent, Promtail, has reached end of life, so Alloy is planned in its place. Neither agent is collecting logs yet.

## Purpose

The lab is the backbone of my home network. It is also a safe, isolated place to learn IT security by building, breaking, and fixing things. The Sandbox VLAN is set aside for controlled experiments. Its internet access is meant to go through a Squid web proxy, which is in progress and not serving it yet.

## Design decisions

- **Log analysis instead of a permanent mirror port.** I considered mirroring all traffic to the Raspberry Pi, but a full-time mirror port risks packet drops, CPU throttling, and storage problems on a Pi. I chose a log-based pipeline instead, keeping temporary port mirroring as an option for deep packet inspection.
- **OPNsense as the only firewall.** The ISP gateway runs in IP passthrough with its Wi-Fi and packet filtering turned off. This gives OPNsense the public IP address, which avoids double NAT. OPNsense is the only firewall and router for my network.
- **Scoped rules for noisy devices.** The Ring cameras and a game console each need a wide range of ports. I gave them static DHCP reservations so those permissive rules apply to those devices only, not the whole IoT VLAN.
- **Aliases for maintainability.** Firewall rules reference named aliases for hosts, subnets, and port groups, so a change is made in one place.
- **Temporary access, then removed.** When the Pi needed internet access to install Docker and software, I created a temporary rule limited to the Pi's address on web ports, then disabled it afterward.
- **Wireless security by segment.** Main uses WPA3 with protected management frames required, Guest has client isolation, and IoT uses WPA2 for device compatibility.
- **Verified downloads.** I checked file hashes for the OPNsense image and the Lubuntu ISO before flashing them.
- **Self-hosted controller.** The UniFi controller runs in Docker on the Pi (Server VLAN), so the access point is managed locally, with no cloud account.

## Troubleshooting highlights

- **Router boot loop.** After I added two flow-control tunables to chase inconsistent Wi-Fi speeds, the router stopped starting. First it gave a hardware error beep code, which a CMOS reset cleared. Then OPNsense crashed during boot. I tried unsetting the tunables at the loader prompt, then booted the installer USB, imported the ZFS pool, and removed them from the configuration file. Neither fixed it. Verbose boot output showed the crash right after the EFI framebuffer initialized, and forcing a basic text console in the loader configuration resolved it.
- **Access point traffic blocked by my own rules.** While chasing slow Wi-Fi speeds, I saw in firewall live view that the access point's DNS, NTP, and logging traffic was hitting the Management VLAN's deny rule. I added allow rules for that traffic; the web rule also permits HTTP(S) and still needs a narrower destination. In later tests the very slow results appeared only when I ran them back to back. I did not confirm the cause, but I stopped tuning.
- **UniFi controller authentication loop.** The controller container failed to start because its database user was never created. I rebuilt the Docker Compose configuration to define that user and relaunched the stack.
- **Sandbox laptop install.** An encrypted-root install of Lubuntu kept failing at the GRUB stage. After checking partitions, crypttab, initramfs, and the bootloader from a live USB, I changed the design. The home partition plus swap stay encrypted, while root does not. I also disabled the splash screen so the passphrase prompt appears reliably.
- **No firewall logs in Grafana.** My queries came back empty, so I checked Loki's labels, then the Promtail container logs. Promtail was listening on TCP while OPNsense sent UDP. After I fixed that, a log format mismatch appeared, so I switched OPNsense to RFC5424. Log collection is still in progress.

## Hardware and cost

The Request for Change, presented to my household as a simulated Change Advisory Board, was approved with a **$290** budget.

| Item | Role | Cost |
| --- | --- | --- |
| HP t620 Plus thin client, 128 GB SanDisk SSD, 65 W adapter, Intel NIC (bundle) | OPNsense router and firewall | $116.43 |
| Netgear 8-port managed gigabit switch | 802.1Q trunk and access ports | $49.99 |
| Ubiquiti UniFi U7 Lite | Wi-Fi with SSID-to-VLAN mapping | $99.99 |
| TP-Link USB 3.0 to gigabit adapter | Wired connection for the Sandbox laptop | $13.99 |
| Inland CAT6 patch cables (3-pack) | Cabling | $8.99 |
| **Planned total** | | **$289.39** |

Unplanned purchases:

| Item | Reason | Cost |
| --- | --- | --- |
| Replacement Intel i350 NIC | The first NIC arrived cracked and was returned | $40.29 |
| HP M.2 standoff screw | Needed to mount the SSD | $16.11 |
| Ubiquiti PoE+ injector | The access point is powered over Ethernet, which the switch does not provide | $21.89 |

Actual spending was $367.68 (roughly $78 over budget) before the refund for the returned NIC.

Reused equipment: a Raspberry Pi, an old Dell laptop for the Sandbox, and the ISP gateway.

**Lesson learned:** I did not check how the access point would be powered before buying it, which caused a delay and an extra purchase. I now check power and compatibility requirements before ordering hardware.

## Repository guide

| Folder / File | Contents |
| --- | --- |
| [01-Legacy-Flat-Network](01-Legacy-Flat-Network) | Original network: gap analysis, diagram, and topology review |
| [02-Hardened-Segmented-Design](02-Hardened-Segmented-Design) | Network plan, firewall rules, architecture diagram, and firewall testing video |
| [03-Change-Management](03-Change-Management) | Implementation plan, RFC, change log, snapshots, and work logs |
| [04-System-Operations](04-System-Operations) | Plain-language internet outage guide and an incident report from using it |
| [project-objectives.md](project-objectives.md) | The project's objectives, including revisions to the original plan |

## Plain-language version
Before the change, my home internet was like a giant studio apartment with no internal walls. The front door is locked, but once someone is inside, they have a key to every drawer, the safe, and the jewelry box. If a 'smart' lightbulb or a cheap security camera gets hacked, the hacker is standing in the middle of the room with our sensitive information.

My project is like remodeling that studio into a secure mansion.
- VLANs (The Walls): Building solid walls and locking the doors between the 'public' areas (like the Guest Wi-Fi or the TV) and our 'private' areas (like my computer and mobile phone).
- OPNsense (The Security Guard): Installing a smart security guard at the front door who checks everyone's ID. He also watches the hallways to make sure the 'Guest' in the living room isn't trying to sneak into the 'Private' bedroom.
- The Result: Even if a hacker 'breaks in' through a cheap smart device, they are shut in that room and can’t wander into the private rooms. It makes our digital life much safer and more organized.

---

*Note: I used Claude, an AI assistant, to help review, edit and redact this documentation. I built and tested the lab myself, and I'm happy to walk through any part of it.*
