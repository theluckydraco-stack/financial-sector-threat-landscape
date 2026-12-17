# Silence: Banking Intrusions and Financial Theft

Silence, also tracked as Whisper Spider, is a financially motivated threat group that has targeted financial institutions since at least 2016.

Initially targeting banks in Eastern Europe and Central Asia, the group expanded its operations internationally. Its attacks involved ATM infrastructure, card-processing systems and interbank payment systems.

A notable feature of Silence's operations is the surveillance of bank employees to understand internal banking procedures before conducting financial theft.

**Sources:** [MITRE ATT&CK: Silence](https://attack.mitre.org/groups/G0091/) · [Group-IB: Silence 2.0](https://www.group-ib.com/media-center/press-releases/silence-attacks/).

## Actor Attribution

[MITRE ATT&CK](https://attack.mitre.org/groups/G0091/) tracks Silence under G0091 and associates it with Whisper Spider.

![MITRE ATT&CK: Silence (G0091)](../assets/images/silence/01-mitre-silence.png)

*Source illustration: [MITRE ATT&CK: Silence (G0091)](https://attack.mitre.org/groups/G0091/).*

*© 2026 The MITRE Corporation. This work is reproduced and distributed with the permission of The MITRE Corporation. [MITRE ATT&CK® Terms of Use and licence](https://attack.mitre.org/resources/legal-and-branding/terms-of-use/).*

Group-IB assessed the group to be Russian-speaking based on malware commands, hosting providers and infrastructure selection. Its 2018 investigation also suggested that members may have previously worked in cybersecurity, citing their reverse-engineering capabilities and access to non-public malware samples.

### Relationship with TA505

In 2019, Group-IB identified similarities between Silence.Downloader (TrueBot, a malware loader) and FlawedAmmyy.Downloader, a loader associated with TA505. Researchers assessed that the tools likely shared a developer.

In a subsequent investigation, Group-IB assessed that TA505 likely provided Silence with access to a compromised European bank in late 2019. These findings support an operational relationship but do not establish that Silence and TA505 are the same group, or that Silence collaborated directly with CL0P. See [CL0P research](./clop.md#actor-attribution) for the separate attribution discussion.

![Group-IB: Silence and TA505 relationship](../assets/images/silence/02-group-ib-ta505-relationship.png)

*Source illustration: [Group-IB: Silence and TA505 relationship](https://www.group-ib.com/media-center/press-releases/silence_ta505_attacks_in_europe/).*

**Sources:** [Group-IB: Moving into the Darkside](https://www.group-ib.com/blog/silence/) · [Silence 2.0](https://www.group-ib.com/media-center/press-releases/silence-attacks/) · [Western European investigation](https://www.group-ib.com/media-center/press-releases/silence_ta505_attacks_in_europe/).

## Targeting and Motivation

Silence primarily targeted financial institutions in Russia, Ukraine, Belarus, Azerbaijan, Poland and Kazakhstan.

By August 2019, Group-IB had identified at least 16 additional banking campaigns following its initial report in September 2018. Compromised systems were identified across more than 30 countries in 2019.

Group-IB estimated confirmed financial theft between June 2016 and June 2019 at no less than $4.2 million.

The group's operations extended beyond compromising banking infrastructure to monitoring employee activity and studying transaction procedures.

**Source:** [Group-IB: Silence 2.0](https://www.group-ib.com/media-center/press-releases/silence-attacks/).

## Banking Operations

Silence maintained access to compromised banking networks to study internal systems and employee activity before conducting financial theft.

In 2016, following an unsuccessful attempt to steal funds through the Russian Central Bank's Automated Workstation Client (AWS CBR), the group regained access to the affected bank and deployed screen-capture malware to observe banking operations.

Kaspersky documented similar behaviour in 2017, identifying malware modules that captured employee activity and transmitted collected information to the attackers.

This approach shares similarities with the operations examined in the [Cobalt Group research](./cobalt-group.md), where attackers studied internal banking processes before accessing payment and ATM infrastructure.

**Sources:** [Group-IB: Moving into the Darkside](https://www.group-ib.com/blog/silence/) · [Kaspersky: Silence – A New Financial APT Campaign](https://www.kaspersky.com/blog/silence-financial-apt/19993/).

## Campaign Analysis

![Group-IB: Tools and attacks, 2016–2019](../assets/images/silence/03-group-ib-timeline-2016-2019.png)

*Source illustration: [Group-IB: Tools and attacks, 2016–2019](https://go.group-ib.com/hubfs/report/group-ib-silence-2-0-going-global-threat-research-2019-en.pdf).*

### Attacks on Banking Infrastructure: 2016–2018

Group-IB first identified Silence in June 2016 during early attacks against Russian financial institutions. Following unsuccessful attempts to compromise interbank transactions, the group targeted ATM and card-processing infrastructure.

| Period | Targeted infrastructure | Outcome |
|---|---|---|
| 2016 | Interbank payment systems | Attempted theft prevented. |
| Late 2017 | ATM systems | Over $100,000 stolen. |
| February 2018 | Card processing | Over $550,000 stolen. |
| April 2018 | ATM systems | Approximately $150,000 stolen. |

The group developed Atmosphere (malware designed to control ATM operations) alongside its existing remote-access and surveillance capabilities.

**Source:** [Group-IB: Moving into the Darkside](https://www.group-ib.com/blog/silence/).

### International Expansion: 2018–2019

Silence expanded beyond Eastern Europe and Central Asia, with successful attacks reported in India, Russia, Kyrgyzstan and other countries.

From October 2018, the group sent reconnaissance emails to identify valid email addresses and security products before distributing malicious attachments. Group-IB identified more than 170,000 such emails, including messages targeting UK financial organisations.

The group also introduced Ivoke (a fileless PowerShell loader) and EmpireDNSAgent, or EDA (a backdoor using DNS tunnelling for command and control).

Group-IB identified communications between Dutch-Bangla Bank infrastructure and known Silence C2 infrastructure from February 2019, before the reported theft in May 2019. This supported Group-IB's assessment that Silence was likely responsible; the precise theft method remained unconfirmed.

**Sources:** [Group-IB: Silence 2.0](https://go.group-ib.com/hubfs/report/group-ib-silence-2-0-going-global-threat-research-2019-en.pdf) · [Bangladesh Cyber Heist 2.0](https://www.group-ib.com/media-center/press-releases/silence-apt/).

### Western European Campaign: 2019–2020

Following the late-2019 European banking intrusion, Group-IB identified attacks in January 2020 affecting pharmaceutical and manufacturing companies in Belgium and Germany.

Malware analysis identified updated versions of Silence.MainModule (the group's primary backdoor) and Silence.ProxyBot (a network traffic proxy). Investigators also identified a component compressed using a packer developed by TA505.

Group-IB attributed the January 2020 campaign to Silence with moderate confidence. The attackers' specific objectives and extent of damage remained unconfirmed.

![Group-IB: Western European malware analysis](../assets/images/silence/04-group-ib-western-europe-malware.png)

*Source illustration: [Group-IB: Western European malware analysis](https://www.group-ib.com/media-center/press-releases/silence_ta505_attacks_in_europe/).*

**Source:** [Group-IB: Financially Motivated Attacks in Western Europe](https://www.group-ib.com/media-center/press-releases/silence_ta505_attacks_in_europe/).

## MITRE ATT&CK Mappings

| Technique | Observed behaviour | Relevant telemetry |
|---|---|---|
| [T1566.001: Spearphishing Attachment](https://attack.mitre.org/techniques/T1566/001/) | Malicious documents and archives sent to bank employees. | Email gateway and attachment analysis. |
| [T1204.002: Malicious File](https://attack.mitre.org/techniques/T1204/002/) | Execution of malicious attachments. | Endpoint process and file activity. |
| [T1218.001: Compiled HTML File](https://attack.mitre.org/techniques/T1218/001/) | Execution through malicious CHM files. | Process creation and command-line logs. |
| [T1059.001: PowerShell](https://attack.mitre.org/techniques/T1059/001/) | Script execution and malware delivery. | PowerShell logs and EDR. |
| [T1547.001: Registry Run Keys / Startup Folder](https://attack.mitre.org/techniques/T1547/001/) | Persistence through registry and startup entries. | Registry changes and file creation. |
| [T1003.001: LSASS Memory](https://attack.mitre.org/techniques/T1003/001/) | Credential extraction using a Mimikatz-based utility. | EDR and process-access events. |
| [T1078: Valid Accounts](https://attack.mitre.org/techniques/T1078/) | Access to internal systems using compromised credentials. | Authentication and privileged-access logs. |
| [T1018: Remote System Discovery](https://attack.mitre.org/techniques/T1018/) | Internal network discovery using Nmap. | Network flow and endpoint telemetry. |
| [T1021.001: Remote Desktop Protocol](https://attack.mitre.org/techniques/T1021/001/) | Lateral movement through RDP. | Authentication and remote-session logs. |
| [T1113: Screen Capture](https://attack.mitre.org/techniques/T1113/) | Capture of employee activity to study banking procedures. | EDR and screen-capture activity. |
| [T1072: Software Deployment Tools](https://attack.mitre.org/techniques/T1072/) | Remote control of workstations and ATMs using RAdmin. | Remote-management and endpoint logs. |
| [T1071.004: DNS](https://attack.mitre.org/techniques/T1071/004/) | DNS-based C2 using EmpireDNSAgent. | DNS and endpoint network activity. |
| [T1553.002: Code Signing](https://attack.mitre.org/techniques/T1553/002/) | Use of a valid certificate to sign TrueBot. | Digital signatures, certificate metadata and file hashes. |
| [T1070.004: File Deletion](https://attack.mitre.org/techniques/T1070/004/) | Removal of files associated with malicious activity. | Endpoint and file activity. |

T1071.004 is an analytical mapping based on Group-IB's DNS tunnelling findings. T1113 describes the repeated screenshot collection examined here; MITRE also lists [T1125: Video Capture](https://attack.mitre.org/techniques/T1125/).

**Sources:** [MITRE ATT&CK: Silence](https://attack.mitre.org/groups/G0091/) · [Group-IB: Silence 2.0](https://www.group-ib.com/media-center/press-releases/silence-attacks/) · [Kaspersky: Silence](https://www.kaspersky.com/blog/silence-financial-apt/19993/).

## Detection and Threat Hunting

| Hunting opportunity | Evidence and investigation |
|---|---|
| Spear-phishing | Investigate suspicious attachments, including CHM and LNK files. Correlate email delivery with subsequent process execution. |
| Script execution | Examine unexpected PowerShell and script activity originating from email attachments or user applications. |
| Credential theft | Correlate suspicious credential-access activity with subsequent privileged authentication. |
| Lateral movement | Investigate internal network scanning, unexpected RDP sessions and remote administration between employee networks and banking infrastructure. |
| Employee surveillance | Investigate unauthorised screen-capture activity on financial workstations. Correlate the responsible processes with file creation and outbound connections. |
| DNS-based command and control | Examine unusual DNS query patterns and correlate them with initiating processes. |
| Financial transaction manipulation | Correlate administrative access to ATM and payment systems with transaction records and dispensing activity. |
| Indicator removal | Investigate unexpected file and log deletions following suspicious endpoint activity. |

Where financial theft is suspected, extend investigations to earlier endpoint and authentication activity to identify evidence of prolonged access and reconnaissance.

**Related detection specification:** [Payment System Operator Imitation](../detections/payment-system-operator-imitation.md).

**Related research:** [Cobalt Group](./cobalt-group.md).

**Sources:** [Group-IB: Moving into the Darkside](https://www.group-ib.com/blog/silence/) · [Silence 2.0](https://www.group-ib.com/media-center/press-releases/silence-attacks/) · [Kaspersky: Silence](https://www.kaspersky.com/blog/silence-financial-apt/19993/).

## Defensive Measures

| Area | Recommended measures |
|---|---|
| Email security | Inspect attachments and restrict high-risk file formats where they are not required for business operations. |
| Endpoint security | Restrict unauthorised script execution, screen-capture software and remote administration tools. |
| Privileged access | Protect administrative credentials and restrict access to critical banking systems through controlled management infrastructure. |
| Network segmentation | Isolate ATM, card-processing and payment systems from employee networks. |
| DNS security | Monitor DNS traffic and enforce the use of approved DNS resolvers. |
| Transaction security | Enforce dual authorisation, independent reconciliation and transaction monitoring. |
| Log retention | Enable process, PowerShell and remote-access logging. Retain endpoint, authentication and transaction records to support investigations of prolonged compromise. |
| Incident response | Preserve forensic evidence before remediation where operationally feasible. Coordinate investigations across security, fraud and payment operations teams. |

**Supporting resources:** [Swift Customer Security Controls Framework](https://www.swift.com/myswift/customer-security-programme/understand-controls) · [Group-IB: Moving into the Darkside](https://www.group-ib.com/blog/silence/).

## Research Limitations

The investigations examined cover Silence's operations between 2016 and 2020. The group is included as a historical comparison rather than a priority threat for the 2023–2026 assessment.

Detection coverage depends on the availability of endpoint, authentication and transaction records.

## References

### Threat Intelligence and Incident Investigations

- Group-IB: [Silence – Moving into the Darkside (2018)](https://www.group-ib.com/blog/silence/)
- Group-IB: [Silence 2.0 – Going Global (2019)](https://go.group-ib.com/hubfs/report/group-ib-silence-2-0-going-global-threat-research-2019-en.pdf)
- Group-IB: [Damage from Silence Operations Increases Fivefold (2019)](https://www.group-ib.com/media-center/press-releases/silence-attacks/)
- Group-IB: [Bangladesh Cyber Heist 2.0 (2019)](https://www.group-ib.com/media-center/press-releases/silence-apt/)
- Group-IB: [Financially Motivated Attacks in Western Europe (2020)](https://www.group-ib.com/media-center/press-releases/silence_ta505_attacks_in_europe/)
- Kaspersky: [Silence – A New Financial APT Campaign (2017)](https://www.kaspersky.com/blog/silence-financial-apt/19993/)

### ATT&CK and Defensive Guidance

- MITRE ATT&CK: [Silence (G0091)](https://attack.mitre.org/groups/G0091/)
- MITRE ATT&CK: [TA505 (G0092)](https://attack.mitre.org/groups/G0092/)
- Swift: [Customer Security Controls Framework](https://www.swift.com/myswift/customer-security-programme/understand-controls)
