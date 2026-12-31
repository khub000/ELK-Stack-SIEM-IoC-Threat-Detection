# ELK Stack SIEM – Threat Intelligence & IoC Integration

## Project Overview

This project demonstrates the deployment and configuration of an ELK Stack (Elasticsearch, Logstash, and Kibana) in a virtualized Windows environment for centralized security monitoring and threat detection.

The lab integrates Windows endpoint logs using Winlogbeat and implements IoC-based detection through Logstash processing and custom indicator dictionaries.

The objective is to understand how SIEM technology and threat intelligence can support SOC monitoring, suspicious activity identification, and security incident investigation.

## Lab Architecture

The environment consists of three virtual machines:

| Machine | Role |
|---|---|
| Ubuntu Linux | Attacker machine |
| Windows Server | Web server and log source |
| Windows Analyst VM | ELK Stack SIEM and security monitoring |

## Technologies Used

- Elasticsearch 8.14.3
- Logstash 8.14.3
- Kibana 8.14.3
- Winlogbeat 8.14.3
- Windows Server
- Ubuntu Linux
- Nmap
- Hydra
- PowerShell

## Implementation

1. Installed and configured Elasticsearch, Logstash, and Kibana.
2. Configured ELK services on the Windows analyst machine.
3. Installed and configured Winlogbeat on the Windows web server.
4. Forwarded endpoint logs to Logstash.
5. Configured Logstash processing using a custom `malware.yml` dictionary.
6. Created a Kibana data view to investigate collected Windows events.
7. Simulated suspicious activities in the isolated lab environment.
8. Investigated account creation and malware-related events.

## Detection Use Cases

### 1. Unauthorized Local Administrator Account Creation

Simulated SSH remote access to the Windows server and created a local user account named `Bob`.

The account was subsequently added to the local Administrators group.

Windows Event ID 4720 was investigated in Kibana to identify the account creation activity.

### 2. Wikiworm.exe Malware Detection Investigation

Used a custom Logstash dictionary-based matching approach to investigate the `Wikiworm.exe` filename and examine related endpoint events.

## Skills Demonstrated

- SIEM deployment and configuration
- Windows event log monitoring
- Log collection and processing
- Threat intelligence and IoC concepts
- Logstash pipeline configuration
- Kibana log investigation
- Security event analysis
- Incident detection and triage

## Documentation

Refer to the `Documentation` directory for the detailed technical lab report, installation procedures, configuration steps, and implementation screenshots.

## Disclaimer

This project was developed for educational and cybersecurity lab purposes. All simulated activities were conducted within an authorized virtual lab environment.
