# Architecture

## Purpose
This document describes the test architecture for a Linux-hosted PRTG Multi-platform Remote Probe.

## Logical Architecture
```mermaid

flowchart TB
    PRTG["PRTG Hosted Monitor<br/>Central NMS"]
    subgraph SITE["Remote monitoring site / test LAN"]
      PROBE["Dell OptiPlex 990<br/>Ubuntu 24.04 LTS<br/>PRTG Multi-Platform Remote Probe"]
      ROUTER["MikroTik RB5009<br/>SNMP agent"]
      PROBE -->|"ICMP probes"| ROUTER
      PROBE -->|"SNMP polling"| ROUTER
      ROUTER -.->|"Device and interface data"| PROBE
    end
    PRTG <-->|"NATS connection over TLS"| PROBE
```

## Roles
- PRTG Hosted Monitor: central monitoring platform
- Linux remote probe: performs monitoring tasks from the remote network and communicates results to PRTG
- MikroTik RB5009: test network device exposing SNMP data and respond to permitted ICMP requests.


This diagram represents the lab/test arrangement. It does not imply a production high-availability design, redundant probe, or validated offshore deployment.
