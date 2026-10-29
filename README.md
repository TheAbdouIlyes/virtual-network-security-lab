# virtual-network-security-lab

A hands-on cybersecurity lab built with VirtualBox, Kali Linux, Ubuntu, and Wireshark to explore network traffic, HTTP load testing, ARP poisoning, and Man-in-the-Middle (MITM) detection.

The project focuses on generating controlled traffic, capturing packets, analyzing network behavior, and documenting findings in an isolated virtual environment.

## Objectives

- Build an isolated virtual network for cybersecurity experiments.
- Generate HTTP traffic and evaluate server responsiveness under load.
- Explore ARP behavior and investigate MITM interception.
- Capture and analyze packets using Wireshark.
- Interpret PCAP files and document network activity.
- Understand the limitations of packet capture and validate conclusions using evidence.

## Lab Environment

| Component | Role |
|---|---|
| Ryoku (Arch Linux) | Host operating system |
| VirtualBox | Virtualization platform |
| Kali Linux | Security testing and packet analysis |
| Ubuntu 1 | HTTP server and test target |
| Ubuntu 2 | Legitimate HTTP client |
| Wireshark | Packet capture and analysis |
| Ettercap | ARP poisoning and MITM investigation |

## Network Architecture

The lab consists of three virtual machines connected through a VirtualBox Internal Network.

**Internal network:** `intnet-lab`

| Machine | Internal IP | Role |
|---|---|---|
| Kali Linux | `192.168.50.10` | Testing and packet analysis |
| Ubuntu 1 | `192.168.50.20` | HTTP server |
| Ubuntu 2 | `192.168.50.30` | HTTP client |

Each VM was configured with two network adapters:

- **Adapter 1 — NAT:** Provides outbound connectivity when required.
- **Adapter 2 — Internal Network:** Enables communication between the lab VMs through `intnet-lab`.

The internal network is used for the experiments. Unnecessary external connectivity should be disabled during security testing.

## Experiments

### 1. HTTP Load Testing / DoS Simulation

**Objective:** Generate HTTP requests against a test web server and observe the traffic and server response.

Ubuntu 1 hosts a simple Python HTTP server on port `8000`.

Test URL:

`http://192.168.50.20:8000/`

A bounded HTTP load test was performed using ApacheBench. More than 100,000 requests were subsequently reported.

**Observations:**
- The HTTP server responded to requests.
- The server remained available during the reported experiment.
- A successful denial-of-service impact was not established.
- Further measurements are needed to determine whether performance degradation occurred.

**Tools:** ApacheBench, Python HTTP server, curl, Wireshark.

### 2. Man-in-the-Middle (MITM) Investigation

**Objective:** Investigate ARP poisoning and determine whether HTTP traffic between Ubuntu 2 and Ubuntu 1 can be intercepted through Kali.

Ettercap was used to explore ARP poisoning in the isolated lab. Wireshark was used to inspect ARP packets and HTTP traffic.

**Observations:**
- ARP-poisoning activity was reported as started.
- Wireshark displayed a `Duplicate IP address detected` warning.
- HTTP requests were generated from Ubuntu 2 to Ubuntu 1.
- Successful transparent MITM interception and relay have not yet been conclusively verified.

The duplicate-IP warning alone is not proof of a successful MITM attack. Packet-level evidence is required to establish whether traffic was actually intercepted and relayed.

**Tools:** Ettercap, Wireshark, curl.

### 3. Packet Capture and Analysis

The capture `TP-Home.pcapng` was reported as saved on Kali's Desktop.

The capture will be examined for:
- ARP requests, replies, and unusual address mappings.
- TCP connections to the HTTP server.
- HTTP requests and responses.
- Relevant packet sequences and timestamps.
- Evidence supporting or limiting the conclusions of each experiment.

Useful Wireshark display filters:

| Purpose | Filter |
|---|---|
| ARP traffic | `arp` |
| ICMP traffic | `icmp` |
| DNS queries | `dns` |
| HTTP server traffic | `tcp.port == 8000` |
| HTTP packets | `http` |
| Traffic between Ubuntu 1 and Ubuntu 2 | `ip.addr == 192.168.50.20 && ip.addr == 192.168.50.30` |

Packet capture visibility depends on the interface and network configuration. Running Wireshark on Kali does not automatically guarantee visibility into every packet exchanged between the two Ubuntu VMs.

## Current Project Status

| Task | Status |
|---|---|
| Three-VM lab configured | Completed |
| HTTP server configured | Working |
| HTTP load testing performed | Completed |
| Successful DoS impact demonstrated | Not established |
| Ettercap launched | Reported working |
| ARP warning observed | Yes |
| HTTP traffic generated for MITM investigation | Completed |
| Successful MITM relay verified | Pending |
| PCAP saved on Kali | Reported completed |
| PCAP transferred and analyzed on Arch | Completed |

## Safety Guidelines

- Use only systems you own or have explicit authorization to test.
- Keep security experiments confined to the intended virtual lab.
- Prefer bounded, monitored tests and stop if systems become unstable.
- Avoid uncontrolled traffic floods and testing against public services.
- Inspect packet captures before sharing them.
- Do not publish credentials, cookies, session tokens, or other sensitive information.

## Future Improvements

- Complete the PCAP analysis and document packet-level evidence.
- Compare server response times and resource usage under normal and test traffic.
- Verify MITM interception and relay using appropriate evidence.
- Add sanitized screenshots and experiment reports.
- Explore network anomaly detection and SIEM integration.

## Disclaimer

This project is intended for educational purposes and authorized cybersecurity testing in a controlled virtual environment.
