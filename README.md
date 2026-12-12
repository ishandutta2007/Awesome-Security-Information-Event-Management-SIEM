![Awesome SIEM Banner](assets/banner.svg)

<p align="left">
<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome-Security-Information-Event-Management-SIEM

## 🌐 Top Security Information & Event Management (SIEM) Ecosystem



**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  

*Focused on SIEM, Log Aggregation & Security Data Lakes, Detection-as-Code (Sigma), Endpoint & Network Telemetry, Threat Intel Enrichment & Open-Source SOAR*  

**Last updated: December 2026**



This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **Security Information & Event Management (SIEM)**. These systems centralize, parse, normalize, and correlate security logs and telemetry across cloud workloads, endpoints, networks, and business applications—enabling real-time MITRE ATT&CK threat detection, compliance auditing, forensic log search, and automated incident response.



**Examples** include SAP Enterprise Threat Detection, Splunk Enterprise Security, Microsoft Sentinel, Datadog Cloud SIEM, Sumo Logic Cloud SIEM, Exabeam, Securonix, LogRhythm, IBM QRadar, and Panther (the category leaders).



**Open-source emphasis**: This section is heavily expanded with every major active project for unified open-source SIEM/XDR suites, high-speed columnar security data lakes, Detection-as-Code rule engines (Sigma), log normalization pipelines (Vector/Fluent Bit/Logstash), network sensors (Suricata/Zeek), and open-source SOAR platforms — ideal for SOC analysts, detection engineers, blue teams, and security architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)

- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)

- [📈 Star History](#-star-history)

- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global Security Information and Event Management (SIEM) market is estimated at **$6.7B–$12.0B in 2026** (growing at ~9%–15% CAGR), driven by cloud migration, compliance mandates, and AI-assisted threat detection. The sector is **moderately concentrated**: a top-tier oligopoly of hyperscalers and legacy leaders (Microsoft Sentinel, Splunk/Cisco, IBM QRadar, SAP) commands the bulk of enterprise spend, while a **highly fragmented edge** of cloud-native disruptors and open-source platforms competes aggressively on log-volume economics and Detection-as-Code.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[Microsoft Sentinel](https://microsoft.com)** | Cloud-native SIEM and SOAR platform built on Azure featuring AI-assisted threat analytics, Microsoft Defender XDR integration, and hundreds of data connectors. | Pay-As-You-Go ~$4.30/GB ingested (Analytics tier); commitment tiers from 100 GB/day to 50,000 GB/day | 31-day free trial waiving first 10 GB/day (Analytics tier + Log Analytics), up to 20 workspaces per Azure tenant | ~$331.84B annual revenue (FY2026) |
| **[IBM Security QRadar SIEM](https://ibm.com)** | Enterprise SIEM solution offering real-time log and network flow correlation, MITRE ATT&CK mapping, offense prioritization, and hybrid cloud visibility. | Starts ~$12,000+/yr on AWS Marketplace (500 EPS / 10,000 FPM); $10,000–$25,000/yr for <2,500 EPS | 14-day or 30-day guided PoC via sales; QRadar Community Edition permanently free (capped at 100 EPS and 5,000 flows/min) | ~$69.87B TTM revenue (2026; FY2025: $67.54B) |
| **[Splunk Enterprise Security (Cisco)](https://splunk.com)** | Industry-standard enterprise SIEM and SOC platform delivering risk-based alerting, threat intelligence correlation, SPL threat hunting, and SOAR integration. | Starts around $1,800–$2,500+/GB/day annually (list price for low volumes; ES add-on layered on core Splunk) | 30-day ES Essentials / 90-day ES Premier sales-provisioned trial; 14-day Splunk Cloud trial; Splunk Free dev license capped at 500 MB/day | ~$63.33B annual revenue (Cisco FY2026) |
| **[SAP Enterprise Threat Detection (ETD)](https://sap.com)** | Specialized enterprise SIEM solution designed to monitor SAP landscapes, ERP application logs, and business-critical transactions for insider threats and cyberattacks. | Custom enterprise BTP/CPEA subscription; often included at no extra base license cost with RISE with SAP (S/4HANA Cloud Private Edition) | No self-service free trial; guided PoC / sandbox evaluation via SAP Cloud Appliance Library (CAL) on hyperscalers | ~$41.6B–$43.2B annual revenue (FY2025; €36.8B) |
| **[Datadog Cloud SIEM](https://datadoghq.com)** | Real-time cloud security monitoring solution analyzing operational and security logs on the fly with out-of-the-box MITRE ATT&CK detection rules. | Starts around $5.00 per million analyzed log events (on-demand), plus Datadog Log Management (~$0.10/GB ingested) | 14-day full-platform free trial (includes Cloud SIEM and Log Management, no credit card required) | ~$4.52B est. annual revenue (FY2026 guidance; FY2025: $3.43B) |
| **[Exabeam](https://exabeam.com)** | AI-driven SecOps and User and Entity Behavior Analytics (UEBA) platform automating timeline reconstruction, insider threat detection, and TDIR workflows. | Starts ~$31,000–$51,000+/yr (50 GB/day baseline) to ~$75,000+/yr for typical enterprise implementations | No self-service free trial; 30–60 day Proof of Value (POV) pilot with live log ingestion via sales/partners | ~$2.5B–$3.0B valuation (~$300M+ combined est. revenue) |
| **[LogRhythm (Exabeam)](https://logrhythm.com)** | Enterprise SIEM platform uniting log management, network and endpoint monitoring, UEBA, and compliance reporting for on-premise and hybrid SOCs. | Starts ~$2,000–$28,000/yr for entry-level configurations (billed by GB/day or MPS) | No self-service free trial for core SIEM; limited 5-day (120-hour) LogRhythm Axon trial capped at 15 GB/day via select partners | ~$2.5B–$3.0B combined valuation (~$100M–$170M standalone est. revenue) |
| **[Sumo Logic Cloud SIEM](https://sumologic.com)** | Cloud-native SIEM offering automated alert triage, entity correlation, compliance reporting, and multi-cloud log analytics. | Enterprise Suite custom quote based on daily log ingestion/analytics credits | 14-day agentic sandbox trial (preloaded sample data); 30-day full-access live-data trial via AWS Marketplace | ~$1.7B acquisition valuation (~$270M–$300M+ est. revenue) |
| **[Panther](https://panther.com)** | Cloud-scale, Detection-as-Code SIEM built for security engineering teams using Python detection rules, Snowflake/data-lake storage, and CI/CD Git workflows. | Starts at $50,000/yr per 1 TB/month ingestion (AWS Marketplace, 12-month contract, 1-year retention) | No self-serve free trial; time-limited PoC / guided trial arranged via sales team | ~$1.4B valuation (~$56.6M est. revenue) |
| **[Securonix](https://securonix.com)** | Cloud-native Next-Gen SIEM combining UEBA, behavioral threat detection, threat intelligence, and automated response on a scalable data lake architecture. | Custom GB/day capacity-based tiered bundles (hybrid commitment + overage rates via sales/AWS Marketplace) | No self-service free trial; guided Proof of Concept (PoC) and live demos via sales engineering | ~$1.0B+ growth investment (~$126M est. revenue) |



## 🔓 Open-Source GitHub Projects

- **[Grafana (`grafana/grafana`)](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  Open-source analytics and interactive visualization platform widely used for SOC dashboards, security metrics, and unified alerting across SIEM data sources.

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Blazing-fast open-source columnar OLAP database widely deployed as the storage and SQL query backbone for modern high-volume open-source security data lakes.

- **[Grafana Loki (`grafana/loki`)](https://github.com/grafana/loki)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers)  
  Horizontally scalable, label-indexed log aggregation system paired with LogQL alerts for cloud-native security logs.

- **[osquery (`osquery/osquery`)](https://github.com/osquery/osquery)** [![GitHub_Stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers)  
  SQL-powered OS instrumentation framework streaming structured Linux, Windows, and macOS endpoint telemetry directly into SIEM pipelines.

- **[Vector (`vectordotdev/vector`)](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  Ultra-fast, lightweight open-source telemetry pipeline written in Rust for collecting, scrubbing PII, normalizing (OCSF), and routing security logs to SIEMs.

- **[Elastic Kibana (`elastic/kibana`)](https://github.com/elastic/kibana)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/kibana?style=social&color=white)](https://github.com/elastic/kibana/stargazers)  
  Open-source SIEM, endpoint security, and threat hunting UI backed by Elasticsearch for log exploration, timeline investigation, and case management.

- **[Wazuh (`wazuh/wazuh`)](https://github.com/wazuh/wazuh)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Leading unified open-source XDR and SIEM platform providing endpoint agents, log data analysis, file integrity monitoring (FIM), vulnerability detection, and active response.

- **[CrowdSec (`crowdsecurity/crowdsec`)](https://github.com/crowdsecurity/crowdsec)** [![GitHub_Stars](https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white)](https://github.com/crowdsecurity/crowdsec/stargazers)  
  Collaborative open-source log-based intrusion detection and automated bouncer remediation across servers and proxies.

- **[OpenSearch (`opensearch-project/OpenSearch`)](https://github.com/opensearch-project/OpenSearch)** [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers)  
  Apache 2.0 open-source search and analytics engine powering OpenSearch Security Analytics with native Sigma rule ingestion and alerting.

- **[Keep (`keephq/keep`)](https://github.com/keephq/keep)** [![GitHub_Stars](https://img.shields.io/github/stars/keephq/keep?style=social&color=white)](https://github.com/keephq/keep/stargazers)  
  Open-source alert management and AIOps console deduplicating, correlating, and routing alerts across SIEM and monitoring tools.

- **[Sigma (`SigmaHQ/sigma`)](https://github.com/SigmaHQ/sigma)** [![GitHub_Stars](https://img.shields.io/github/stars/SigmaHQ/sigma?style=social&color=white)](https://github.com/SigmaHQ/sigma/stargazers)  
  Generic, vendor-agnostic open-source signature format and rule repository enabling detection engineers to write portable SIEM detections compiled to any backend.

- **[OpenCTI (`OpenCTI-Platform/opencti`)](https://github.com/OpenCTI-Platform/opencti)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenCTI-Platform/opencti?style=social&color=white)](https://github.com/OpenCTI-Platform/opencti/stargazers)  
  Open-source Threat Intelligence Platform feeding curated STIX/TAXII Indicators of Compromise (IOCs) directly into SIEM correlation engines.

- **[Falco (`falcosecurity/falco`)](https://github.com/falcosecurity/falco)** [![GitHub_Stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers)  
  CNCF cloud-native runtime security streaming anomalous Linux syscall and Kubernetes container alerts into SIEMs.

- **[Zeek (`zeek/zeek`)](https://github.com/zeek/zeek)** [![GitHub_Stars](https://img.shields.io/github/stars/zeek/zeek?style=social&color=white)](https://github.com/zeek/zeek/stargazers)  
  Industry-standard open-source network security monitor generating rich, structured protocol logs (DNS, HTTP, TLS/JA4, SMB, Kerberos) for deep SIEM threat hunting.

- **[Fluent Bit (`fluent/fluent-bit`)](https://github.com/fluent/fluent-bit)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers)  
  CNCF graduated high-performance log and metrics processor written in C, ideal for forwarding container, Kubernetes, and Linux security logs to SIEM backends.

- **[Graylog Open (`Graylog2/graylog2-server`)](https://github.com/Graylog2/graylog2-server)** [![GitHub_Stars](https://img.shields.io/github/stars/Graylog2/graylog2-server?style=social&color=white)](https://github.com/Graylog2/graylog2-server/stargazers)  
  Scalable open-source log management and SIEM foundation offering high-speed ingestion pipelines, structured parsing, dashboards, and threshold alerting.

- **[Suricata (`OISF/suricata`)](https://github.com/OISF/suricata)** [![GitHub_Stars](https://img.shields.io/github/stars/OISF/suricata?style=social&color=white)](https://github.com/OISF/suricata/stargazers)  
  High-performance, multi-threaded open-source Network IDS, IPS, and Network Security Monitoring (NSM) engine feeding EVE JSON alerts into SIEMs.

- **[MISP (`MISP/MISP`)](https://github.com/MISP/MISP)** [![GitHub_Stars](https://img.shields.io/github/stars/MISP/MISP?style=social&color=white)](https://github.com/MISP/MISP/stargazers)  
  Open-source Threat Intelligence Sharing Platform feeding curated IOCs and threat context directly into SIEM correlation engines.

- **[Security Onion (`security-onion-solutions/securityonion`)](https://github.com/security-onion-solutions/securityonion)** [![GitHub_Stars](https://img.shields.io/github/stars/security-onion-solutions/securityonion?style=social&color=white)](https://github.com/security-onion-solutions/securityonion/stargazers)  
  Free and open-source Linux distribution for threat hunting, enterprise security monitoring, and log management integrating Suricata, Zeek, Wazuh, and Kibana.

- **[Velociraptor (`Velocidex/velociraptor`)](https://github.com/Velocidex/velociraptor)** [![GitHub_Stars](https://img.shields.io/github/stars/Velocidex/velociraptor?style=social&color=white)](https://github.com/Velocidex/velociraptor/stargazers)  
  Advanced open-source endpoint visibility, digital forensics, and incident response (DFIR) tool using VQL queries to hunt across thousands of hosts in real time.

- **[TheHive (`TheHive-Project/TheHive`)](https://github.com/TheHive-Project/TheHive)** [![GitHub_Stars](https://img.shields.io/github/stars/TheHive-Project/TheHive?style=social&color=white)](https://github.com/TheHive-Project/TheHive/stargazers)  
  Scalable, open-source Security Incident Response Platform (SIRP) enabling SOC teams to triage SIEM alerts, track observables, and collaborate on investigations.

- **[Elastic Detection Rules (`elastic/detection-rules`)](https://github.com/elastic/detection-rules)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/detection-rules?style=social&color=white)](https://github.com/elastic/detection-rules/stargazers)  
  Thousands of community-maintained MITRE ATT&CK detection rules for Elastic Security.

- **[Shuffle (`Shuffle/Shuffle`)](https://github.com/Shuffle/Shuffle)** [![GitHub_Stars](https://img.shields.io/github/stars/Shuffle/Shuffle?style=social&color=white)](https://github.com/Shuffle/Shuffle/stargazers)  
  Open-source Security Orchestration, Automation, and Response (SOAR) platform connecting SIEM alerts, EDR agents, threat intel APIs, and ticketing systems visually.

- **[Open Cybersecurity Schema Framework (`ocsf/ocsf-schema`)](https://github.com/ocsf/ocsf-schema)** [![GitHub_Stars](https://img.shields.io/github/stars/ocsf/ocsf-schema?style=social&color=white)](https://github.com/ocsf/ocsf-schema/stargazers)  
  Vendor-neutral open standard normalizing security logs across EDR, cloud, firewall, and SIEM platforms.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Security-Information-Event-Management-SIEM&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Security-Information-Event-Management-SIEM&type=date&legend=top-left)

## 💖 Support

Thank you for exploring this repository! 🙏 If you found this curated SIEM list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing via Pull Requests
- 📢 **Sharing** it with your security & DevSecOps community
- ☕ **Buying me a coffee** on my [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)
