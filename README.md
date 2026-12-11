# Awesome-Server-Host-Monitoring

# Top Server & Host Monitoring Ecosystem

**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  
*Focused on Host Telemetry (CPU, Memory, Disk, Network), Linux/Windows Server Agents, eBPF Kernel Observability, SNMP Monitoring, Container/VM Vitals & Real-Time Alerting*  
**Last updated: December 2026**

This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Server & Host Monitoring**. These systems collect granular operating system metrics, hardware sensor health, process-level resource consumption, network interface throughput, and systemd/service states across bare-metal servers, virtual machines, cloud instances, and edge nodes.

**Examples** include Dynatrace Host Monitoring, Datadog, New Relic, Grafana Cloud, Zabbix, Nagios, Checkmk, SolarWinds, Site24x7, and Netdata (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for real-time per-second server agents, Prometheus exporters, enterprise host/network monitoring suites, lightweight Docker/VPS resource dashboards, and CLI system monitors — ideal for sysadmins, SREs, DevOps engineers, and homelab/cloud infrastructure operators.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace Host Monitoring](https://dynatrace.com)**  
  AI-powered infrastructure observability solution offering OneAgent automatic host discovery, process-level topology mapping, hardware vitals, and Davis AI root-cause analysis.

- **[Datadog Infrastructure Monitoring](https://datadoghq.com)**  
  Cloud-scale server and host monitoring platform uniting live host maps, OS/process metrics, cloud provider integrations, and anomaly alerting.

- **[New Relic Infrastructure Monitoring](https://newrelic.com)**  
  Full-stack observability suite providing real-time Linux/Windows host telemetry, configuration change tracking, container metrics, and alert policies.

- **[Grafana Cloud](https://grafana.com)**  
  Managed observability stack built around Prometheus, Loki, and Grafana Alloy for hosted Linux/Windows node monitoring, dashboards, and on-call alerting.

- **[Zabbix Cloud](https://zabbix.com)**  
  Official managed SaaS hosting for Zabbix enterprise monitoring, providing agent-based and agentless SNMP server tracking with zero maintenance overhead.

- **[Nagios XI](https://nagios.com)**  
  Commercial enterprise server and network monitoring platform built atop Nagios Core with wizard-driven host configuration, capacity planning, and reporting.

- **[Checkmk Cloud & Enterprise](https://checkmk.com)**  
  Hybrid IT infrastructure monitoring platform delivering automated host/service discovery, 2,000+ official check plugins, and low-overhead agent telemetry.

- **[SolarWinds Server & Application Monitor (SAM)](https://solarwinds.com)**  
  Enterprise IT monitoring software tracking physical/virtual server hardware health, OS performance, IIS/SQL/Linux daemons, and capacity forecasts.

- **[Site24x7 Server Monitoring](https://site24x7.com)**  
  Cloud-based server and infrastructure monitoring service supporting Linux, Windows, FreeBSD, macOS, Docker, and VMware with automated root-cause analysis.

- **[Netdata Cloud](https://netdata.cloud)**  
  Real-time, per-second infrastructure monitoring control plane aggregating distributed open-source Netdata agents into unified multi-node health dashboards and ML anomaly alerts.

## Open-Source GitHub Projects

- **[Netdata (`netdata/netdata`)](https://github.com)**  
  High-resolution, zero-configuration real-time server and host monitoring agent collecting thousands of per-second OS, kernel, eBPF, hardware, and container metrics.

- **[Prometheus (`prometheus/prometheus`)](https://github.com)**  
  CNCF graduated time-series monitoring engine forming the backbone of modern cloud-native server metric collection, PromQL querying, and alerting.

- **[Prometheus Node Exporter (`prometheus/node_exporter`)](https://github.com)**  
  Official open-source Prometheus exporter exposing comprehensive Linux and UNIX hardware, CPU, memory, disk I/O, filesystem, and kernel metrics.

- **[Windows Exporter (`prometheus-community/windows_exporter`)](https://github.com)**  
  Official community Prometheus exporter for Windows Server machines collecting WMI/Performance Counter metrics across CPU, memory, IIS, services, and Hyper-V.

- **[Zabbix (`zabbix/zabbix`)](https://github.com)**  
  Enterprise-grade open-source monitoring platform supporting native C/Go agents, agentless SNMP/IPMI/SSH checks, auto-discovery, and SLA alerting.

- **[Checkmk Raw Edition (`Checkmk/checkmk`)](https://github.com)**  
  Open-source edition of Checkmk providing high-speed server and network monitoring with auto-discovery and over 2,000 community and official check plugins.

- **[Icinga 2 (`Icinga/icinga2`)](https://github.com)**  
  Scalable, distributed open-source host and service monitoring system (Nagios fork) featuring rule-based configuration, REST APIs, and cluster high availability.

- **[Nagios Core (`NagiosEnterprises/nagioscore`)](https://github.com)**  
  Classic, battle-tested open-source host and network monitoring engine renowned for its vast ecosystem of Nagios Plugins (`monitoring-plugins`).

- **[Telegraf (`influxdata/telegraf`)](https://github.com)**  
  Plugin-driven open-source server agent written in Go with 300+ input and output plugins for shipping host, database, and hardware metrics to Prometheus, InfluxDB, or VictoriaMetrics.

- **[Grafana (`grafana/grafana`)](https://github.com)**  
  Industry-standard open-source operational dashboarding platform used to visualize host fleet health, Node Exporter metrics, and multi-channel alerts.

- **[VictoriaMetrics (`VictoriaMetrics/VictoriaMetrics`)](https://github.com)**  
  Fast, low-footprint open-source time-series database and monitoring stack (`vmagent` + `victoria-metrics`) optimized for high-cardinality server metrics.

- **[Beszel (`henrygd/beszel`)](https://github.com)**  
  Lightweight, modern open-source server monitoring hub featuring a single-binary agent, Docker container resource stats, historical charts, and configurable alerts.

- **[Glances (`nicolargo/glances`)](https://github.com)**  
  Cross-platform open-source system monitoring tool written in Python offering terminal curses UI, responsive web UI, REST API, and Prometheus/InfluxDB export modes.

- **[Cockpit (`cockpit-project/cockpit`)](https://github.com)**  
  Red Hat-backed open-source web-based graphical interface for Linux servers providing live CPU/memory/disk/network graphs, systemd service control, logs, and terminal access.

- **[Munin (`munin-monitoring/munin`)](https://github.com)**  
  Established, lightweight open-source networked resource monitoring tool generating historical RRD graphs across Linux/UNIX server fleets with simple plugin scripts.

- **[Monit (`tildeslash/monit`)](https://github.com)**  
  Compact, self-healing open-source utility for monitoring UNIX processes, files, directories, and host load—automatically restarting crashed daemons when thresholds breach.

- **[Collectd (`collectd/collectd`)](https://github.com)**  
  High-efficiency C daemon that periodically collects system and application performance metrics with minimal CPU overhead for large server fleets.

- **[osquery (`osquery/osquery`)](https://github.com)**  
  SQL-powered operating system instrumentation framework exposing Linux, macOS, and Windows host state (processes, sockets, users, hardware) as queryable relational tables.

- **[LibreNMS (`librenms/librenms`)](https://github.com)**  
  Auto-discovering open-source PHP/MySQL/SNMP server and network monitoring platform featuring hardware temperature/fan sensors, alerting, and mobile apps.

- **[OpenNMS (`OpenNMS/opennms`)](https://github.com)**  
  Enterprise-grade open-source network and host management platform built for large-scale fault correlation, SNMP/WMI polling, and performance reporting.

### Additional Strong Open-Source Options

- **[btop (`aristocratos/btop`)](https://github.com)** for a modern, mouse-interactive C++ terminal resource monitor displaying live CPU, memory, disk, network, and GPU stats.
- **[htop (`htop-dev/htop`)](https://github.com)** for the indispensable interactive cross-platform CLI process viewer and real-time host load monitor.
- **[cAdvisor (`google/cadvisor`)](https://github.com)** for exposing granular container-level CPU, memory, filesystem, and network metrics on Linux hosts.
- **[smartmontools (`smartmontools/smartmontools`)](https://github.com)** for monitoring S.M.A.R.T. health attributes and predicting NVMe/SSD/HDD drive failures on bare-metal servers.
- **[Grafana Alloy (`grafana/alloy`)](https://github.com)** for an OpenTelemetry-compatible collector distribution unifying host metrics, systemd journal logs, and eBPF profiling.
