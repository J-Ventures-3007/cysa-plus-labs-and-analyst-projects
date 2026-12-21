# CySA+ Skills Matrix

This matrix maps demonstrated skills to portfolio evidence.

| Skill | Evidence Source | Tools / Technologies | Portfolio State |
|---|---|---|---|
| Security operations | [Virtualized Security Lab Environment](../01-security-operations/CYSA-C02-L02-virtualized-security-lab/README.md) and chapter labs | Linux, Windows, QEMU/KVM, libvirt | Demonstrated |
| Network reconnaissance | [Chapter 5 Network Reconnaissance Workflow](../01-security-operations/CYSA-C05-network-reconnaissance-and-scanning/README.md) | Nmap, Wireshark | Demonstrated |
| Service enumeration | [Chapter 5 Network Reconnaissance Workflow](../01-security-operations/CYSA-C05-network-reconnaissance-and-scanning/README.md) | Nmap, Metasploit, Wmap | Demonstrated |
| Threat intelligence | [Chapter 4 Threat Intelligence Workflow](../02-threat-intelligence/CYSA-C04-threat-intelligence-workflow/README.md) | OTX, Pulsedive, STIX 2.1, TAXII 2.1 | Demonstrated |
| IOC analysis | [OTX Indicator Review](../02-threat-intelligence/CYSA-C04-threat-intelligence-workflow/README.md#activity-a01--public-indicator-review) | OTX, public sources | Demonstrated |
| Structured threat intelligence | [STIX/TAXII Collection Workflow](../02-threat-intelligence/CYSA-C04-threat-intelligence-workflow/README.md#activity-a02--structured-stixtaxii-collection) | STIX 2.1, TAXII 2.1, Pulsedive, Python | Demonstrated |
| Lab isolation and routing validation | [Virtualized Security Lab Environment](../01-security-operations/CYSA-C02-L02-virtualized-security-lab/README.md) | QEMU/KVM, libvirt, IPv4 routing | Demonstrated |
| Vulnerability scanning | [Chapter 6 Vulnerability Scanner Workflow](../03-vulnerability-management/CYSA-C06-vulnerability-scanning-workflow/README.md) | Nessus Essentials, Nmap | Demonstrated |
| Vulnerability analysis | [Chapter 7 Vulnerability Analysis and Remediation](../03-vulnerability-management/CYSA-C07-vulnerability-analysis-and-remediation/README.md) | Nessus Essentials, Linux validation | Demonstrated |
| Vulnerability prioritization | [Chapter 7 CVSS Analysis](../03-vulnerability-management/CYSA-C07-vulnerability-analysis-and-remediation/README.md#lab-2--validate-cvss-and-prioritize) | FIRST CVSS Calculator, scan evidence, risk context | Demonstrated |
| Remediation planning | [Chapter 7 Remediation Workflow](../03-vulnerability-management/CYSA-C07-vulnerability-analysis-and-remediation/README.md#lab-3--remediate-and-verify) | Change planning, snapshots, rollback criteria | Demonstrated |
| Remediation verification | [Chapter 7 Remediation Workflow](../03-vulnerability-management/CYSA-C07-vulnerability-analysis-and-remediation/README.md#verified-outcome) | Comparative scanning, target-side checks | Demonstrated |
| Incident response | [Chapter 9 Incident Response Planning](../04-incident-response/CYSA-C09-incident-response-planning-and-threat-mapping/README.md) | NIST SP 800-61, evidence-bounded analysis | Demonstrated |
| Incident reporting | [Chapter 12 Security Reporting](../05-security-reporting/CYSA-C12-security-reporting-and-documentation/README.md) | Synthetic logs, structured reporting | Demonstrated |
| Public incident analysis | [Chapter 12 Public Incident Critique](../05-security-reporting/CYSA-C12-security-reporting-and-documentation/README.md#labs-completed) | Public disclosures, source corroboration | Demonstrated |
| MITRE ATT&CK mapping | [Chapter 9 Threat Mapping](../04-incident-response/CYSA-C09-incident-response-planning-and-threat-mapping/README.md) | MITRE ATT&CK, vendor reporting | Demonstrated |
| Technical documentation | [Project index](PROJECT-INDEX.md) | Markdown, structured reports | Demonstrated |
| Executive security reporting | [Chapter 12 Security Reporting](../05-security-reporting/CYSA-C12-security-reporting-and-documentation/README.md) | Evidence synthesis, written analysis | Demonstrated |
| Root-cause analysis | [Chapter 10 Log Analysis](../04-incident-response/CYSA-C10-indicator-log-and-preservation-analysis/README.md) | Authentication logs, timelines, integrity checks | Demonstrated |
| Evidence handling | [Virtualized Lab](../01-security-operations/CYSA-C02-L02-virtualized-security-lab/README.md), [Chapter 5](../01-security-operations/CYSA-C05-network-reconnaissance-and-scanning/README.md), [Chapter 6](../03-vulnerability-management/CYSA-C06-vulnerability-scanning-workflow/README.md), [Chapter 7](../03-vulnerability-management/CYSA-C07-vulnerability-analysis-and-remediation/README.md), and [Chapter 10](../04-incident-response/CYSA-C10-indicator-log-and-preservation-analysis/README.md) | Logs, packets, scan results, integrity checks, structured evidence | Demonstrated |
| Metasploit auxiliary scanning | [Chapter 5 Auxiliary Scanning](../01-security-operations/CYSA-C05-network-reconnaissance-and-scanning/README.md#lab-3--metasploit-auxiliary-scanning) | Metasploit, Wmap | Demonstrated |
| Host firewall configuration and rule testing | [Security Operations Foundations](../01-security-operations/CYSA-C01-security-operations-foundations/README.md) | Windows Defender Firewall, UFW, network namespaces | Demonstrated |
| System hardening against a benchmark | [Lab Host Baseline and CIS Benchmark Review](../01-security-operations/CYSA-C02-host-baseline-and-hardening/README.md) | CIS Benchmark, auditpol, Group Policy, reg query | Demonstrated |
| Scan identification in packet capture | [Identifying a Network Scan](../01-security-operations/CYSA-C03-network-scan-identification/README.md) | Wireshark, Nmap | Demonstrated |
| Cross-tool vulnerability validation | [Scanner and Web Assessment Enrichment](../03-vulnerability-management/CYSA-C06-ENR-scanner-and-web-assessment-enrichment/README.md) | OpenVAS, Nikto, curl | Demonstrated |
| Web application interception | [Scanner and Web Assessment Enrichment](../03-vulnerability-management/CYSA-C06-ENR-scanner-and-web-assessment-enrichment/README.md) | OWASP ZAP, Burp Suite Community | Demonstrated |
| Cloud assessment output interpretation | [Scanner and Web Assessment Enrichment](../03-vulnerability-management/CYSA-C06-ENR-scanner-and-web-assessment-enrichment/README.md) | Scout Suite, Prowler, Pacu (synthetic output) | Recognition level |
| Containment and sanitization decisions | [Chapter 11 Containment and Media Sanitization](../04-incident-response/CYSA-C11-containment-and-media-sanitization/README.md) | NIST SP 800-88 | Demonstrated (tabletop) |
| Security workflow automation | CS0-004 extension labs | Automation concepts, scripts | Planned |
| AI-assisted security operations | CS0-004 extension labs | AI workflow design | Planned |
| AI security risk analysis | AI-specific threat labs | Prompt injection, data poisoning concepts | Planned |

## How This Matrix Is Used

The purpose of this matrix is to show the difference between:

- material studied,
- guided labs performed,
- independently demonstrated skills,
- and integrated portfolio-level capability.

As projects mature, entries should be updated from **Building** or **Planned** to **Demonstrated**, with direct links to the relevant project documentation.
