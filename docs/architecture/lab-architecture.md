# Lab Architecture

## Overview

Home SIEM lab built with Wazuh, Docker, and Linux to simulate a real-world 
security monitoring environment.

## Components

| Component | Role | Technology |
|---|---|---|
| Wazuh Manager | Event correlation and alert generation | Wazuh 4.x |
| Wazuh Indexer | Event storage and search | OpenSearch |
| Wazuh Dashboard | Visualization and investigation | Kibana-based |
| Linux Agent | Linux log collection | Wazuh Agent |
| Windows Agent | Windows Event Log collection | Wazuh Agent |

## Network

- Docker internal network: 172.20.0.0/24
- Dashboard access: https://localhost:443
- Agent communication: port 1514/UDP, 1515/TCP

## Hardware Requirements

| Resource | Minimum | Recommended |
|---|---|---|
| RAM (VM) | 4 GB | 6 GB |
| CPU (VM) | 2 vCPUs | 4 vCPUs |
| Disk (VM) | 50 GB | 60 GB |