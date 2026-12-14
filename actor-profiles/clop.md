# CL0P: Mass Exploitation and Data Extortion
CL0P is a ransomware and data extortion brand predominantly associated with FIN11, a financially motivated threat actor tracked by Mandiant. MITRE ATT&CK also associates CL0P ransomware with TA505.

Its operations have increasingly focused on exploiting vulnerabilities in enterprise applications to steal sensitive information and demand payment in exchange for withholding its publication.

The MOVEit Transfer campaign in 2023 and the Oracle E-Business Suite campaign in 2025 illustrate how this approach can expose organisations through the software and third-party services they depend on.

![MITRE ATT&CK TA505 profile, group identifier and associated group names](../assets/images/clop/01-mitre-ta505.png)

*Source illustration: [MITRE ATT&CK: TA505 profile and associated groups](https://attack.mitre.org/groups/G0092/).*

*Copyright: The MITRE Corporation. ATT&CK® material is reproduced under the [MITRE ATT&CK Terms of Use](https://attack.mitre.org/resources/terms-of-use/). This work is reproduced and distributed with the permission of The MITRE Corporation.*

## Actor Attribution

Mandiant initially tracked the MOVEit exploitation activity as UNC4857 before merging it into FIN11 on 6 June 2023. This decision was based on similarities in targeting, network infrastructure, digital certificates and the use of CL0P's data leak site.

Google Threat Intelligence now tracks FIN11 as RAZOR COMET under its revised naming system. Although FIN11 has been the primary actor associated with CL0P-branded extortion, evidence suggests that other operators also use the brand.

![Mandiant attribution of MOVEit exploitation activity to FIN11](../assets/images/clop/03-mandiant-moveit-attribution.png)

*Source illustration: [Mandiant: MOVEit attribution and FIN11 overlaps](https://cloud.google.com/blog/topics/threat-intelligence/zero-day-moveit-data-theft).*

## Targeting and Financial Motivation

FIN11's operations have evolved from payment-card theft and ransomware deployment to large-scale data extortion.

Its exploitation of file transfer platforms such as Accellion, GoAnywhere, MOVEit and Cleo demonstrates a recurring interest in applications that hold sensitive information across multiple organisations.

Google Threat Intelligence observed zero-day exploitation by FIN11 or associated clusters in four of the five years between 2021 and 2025, indicating a sustained investment in vulnerability exploitation.

This approach is particularly relevant to financial services, where compromised file transfer platforms may expose customer records, payroll information and financial documents held by third-party providers.

## MOVEit Transfer Campaign: 2023

![Mandiant MOVEit investigation headline and publication date](../assets/images/clop/02-mandiant-moveit-headline.png)

*Source illustration: [Mandiant: MOVEit investigation, 2 June 2023](https://cloud.google.com/blog/topics/threat-intelligence/zero-day-moveit-data-theft).*

MOVEit Transfer is a managed file transfer (MFT) application used by organisations to exchange sensitive information securely.

Mandiant identified exploitation of a previously undisclosed SQL injection vulnerability (CVE-2023-34362) as early as 27 May 2023, four days before its public disclosure.

Following exploitation, the attackers deployed LEMURLOOT, a web shell designed specifically for MOVEit environments. Its capabilities included retrieving stored files, accessing Azure storage credentials and manipulating application user accounts. In some cases, Mandiant observed data theft within minutes of web shell deployment.

On 6 June 2023, CL0P claimed responsibility through its data leak site (Mandiant MOVEit report, Figure 2), threatening to publish stolen information unless affected organisations paid.

![Mandiant MOVEit Figure 2: CL0P data leak site post, contact details redacted](../assets/images/clop/04-mandiant-moveit-figure-2.png)

*Source illustration: [Mandiant MOVEit report, Figure 2: CL0P data leak site post](https://cloud.google.com/blog/topics/threat-intelligence/zero-day-moveit-data-theft).*

The campaign demonstrates how vulnerabilities in shared enterprise applications can expose sensitive information belonging to multiple organisations, including those whose own infrastructure was not directly compromised.

[Full MOVEit campaign analysis](../campaign-analysis/moveit-2023.md)

## Cleo Managed File Transfer Campaign: 2024

In late 2024, a suspected FIN11 activity cluster (UNC5936) exploited a zero-day vulnerability (CVE-2024-55956) affecting multiple Cleo managed file transfer products for data theft and extortion.

The campaign marked the third year within a four-year period (2021, 2023 and 2024) in which FIN11 or an associated cluster had exploited zero-day vulnerabilities, primarily targeting file transfer software.

![Google Threat Intelligence analysis of FIN11-associated zero-day exploitation](../assets/images/clop/05-gtig-cleo-zero-day-analysis.png)

*Source illustration: [GTIG 2024 zero-day analysis: Non-State Exploitation](https://cloud.google.com/blog/topics/threat-intelligence/2024-zero-day-trends).*

Google Threat Intelligence subsequently identified similarities between malware deployed during the Cleo campaign and that observed in the 2025 Oracle E-Business Suite compromise.

These technical overlaps reinforce the relevance of examining both campaigns as part of an evolving mass exploitation and data extortion model.

**Sources:** [Google Threat Intelligence: 2024 Zero-Day Exploitation Analysis](https://cloud.google.com/blog/topics/threat-intelligence/2024-zero-day-trends) · [Oracle E-Business Suite Extortion Campaign](https://cloud.google.com/blog/topics/threat-intelligence/oracle-ebusiness-suite-zero-day-exploitation)

## Oracle E-Business Suite Campaign: 2025

The targeting of Oracle E-Business Suite (EBS) extended this exploitation model beyond file transfer software to enterprise applications supporting finance, procurement and other business operations.

Mandiant identified suspected exploitation activity dating back to July 2025, with evidence of likely zero-day exploitation from 9 August. On 4 October, Oracle released an emergency patch addressing CVE-2025-61882, a critical vulnerability with a CVSS score of 9.8 that allowed remote code execution without authentication.

The investigation identified Java-based malware, including GOLDVEIN.JAVA, which shared similarities with tooling observed during the 2024 Cleo campaign.

On 29 September 2025, actors claiming affiliation with CL0P began contacting executives at affected organisations. The extortion email in Mandiant’s Oracle EBS report (Figure 2) illustrates how the threat of regulatory penalties, reputational damage and financial losses was used to pressure victims into paying.

![Mandiant Oracle EBS Figure 2: extortion email, contact details redacted](../assets/images/clop/06-mandiant-oracle-ebs-figure-2.png)

*Source illustration: [Mandiant Oracle EBS report, Figure 2: extortion email](https://cloud.google.com/blog/topics/threat-intelligence/oracle-ebusiness-suite-zero-day-exploitation).*

Mandiant’s Figure 3 shows SAGEGIFT loading SAGELEAF, which installs the malicious SAGEWAVE servlet filter. Mandiant had not directly observed the final-stage payload at the time of reporting. The in-memory components are relevant to application runtime inspection and memory forensics.

![Mandiant Oracle EBS Figure 3: SAGE infection chain and servlet filter](../assets/images/clop/07-mandiant-oracle-ebs-figure-3.png)

*Source illustration: [Mandiant Oracle EBS report, Figure 3: SAGE infection chain](https://cloud.google.com/blog/topics/threat-intelligence/oracle-ebusiness-suite-zero-day-exploitation).*

The interval between initial compromise and extortion demonstrates the importance of investigating historical application activity alongside emergency patching.

[Full Oracle EBS campaign analysis](../campaign-analysis/oracle-ebs-2025.md)

## Third-Party Exposure and Concentration Risk

The MOVEit campaign demonstrates how financial institutions can suffer data breaches through service providers without their own infrastructure being directly compromised.

In June 2023, Pension Benefit Information (PBI) disclosed a MOVEit-related breach affecting data held on behalf of financial institutions, including insurance and retirement services providers.

Following the campaign, the UK's Financial Conduct Authority (FCA) advised firms to investigate MOVEit usage across their supply chains and establish the extent of their exposure.

![Financial Conduct Authority MOVEit vulnerability statement](../assets/images/clop/08-fca-moveit-statement.png)

*Source illustration: [FCA: MOVEit vulnerability statement, 19 June 2023](https://www.fca.org.uk/news/statements/moveit-vulnerability).*

These incidents highlight concentration risk: where multiple organisations depend on the same software or service provider, a single vulnerability can expose sensitive information across those organisations.

Understanding this exposure requires visibility into the applications suppliers use, the information they process and their ability to identify and report security incidents.

**References:** [Union Labor Life Insurance: PBI/MOVEit Breach](https://www.ullico.com/resource-for-pbi-moveit-transfer-breach/) · [FCA: MOVEit Vulnerability](https://www.fca.org.uk/news/statements/moveit-vulnerability)

## MITRE ATT&CK Mappings

The following techniques reflect behaviours observed across the campaigns, with particular emphasis on application exploitation, access to stored information and data theft.

| Technique | Observed behaviour | Telemetry |
|---|---|---|
| [T1190: Exploit Public-Facing Application](https://attack.mitre.org/techniques/T1190/) | Exploitation of internet-facing MOVEit, Cleo and Oracle EBS applications. | Web access, WAF and application logs. |
| [T1505.003: Web Shell](https://attack.mitre.org/techniques/T1505/003/) | Deployment of LEMURLOOT within MOVEit environments. | Web server logs, file integrity and endpoint telemetry. |
| [T1505: Server Software Component](https://attack.mitre.org/techniques/T1505/) | Installation of malicious Java servlet filters within Oracle EBS environments. | Application runtime logs, loaded Java classes and memory artefacts. |
| [T1098: Account Manipulation](https://attack.mitre.org/techniques/T1098/) | LEMURLOOT's capability to create or remove application accounts. | Application-user changes and administrative audit logs. |
| [T1083: File and Directory Discovery](https://attack.mitre.org/techniques/T1083/) | Enumeration of files and folders within MOVEit environments. | Application audit and database query logs. |
| [T1005: Data from Local System](https://attack.mitre.org/techniques/T1005/) | Collection of files stored within compromised applications. | File access, database queries and download records. |
| [T1552: Unsecured Credentials](https://attack.mitre.org/techniques/T1552/) | LEMURLOOT's capability to retrieve Azure storage credentials from application settings. | Configuration access, credential usage and cloud audit logs. |

[T1530: Data from Cloud Storage](https://attack.mitre.org/techniques/T1530/) is a potential subsequent behaviour to investigate. The ability to retrieve storage credentials does not establish that cloud-hosted data was accessed.

**Sources:** [CISA: CL0P MOVEit Advisory](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-158a) · [Mandiant: MOVEit Investigation](https://cloud.google.com/blog/topics/threat-intelligence/zero-day-moveit-data-theft) · [Oracle EBS Investigation](https://cloud.google.com/blog/topics/threat-intelligence/oracle-ebusiness-suite-zero-day-exploitation)

## Detection and Threat Hunting

The campaigns examined highlight the importance of correlating application logs with endpoint, database and network telemetry, particularly where exploitation precedes patch availability and extortion begins weeks or months after compromise.

| Hunting opportunity | Evidence and investigation |
|---|---|
| MOVEit exploitation | Review IIS, WAF and reverse-proxy logs for POST requests to `guestaccess.aspx`. Investigate unexpected ASP.NET files, including `human2.aspx` and `_human2.aspx`, and correlate these with subsequent file downloads. |
| MOVEit account manipulation | Investigate the creation or deletion of accounts associated with `Health Check Service`. Correlate application audit logs, database records and authenticated sessions. |
| Abnormal process execution | Huntress's Figure 2 shows `nltest.exe` within a process tree originating from Cleo VLTrader. Use EDR process creation events to investigate enterprise applications spawning command interpreters or domain reconnaissance utilities. For Cleo environments, correlate this activity with unexpected configuration imports recorded in `LexiCom.xml` and `LexiCom.dbg`, where available. |
| Suspicious PowerShell execution | Huntress Figure 5 illustrates an EDR alert involving encoded PowerShell. Examine parent-child process relationships, command-line arguments, PowerShell script block logs and subsequent network connections to distinguish exploitation from authorised automation. |
| Oracle EBS database activity | Examine template creation and modification within `XDO_TEMPLATES_B` and `XDO_LOBS`. Correlate database changes with approved change requests and application activity. |
| Application runtime compromise | Investigate Java application processes spawning unexpected shells, particularly under service accounts such as Oracle's `applmgr`. Preserve JVM memory for forensic examination where an in-memory implant is suspected. |
| Data exfiltration | Correlate application download records, database queries, proxy logs, firewall logs and network flow records. Investigate deviations from normal transfer volumes, destinations and operating schedules. |
| Cloud storage access | Where compromised applications use cloud storage credentials, examine storage data-access logs for unusual object enumeration and retrieval. Correlate these events with application compromise and credential usage. |
| Third-party exposure | Establish which organisational data was held by compromised suppliers, the exposure period and whether available audit records indicate unauthorised access or retrieval. |

![Huntress Cleo Figure 2: EDR process ancestry and domain reconnaissance](../assets/images/clop/09-huntress-cleo-figure-2.png)

*Source illustration: [Huntress Cleo report, Figure 2: EDR process ancestry](https://www.huntress.com/blog/threat-advisory-oh-no-cleo-cleo-software-actively-being-exploited-in-the-wild).*

![Huntress Cleo Figure 5: encoded PowerShell detection](../assets/images/clop/10-huntress-cleo-figure-5.png)

*Source illustration: [Huntress Cleo report, Figure 5: EDR detection](https://www.huntress.com/blog/threat-advisory-oh-no-cleo-cleo-software-actively-being-exploited-in-the-wild).*

Huntress Figures 5 and 6 retain the earlier CVE-2024-50623 designation. Huntress later reported that version 5.8.0.21 remained exploitable; CVE-2024-55956 identifies the subsequent vulnerability.

### Telemetry Requirements

The behaviours identified can inform detection engineering across different security platforms.

| Data source | Relevant events and fields |
|---|---|
| Endpoint detection and response (EDR) | Process name, parent process, command line, executing account, file creation and network connections. |
| Windows event logs | Security Event ID 4688 (process creation), PowerShell Event ID 4104 (script block logging). |
| Sysmon | Event IDs 1 (process creation), 3 (network connection) and 11 (file creation). |
| Linux endpoint telemetry | Process execution, parent process, service account activity and network connections through EDR or Linux Audit. |
| Web application logs | HTTP method, request URI, source IP, response status and timestamp. |
| Database audit logs | Executing account, affected tables, query activity and administrative changes. |
| Network telemetry | Source and destination addresses, protocol, transferred bytes and connection timestamps. |
| Cloud storage audit logs | Object enumeration, read and download operations, authentication method, source IP, storage account and request timestamp. |

Telemetry availability depends on the organisation's logging configuration and security infrastructure.

### Detection Resources

| Resource | Application |
|---|---|
| Mandiant's LEMURLOOT YARA rules | Identification of known MOVEit web shell artefacts. |
| Huntress's Cleo exploitation Sigma rules | Behaviour-based detection of suspicious application and process execution. |
| Mandiant's Oracle EBS forensic guidance | Investigation of database, application and memory artefacts. |

Huntress also developed an internal investigation guide (Figure 6) incorporating reusable CyberChef recipes for analysing encoded PowerShell. This demonstrates how detection rules can be supported by investigation procedures to promote consistent alert triage across a SOC.

![Huntress Cleo Figure 6: SOC investigation guide](../assets/images/clop/11-huntress-cleo-figure-6.png)

*Source illustration: [Huntress Cleo report, Figure 6: SOC investigation guide](https://www.huntress.com/blog/threat-advisory-oh-no-cleo-cleo-software-actively-being-exploited-in-the-wild).*

**References:** [Mandiant: MOVEit investigation](https://cloud.google.com/blog/topics/threat-intelligence/zero-day-moveit-data-theft) · [Huntress: Cleo investigation](https://www.huntress.com/blog/threat-advisory-oh-no-cleo-cleo-software-actively-being-exploited-in-the-wild) · [Mandiant: Oracle EBS investigation](https://cloud.google.com/blog/topics/threat-intelligence/oracle-ebusiness-suite-zero-day-exploitation) · [Microsoft: Sysmon documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)

## Defensive Measures

The exploitation of MOVEit, Cleo and Oracle EBS before patches became available demonstrates the importance of limiting application exposure and restricting what compromised applications can access or execute.

| Security control | Recommended measures |
|---|---|
| Attack surface and vulnerability management | Maintain an inventory of internet-facing enterprise applications, software versions and business owners. Prioritise actively exploited vulnerabilities using vendor advisories and the CISA Known Exploited Vulnerabilities catalogue. Restrict access to vulnerable services where patches are unavailable. Identify unsupported enterprise applications and establish replacement or isolation plans. |
| Application hardening | Disable unnecessary application functionality, restrict administrative interfaces to approved management networks and enforce application execution policies. Limit the ability of application service accounts to launch unauthorised scripts and command interpreters. |
| Network segmentation and egress filtering | Isolate internet-facing applications within dedicated network segments. Restrict connectivity to authorised database, storage and integration services. Use firewall and proxy policies to restrict non-essential outbound internet access. |
| Service-account and credential security | Apply least privilege to application service accounts, database users and cloud storage identities. Restrict access to application configuration files and credentials. Where compromise is suspected, revoke or rotate potentially exposed credentials and investigate their subsequent use. |
| Data protection | Enforce retention and deletion policies for sensitive files held on transfer platforms. Restrict application identities and users to authorised datasets, storage locations and export operations. |
| Security logging and retention | Forward application audit logs, database activity and endpoint telemetry to centralised logging infrastructure. Protect retained logs from modification by compromised application accounts and retain evidence for retrospective investigations. |
| Third-party risk management | Maintain records of suppliers, their critical software dependencies and the information they process. Establish requirements for vulnerability remediation, incident notification, evidence preservation and identification of affected datasets. |
| Incident response | Investigate historical activity following exploitation, rather than treating patch installation as evidence of remediation. Preserve forensic evidence, identify compromised accounts and affected information, remove persistence and coordinate applicable breach notifications. Preserve extortion communications as incident evidence. Test whether affected datasets, customers and downstream organisations can be identified following a breach. |

### Campaign-Specific Mitigations

| Application | Recommended measures |
|---|---|
| MOVEit Transfer | Apply Progress security updates, investigate LEMURLOOT artefacts and unauthorised application accounts, and assess whether database or Azure storage credentials were exposed. |
| Cleo Harmony, VLTrader and LexiCom | Apply supported security updates addressing CVE-2024-55956, originally resolved in version 5.8.0.24. Disable Autorun functionality where it is not operationally required. This reduces the available execution paths but is not a substitute for patching. |
| Oracle E-Business Suite | Apply applicable Oracle security updates and restrict non-essential outbound internet access. Where compromise is suspected, investigate malicious database-stored templates and preserve Java runtime memory for forensic analysis. |

Patching closes known vulnerabilities but does not establish whether an application was previously compromised or sensitive information was already stolen. Network segmentation and execution restrictions can limit the impact of exploitation, but cannot fully protect information that a compromised application is legitimately authorised to access.

## Research Limitations

This research relies on publicly available threat intelligence and incident investigations. The full extent of data theft, affected organisations and subsequent attacker activity cannot be established from these sources alone.

Although the campaigns share exploitation methods, malware characteristics and extortion branding, these similarities do not confirm that the same operators conducted every intrusion.

The detection opportunities are derived from reported attack behaviours. Their applicability depends on the telemetry available within each organisation, particularly where exploitation occurs within application runtimes or supplier-managed infrastructure.

Related detection specifications: [Public Application Exploitation](../detections/public-app-exploitation-to-web-shell.md) and [Bulk Data Collection and Exfiltration](../detections/bulk-data-to-cloud-exfiltration.md).

## References

### Threat Intelligence and Campaign Investigations

- MITRE ATT&CK: [TA505 (G0092)](https://attack.mitre.org/groups/G0092/)
- Mandiant: [FIN11: Widespread Email Campaigns as Precursor for Ransomware and Data Theft](https://cloud.google.com/blog/topics/threat-intelligence/fin11-email-campaigns-precursor-for-ransomware-data-theft)
- Mandiant: [Threat Actors Exploit Accellion FTA for Data Theft and Extortion](https://cloud.google.com/blog/topics/threat-intelligence/accellion-fta-exploited-for-data-theft-and-extortion)
- Mandiant: [Zero-Day Vulnerability in MOVEit Transfer Exploited for Data Theft](https://cloud.google.com/blog/topics/threat-intelligence/zero-day-moveit-data-theft)
- Huntress: [Cleo Software Actively Being Exploited in the Wild](https://www.huntress.com/blog/threat-advisory-oh-no-cleo-cleo-software-actively-being-exploited-in-the-wild)
- Google Threat Intelligence Group: [Hello 0-Days, My Old Friend: A 2024 Zero-Day Exploitation Analysis](https://cloud.google.com/blog/topics/threat-intelligence/2024-zero-day-trends)
- Mandiant and Google Threat Intelligence Group: [Oracle E-Business Suite Zero-Day Exploited in Widespread Extortion Campaign](https://cloud.google.com/blog/topics/threat-intelligence/oracle-ebusiness-suite-zero-day-exploitation)
- Google Threat Intelligence Group: [Look What You Made Us Patch: 2025 Zero-Days in Review](https://cloud.google.com/blog/topics/threat-intelligence/2025-zero-day-review)
- Google Threat Intelligence Group: [Updated Cyber Threat Actor Naming System](https://cloud.google.com/blog/topics/threat-intelligence/updated-cyber-threat-actor-naming-system)

### Security Advisories and Third-Party Exposure

- CISA and FBI: [CL0P Ransomware Gang Exploits CVE-2023-34362 MOVEit Vulnerability (AA23-158A)](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-158a)
- Progress Software: [MOVEit Transfer Critical Vulnerability (CVE-2023-34362)](https://community.progress.com/s/article/MOVEit-Transfer-Critical-Vulnerability-31May2023)
- Cleo: [Product Security Update: CVE-2024-55956](https://support.cleo.com/hc/en-us/articles/28408134019735-Cleo-Product-Security-Update-CVE-2024-55956)
- Oracle: [Security Alert Advisory: CVE-2025-61882](https://www.oracle.com/security-alerts/alert-cve-2025-61882.html)
- Financial Conduct Authority: [MOVEit Vulnerability](https://www.fca.org.uk/news/statements/moveit-vulnerability)
- Union Labor Life Insurance: [Resource for PBI / MOVEit Transfer Breach](https://www.ullico.com/resource-for-pbi-moveit-transfer-breach/)

### Detection and Telemetry

- Microsoft: [Sysmon Documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- Microsoft: [Windows Security Event 4688: Process Creation](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688)
- Microsoft: [PowerShell Logging](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging?view=powershell-5.1)
- Microsoft: [Azure Blob Storage monitoring scenarios](https://learn.microsoft.com/en-us/azure/storage/blobs/blob-storage-monitoring-scenarios)
