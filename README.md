# Project-3-Network-Intrusion-Detection-using-Suricata-and-Wazuh-SIEM
## Project Overview
This project demonstrates the setup and integration of a Network Intrusion Detection System (NIDS) with a Security Information and Event Management (SIEM) platform. By using Suricata to monitor network traffic and Wazuh to centralize and analyze alerts, this lab simulates a professional Security Operations Center (SOC) environment.

## Lab Architecture
Attacker Machine: Kali Linux (IP: 192.168.0.115)

SIEM & NIDS Machine: Ubuntu Server (IP: 192.168.0.79)

Wazuh Manager: Collects and parses logs.

Suricata IDS: Inspects network traffic on interface enp0s3.

Network: VirtualBox Bridged/NAT Network.

## Prerequisites
VirtualBox

Kali Linux VM (Attacker)

Ubuntu Server VM (Wazuh Manager installed)

Suricata 7.0+

Network Connectivity: Both VMs on the same subnet (192.168.0.0/24).

## Step-by-Step Implementation
1. Suricata Installation & Configuration
Install Suricata and update the rule signatures:

sudo apt update && sudo apt install suricata -y
sudo suricata-update
Configure the network interface in /etc/suricata/suricata.yaml:

Set HOME_NET to [192.168.0.0/24]

Set af-packet interface to enp0s3

Enable Promiscuous mode:

sudo ip link set enp0s3 promisc on
2. Service Management
Start and enable the Suricata service:

sudo systemctl enable suricata
sudo systemctl start suricata
sudo systemctl status suricata
3. Wazuh Integration
Edit the Wazuh manager configuration (/var/ossec/etc/ossec.conf) to monitor Suricata’s JSON logs:

XML

<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
Restart Wazuh to apply changes:

sudo systemctl restart wazuh-manager
4. Attack Simulation
From the Kali Linux machine, perform an aggressive scan or a forced NIDS test:

# Aggressive Nmap Scan
sudo nmap -A 192.168.0.79

# Forced NIDS Test
curl http://testmynids.org/uid/index.html

## Monitoring & Results
Local Logs: Alerts are captured in /var/log/suricata/eve.json.

SIEM Dashboard: Real-time alerts are visible in the Wazuh Dashboard under the Discover tab.

Key Detections Captured:
SURICATA ICMPv4 unknown code

SURICATA HTTP invalid content length field in request

GPL ATTACK_RESPONSE id check returned root

## Conclusion
This lab demonstrates the "Monitor" and "Detect" phases of the Cyber Defense Life Cycle. By integrating Suricata with Wazuh, we transformed raw network packets into actionable security intelligence, allowing a SOC analyst to identify the source and nature of an attack in real-time.
