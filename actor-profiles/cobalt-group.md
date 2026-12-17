# Cobalt Group: Financial Theft and Banking Infrastructure

Cobalt Group is a financially motivated threat group that has targeted financial institutions since at least 2016, primarily across Eastern Europe and Asia.

Its operations targeted ATMs, card-processing systems, payment gateways and SWIFT-connected infrastructure. The group provides a historical example of how compromise of corporate IT can expose the systems responsible for authorising and executing financial transactions.

## Actor Attribution

[MITRE ATT&CK](https://attack.mitre.org/groups/G0080/) tracks Cobalt Group under G0080 and associates it with GOLD KINGSWOOD, Cobalt Gang and Cobalt Spider.

![MITRE ATT&CK: Cobalt Group (G0080)](../assets/images/cobalt/01-mitre-cobalt.png)

*Source illustration: [MITRE ATT&CK: Cobalt Group (G0080)](https://attack.mitre.org/groups/G0080/).*

*© 2026 The MITRE Corporation. This work is reproduced and distributed with the permission of The MITRE Corporation. [MITRE ATT&CK® Terms of Use](https://attack.mitre.org/resources/legal-and-branding/terms-of-use/).*

### Relationship with Carbanak

Group-IB reported Cobalt-linked SWIFT thefts in Hong Kong and Ukraine in 2016 and assessed that the group probably had assistance. In 2017, investigators identified an SSH backdoor previously used by Carbanak in 2014. They also found evidence of Carbanak involvement in a September 2017 attack against an electronic wallet provider.

MITRE tracks [Carbanak (G0008)](https://attack.mitre.org/groups/G0008/) separately from Cobalt Group despite these overlaps.

### Law Enforcement

On 26 March 2018, Europol announced the arrest of the alleged leader of the criminal operation behind the Carbanak and Cobalt attacks. Group-IB continued to observe Cobalt-related phishing campaigns following the arrest.

**Sources:** [Group-IB: Cobalt Renaissance](https://www.group-ib.com/blog/renaissance/) · [Europol: Criminal Investigation](https://www.europol.europa.eu/media-press/newsroom/news/mastermind-behind-eur-1-billion-cyber-bank-robbery-arrested-in-spain).

## Targeting and Motivation

Cobalt Group primarily targeted banks across Eastern Europe, Central Asia and Southeast Asia, with subsequent campaigns extending to other regions. After gaining access, the group studied internal banking processes before attempting fraudulent transactions.

From 2017, Cobalt increasingly targeted third parties, including system integrators, software providers and payment service providers. Compromised email accounts and infrastructure facilitated further attacks against financial institutions.

**Sources:** [MITRE ATT&CK: Cobalt Group](https://attack.mitre.org/groups/G0080/) · [Positive Technologies: Cobalt Strikes Back](https://global.ptsecurity.com/en/research/analytics/cobalt-strikes-back-an-evolving-multinational-threat-to-finance/).

## Financial Theft Operations

In March 2018, Europol reported cumulative losses exceeding €1 billion from the wider criminal operation behind the Carbanak and Cobalt attacks, which targeted over 100 financial institutions in more than 40 countries.

![Europol arrest announcement](../assets/images/cobalt/02-europol-announcement.png)

*Source illustration: [Europol arrest announcement](https://www.europol.europa.eu/media-press/newsroom/news/mastermind-behind-eur-1-billion-cyber-bank-robbery-arrested-in-spain).*

| Method | Observed activity |
|---|---|
| ATM jackpotting | Unauthorised cash dispensing through compromised ATM infrastructure. |
| Fraudulent transfers | Misuse of payment systems to transfer funds to criminal accounts. |
| Account balance manipulation | Unauthorised changes to account balances followed by withdrawals through money mules. |

These operations combined network intrusion with knowledge of banking processes and money-laundering networks. Europol reported that losses in individual Cobalt-enabled thefts could reach €10 million.

![Europol: Carbanak/Cobalt, a global threat to financial institutions](../assets/images/cobalt/03-europol-cobalt-infographic.png)

*Source illustration: [Europol: Carbanak/Cobalt, a global threat to financial institutions](https://www.europol.europa.eu/publications-events/publications/carbanak/cobalt-infographic).*

## Campaign Analysis

### Attacks on Banking Infrastructure: 2016

In June 2016, Group-IB investigated an attempted ATM theft at a Russian bank involving a compromised domain administrator account and access to an ATM management server. The bank's security team contained the intrusion.

In July 2016, an attack on First Bank in Taiwan resulted in losses exceeding $2 million through ATM jackpotting. Group-IB also reported a successful theft involving card processing at a bank in Kazakhstan in November 2016.

![Group-IB: Secrets of Cobalt, Figure 1: stages of attack](../assets/images/cobalt/04-group-ib-stages-of-attack.png)

*Source illustration: [Group-IB: Secrets of Cobalt, Figure 1: stages of attack](https://www.group-ib.com/blog/cobalt/).*

**Sources:** [Group-IB: Secrets of Cobalt](https://www.group-ib.com/blog/cobalt/) · [Cobalt Renaissance](https://www.group-ib.com/blog/renaissance/).

### Third-Party Compromise and Financial Theft: 2017

In February 2017, Group-IB identified the compromise of a system integrator whose infrastructure was subsequently used to target other organisations.

Positive Technologies observed phishing emails sent from compromised accounts at businesses trusted by banks. Cobalt continued targeting financial infrastructure, including electronic payment providers and SWIFT-connected banking environments. Group-IB distinguished compromise of a bank's internal systems from compromise of the SWIFT network itself.

The abuse of third-party trust presents similarities with the attacks examined in the [DPRK financial-theft research](./dprk-financial-theft.md), although the methods differed.

**Sources:** [Group-IB: Cobalt Renaissance](https://www.group-ib.com/blog/renaissance/) · [Positive Technologies: Cobalt Strikes Back](https://global.ptsecurity.com/en/research/analytics/cobalt-strikes-back-an-evolving-multinational-threat-to-finance/).

### Spear-Phishing Campaigns: 2018

In August 2018, NETSCOUT identified phishing campaigns targeting banks in Russia and Romania through impersonation of financial institutions and suppliers.

NETSCOUT linked two malware families to previous Cobalt activity: a JavaScript backdoor (used to deliver additional payloads) and CobInt, also known as COOLPANTS (a reconnaissance backdoor). Similarities in malware functionality and C2 communications supported the attribution.

![NETSCOUT: Double the Infection, Double the Fun, Figure 1: CobInt/COOLPANTS](../assets/images/cobalt/05-netscout-cobint-figure-1.png)

*Source illustration: [NETSCOUT: Double the Infection, Double the Fun, Figure 1: CobInt/COOLPANTS](https://www.netscout.com/blog/asert/double-infection-double-fun).*

**Source:** [NETSCOUT: Double the Infection, Double the Fun](https://www.netscout.com/blog/asert/double-infection-double-fun).

## MITRE ATT&CK Mappings

| Technique | Observed behaviour | Relevant telemetry |
|---|---|---|
| [T1566.001: Spearphishing Attachment](https://attack.mitre.org/techniques/T1566/001/) | Malicious attachments sent to financial-sector employees. | Email gateway and attachment analysis. |
| [T1566.002: Spearphishing Link](https://attack.mitre.org/techniques/T1566/002/) | Emails directing employees to malicious documents. | Email, DNS and proxy logs. |
| [T1204.002: Malicious File](https://attack.mitre.org/techniques/T1204/002/) | Execution of malicious documents and macros. | Endpoint process and file activity. |
| [T1203: Exploitation for Client Execution](https://attack.mitre.org/techniques/T1203/) | Exploitation of client software vulnerabilities. | EDR, application and vulnerability records. |
| [T1059.001: PowerShell](https://attack.mitre.org/techniques/T1059/001/) | Script execution and payload delivery. | PowerShell logs and EDR. |
| [T1003: OS Credential Dumping](https://attack.mitre.org/techniques/T1003/) | Mimikatz (credential extraction tool) used to obtain administrative credentials. | EDR and credential-access telemetry. |
| [T1055: Process Injection](https://attack.mitre.org/techniques/T1055/) | Malicious code execution within legitimate processes. | EDR and memory artefacts. |
| [T1543.003: Windows Service](https://attack.mitre.org/techniques/T1543/003/) | Service creation for persistence. | Service installation and process events. |
| [T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) | Internal network scanning. | Network flow, firewall and endpoint logs. |
| [T1021.001: Remote Desktop Protocol](https://attack.mitre.org/techniques/T1021/001/) | Lateral movement through RDP. | Authentication and remote-access logs. |
| [T1219: Remote Access Tools](https://attack.mitre.org/techniques/T1219/) | Abuse of legitimate remote support software. | Software inventory, endpoint and network activity. |
| [T1195.002: Compromise Software Supply Chain](https://attack.mitre.org/techniques/T1195/002/) | Compromise of browser updates to distribute malware, as reported by MITRE. | Software integrity and update records. |
| [T1071.004: DNS](https://attack.mitre.org/techniques/T1071/004/) | DNS-based C2. | DNS and network traffic. |
| [T1070.004: File Deletion](https://attack.mitre.org/techniques/T1070/004/) | Removal of malware following execution. | File activity and endpoint telemetry. |

T1003 is an analyst mapping based on Group-IB's credential-theft findings. Compromised supplier email accounts are distinct from software supply-chain compromise.

**Sources:** [MITRE ATT&CK: Cobalt Group](https://attack.mitre.org/groups/G0080/) · [Group-IB: Secrets of Cobalt](https://www.group-ib.com/blog/cobalt/).

## Detection and Threat Hunting

| Hunting opportunity | Evidence and investigation |
|---|---|
| Spear-phishing | Investigate suspicious attachments and links, including messages from trusted partners. Correlate delivery with endpoint activity. |
| Malicious document execution | Examine Office applications spawning unexpected command interpreters or scripting processes. Correlate process ancestry with file creation and outbound connections. |
| Credential theft | Investigate suspicious credential access and subsequent privileged authentication. |
| Lateral movement | Examine unexpected RDP sessions, remote service creation and administrative access between employee networks and banking infrastructure. |
| Remote access tools | Investigate remote support software against approved administrative activity. |
| Command and control | Correlate unusual DNS and outbound connections with initiating processes. |
| Financial transaction manipulation | Correlate privileged access with unusual payment instructions, balance changes and ATM dispensing activity. |
| Forensic evidence removal | Investigate unexpected file deletions and service removal following suspicious activity. |

Correlating cybersecurity alerts with payment and fraud-monitoring records could help identify unauthorised activity before or during financial theft.

**Related detection specification:** [Payment System Operator Imitation](../detections/payment-system-operator-imitation.md).

**Sources:** [Group-IB: Secrets of Cobalt](https://www.group-ib.com/blog/cobalt/) · [Europol: Carbanak and Cobalt Investigation](https://www.europol.europa.eu/media-press/newsroom/news/mastermind-behind-eur-1-billion-cyber-bank-robbery-arrested-in-spain).

## Defensive Measures

| Area | Recommended measures |
|---|---|
| Email security | Inspect attachments and links, including those from trusted suppliers. |
| Endpoint security | Restrict untrusted macros, unauthorised scripts and unexpected Office child processes. |
| Privileged access | Protect administrative credentials and restrict access to critical banking systems through approved management infrastructure. |
| Network segmentation | Isolate ATM, card-processing and payment systems from corporate networks. |
| Remote access | Restrict unapproved remote support tools and monitor administrative sessions. |
| Network security | Monitor DNS and outbound traffic from critical systems; restrict unnecessary external connections. |
| Third-party security | Verify unexpected supplier communications and monitor third-party access. |
| Transaction security | Enforce dual authorisation, transaction monitoring and independent reconciliation. |
| Incident response | Retain endpoint, authentication, application and transaction records for investigations across cybersecurity and fraud teams. |

**Supporting resources:** [Swift Customer Security Controls Framework](https://www.swift.com/myswift/customer-security-programme/understand-controls) · [Microsoft: Attack Surface Reduction Rules](https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference).

## Research Limitations

The principal investigations examined cover Cobalt Group's banking campaigns between 2016 and 2018. The group is included as a historical comparison rather than a priority threat for the 2023–2026 assessment.

Detection coverage depends on the availability of endpoint, banking application and transaction records.

## References

### Threat Intelligence and Incident Investigations

- Group-IB: [Secrets of Cobalt](https://www.group-ib.com/blog/cobalt/)
- Group-IB: [Cobalt Renaissance](https://www.group-ib.com/blog/renaissance/)
- Positive Technologies: [Cobalt Strikes Back: An Evolving Multinational Threat to Finance](https://global.ptsecurity.com/en/research/analytics/cobalt-strikes-back-an-evolving-multinational-threat-to-finance/)
- NETSCOUT: [Double the Infection, Double the Fun](https://www.netscout.com/blog/asert/double-infection-double-fun)
- Europol: [Carbanak and Cobalt Criminal Investigation](https://www.europol.europa.eu/media-press/newsroom/news/mastermind-behind-eur-1-billion-cyber-bank-robbery-arrested-in-spain)

### ATT&CK and Defensive Guidance

- MITRE ATT&CK: [Cobalt Group (G0080)](https://attack.mitre.org/groups/G0080/)
- MITRE ATT&CK: [Carbanak (G0008)](https://attack.mitre.org/groups/G0008/)
- Swift: [Customer Security Controls Framework](https://www.swift.com/myswift/customer-security-programme/understand-controls)
- Microsoft: [Attack Surface Reduction Rules](https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference)
