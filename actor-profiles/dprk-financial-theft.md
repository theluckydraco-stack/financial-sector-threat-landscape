# DPRK Financial-Theft Activity

North Korean cyber operations have expanded from targeting traditional banking and payment systems to cryptocurrency services. Historical banking attacks are associated with APT38, while more recent cryptocurrency thefts have been attributed to TraderTraitor, also tracked as Jade Sleet, UNC4899 and Slow Pisces in public reporting. These names describe overlapping activity, rather than necessarily identical groups.

[![MITRE ATT&CK profile for APT38](../assets/images/dprk/mitre-apt38.png)](https://attack.mitre.org/groups/G0082/)

*Source: MITRE ATT&CK®: APT38 (G0082), version 4.0. Copyright: The MITRE Corporation. [Terms of use](https://attack.mitre.org/resources/terms-of-use/).*

## Actor Attribution

Mandiant associates historical APT38 operations with North Korea's Reconnaissance General Bureau (RGB). Its 2023 assessment describes a shift towards more fluid collaboration between cyber units, with shared resources and targeting.

[![Mandiant's assessed structure of DPRK cyber programmes in 2023](../assets/images/dprk/mandiant-dprk-structure-2023.png)](https://cloud.google.com/blog/topics/threat-intelligence/north-korea-cyber-structure-alignment-2023)

*Source: Mandiant, [Assessed Cyber Structure and Alignments of North Korea in 2023](https://cloud.google.com/blog/topics/threat-intelligence/north-korea-cyber-structure-alignment-2023), Figure 2. This is an assessment as of 2023, not a verified current organisational chart.*

Google Threat Intelligence Group (GTIG) subsequently assessed, on limited evidence, that TraderTraitor (UNC4899) and CryptoCore (UNC1069) may be successors to APT38. The research retains the names used in the original reports; shared methods or aliases alone do not establish common personnel or command structures. See the [2020 assessment](https://cloud.google.com/blog/topics/threat-intelligence/mapping-dprk-groups-to-government) for historical context and the [actor alias register](../data/actor-alias-register.csv) for later naming changes, including MIDNIGHT NEPTUNE (UNC1069/MASAN).

Sources: [Mandiant's 2023 assessment](https://cloud.google.com/blog/topics/threat-intelligence/north-korea-cyber-structure-alignment-2023) · [GTIG: Cybercrime as a national security threat](https://cloud.google.com/blog/topics/threat-intelligence/cybercrime-multifaceted-national-security-threat) · [GTIG naming update](https://cloud.google.com/blog/topics/threat-intelligence/updated-cyber-threat-actor-naming-system)

## Objectives

Beyond the immediate financial gain, these operations form part of a wider effort to generate revenue for the North Korean government. The U.S. Treasury links cybercrime proceeds and fraudulent overseas IT employment to funding for nuclear and ballistic missile programmes. In November 2025 it reported that North Korea-affiliated cybercriminals had stolen more than $3 billion over the preceding three years, primarily in cryptocurrency.

[![U.S. Treasury announcement concerning DPRK cybercrime proceeds and IT worker funds](../assets/images/dprk/us-treasury-dprk-sanctions-2025.png)](https://home.treasury.gov/news/press-releases/sb0302)

*Source: [U.S. Treasury, 4 November 2025](https://home.treasury.gov/news/press-releases/sb0302).*

The consequences extend beyond the affected institution to sanctions enforcement and international security, although the final allocation of proceeds from individual incidents is not always established by public evidence.

## Campaign Analysis

### DMM Bitcoin: 2024

The attackers targeted an employee of Ginco, a wallet-software provider, through a fake recruitment opportunity. Posing as a recruiter on LinkedIn, the attackers sent a malicious Python coding test hosted on GitHub, leading to the employee's compromise. The authorities reported that the attackers used session-cookie information to impersonate the employee, access Ginco's unencrypted communications system and likely manipulate a legitimate transaction request. The resulting loss was approximately $308 million (4,502.9 BTC).

[![Joint FBI, DC3 and Japan NPA announcement concerning DMM Bitcoin](../assets/images/dprk/fbi-dmm-bitcoin-2024.png)](https://www.fbi.gov/news/press-releases/fbi-dc3-and-npa-identification-of-north-korean-cyber-actors-tracked-as-tradertraitor-responsible-for-theft-of-308-million-from-bitcoindmmcom)

*Source: [FBI, DC3 and Japan's National Police Agency, 23 December 2024](https://www.fbi.gov/news/press-releases/fbi-dc3-and-npa-identification-of-north-korean-cyber-actors-tracked-as-tradertraitor-responsible-for-theft-of-308-million-from-bitcoindmmcom). The agencies attribute the incident to TraderTraitor.*

### Bybit: 2025

The compromise of a Safe{Wallet} developer gave attackers access to software infrastructure used in transaction signing. Sygnia's investigation identified altered JavaScript served from Safe's AWS environment. The compromised interface misled authorised signers, allowing an unauthorised change to the Ethereum cold wallet's control and the theft of approximately $1.5 billion.

![Bybit 2025 attack flow with proposed defensive monitoring opportunities](../assets/images/dprk/bybit-2025-attack-flow.png)

*Figure: Bybit 2025 attack flow and proposed detection and prevention opportunities. Developed for this research from [Sygnia's investigation](https://www.sygnia.co/blog/sygnia-investigation-bybit-hack/). Dashed connections indicate proposed defensive measures, not controls independently validated by this research.*

[Editable draw.io diagram](../assets/images/dprk/bybit-2025-attack-flow.drawio) · [Sygnia: investigation timeline, Figure 5](https://www.sygnia.co/blog/sygnia-investigation-bybit-hack/) · [Full Bybit case study](../campaign-analysis/bybit-2025.md)

The FBI's [26 February 2025 announcement](https://www.ic3.gov/PSA/2025/PSA250226) attributes the incident to TraderTraitor and describes the subsequent movement of stolen assets across blockchain addresses. It does not itself establish the complete initial access path. The technical account above draws on the separate forensic investigation.

### Cloud Compromise: 2024–2025

Mandiant investigated two cryptocurrency thefts attributed to UNC4899, involving separate Google Cloud and AWS environments between Q3 2024 and Q1 2025. Fake software-development opportunities led to employee workstation compromise, followed by abuse of cloud credentials and sessions. Both organisations lost several million dollars in cryptocurrency.

[![UNC4899 lifecycle in a Google Cloud environment](../assets/images/dprk/unc4899-google-cloud-lifecycle.png)](https://cloud.google.com/security/report/resources/cloud-threat-horizons-report-h2-2025)

*Source: Google Cloud, [Threat Horizons Report, H2 2025](https://cloud.google.com/security/report/resources/cloud-threat-horizons-report-h2-2025), Figure 3: Google Cloud attack lifecycle.*

[![UNC4899 lifecycle in an AWS environment](../assets/images/dprk/unc4899-aws-lifecycle.png)](https://cloud.google.com/security/report/resources/cloud-threat-horizons-report-h2-2025)

*Source: Google Cloud, [Threat Horizons Report, H2 2025](https://cloud.google.com/security/report/resources/cloud-threat-horizons-report-h2-2025), Figure 4: AWS attack lifecycle.*

MFA and IAM restrictions hindered both intrusions. In one case, administrative privileges allowed changes to MFA requirements; in the other, evidence suggested that session theft enabled access despite restrictions on temporary credentials. The AWS case also involved unauthorised modification of application JavaScript. These findings highlight the need to protect authenticated sessions and monitor administrative changes alongside initial authentication.

### MIDNIGHT NEPTUNE: Cryptocurrency Targeting and Software Supply Chain, 2026

GTIG tracks MIDNIGHT NEPTUNE as a distinct North Korea-linked activity cluster, previously designated UNC1069 and MASAN.

In February 2026, Mandiant reported an intrusion against a cryptocurrency-sector fintech entity involving a hijacked messaging account and a fraudulent video meeting. The victim was persuaded to execute a command through ClickFix social engineering (a fake technical troubleshooting request). Investigators identified seven malware families, including tools that collected credentials, browser sessions and messaging data. The victim reported suspected AI-generated video, but Mandiant could not independently verify its use in this incident.

On 31 March 2026, GTIG identified compromised Axios npm releases, versions 1.14.1 and 0.30.4. A compromised maintainer account was used to publish releases containing the malicious dependency `plain-crypto-js`, which installed the WAVESHAPER.V2 backdoor on Windows, macOS and Linux systems. GTIG attributed the incident to UNC1069 based on malware and infrastructure overlaps.

Axios had over 100 million weekly downloads; the number of downloads is not the number of compromised systems. The incident demonstrates exposure through software dependencies and developer environments, but does not establish that downstream financial transactions were manipulated.

**Sources:** [Mandiant: UNC1069 cryptocurrency targeting](https://cloud.google.com/blog/topics/threat-intelligence/unc1069-targets-cryptocurrency-ai-social-engineering) · [GTIG: Axios compromise](https://cloud.google.com/blog/topics/threat-intelligence/north-korea-threat-actor-targets-axios-npm-package) · [GTIG: Supply-chain mitigation guidance](https://cloud.google.com/blog/topics/threat-intelligence/mitigation-guidance-for-supply-chain-compromise) · [GTIG: Actor naming](https://cloud.google.com/blog/topics/threat-intelligence/updated-cyber-threat-actor-naming-system).

### Recurring Attack Behaviours

The DMM Bitcoin and Bybit incidents illustrate the risks posed by third-party providers with access to financial processes. The cloud cases similarly show how compromised developer environments can expose transaction-critical resources. Monitoring endpoints alone would not provide sufficient visibility across these relationships.

The Axios compromise extends this exposure to software dependencies and build environments. [Supply-chain detection and investigation requirements](../detections/developer-to-transaction-compromise.md) cover these additional data sources.

## Fraudulent IT Employment

North Korean IT workers also gain access to organisations by securing remote employment under false or stolen identities. GTIG has documented expansion into Europe, including blockchain and AI development projects in the United Kingdom, along with facilitators and multiple worker identities. Reports also describe extortion involving stolen proprietary data after termination.

[![Countries impacted by DPRK IT workers](../assets/images/dprk/mandiant-it-worker-geography.png)](https://cloud.google.com/blog/topics/threat-intelligence/dprk-it-workers-expanding-scope-scale)

*Source: GTIG, [DPRK IT Workers Expanding in Scope and Scale](https://cloud.google.com/blog/topics/threat-intelligence/dprk-it-workers-expanding-scope-scale), Figure 1: Countries impacted by DPRK IT workers.*

Unlike the intrusion cases above, fraudulent employment can provide legitimate access through recruitment and outsourcing. This extends the security considerations to identity verification, contractor access and the monitoring of sensitive resources throughout employment. IT-worker activity is treated as a related revenue and insider-risk model, not automatically attributed to the same operators as TraderTraitor.

## MITRE ATT&CK Mappings

Comparing the techniques observed across the campaigns helps establish the monitoring requirements for financial environments. Figures 3 and 4 above provide more extensive source mappings; the following selection focuses on behaviours relevant to the research.

| Technique | Observed behaviour | Telemetry |
|---|---|---|
| [T1566.003: Spearphishing via Service](https://attack.mitre.org/techniques/T1566/003/) / [T1656: Impersonation](https://attack.mitre.org/techniques/T1656/) | Fake recruitment or freelance approaches through social platforms. | Employee reports, communication records where available, endpoint activity. |
| [T1204.002: Malicious File](https://attack.mitre.org/techniques/T1204/002/) / [T1204.003: Malicious Image](https://attack.mitre.org/techniques/T1204/003/) | Execution of malicious code or container images presented as development tasks. | EDR, process creation, shell and container runtime logs. |
| [T1539: Steal Web Session Cookie](https://attack.mitre.org/techniques/T1539/) | Theft of authenticated session information. | Browser and endpoint telemetry. |
| [T1550.004: Web Session Cookie](https://attack.mitre.org/techniques/T1550/004/) | Use of stolen session information to access services. | Identity and session activity logs. |
| [T1552.001: Credentials In Files](https://attack.mitre.org/techniques/T1552/001/) | Access to locally stored cloud credentials and SSH keys. | EDR file access, secret scanning and cloud key-use logs. |
| [T1078.004: Cloud Accounts](https://attack.mitre.org/techniques/T1078/004/) | Abuse of legitimate cloud accounts. | Cloud audit and identity logs. |
| [T1565.001: Stored Data Manipulation](https://attack.mitre.org/techniques/T1565/001/) | Modification of application code to influence transactions. | File integrity, deployment and cloud storage logs. |
| [T1195.001: Compromise Software Dependencies and Development Tools](https://attack.mitre.org/techniques/T1195/001/) | Malicious dependency introduced into Axios releases (MIDNIGHT NEPTUNE). | Package publication, dependency changes, package installation, build and endpoint logs. |
| [T1195.002: Compromise Software Supply Chain](https://attack.mitre.org/techniques/T1195/002/) | Compromise of trusted software delivery affecting downstream users. | Repository, build, deployment and software integrity records. |

These mappings describe reported activity rather than techniques necessarily used by every DPRK-linked cluster. ATT&CK technique IDs are linked to their definitions. The distinction between stealing session information and using it is important because each behaviour presents different opportunities for detection.

## Detection and Threat Hunting

The campaigns examined suggest that monitoring individual systems in isolation may leave gaps in detection. Correlating activity across developer endpoints, cloud environments and financial systems could help identify suspicious behaviour before funds are transferred.

| Hunting opportunity | Activity to investigate |
|---|---|
| Developer compromise | Unexpected interpreter or container activity following external recruitment or collaboration requests, particularly when followed by credential access. Correlate developer endpoint activity with repository access and communications-platform audit logs. |
| Session abuse | Authenticated sessions used from unexpected devices or locations, including session reuse without a corresponding authentication event. |
| Cloud account compromise | Unexpected resource enumeration, MFA or permission changes, unusual cloud CLI use and access to transaction-critical systems. |
| Software dependencies | Investigate unexpected package changes or lifecycle-script execution and correlate with credential access, build activity and subsequent cloud sessions. Search dependency inventories for affected releases. |
| Software integrity | Changes to transaction-related code outside approved deployment processes. Correlate storage audit events with deployment records. |
| Financial transactions | Unusual transfers following suspicious identity or application activity; preserve transaction and wallet evidence for fraud and compliance teams. |
| Insider threats | Inconsistencies in employee identities, access patterns, remote-device activity and source-code access. |

These hunting opportunities inform the [developer compromise and transaction manipulation detection specification](../detections/developer-to-transaction-compromise.md), which is yet to undergo laboratory validation.

## Defensive Measures

The campaigns examined reveal weaknesses in how organisations manage trusted identities, software infrastructure and financial transactions.

| Area | Recommended measures |
|---|---|
| Identity and session security | Require existing MFA verification when registering new authentication devices. Limit session lifetimes, revoke active sessions after suspected compromise and restrict access from unmanaged devices. Prevent unilateral weakening of MFA policy by privileged users. |
| Developer security | Isolate untrusted code execution from environments containing production credentials. Replace long-lived cloud credentials with short-lived alternatives and store secrets in managed systems. |
| Cloud infrastructure | Restrict administrative permissions, segment critical workloads and correlate endpoint activity with cloud audit logs. |
| Dependency security | Review lockfile and registry changes, restrict package lifecycle scripts and isolate build runners from production credentials. Maintain dependency inventories and verify build provenance. |
| Software integrity | Prevent unauthorised direct modification of production application files. Enforce approved deployment processes, independent code reviews and verification of deployed artefacts. Limit CI/CD service account permissions. |
| Transaction security | Independently verify transaction destinations, amounts and contract operations before signing. Require additional approval for changes to wallet control and separate development access from transaction approval. |
| Third-party security | Identify suppliers with access to transaction-critical systems and assess their access controls, deployment processes and incident reporting capabilities. |
| Recruitment | Independently verify identity documents, work history and candidate details. Use video interviews where appropriate and train recruiters to investigate conflicting identity information and potentially manipulated profile images. |
| Insider risk | Investigate discrepancies between declared working locations and device activity. Monitor unauthorised remote administration tools, network-connected KVM devices and unusual source-code access. |

[![Mandiant guidance on vetting job candidates](../assets/images/dprk/mandiant-it-worker-vetting.png)](https://cloud.google.com/blog/topics/threat-intelligence/mitigating-dprk-it-worker-threat)

*Source: Mandiant, [Mitigating the DPRK IT Worker Threat](https://cloud.google.com/blog/topics/threat-intelligence/mitigating-dprk-it-worker-threat), section: Vetting of Job Candidates.*

Effective defence also requires coordination between security operations, fraud prevention and compliance teams, particularly when stolen assets move across financial platforms. Individual employment anomalies do not establish malicious intent; investigations should consider corroborating evidence and comply with privacy and employment requirements.

Sources: [Google Cloud: Threat Horizons H2 2025](https://cloud.google.com/security/report/resources/cloud-threat-horizons-report-h2-2025) · [Mandiant: IT worker mitigation](https://cloud.google.com/blog/topics/threat-intelligence/mitigating-dprk-it-worker-threat) · [Sygnia: Bybit investigation](https://www.sygnia.co/blog/sygnia-investigation-bybit-hack/). The measures include both published guidance and recommendations derived from the research.

## Research Limitations

Different intelligence organisations track North Korean cyber activity using definitions that may only partially overlap. The possible successor relationship with APT38 is an assessment based on limited indicators. Public reporting is incomplete and may not establish every step in an incident, the exact composition of actor groups or the final allocation of stolen assets.

The research identifies DPRK-linked activity as a priority for digital finance, based on documented thefts and the relevance of the targeted infrastructure. This is a research prioritisation, not a measurement of global actor prevalence. See the [relevance-scoring method](../methodology/relevance-scoring.md).

The proposed detection and mitigation measures are informed by published investigations but have not been independently validated within this research.

## References

- [Mandiant: UNC1069 Cryptocurrency Targeting](https://cloud.google.com/blog/topics/threat-intelligence/unc1069-targets-cryptocurrency-ai-social-engineering)
- [GTIG: Axios Supply-Chain Compromise](https://cloud.google.com/blog/topics/threat-intelligence/north-korea-threat-actor-targets-axios-npm-package)
- [GTIG: Mitigation Guidance for Supply Chain Compromise](https://cloud.google.com/blog/topics/threat-intelligence/mitigation-guidance-for-supply-chain-compromise)
- [MITRE ATT&CK: APT38 (G0082)](https://attack.mitre.org/groups/G0082/)
- [Mandiant: Assessed Cyber Structure and Alignments of North Korea in 2023](https://cloud.google.com/blog/topics/threat-intelligence/north-korea-cyber-structure-alignment-2023)
- [GTIG: Cybercrime as a Multifaceted National Security Threat](https://cloud.google.com/blog/topics/threat-intelligence/cybercrime-multifaceted-national-security-threat)
- [GTIG: Updated Cyber Threat Actor Naming System](https://cloud.google.com/blog/topics/threat-intelligence/updated-cyber-threat-actor-naming-system)
- [FBI, DC3 and Japan NPA: DMM Bitcoin Theft, 2024](https://www.fbi.gov/news/press-releases/fbi-dc3-and-npa-identification-of-north-korean-cyber-actors-tracked-as-tradertraitor-responsible-for-theft-of-308-million-from-bitcoindmmcom)
- [FBI: Bybit Theft, 2025](https://www.ic3.gov/PSA/2025/PSA250226)
- [Sygnia: Investigation into the Bybit Hack](https://www.sygnia.co/blog/sygnia-investigation-bybit-hack/)
- [Google Cloud: Threat Horizons Report, H2 2025](https://cloud.google.com/security/report/resources/cloud-threat-horizons-report-h2-2025)
- [GTIG: DPRK IT Workers Expanding in Scope and Scale](https://cloud.google.com/blog/topics/threat-intelligence/dprk-it-workers-expanding-scope-scale)
- [Mandiant: Mitigating the DPRK IT Worker Threat](https://cloud.google.com/blog/topics/threat-intelligence/mitigating-dprk-it-worker-threat)
- [U.S. Treasury: DPRK Cybercrime Proceeds and IT Worker Funds](https://home.treasury.gov/news/press-releases/sb0302)
- [CISA, FBI and U.S. Treasury: TraderTraitor Targets Blockchain Companies](https://www.cisa.gov/sites/default/files/publications/AA22-108A-TraderTraitor-North_Korea_APT_Targets_Blockchain_Companies.pdf)
