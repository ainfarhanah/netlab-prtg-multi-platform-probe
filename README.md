# PRTG Multi-Platform Remote Probe on Linux

## Overview

This project documents an experiment to deploy a **PRTG Multi-Platform Remote Probe** on a Linux-based machine.

Our operations team experienced monitoring interruptions caused by automatic Windows updates and system restarts on existing monitoring machines. These interruptions affected the availability and continuity of network monitoring.

To address this, we decided to explore deploying the PRTG Multi-Platform Remote Probe on a Linux-based machine as an alternative platform for remote network monitoring and troubleshooting.

## Hardware Specifications

An older Dell OptiPlex 990 Desktop PC running **Ubuntu 24.04 LTS Desktop** is used as the test environment to host the PRTG Multi-Platform Remote Probe.

| Component | Specification |
|---|---|
| Model | Dell OptiPlex 990 |
| Processor | Intel® Core™ i3-2120 (4 threads) |
| Memory | 16 GB RAM |
| Storage | 500.1 GB |
| Firmware | A13 |
| Operating System | Ubuntu 24.04 LTS Desktop |

## Network Equipment

The remote probe is configured and tested to retrieve monitoring data from the following network equipment:

| Device | Description |
|---|---|
| MikroTik RB5009 | Network router |
| SNMP Version | SNMPv2c |

## Software and Monitoring Infrastructure

**PRTG Hosted Monitor** is the primary Network Monitoring System (NMS) used by our operations team to monitor network infrastructure across remote sites, including offshore locations.

The Linux-based Multi-Platform Remote Probe is integrated with PRTG Hosted Monitor to collect monitoring data from network devices through SNMP.

## Network Architecture
                 ┌──────────────────────────────┐
                 │      PRTG Hosted Monitor     │
                 │                              │
                 │  Central Network Monitoring  │
                 │             NMS              │
                 └──────────────┬───────────────┘
                                │
                                │ NATS Communication
                                │
                 ┌──────────────▼───────────────┐
                 │       Remote Site / LAN      │
                 │                              │
                 │  ┌────────────────────────┐  │
                 │  │   Dell OptiPlex 990    │  │
                 │  │                        │  │
                 │  │   Ubuntu 24.04 LTS     │  │
                 │  │                        │  │
                 │  │  PRTG Multi-Platform   │  │
                 │  │     Remote Probe       │  │
                 │  └────────────┬───────────┘  │
                 │               │              │
                 │               │              │
                 │          SNMPv2c / ICMP      │
                 │               │              │
                 │  ┌────────────▼───────────┐  │
                 │  │    MikroTik RB5009     │  │
                 │  │                        │  │
                 │  │    Network Router      │  │
                 │  │    SNMP Agent          │  │
                 │  └────────────────────────┘  │
                 │                              │
                 └──────────────────────────────┘

## Screenshots
![alt text](screenshots/image.png)

