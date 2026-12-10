# Firewall Implementation Logic: VLAN Segmentation (inspired by Zero Trust)
This document outlines the stateful inspection rules for the OPNsense firewall.

- **Global Policy:** Default Deny (All traffic is blocked unless a specific 'Allow' rule exists). To facilitate monitoring, explicit "Block & Log" (or "Reject & Log") rules are set on the Server, IoT, Sandbox, and Management VLANs, so that denied traffic is recorded. Collecting those logs in the monitoring stack is still in progress.
- **Note on Splunk:** The original plan sent logs to Splunk. The plan changed to Grafana and Loki. Configuration screenshots taken before that change still show Splunk descriptions and port 9997 in SIEM_Ports.
- **Aliases:** hosts, subnets, and port groups are named once and reused in the rules.

#### Alias Definitions
- **Main_Admin_Host:** 10.0.10.10
	- Static IP Address for my PC
- **Rasp_Pi:** 10.0.30.10
	- Static IP Address for the Raspberry Pi
- **SIEM_Ports:** 514, 1514, 2055
	- Facilitates secure security monitoring by consolidating the ports for centralized system logging (Syslog on 514, and on 1514 for the log agent, Grafana Alloy, planned) and network flow analysis (NetFlow). NetFlow export is not set up yet. Port 9997, reserved for the originally planned Splunk Universal Forwarder, has been removed.
- **Main_Net:** 10.0.10.0/24
	- IP Address range for the Main VLAN
- **Guest_Net:** 10.0.20.0/24
	- IP Address range for the Guest VLAN
- **Server_Net:** 10.0.30.0/24
	- IP Address range for the Server VLAN
- **IoT_Net:** 10.0.40.0/24
	- IP Address range for the IoT VLAN
- **Sandbox_Net:** 10.0.50.0/24
	- IP Address range for the Sandbox VLAN
- **MGMT_Net:** 10.0.60.0/24 
	- IP Address range for the Management VLAN
- **Private_Networks:** 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16
	- The private (RFC 1918) IPv4 ranges, which include the VLANs I created
- **SIEM_Alert_Ports:** 25, 587, 8088, 8089, 465, 9997
	- Facilitates outbound communication from the security stack to authorized administrative endpoints by consolidating protocols for secure email notifications (SMTP/S). Ports 8088, 8089, and 9997 are left over from the Splunk plan.
- **Server_Admin_Ports:** 22, 80, 443, 445, 2049, 5000, 5001, 137:139, 1900, 3702, 8000, 9997, 9100, 631, 515, 5353
	- Facilitates comprehensive management of the server segment by consolidating protocols for secure remote access (SSH), web-based administration (HTTP/S), enterprise file sharing (SMB/NFS), network discovery ports (WSD/mDNS/NetBIOS; broadcast discovery would also need a repeater), and multi-protocol printing and scanning services (IPP/RAW/LPR).
- **IoT_Services:** 80, 443, 123, 53, 1194, 8008, 8009, 3478, 3479, 161, 162, 500, 3000, 3001, 3074, 3544, 4500, 5061, 5353, 8557, 9100, 9955, 9998, 9999
	- The outbound ports that services on the IoT devices use. IoT devices may reach the internet only on these ports (plus DNS to the firewall, ping, logs to the Pi, and the camera and console rules); private networks are otherwise blocked.
- **Ring_Cameras:** 10.0.40.50, 10.0.40.51, 10.0.40.52, 10.0.40.53, 10.0.40.54, 10.0.40.55, 10.0.40.56
	- Static IP Addresses for my 7 security cameras (.57 to .59 are left free for future cameras).
- **Ring_Video:** 16500:65000
	- Permits the high-range TCP/UDP ports that Ring video needs, for my cameras only.
- **Sandbox_Services:** 53, 3128, 3129
	- Protocol-break design: the Sandbox may only reach DNS and the web proxy on the firewall, so web traffic passes through one inspection point. Transparent interception is still in progress. No proxy interface is selected right now.
- **Nintendo_Ports:** 45000:65535
	- A high port range I allow for the Nintendo Switch's online gaming
- **Nintendo_Switch:** 10.0.40.30
	- Static IP Address for the Nintendo Switch so that I can allow only the Switch access to Nintendo_Ports.
- **UniFi_Ports:** 3478, 10001, 1900, 8080
	- Ports needed for the Access Point
- **Web_GUI_Ports:** 443, 80
	- Allows access just to HTTP and HTTPS
- **Web_Ports:** 53, 80, 123, 443
	- Ports needed for a simple web connection (DNS, HTTP(S), NTP)
## Inter-VLAN Routing Matrix

| **Interface**  | **Source**      | **Protocol** | **Destination**   | **Dest Port**      | **Action** | **Description**                                                                                 |
| -------------- | --------------- | ------------ | ----------------- | ------------------ | ---------- | ----------------------------------------------------------------------------------------------- |
| **Main**       | Main_Admin_Host | Any          | MGMT_Net          | Any                | **ALLOW**  | Full access to MGMT VLAN from main PC                                                           |
| **Main**       | Main_Admin_Host | TCP/UDP      | This Firewall     | Web_GUI_Ports      | **ALLOW**  | Explicitly allow main PC to access the OPNsense web GUI                                         |
| **Main**       | Main_Admin_Host | TCP/UDP      | Rasp_Pi           | 8443               | **ALLOW**  | Explicitly allow main PC to access the Raspberry Pi at port 8443 to access the AP's controller. |
| **Main**       | Any             | Any          | MGMT_Net          | Any                | **BLOCK**  | Block all other devices from accessing the management VLAN                                      |
| **Main**       | Any             | TCP/UDP      | This Firewall     | Web_GUI_Ports      | **BLOCK**  | Block any other devices from accessing the OPNsense web GUI (currently disabled, to be fixed)   |
| **Main**       | Any             | TCP/UDP      | Rasp_Pi           | 8443               | **BLOCK**  | Block other devices from accessing the Access Point's controller                                 |
| **Main**       | Main_Admin_Host | TCP/UDP      | Server_Net        | Server_Admin_Ports | **ALLOW**  | Explicitly allow main PC to manage the Server VLAN so I can log it                              |
| **Main**       | Main_Net        | Any          | Any               | Any                | **ALLOW**  | Allow Main VLAN to everything (LAN & WAN)                                                       |
| **Guest**      | Guest_Net       | TCP/UDP      | 10.0.20.1/24      | DOMAIN (53)        | **ALLOW**  | Allow Guest VLAN to query DNS                                                                   |
| **Guest**      | Guest_Net       | TCP/UDP      | Rasp_Pi           | SIEM_Ports         | **ALLOW**  | From Guest, allow Syslog, NetFlow, and log agents to send logs to the Pi                        |
| **Guest**      | Guest_Net       | Any          | !Private_Networks | Any                | **ALLOW**  | Allow Guest traffic if it is NOT to private networks                                            |
| **Server**     | Server_Net      | TCP/UDP      | Main_Admin_Host   | SIEM_Alert_Ports   | **ALLOW**  | Allow traffic from Server if going to Main PC through ports used for alerts                     |
| **Server**     | Server_Net      | Any          | Any               | Any                | **BLOCK**  | Explicitly block all traffic to log packets handled by this rule                                |
| **IoT**        | IoT_Net         | TCP/UDP      | 10.0.40.1/24      | DOMAIN (53)        | **ALLOW**  | Allow IoT VLAN to query DNS                                                                     |
| **IoT**        | IoT_Net         | ICMP         | !Private_Networks | Any                | **ALLOW**  | Allow IoT to ping the internet                                                                  |
| **IoT**        | IoT_Net         | TCP/UDP      | Rasp_Pi           | SIEM_Ports         | **ALLOW**  | From IoT, allow Syslog, NetFlow, and log agents to send logs to the Pi                          |
| **IoT**        | Ring_Cameras    | TCP/UDP      | !Private_Networks | Ring_Video         | **ALLOW**  | Allow Ring cameras to use the large port range required for video streaming                     |
| **IoT**        | Nintendo_Switch | TCP/UDP      | !Private_Networks | Nintendo_Ports     | **ALLOW**  | Allow Nintendo Switch to use the large port range for online gaming                             |
| **IoT**        | IoT_Net         | TCP/UDP      | !Private_Networks | IoT_Services       | **ALLOW**  | Allow ports needed by services on IoT devices                                                   |
| **IoT**        | IoT_Net         | Any          | Any               | Any                | **BLOCK**  | Explicitly block all traffic to log packets handled by this rule                                |
| **Sandbox**    | Sandbox_Net     | UDP          | Any               | HTTPS (443)        | **REJECT** | Force failover to TCP by rejecting QUIC                                                         |
| **Sandbox**    | Sandbox_Net     | TCP/UDP      | This Firewall     | Sandbox_Services   | **ALLOW**  | Allow proxied internet access from Sandbox                                                      |
| **Sandbox**    | Server address  | TCP          | Any               | Any                | **ALLOW**  | Allow Proxy to communicate back to Sandbox clients                                              |
| **Sandbox**    | Sandbox_Net     | TCP/UDP      | Rasp_Pi           | SIEM_Ports         | **ALLOW**  | From Sandbox, allow Syslog, NetFlow, and log agents to send logs to the Pi                      |
| **Sandbox**    | Sandbox_Net     | Any          | Any               | Any                | **BLOCK**  | Explicitly block all traffic to log packets handled by this rule                                |
| **Management** | MGMT_Net        | TCP/UDP      | Rasp_Pi           | SIEM_Ports         | **ALLOW**  | From Management, allow Syslog, NetFlow, and log agents to send logs to the Pi                   |
| **Management** | 10.0.60.20      | TCP/UDP      | Rasp_Pi           | UniFi_Ports        | **ALLOW**  | Allow AP to talk to its controller                                                              |
| **Management** | MGMT_Net        | TCP/UDP      | Any               | Web_Ports          | **ALLOW**  | Allows Management to access web ports                                                           |
| **Management** | MGMT_Net        | UDP          | Rasp_Pi           | 5514               | **ALLOW**  | Allow UniFi Devices to send logs to controller                                                  |
| **Management** | MGMT_Net        | Any          | Any               | Any                | **REJECT** | Explicitly reject all traffic to log packets handled by this rule                               |

Note: Rules are separated in OPNsense by interface, and within each interface they are applied in top-down priority; specific inter-VLAN restrictions are placed above general WAN egress rules. 

## Known gaps (to be fixed)

- The rule that blocks other Main VLAN devices from the OPNsense web GUI is disabled, so any Main VLAN device can open the login page. The rule caused unexpected trouble for one PC and needs troubleshooting.
- Only my PC has the named Server VLAN admin rule, but the "Allow Main VLAN to everything" rule below it still lets other Main devices reach the Server VLAN.
- Guest, IoT, Sandbox, and Management may send logs to the Pi. The untrusted segments may not need these rules.
- The Sandbox rule with the source "Server address" is unlikely to ever match and should be reviewed.
- Every switch port is still a member of the default VLAN 1. Untagged traffic goes to each port's own VLAN, but removing VLAN 1 from the access ports would close the gap for tagged frames.
- Devices on the Management VLAN (the switch and access point) can connect out to any address on ports 53, 80, 123, and 443. That includes other VLANs and the OPNsense web GUI. This rule only covers connections that start on the Management VLAN; it should be limited to the internet, with DNS and NTP allowed to the firewall.
- The Sandbox web proxy has no rule yet that denies private addresses. Because the proxy runs on the firewall, a working proxy could let a Sandbox computer reach internal web pages.
- Splunk-era ports are still allowed: 8088, 8089, and 9997 in SIEM_Alert_Ports, plus 9997 in Server_Admin_Ports. Printing ports also remain there from before the printer moved to IoT.
- The Server VLAN alert rule only reaches my PC. Sending email or webhooks to an outside service would need another rule.

