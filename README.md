# FortiGate Network & SD-WAN Monitoring for Grafana & Zabbix

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Zabbix](https://img.shields.io/badge/Zabbix-6.4%20%7C%207.x%20%7C%208.0-red.svg)](https://www.zabbix.com/)
[![Grafana](https://img.shields.io/badge/Grafana-10.x%20%7C%2011.x%20%7C%2012.x%20%7C%2013.x-orange.svg)](https://grafana.com/)
[![Template](https://img.shields.io/badge/Zabbix%20Template-FortiGate%20by%20SNMP%20(Official)-blue.svg)](https://www.zabbix.com/integrations/fortigate)

> 🇮🇷 **Persian Documentation (مستندات فارسی):** [README.fa.md](./README.fa.md)

A **100% auto-discovering**, production-ready Grafana dashboard for **FortiGate Network Interfaces & SD-WAN Performance SLA Monitoring**, powered exclusively by the **official Zabbix `FortiGate by SNMP` template** — **zero custom Zabbix items, zero custom scripts, and zero hardcoded interface or firewall names**.

---

## Dashboard Preview

![FortiGate Network & SD-WAN Monitoring Preview](./docs/images/dashboard-preview.jpg)

---

## Key Features

- **100% Official Zabbix Template Compatibility**: Uses **only** native SNMP items from the official Zabbix `FortiGate by SNMP` template. No custom OIDs, external scripts, or template modifications required.
- **Full Dynamic Auto-Discovery**: Automatically populates Host Groups, FortiGate Firewalls, Network/WAN Interfaces, and SD-WAN Health Check SLAs via Grafana template variables (`$DS_ZABBIX`, `$group`, `$host`, `$interface`, `$sla_primary`).
- **Multi-Layer Availability Correlation**: Side-by-side **State Timeline** comparing **Physical Port Operational Status** vs. **SD-WAN Health Check State** — instantly distinguishing physical link flaps from upstream ISP/routing blackouts.
- **Traffic & Bandwidth Visibility**: Real-time Download/Upload throughput curves plus integrated Total Download, Total Upload, Total Traffic, Link Speed, and Port Status KPI cards.
- **SD-WAN SLA Quality Metrics**: Live SLA availability percentage gauge, average packet loss gauge, health status indicator (`SD-WAN OK` / `SD-WAN DOWN`), and dual-axis **Packet Loss & Jitter** time-series graph.
- **Zabbix 7.x & 8.0 Ready**: Pre-configured with `useTrends: "false"` on history-sensitive queries for seamless compatibility with `alexanderzobnin-zabbix-app` on Zabbix 7.x / 8.0 and Grafana 12 / 13.

---

## Panel Overview (11 Panels)

| Row | Panel | Visualization | What It Shows |
| :---: | :--- | :--- | :--- |
| **1** | **Total Download (`$interface`)** | Stat | Cumulative inbound traffic over the selected time range |
| **1** | **Total Upload (`$interface`)** | Stat | Cumulative outbound traffic over the selected time range |
| **1** | **Total Traffic (`$interface`)** | Stat | Combined bidirectional traffic volume |
| **1** | **Link Speed (`$interface`)** | Stat | Negotiated interface link speed (e.g., `1 Gbps`, `10 Gbps`) |
| **1** | **Port Status (`$interface`)** | Stat | Live physical interface operational state (`UP` / `DOWN`) |
| **2** | **SD-WAN SLA (`$sla_primary`)** | Gauge | Computed SD-WAN SLA uptime percentage |
| **2** | **SD-WAN SLA Avg Packet Loss** | Gauge | Average packet loss across the selected time window |
| **2** | **SD-WAN SLA Status** | Stat | Current health check status (`SD-WAN OK` / `SD-WAN DOWN`) |
| **3** | **Multi-Layer Availability Timeline** | State Timeline | Correlated timeline of **Physical Port** vs **SD-WAN Health** |
| **4** | **SD-WAN SLA - Packet Loss & Jitter** | Time Series | Dual-axis graph of packet loss (`%`) and jitter (`ms`) |
| **5** | **Real-Time Bandwidth Usage** | Time Series | Inbound (Download) and Outbound (Upload) throughput (`bps`) |

---

## Required Zabbix Items (100% Native)

All **7 items** used by this dashboard are created automatically by Zabbix's built-in **FortiGate by SNMP** template:

| Metric | Official Zabbix Item Pattern |
| :--- | :--- |
| Download Throughput | `Interface <ifName>: Bits received` |
| Upload Throughput | `Interface <ifName>: Bits sent` |
| Interface Speed | `Interface <ifName>: Speed` |
| Operational Status | `Interface <ifName>: Operational status` |
| SD-WAN Packet Loss | `SD-WAN Health check <SLA> on interface <ifName>: Packets loss` |
| SD-WAN Jitter | `SD-WAN Health check <SLA> on interface <ifName>: Jitter` |
| SD-WAN Health State | `SD-WAN Health check <SLA> on interface <ifName>: State` |

---

## Auto-Discovery Variables

| Variable | Label | Auto-Discovered From |
| :--- | :--- | :--- |
| `$DS_ZABBIX` | Zabbix Datasource | Selected at Grafana import time |
| `$group` | Host Group | All Zabbix host groups |
| `$host` | Firewall Host | Hosts inside `$group` |
| `$interface` | Interface / WAN Link | Regex-extracted from `Interface (...): Bits received` on `$host` |
| `$sla_primary` | SD-WAN SLA | Regex-extracted from `SD-WAN Health check (...) on interface $interface: State` |

---

## Prerequisites

1. **Zabbix Server** (`6.4`, `7.x`, or `8.0`) monitoring your FortiGate firewall(s) with the official **`FortiGate by SNMP`** template.
2. **FortiGate SD-WAN Performance SLAs** configured on the firewall (for the SD-WAN panels; physical interface panels work even without SD-WAN).
3. **Grafana** (`10.x` – `13.x`) with the official **[Zabbix Data Source plugin](https://grafana.com/grafana/plugins/alexanderzobnin-zabbix-app/)** (`alexanderzobnin-zabbix-app`) installed and connected.

---

## Quick Start (1-Minute Import)

1. Download [`grafana/fortigate-sdwan-network-monitoring.json`](./grafana/fortigate-sdwan-network-monitoring.json).
2. In Grafana, navigate to **Dashboards → New → Import**.
3. Upload the JSON file (or paste its contents).
4. Select your **Zabbix Datasource** when prompted and click **Import**.
5. Use the top dropdowns (**Host Group → Firewall Host → Interface / WAN Link → SD-WAN SLA**) to inspect any firewall and WAN link in your environment immediately.

---

## Repository Structure

```text
.
├── grafana/
│   └── fortigate-sdwan-network-monitoring.json   # Ready-to-import Grafana dashboard (11 panels)
├── docs/
│   └── images/
│       └── dashboard-preview.jpg                 # Dashboard sample preview
├── README.md                                     # English documentation
├── README.fa.md                                  # Persian documentation
├── LICENSE                                       # MIT License
└── .gitignore
```

---

## Contributing & License

Contributions, issues, and feature requests are welcome!
Licensed under the **MIT License** — see [LICENSE](./LICENSE) for details.

**Author:** [AmirhesamNiami](https://github.com/AmirHesamNiami)
