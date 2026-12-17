# Digital Financial Services Threat Landscape

This independent threat intelligence research looks at cyber threats targeting banks, payment processors, fintech platforms, and cryptocurrency services. It focuses on how attackers take advantage of trusted identities, infrastructure, suppliers, and financial processes.

The research examines threat actors and reported campaigns. It maps recurring attack behaviours to MITRE ATT&CK to help security teams know what telemetry they need to detect and investigate similar activity.

The main research covers 2023 to 2026, focusing on Europe and including historical comparisons when relevant.

[![FBI announcement on Bybit theft](assets/images/fbi-bybit-2025.png)](https://www.ic3.gov/PSA/2025/PSA250226)

*Source: [FBI Public Service Announcement, 26 February 2025](https://www.ic3.gov/PSA/2025/PSA250226)*.

## Research Findings

The campaigns examined reveal how attackers exploit trusted identities, software dependencies and legitimate financial processes, as seen in the $1.5 billion Bybit theft in 2025. These findings offer insight into the visibility security teams need to detect such activity and help prevent similar incidents.

[Full financial-sector assessment](analysis/executive-assessment.md)

## Threat Actors

The research focuses on actors and campaigns selected for their relevance to financial services, including historical activity that helps explain current threats.

| Actor or activity | Research focus |
|---|---|
| [DPRK financial-theft activity](actor-profiles/dprk-financial-theft.md) | Financial theft through trusted identities, software suppliers and transaction systems. Includes APT38 and TraderTraitor. |
| [Scattered Spider](actor-profiles/scattered-spider.md) | Exploitation of identity recovery and help-desk processes. |
| [CL0P](actor-profiles/clop.md) | Exploitation of enterprise applications for large-scale data theft and extortion. |
| [APT41](actor-profiles/apt41.md) | The overlap between espionage and financially motivated attacks. |
| [Cobalt Group](actor-profiles/cobalt-group.md) | Employee compromise leading to manipulation of banking and payment systems. |
| [Silence](actor-profiles/silence.md) | Observation and imitation of legitimate banking procedures. |

[Actor selection and relevance-scoring methodology](methodology/relevance-scoring.md)

## Campaign Analysis

The following incidents illustrate how different attack methods can expose financial institutions and the services they depend on.

| Campaign or incident | Year | Research focus |
|---|---|---|
| [MOVEit](actor-profiles/clop.md#moveit-transfer-campaign-2023) | 2023 | Mass data theft through shared enterprise software. |
| [DMM Bitcoin](actor-profiles/dprk-financial-theft.md#dmm-bitcoin-2024) | 2024 | Compromise of a trusted wallet-software provider. |
| [Bybit](campaign-analysis/bybit-2025.md) | 2025 | Manipulation of transaction authorisation. |
| [Coinbase](campaign-analysis/coinbase-2025-support-insider-extortion.md) | 2025 | Abuse of customer-support access to facilitate fraud. |
| [Oracle E-Business Suite](actor-profiles/clop.md#oracle-e-business-suite-campaign-2025) | 2025 | Exploitation of enterprise applications for data theft and extortion. |
| [UNC1069 and Axios](actor-profiles/dprk-financial-theft.md#midnight-neptune-cryptocurrency-targeting-and-software-supply-chain-2026) | 2026 | Developer targeting and open-source supply-chain compromise. |
| [Kali365](campaign-analysis/kali365-microsoft-365-token-phishing-2026.md) | 2026 | Theft of Microsoft 365 access tokens without stealing passwords. |

[All campaign analyses](campaign-analysis/) · [Financial threat timeline](analysis/campaign-timeline-2023-2026.md)

## Detection Opportunities

The attack behaviours identified in this research inform twelve detection specifications. Each describes the activity to monitor, the logs needed to identify it and how security teams could investigate it.

| Activity | Telemetry |
|---|---|
| Account recovery followed by suspicious cloud access | Password resets, MFA changes and SaaS audit logs |
| Microsoft 365 token abuse | Authentication, token issuance and application access logs |
| Developer compromise | Endpoint, repository and CI/CD activity |
| Unusual customer-data access | Support-agent activity and data access logs |
| Payment-detail manipulation | Identity, communication and transaction records |
| Application exploitation | Web server, application and endpoint logs |

[Detection catalogue](detections/README.md) · [MITRE ATT&CK mappings](attack-mapping/common-techniques.md) · [Telemetry catalogue](analysis/financial-soc-telemetry-catalogue.md)

The detection specifications are independent of any particular SIEM platform and are yet to undergo laboratory validation.

## Research Methodology

The research draws on publicly available intelligence from government agencies, security research organisations and incident reports.

Threat actors are selected based on their recent activity, relevance to financial services and documented impact. Reported evidence is distinguished from source assessments and conclusions drawn within this research, particularly where actor attribution remains uncertain.

MITRE ATT&CK provides a common framework for comparing attack behaviours across campaigns.

[Analytical framework](methodology/analytic-framework.md) · [Relevance scoring](methodology/relevance-scoring.md) · [Actor attribution](methodology/actor-alias-management.md) · [Source register](data/source-log.csv)

## Research Status

The research is ongoing, with newly reported threats monitored weekly. The next phase involves validating the detection specifications in a controlled laboratory environment.

[Research updates](updates/README.md) · [Detection validation roadmap](lab-plans/detection-validation-roadmap.md)

## Use of AI

AI supports this research by identifying related incidents, assisting with event correlation, monitoring newly reported threats and refining documentation. Its outputs are subject to my evaluation, and I remain responsible for the conclusions drawn.
