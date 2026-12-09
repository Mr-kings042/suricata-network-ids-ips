# Network Intrusion Detection and Prevention System Using Suricata

## Project Overview

This project demonstrates the design and implementation of a network intrusion detection solution using **Suricata**, an open-source network security monitoring and IDS/IPS engine.

The implementation was carried out in an isolated virtual laboratory using two Kali Linux virtual machines hosted on Oracle VirtualBox.

One machine was configured as the network monitoring system, while the second machine generated controlled network traffic to test the detection rules.

Suricata monitored traffic on the internal network interface and generated security alerts when traffic matched the custom detection rules.

> **Implementation scope:** The practical work documented here demonstrates network intrusion detection and alert generation. Inline intrusion prevention and traffic blocking were not demonstrated as part of this implementation.

## Project Objectives

- Build an isolated virtual network for security testing.
- Install and configure Suricata on Kali Linux.
- Monitor network traffic through a dedicated interface.
- Develop custom detection rules for ICMP echo requests and repeated TCP SYN activity.
- Generate controlled traffic using Nmap and Linux networking tools.
- Examine Suricata alerts and event logs.
- Document the implementation and test results.

## Laboratory Architecture

| Component | Configuration |
|---|---|
| Virtualization platform | Oracle VirtualBox |
| Operating system | Kali Linux |
| Monitoring machine | Kali Linux 1 |
| Traffic generator | Kali Linux 2 |
| Internal network | NIDS-LAB |
| Network subnet | 192.168.100.0/24 |
| Monitoring IP | 192.168.100.10 |
| Traffic generator IP | 192.168.100.20 |
| Monitoring interface | eth1 |
| Detection engine | Suricata 8.0.8 |

### Network Traffic Flow

```text
Kali Linux 2
Traffic Generator
192.168.100.20
       |
       | NIDS-LAB Internal Network
       |
       v
Kali Linux 1
Monitoring Machine
192.168.100.10
       |
       v
Suricata Detection Engine
       |
       v
Custom Detection Rules
       |
       v
Security Alerts
       |
       v
fast.log and eve.json
```

## Tools and Technologies

- **Kali Linux:** Operating system for the laboratory machines.
- **Oracle VirtualBox:** Virtualisation platform.
- **Suricata 8.0.8:** Network intrusion detection and security monitoring.
- **Nmap:** Controlled network scanning and TCP SYN traffic generation.
- **tcpdump:** Network packet capture and inspection.
- **Linux networking utilities:** Interface and connectivity configuration.
- **YAML:** Suricata configuration format.
- **Suricata Rules:** Custom traffic detection logic.

## Custom Detection Rules

The project uses two custom Suricata rules.

### 1. ICMP Echo Request Detection

```suricata
alert icmp any any -> $HOME_NET any (msg:"LOCAL ALERT: ICMP Echo Request Detected"; itype:8; sid:1000001; rev:2;)
```

This rule identifies ICMP echo request packets directed towards the configured protected network.

### 2. TCP SYN Scan Detection

```suricata
alert tcp any any -> $HOME_NET any (msg:"LOCAL ALERT: Possible TCP SYN Port Scan"; flags:S; flow:stateless; detection_filter: track by_src, count 20, seconds 10; sid:1000002; rev:2;)
```

This rule generates an alert when repeated TCP SYN packets from a source match the configured threshold within the observation period.

These rules generate alerts; they do not independently block traffic.

## Testing and Validation

### ICMP Detection Test

ICMP traffic was generated from Kali Linux 2 towards Kali Linux 1.

Test command:

```bash
ping -c 5 192.168.100.10
```

The traffic was monitored using tcpdump and Suricata.

The ICMP rule generated matching alert records in:

- `fast.log`
- `eve.json`

The relevant rule identifier was `1000001`.

### TCP SYN Detection Test

A controlled TCP SYN scan was performed against the monitoring machine.

Test command:

```bash
sudo nmap -sS -p 1-1000 --reason 192.168.100.10
```

The traffic was evaluated against the custom TCP SYN detection rule with SID `1000002`.

The corresponding Nmap output and Suricata alert records are included in the evidence directory when available.

## Repository Structure

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── Project-Documentation-Report.pdf
│   ├── network-architecture.png
│   └── screenshots/
├── config/
│   ├── suricata.yaml
│   └── README.md
├── rules/
│   └── local.rules
├── evidence/
│   ├── logs/
│   ├── packet-captures/
│   └── scan-results/
└── scripts/
    └── collect-evidence.sh
```

## Evidence

The `evidence/` directory contains selected outputs from the laboratory tests:

- Filtered Suricata alert logs.
- Structured Suricata JSON events.
- ICMP and TCP SYN packet captures.
- Nmap scan output.

The `docs/screenshots/` directory contains screenshots of the configuration, testing process, and results.

The packet captures and logs are provided for educational and verification purposes.

## Reproducing the Tests

1. Set up two Kali Linux virtual machines in Oracle VirtualBox.
2. Connect both machines to an Internal Network named `NIDS-LAB`.
3. Configure their internal interfaces with the laboratory IP addresses.
4. Install Suricata on the monitoring machine.
5. Configure Suricata to monitor `eth1`.
6. Add the custom rules from `rules/local.rules` to the Suricata rules configuration.
7. Validate the configuration:

   ```bash
   sudo suricata -T -c /etc/suricata/suricata.yaml
   ```

8. Start Suricata:

   ```bash
   sudo suricata -c /etc/suricata/suricata.yaml --af-packet
   ```

9. Generate ICMP traffic from the second machine:

   ```bash
   ping -c 5 192.168.100.10
   ```

10. Generate controlled TCP SYN scan traffic:

    ```bash
    sudo nmap -sS -p 1-1000 --reason 192.168.100.10
    ```

11. Review the Suricata alert logs:

    ```bash
    sudo tail -n 20 /var/log/suricata/fast.log
    ```

    ```bash
    sudo grep '"event_type":"alert"' /var/log/suricata/eve.json
    ```

**Configuration note:** Interface names, network addresses, rule paths, and other settings may need to be adjusted to match the user's environment.

## Limitations and Future Improvements

The implementation was conducted in a small isolated virtual environment and is intended for learning and demonstration.

Future improvements include:

- Configure and test Suricata in inline IPS mode.
- Verify actual traffic blocking in a controlled environment.
- Expand the custom detection rules.
- Integrate Suricata with a centralised monitoring and alerting platform.
- Develop automated log collection and analysis.
- Perform additional protocol and attack-simulation tests.

## Project Documentation

The full project report is available in:

`docs/Project-Documentation-Report.pdf`

## Disclaimer

This project was developed for educational and authorised laboratory testing only. Network scanning and security testing should only be performed on systems and networks for which permission has been granted.

## Author

**[Your Full Name]**

Cybersecurity Project

**Project:** Design and Implementation of a Network Intrusion Detection and Prevention System Using Open-Source Security Tools
