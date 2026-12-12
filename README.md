# Awesome-Security-Information-Event-Management-SIEM

# Top Security Information & Event Management (SIEM) Ecosystem

**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  
*Focused on SIEM, Log Aggregation & Security Data Lakes, Detection-as-Code (Sigma), Endpoint & Network Telemetry, Threat Intel Enrichment & Open-Source SOAR*  
**Last updated: December 2026**

This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **Security Information & Event Management (SIEM)**. These systems centralize, parse, normalize, and correlate security logs and telemetry across cloud workloads, endpoints, networks, and business applications—enabling real-time MITRE ATT&CK threat detection, compliance auditing, forensic log search, and automated incident response.

**Examples** include SAP Enterprise Threat Detection, Splunk Enterprise Security, Microsoft Sentinel, Datadog Cloud SIEM, Sumo Logic Cloud SIEM, Exabeam, Securonix, LogRhythm, IBM QRadar, and Panther (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for unified open-source SIEM/XDR suites, high-speed columnar security data lakes, Detection-as-Code rule engines (Sigma), log normalization pipelines (Vector/Fluent Bit/Logstash), network sensors (Suricata/Zeek), and open-source SOAR platforms — ideal for SOC analysts, detection engineers, blue teams, and security architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[SAP Enterprise Threat Detection (ETD)](https://sap.com)**  
  Specialized enterprise SIEM solution designed to monitor SAP landscapes, ERP application logs, and business-critical transactions for insider threats and cyberattacks.

- **[Splunk Enterprise Security (Cisco)](https://splunk.com)**  
  Industry-standard enterprise SIEM and SOC platform delivering risk-based alerting, threat intelligence correlation, SPL threat hunting, and SOAR integration.

- **[Microsoft Sentinel](https://microsoft.com)**  
  Cloud-native SIEM and SOAR platform built on Azure featuring AI-assisted threat analytics, Microsoft Defender XDR integration, and hundreds of data connectors.

- **[Datadog Cloud SIEM](https://datadoghq.com)**  
  Real-time cloud security monitoring solution analyzing operational and security logs on the fly with out-of-the-box MITRE ATT&CK detection rules.

- **[Sumo Logic Cloud SIEM](https://sumologic.com)**  
  Cloud-native SIEM offering automated alert triage, entity correlation, compliance reporting, and multi-cloud log analytics.

- **[Exabeam](https://exabeam.com)**  
  AI-driven SecOps and User and Entity Behavior Analytics (UEBA) platform automating timeline reconstruction, insider threat detection, and TDIR workflows.

- **[Securonix](https://securonix.com)**  
  Cloud-native Next-Gen SIEM combining UEBA, behavioral threat detection, threat intelligence, and automated response on a scalable data lake architecture.

- **[LogRhythm (Exabeam)](https://logrhythm.com)**  
  Enterprise SIEM platform uniting log management, network and endpoint monitoring, UEBA, and compliance reporting for on-premise and hybrid SOCs.

- **[IBM Security QRadar SIEM](https://ibm.com)**  
  Enterprise SIEM solution offering real-time log and network flow correlation, MITRE ATT&CK mapping, offense prioritization, and hybrid cloud visibility.

- **[Panther](https://panther.com)**  
  Cloud-scale, Detection-as-Code SIEM built for security engineering teams using Python detection rules, Snowflake/data-lake storage, and CI/CD Git workflows.

## Open-Source GitHub Projects

- **[Wazuh (`wazuh/wazuh`)](https://github.com)**  
  Leading unified open-source XDR and SIEM platform providing endpoint agents, log data analysis, file integrity monitoring (FIM), vulnerability detection, and active response.

- **[Elastic Security (`elastic/kibana` & `elastic/detection-rules`)](https://github.com)**  
  Open-source SIEM, endpoint security, and threat hunting suite backed by Elasticsearch with thousands of community-maintained MITRE ATT&CK detection rules.

- **[OpenSearch Security Analytics (`opensearch-project/security-analytics`)](https://github.com)**  
  Apache 2.0 open-source SIEM solution built into OpenSearch featuring native Sigma rule ingestion, correlation engines, threat intelligence feeds, and alerting.

- **[Graylog Open (`Graylog2/graylog2-server`)](https://github.com)**  
  Scalable open-source log management and SIEM foundation offering high-speed ingestion pipelines, structured parsing, dashboards, and threshold alerting.

- **[OpenObserve (`openobserve/openobserve`)](https://github.com)**  
  High-performance, Rust-based open-source observability and log analytics engine increasingly adopted as a cost-efficient, petabyte-scale security data lake.

- **[SigNoz (`SigNoz/signoz`)](https://github.com)**  
  OpenTelemetry-native open-source observability and log management platform backed by ClickHouse for fast structured security log search and alerting.

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com)**  
  Blazing-fast open-source columnar OLAP database widely deployed as the storage and SQL query backbone for modern high-volume open-source security data lakes.

- **[Matano (`matanolabs/matano`)](https://github.com)**  
  Open-source cloud-native Security Lake platform for AWS (Panther alternative) ingesting logs into Apache Iceberg tables with Python Detection-as-Code rules.

- **[Sigma (`SigmaHQ/sigma`)](https://github.com)**  
  Generic, vendor-agnostic open-source signature format and rule repository enabling detection engineers to write portable SIEM detections compiled to any backend.

- **[Vector (`vectordotdev/vector`)](https://github.com)**  
  Ultra-fast, lightweight open-source telemetry pipeline written in Rust for collecting, scrubbing PII, normalizing (OCSF), and routing security logs to SIEMs.

- **[Fluent Bit (`fluent/fluent-bit`)](https://github.com)**  
  CNCF graduated high-performance log and metrics processor written in C, ideal for forwarding container, Kubernetes, and Linux security logs to SIEM backends.

- **[Logstash (`elastic/logstash`)](https://github.com)**  
  Established open-source server-side data processing pipeline with hundreds of input, Grok/JSON filter, and output plugins for SIEM log ingestion.

- **[Suricata (`OISF/suricata`)](https://github.com)**  
  High-performance, multi-threaded open-source Network IDS, IPS, and Network Security Monitoring (NSM) engine feeding EVE JSON alerts into SIEMs.

- **[Zeek (`zeek/zeek`)](https://github.com)**  
  Industry-standard open-source network security monitor generating rich, structured protocol logs (DNS, HTTP, TLS/JA4, SMB, Kerberos) for deep SIEM threat hunting.

- **[Malcolm (`idaholab/Malcolm`)](https://github.com)**  
  Powerful, easily deployable open-source network traffic analysis suite uniting Arkime full-packet capture, Zeek, Suricata, and OpenSearch SIEM dashboards.

- **[osquery (`osquery/osquery`) & Fleet (`fleetdm/fleet`)](https://github.com)**  
  SQL-powered OS instrumentation framework and fleet manager streaming structured Linux, Windows, and macOS endpoint telemetry directly into SIEM pipelines.

- **[Velociraptor (`Velocidex/velociraptor`)](https://github.com)**  
  Advanced open-source endpoint visibility, digital forensics, and incident response (DFIR) tool using VQL queries to hunt across thousands of hosts in real time.

- **[TheHive (`TheHive-Project/TheHive`)](https://github.com)**  
  Scalable, open-source Security Incident Response Platform (SIRP) enabling SOC teams to triage SIEM alerts, track observables, and collaborate on investigations.

- **[Shuffle (`Shuffle/Shuffle`)](https://github.com)**  
  Open-source Security Orchestration, Automation, and Response (SOAR) platform connecting SIEM alerts, EDR agents, threat intel APIs, and ticketing systems visually.

- **[MISP (`MISP/MISP`) & OpenCTI (`OpenCTI-Platform/opencti`)](https://github.com)**  
  Leading open-source Threat Intelligence Platforms feeding curated STIX/TAXII Indicators of Compromise (IOCs) directly into SIEM correlation engines.

### Additional Strong Open-Source Options

- **[Open Cybersecurity Schema Framework (`ocsf/ocsf-schema`)](https://github.com)** for the vendor-neutral open standard normalizing security logs across EDR, cloud, firewall, and SIEM platforms.
- **[Falco (`falcosecurity/falco`)](https://github.com)** for CNCF cloud-native runtime security streaming anomalous Linux syscall and Kubernetes container alerts into SIEMs.
- **[CrowdSec (`crowdsecurity/crowdsec`)](https://github.com)** for collaborative open-source log-based intrusion detection and automated bouncer remediation across servers and proxies.
- **[Grafana Loki (`grafana/loki`)](https://github.com)** for a horizontally scalable, label-indexed log aggregation system paired with LogQL alerts for cloud-native security logs.
- **[Keep (`keephq/keep`)](https://github.com)** for an open-source alert management and AIOps console deduplicating, correlating, and routing alerts across SIEM and monitoring tools.
