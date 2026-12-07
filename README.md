# Digital Financial Services Threat Landscape

Independent, ongoing threat intelligence research into banks, payment systems, fintech and cryptocurrency services.

## Problem

Financial services rely on trusted identities, cloud infrastructure, software suppliers and payment processes. Compromising these relationships can provide access to funds, customer data or critical operations.

How can financial security teams use external threat intelligence to identify, detect and respond to such activity?

## Approach

Review reported campaigns and assess their relevance to the financial sector. Map recurring behaviors to MITRE ATT&CK, then turn those findings into telemetry needs and detection rules. Clearly separate observed evidence, source assessments, and your own analysis.

## Research outputs

| Output | Evidence |
|---|---|
| Six actor and historical comparison profiles | [Actor profiles](actor-profiles/) |
| Nine campaign and incident analyses | [Case studies](campaign-analysis/) |
| Financial-sector risk assessment | [Executive assessment](analysis/executive-assessment.md) |
| Twelve vendor-neutral detection specifications | [Detection catalogue](detections/README.md) |
| Security monitoring requirements | [Telemetry catalogue](analysis/financial-soc-telemetry-catalogue.md) |
| Threat intelligence platform design | [MISP model](platform-design/misp-financial-threat-model.md) |

## Status

Research and initial detection design are documented and maintained through a weekly threat watch. Detection effectiveness has not yet been validated in a laboratory or production SIEM.

Next: [Windows identity correlation lab](lab-plans/windows-identity-correlation/README.md).

## Further reading

[Research overview](RESEARCH-OVERVIEW.md) · [Methodology](methodology/analytic-framework.md) · [Source register](data/source-log.csv) · [Project status](PROJECT-STATUS.md) · [Research updates](updates/README.md)
