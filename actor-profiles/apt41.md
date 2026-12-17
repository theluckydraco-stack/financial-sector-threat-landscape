# APT41: Espionage and Financially Motivated Operations

APT41, tracked by Google Threat Intelligence as [SPIRE CASTLE](https://cloud.google.com/blog/topics/threat-intelligence/updated-cyber-threat-actor-naming-system), is a Chinese state-sponsored threat group that also conducts financially motivated attacks.

Active since at least 2012, the group has targeted industries including healthcare, telecommunications, technology, finance and gaming.

Its operations provide insight into how attackers exploit enterprise applications, compromise trusted software and abuse legitimate cloud services to gain access to sensitive information.

## Actor Attribution

[MITRE ATT&CK](https://attack.mitre.org/groups/G0096/) tracks APT41 under G0096 and associates it with Wicked Panda, Brass Typhoon and BARIUM. Mandiant has also identified partial overlaps with Winnti.

![MITRE ATT&CK: APT41 group profile (G0096)](../assets/images/apt41/01-mitre-apt41.png)

*Source illustration: [MITRE ATT&CK: APT41 group profile (G0096)](https://attack.mitre.org/groups/G0096/).*

*Copyright: The MITRE Corporation. ATT&CK® material is reproduced under the [MITRE ATT&CK Terms of Use](https://attack.mitre.org/resources/terms-of-use/). This work is reproduced and distributed with the permission of The MITRE Corporation.*

In its [2019 investigation](https://cloud.google.com/blog/topics/threat-intelligence/apt41-dual-espionage-and-cyber-crime-operation), Mandiant identified evidence of simultaneous espionage and financially motivated attacks from 2014 onwards, including the use of malware associated with espionage for apparent personal financial gain.

## Espionage and Strategic Motivation

Mandiant assessed that APT41's espionage targeting generally aligned with China's Five-Year economic development plans. The group established persistent access within healthcare, telecommunications and technology organisations.

Figure 1 of Mandiant's 2019 report illustrates the industries targeted between 2012 and 2019, including financial organisations in 2018.

![Mandiant 2019, Figure 1: industries targeted by APT41](../assets/images/apt41/02-mandiant-industries-figure-1.png)

*Source illustration: [Mandiant 2019, Figure 1: industries targeted by APT41](https://cloud.google.com/blog/topics/threat-intelligence/apt41-dual-espionage-and-cyber-crime-operation).*

### Surveillance and Intelligence Collection

In 2019, Mandiant identified [MESSAGETAP](https://cloud.google.com/blog/topics/threat-intelligence/messagetap-who-is-reading-your-text-messages/) (SMS interception malware) on telecommunications servers. The malware intercepted SMS messages based on selected phone numbers, subscriber identifiers and keywords.

![Mandiant MESSAGETAP, Figure 1: general overview](../assets/images/apt41/04-mandiant-messagetap-figure-1.png)

*Source illustration: [Mandiant MESSAGETAP, Figure 1: general overview](https://cloud.google.com/blog/topics/threat-intelligence/messagetap-who-is-reading-your-text-messages/).*

The attackers also accessed call detail records (CDRs), which provided information about communication patterns, including phone numbers, call times and duration.

In another investigation, APT41 targeted a hotel's reservation system ahead of a visit by Chinese officials. Mandiant assessed that the activity may have supported reconnaissance of the facility.

These operations illustrate the intelligence value of organisations holding large volumes of sensitive information about individuals.

**Source:** [Mandiant: APT41 Dual Espionage and Cyber Crime Operation](https://cloud.google.com/blog/topics/threat-intelligence/apt41-dual-espionage-and-cyber-crime-operation).

## Financially Motivated Operations

APT41's financially motivated attacks have primarily targeted the video game industry. Mandiant observed virtual currency manipulation, ransomware attempts and the theft of source code and digital certificates.

Figure 2 of Mandiant's 2019 investigation compares the group's operational times against gaming and non-gaming targets. The differences supported its assessment that some operators pursued financial gain outside their regular employment.

![Mandiant 2019, Figure 2: gaming and non-gaming operational times](../assets/images/apt41/03-mandiant-operational-times-figure-2.png)

*Source illustration: [Mandiant 2019, Figure 2: gaming and non-gaming operational times](https://cloud.google.com/blog/topics/threat-intelligence/apt41-dual-espionage-and-cyber-crime-operation).*

The manipulation of virtual currencies also illustrates the risks associated with unauthorised access to systems responsible for managing digital balances and transactions.

**Source:** [Mandiant: APT41 Dual Espionage and Cyber Crime Operation](https://cloud.google.com/blog/topics/threat-intelligence/apt41-dual-espionage-and-cyber-crime-operation).

## Actor Background

### Probable Espionage Contractors

Mandiant linked two online personas, Zhang Xuguang and Wolfzhi, to APT41 through their technical expertise, previous activities and targeting of Chinese-market video games.

Both advertised their services on Chinese-language forums. Zhang's advertised availability was consistent with periods of gaming-related activity observed by Mandiant.

### Criminal Indictments

On 16 September 2020, the US Department of Justice announced charges against five Chinese nationals and two Malaysian businessmen in connection with cyber intrusions affecting more than 100 victims worldwide.

Three defendants were accused of conducting intrusions through Chengdu 404 Network Technology. The allegations included software supply-chain compromise and theft of intellectual property.

The Malaysian defendants, associated with Sea Gamer Mall, allegedly collaborated with other defendants to profit from gaming-sector compromises.

**Sources:** [Mandiant: APT41 Dual Espionage and Cyber Crime Operation](https://cloud.google.com/blog/topics/threat-intelligence/apt41-dual-espionage-and-cyber-crime-operation) · [US Department of Justice: APT41 Indictments](https://www.justice.gov/archives/opa/pr/seven-international-cyber-defendants-including-apt41-actors-charged-connection-computer).

## Campaign Analysis

### Global Exploitation Campaign: 2020

Between 20 January and 11 March 2020, FireEye observed APT41 attempting to exploit enterprise infrastructure across more than 75 customer environments in 20 countries. The targeted industries included banking and finance.

![Mandiant 2020, Figure 1: timeline of key events](../assets/images/apt41/05-mandiant-2020-timeline-figure-1.png)

*Source illustration: [Mandiant 2020, Figure 1: timeline of key events](https://cloud.google.com/blog/topics/threat-intelligence/apt41-initiates-global-intrusion-campaign-using-multiple-exploits).*

| Targeted infrastructure | Vulnerability | Observed activity |
|---|---|---|
| Citrix ADC and Gateway | [CVE-2019-19781](https://nvd.nist.gov/vuln/detail/CVE-2019-19781) | Exploitation attempts and attempts to retrieve external payloads. |
| Cisco RV320 routers | Unconfirmed | Compromise of a telecommunications provider's router. |
| Zoho ManageEngine Desktop Central | [CVE-2020-10189](https://nvd.nist.gov/vuln/detail/CVE-2020-10189) | Remote code execution resulting in at least five confirmed compromises. |

Mandiant identified the reuse of `66.42.98[.]220` across the three exploitation activities.

Endpoint telemetry from the ManageEngine compromise (Figure 7) shows a Java application initiating command execution and using BITSAdmin (a Windows file transfer utility) to download a malicious file. Subsequent activity included the installation of a Windows service associated with Cobalt Strike BEACON (a remote-access payload from a penetration testing framework).

| Evidence from Figure 7 | Observed value |
|---|---|
| Parent process | `C:\ManageEngine\DesktopCentral_Server\jre\bin\java.exe` |
| Process activity | `cmd.exe` and BITSAdmin file transfer |
| Destination file | `C:\Users\Public\install.bat` |

The campaign demonstrates how vulnerabilities across different enterprise products can provide initial access to organisations.

**Source:** [Mandiant: APT41 Initiates Global Intrusion Campaign Using Multiple Exploits](https://cloud.google.com/blog/topics/threat-intelligence/apt41-initiates-global-intrusion-campaign-using-multiple-exploits).

### DUST Campaign: 2023–2024

In July 2024, Mandiant and Google's Threat Analysis Group reported an APT41 campaign affecting shipping, logistics, media, technology and automotive organisations, including businesses operating in the United Kingdom.

The attackers had maintained unauthorised access since 2023, enabling data theft over an extended period.

![Mandiant DUST, Figure 1: attack path](../assets/images/apt41/06-mandiant-dust-attack-path-figure-1.png)

*Source illustration: [Mandiant DUST, Figure 1: attack path](https://cloud.google.com/blog/topics/threat-intelligence/apt41-arisen-from-dust).*

#### Persistence and Command and Control

Mandiant identified ANTSWORD and BLUEBEAM web shells on an Apache Tomcat server. These were used to deploy DUSTPAN (a malware dropper), which loaded Cobalt Strike BEACON into memory.

DUSTPAN had previously been observed during [APT41's targeting of US state governments](https://cloud.google.com/blog/topics/threat-intelligence/apt41-us-state-governments) between 2021 and 2022.

The attackers subsequently deployed DUSTTRAP (a multi-stage malware dropper), which supported in-memory execution and command and control through attacker-controlled infrastructure and compromised Google Workspace accounts.

![Mandiant DUST, Figure 3: DUSTTRAP execution flow](../assets/images/apt41/07-mandiant-dusttrap-figure-3.png)

*Source illustration: [Mandiant DUST, Figure 3: DUSTTRAP execution flow](https://cloud.google.com/blog/topics/threat-intelligence/apt41-arisen-from-dust).*

#### Data Collection and Exfiltration

APT41 used SQLULDR2 (an Oracle database export utility) to extract records into CSV files before transferring collected information to OneDrive using PINEGROVE (a publicly available file upload utility).

Figures 4 and 5 provide command-line evidence of these activities. Correlating database exports, file creation and outbound transfers could help security teams detect similar data theft.

| Evidence | Observed artefacts |
|---|---|
| Figure 4: SQLULDR2 | `sqluldr.exe`, CSV export, `rows=50000000` (configured parameter, not a confirmed count of stolen records) |
| Figure 5: PINEGROVE | `One.exe`, authentication configuration `auth.json`, target file |

**Source:** [Mandiant: APT41 Has Arisen From the DUST](https://cloud.google.com/blog/topics/threat-intelligence/apt41-arisen-from-dust).

### TOUGHPROGRESS Campaign: 2024–2025

In October 2024, Google Threat Intelligence Group (GTIG) discovered a compromised government website hosting malware used to target other government entities. GTIG attributed the malware, named TOUGHPROGRESS, to APT41 with high confidence.

The attackers used spear-phishing emails to distribute malicious archives containing Windows shortcut files disguised as PDF documents. The malware employed process hollowing and in-memory execution.

![GTIG TOUGHPROGRESS, Figure 1: campaign overview](../assets/images/apt41/10-gtig-toughprogress-figure-1.png)

*Source illustration: [GTIG TOUGHPROGRESS, Figure 1: campaign overview](https://cloud.google.com/blog/topics/threat-intelligence/apt41-innovative-tactics).*

#### Cloud-Based Command and Control

TOUGHPROGRESS used Google Calendar for command and control (C2), storing encrypted commands and execution results within calendar events, as illustrated in Figure 6.

![GTIG TOUGHPROGRESS, Figure 6: Calendar event](../assets/images/apt41/11-gtig-toughprogress-figure-6.png)

*Source illustration: [GTIG TOUGHPROGRESS, Figure 6: Calendar event](https://cloud.google.com/blog/topics/threat-intelligence/apt41-innovative-tactics).*

GTIG had previously observed APT41 using Google Sheets and Google Drive for C2 in 2023. Together with the DUST campaign, these findings establish the group's recurring abuse of legitimate cloud services.

Monitoring cloud traffic alongside the processes responsible for it can help identify activity that would otherwise appear legitimate.

**Source:** [GTIG: Mark Your Calendar — APT41 Innovative Tactics](https://cloud.google.com/blog/topics/threat-intelligence/apt41-innovative-tactics), published 28 May 2025.

## Software Supply-Chain Compromise

Mandiant documented APT41 modifying legitimate software within compromised gaming production environments. Additional malware was selectively deployed against intended victims after distribution.

During the DUST investigation, Mandiant also identified malware signed using presumably stolen code-signing certificates, including those associated with South Korean gaming companies.

![Mandiant DUST, Figure 6: CCR INC certificate](../assets/images/apt41/08-mandiant-dust-certificate-figure-6.png)

*Source illustration: [Mandiant DUST, Figure 6: CCR INC certificate](https://cloud.google.com/blog/topics/threat-intelligence/apt41-arisen-from-dust).*

The certificate belonging to Gala Lab Corp. (Figure 8) had previously been observed in UNC3914 activity in 2020. Mandiant identified no direct relationship between UNC3914 and APT41.

![Mandiant DUST, Figure 8: Gala Lab Corp. certificate](../assets/images/apt41/09-mandiant-dust-certificate-figure-8.png)

*Source illustration: [Mandiant DUST, Figure 8: Gala Lab Corp. certificate](https://cloud.google.com/blog/topics/threat-intelligence/apt41-arisen-from-dust).*

Similar abuse of software distribution and code-signing trust was observed during the [2023 3CX supply-chain compromise](https://cloud.google.com/blog/topics/threat-intelligence/3cx-software-supply-chain-compromise), attributed by Mandiant to a suspected North Korean threat actor.

These findings illustrate why a valid digital signature alone cannot establish whether software is safe.

**Related research:** [DPRK Financial-Theft Activity](./dprk-financial-theft.md).

**Sources:** [Mandiant: APT41 Dual Espionage and Cyber Crime Operation](https://cloud.google.com/blog/topics/threat-intelligence/apt41-dual-espionage-and-cyber-crime-operation) · [APT41 DUST](https://cloud.google.com/blog/topics/threat-intelligence/apt41-arisen-from-dust).

## Financial Sector Targeting and Impact

APT41's targeting of financial organisations is documented in Mandiant's 2019 actor profile and the 2020 global exploitation campaign.

In December 2021, APT41 exploited CVE-2021-44228 (Log4Shell) against vulnerable MobileIron servers, targeting several organisations, including a US financial institution. Mandiant assessed the activity as espionage.

| Observed behaviour | Potential financial sector impact |
|---|---|
| Application exploitation | Compromise of internet-facing financial systems and supporting infrastructure. |
| Database extraction | Exposure of customer records and sensitive financial information. |
| Virtual currency manipulation | Unauthorised changes to digital balances and transactions. |
| Software supply-chain compromise | Exposure through trusted software providers. |
| Cloud-service abuse | Command and control and data exfiltration through legitimate services. |
| Intelligence collection | Exposure of sensitive customer and commercial information. |

Unlike [DPRK financial-theft actors](./dprk-financial-theft.md) and [CL0P](./clop.md), APT41's relevance extends beyond direct financial theft to espionage and the compromise of trusted infrastructure.

**Additional source:** [Mandiant: MobileIron Log4Shell Exploitation](https://cloud.google.com/blog/topics/threat-intelligence/mobileiron-log4shell-exploitation).

## MITRE ATT&CK Mappings

| Technique | Observed behaviour | Relevant telemetry |
|---|---|---|
| [T1190: Exploit Public-Facing Application](https://attack.mitre.org/techniques/T1190/) | Exploitation of vulnerable enterprise applications. | Web access, WAF and application logs. |
| [T1195.002: Compromise Software Supply Chain](https://attack.mitre.org/techniques/T1195/002/) | Modification of legitimate software before distribution. | Build logs and software integrity records. |
| [T1505.003: Web Shell](https://attack.mitre.org/techniques/T1505/003/) | Deployment of ANTSWORD and BLUEBEAM. | Web server logs, file changes and EDR. |
| [T1543.003: Windows Service](https://attack.mitre.org/techniques/T1543/003/) | Service creation for persistence. | Service installation and registry events. |
| [T1574.001: DLL](https://attack.mitre.org/techniques/T1574/001/) | Malicious DLL loading through legitimate applications. | Module loads, file paths and hashes. |
| [T1553.002: Code Signing](https://attack.mitre.org/techniques/T1553/002/) | Malware signed using presumably stolen certificates. | Digital signatures and certificate metadata. |
| [T1055.012: Process Hollowing](https://attack.mitre.org/techniques/T1055/012/) | Malicious code execution within legitimate processes. | EDR and memory artefacts. |
| [T1078: Valid Accounts](https://attack.mitre.org/techniques/T1078/) | Access through compromised accounts. | Authentication and privileged-access logs. |
| [T1040: Network Sniffing](https://attack.mitre.org/techniques/T1040/) | Telecommunications traffic interception using MESSAGETAP. | Endpoint and packet-capture activity. |
| [T1213.006: Databases](https://attack.mitre.org/techniques/T1213/006/) | Database extraction using SQLULDR2. | Database audit and export logs. |
| [T1074.001: Local Data Staging](https://attack.mitre.org/techniques/T1074/001/) | Storage of extracted records in CSV files. | File creation and storage activity. |
| [T1102.002: Web Service — Bidirectional Communication](https://attack.mitre.org/techniques/T1102/002/) | Command and control through Google Calendar. | Endpoint, proxy and cloud API logs. |
| [T1567.002: Exfiltration to Cloud Storage](https://attack.mitre.org/techniques/T1567/002/) | Data transfers to OneDrive using PINEGROVE. | Endpoint, network and cloud storage logs. |

**Sources:** [MITRE ATT&CK: APT41](https://attack.mitre.org/groups/G0096/) · [APT41 DUST](https://attack.mitre.org/campaigns/C0040/) · [MESSAGETAP](https://attack.mitre.org/software/S0443/) · [GTIG: TOUGHPROGRESS](https://cloud.google.com/blog/topics/threat-intelligence/apt41-innovative-tactics).

## Detection and Threat Hunting

APT41's use of legitimate applications and cloud services makes correlating endpoint, application and network activity particularly important.

| Hunting opportunity | Evidence and investigation |
|---|---|
| Application compromise | Investigate application processes spawning unexpected command interpreters or download utilities. Correlate process execution with web requests, file creation and network connections. |
| Persistence | Investigate unexpected web scripts and newly created Windows services against approved deployments and administrative activity. |
| Software integrity | Examine unexpected DLL loads and suspicious signed executables. Correlate file hashes and certificate information with published threat intelligence. |
| Memory-based execution | Investigate process injection and hollowing using EDR telemetry. Acquire process memory where compromise is suspected. |
| Database extraction and exfiltration | Correlate unusual database exports with local file creation and cloud uploads. Examine the executing account, destination and transfer volume. |
| Cloud-based command and control | Investigate processes communicating with cloud services outside their expected functionality. Correlate process identity with network activity. |
| Unauthorised data collection | Investigate unexpected packet-capture activity and access to sensitive records against approved monitoring and administrative functions. |
| Transaction integrity | Correlate privileged database changes with authorised transactions and reconciliation records to identify unexplained balance modifications. |

Published indicators and detection rules are available in the [DUST investigation](https://cloud.google.com/blog/topics/threat-intelligence/apt41-arisen-from-dust) and [TOUGHPROGRESS investigation](https://cloud.google.com/blog/topics/threat-intelligence/apt41-innovative-tactics).

**Related detection specifications:** [Public Application Exploitation](../detections/public-app-exploitation-to-web-shell.md) · [Bulk Data Collection and Cloud Exfiltration](../detections/bulk-data-to-cloud-exfiltration.md).

**Supporting resources:** [Financial SOC Telemetry Catalogue](../analysis/financial-soc-telemetry-catalogue.md) · [MITRE DET0035](https://attack.mitre.org/detectionstrategies/DET0035/).

## Defensive Measures

| Area | Recommended measures |
|---|---|
| Vulnerability management | Prioritise actively exploited vulnerabilities and investigate historical activity following emergency patching. |
| Application security | Restrict service-account privileges and prevent unauthorised code execution from enterprise applications. |
| Network security | Segment internet-facing applications from sensitive systems and restrict unnecessary outbound connections. |
| Software supply-chain security | Protect source code, build environments and software distribution infrastructure. Verify release integrity before deployment. |
| Code-signing security | Protect signing keys and establish procedures for revoking compromised certificates. |
| Cloud security | Restrict unapproved cloud applications, application permissions and external data transfers. |
| Database security | Restrict privileged database access and bulk export permissions. |
| Transaction integrity | Enforce separation of duties and independent transaction reconciliation. |
| Incident response | Investigate persistence, compromised credentials and affected software. Preserve relevant forensic evidence. |

**Supporting resources:** [NIST Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final) · [MITRE: Code Signing](https://attack.mitre.org/mitigations/M1045/) · [MITRE: Network Traffic Filtering](https://attack.mitre.org/mitigations/M1037/).

## Research Limitations

Public reporting provides limited visibility into APT41's organisational structure and the objectives of individual campaigns. Targeting financial institutions does not necessarily indicate financial motivation.

Detection coverage depends on the telemetry available within each organisation.

## References

### Threat Intelligence and Campaign Investigations

- Mandiant: [APT41: A Dual Espionage and Cyber Crime Operation](https://cloud.google.com/blog/topics/threat-intelligence/apt41-dual-espionage-and-cyber-crime-operation)
- Mandiant: [MESSAGETAP: Who's Reading Your Text Messages?](https://cloud.google.com/blog/topics/threat-intelligence/messagetap-who-is-reading-your-text-messages/)
- Mandiant: [APT41 Initiates Global Intrusion Campaign Using Multiple Exploits](https://cloud.google.com/blog/topics/threat-intelligence/apt41-initiates-global-intrusion-campaign-using-multiple-exploits)
- Mandiant: [APT41 Targeting U.S. State Government Networks](https://cloud.google.com/blog/topics/threat-intelligence/apt41-us-state-governments)
- Mandiant: [Forged in Fire: A Survey of MobileIron Log4Shell Exploitation](https://cloud.google.com/blog/topics/threat-intelligence/mobileiron-log4shell-exploitation)
- Mandiant: [3CX Software Supply Chain Compromise](https://cloud.google.com/blog/topics/threat-intelligence/3cx-software-supply-chain-compromise)
- Mandiant: [APT41 Has Arisen From the DUST](https://cloud.google.com/blog/topics/threat-intelligence/apt41-arisen-from-dust)
- Google Threat Intelligence Group: [Mark Your Calendar: APT41 Innovative Tactics](https://cloud.google.com/blog/topics/threat-intelligence/apt41-innovative-tactics)
- Google Threat Intelligence Group: [Updated Cyber Threat Actor Naming System](https://cloud.google.com/blog/topics/threat-intelligence/updated-cyber-threat-actor-naming-system)
- US Department of Justice: [APT41 Criminal Indictments](https://www.justice.gov/archives/opa/pr/seven-international-cyber-defendants-including-apt41-actors-charged-connection-computer)

### ATT&CK and Defensive Guidance

- MITRE ATT&CK: [APT41 (G0096)](https://attack.mitre.org/groups/G0096/)
- MITRE ATT&CK: [APT41 DUST (C0040)](https://attack.mitre.org/campaigns/C0040/)
- MITRE ATT&CK: [MESSAGETAP (S0443)](https://attack.mitre.org/software/S0443/)
- MITRE ATT&CK: [Bidirectional Web Service C2 Detection (DET0035)](https://attack.mitre.org/detectionstrategies/DET0035/)
- MITRE ATT&CK: [Code Signing (M1045)](https://attack.mitre.org/mitigations/M1045/)
- MITRE ATT&CK: [Filter Network Traffic (M1037)](https://attack.mitre.org/mitigations/M1037/)
- NIST: [Secure Software Development Framework (SP 800-218)](https://csrc.nist.gov/pubs/sp/800/218/final)
