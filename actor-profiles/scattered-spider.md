# Scattered Spider (UNC3944)

Scattered Spider is a financially motivated cybercriminal group active since at least 2022. Its activities have evolved from SIM swapping and account theft to ransomware and data extortion, with documented targeting of financial institutions in late 2023.

The group relies heavily on social engineering to compromise trusted identities. By exploiting weaknesses in account recovery and authentication processes, it can gain access to cloud services and sensitive organisational data.

Intelligence organisations track overlapping activity under names including UNC3944 (Mandiant), Octo Tempest (Microsoft) and Scattered Spider (CrowdStrike).

[![MITRE ATT&CK profile for Scattered Spider](../assets/images/scattered-spider/mitre-scattered-spider.png)](https://attack.mitre.org/groups/G1015/)

*Source: MITRE ATT&CK®: Scattered Spider (G1015), version 3.0. Copyright: The MITRE Corporation. [Terms of use](https://attack.mitre.org/resources/terms-of-use/).*

## Targeting and Financial Motivation

Scattered Spider's early operations focused on telecommunications providers, supporting SIM swapping and account theft. Its shift towards ransomware and data extortion expanded its targeting to other industries, including financial services in late 2023.

Mandiant observed a preference for large organisations with extensive help-desk operations and outsourced IT services. These environments offer opportunities to exploit identity recovery processes, while access to sensitive customer data provides leverage for extortion. Mandiant also suggests that targeting prominent organisations may help the group gain recognition within cybercriminal communities.

[![UNC3944 global targeting map](../assets/images/scattered-spider/mandiant-unc3944-targeting.png)](https://cloud.google.com/blog/topics/threat-intelligence/unc3944-proactive-hardening-recommendations)

*Source: [Mandiant: Defending Against UNC3944](https://cloud.google.com/blog/topics/threat-intelligence/unc3944-proactive-hardening-recommendations), 6 May 2025, UNC3944 global targeting map. The illustration reflects the publisher's observed targeting, not a measure of all global activity.*

U.S. Department of Justice announcements in [September 2025](https://www.justice.gov/opa/pr/united-kingdom-national-charged-connection-multiple-cyber-attacks-including-critical) and [July 2026](https://www.justice.gov/opa/pr/alleged-member-criminal-cyber-hacking-group-scattered-spider-arrested-finland-and-extradited) describe criminal proceedings involving alleged Scattered Spider participants. The 2025 complaint describes at least 120 intrusions and at least $115 million in ransom payments. These figures represent allegations in the complaint, not an independent estimate of the group's activity or a finding of guilt. Threats against employees may also require coordination with legal, physical security and law-enforcement teams.

## Identity Recovery and Help-Desk Compromise

Mandiant's investigations reveal how Scattered Spider exploits legitimate account recovery processes to bypass authentication controls.

The group collects personal information about employees, including dates of birth and managers' names, which may be sufficient to pass knowledge-based identity checks. By impersonating employees, attackers persuade help-desk personnel to reset passwords or authentication methods associated with privileged accounts.

The weakness in this approach to identity verification is that knowledge of an employee's personal information does not establish their identity.

In financial institutions, where a single identity may provide access to multiple business applications, compromising the account recovery process can undermine otherwise effective authentication controls.

[![UNC3944 attack lifecycle](../assets/images/scattered-spider/mandiant-unc3944-lifecycle.png)](https://cloud.google.com/blog/topics/threat-intelligence/unc3944-targets-saas-applications)

*Source: [Mandiant: UNC3944 Targets SaaS Applications](https://cloud.google.com/blog/topics/threat-intelligence/unc3944-targets-saas-applications), 13 June 2024, Figure 1: UNC3944 attack lifecycle.*

After initial access, Mandiant observed UNC3944 searching internal SharePoint documentation for VPN, virtual desktop and remote-access procedures.

## Cloud and SaaS Compromise

Mandiant observed UNC3944 abusing Okta permissions to expand access from compromised accounts into connected applications, including Salesforce, CyberArk and AWS.

Figure 2 shows an Okta SSO event from 2023 in which access to CrowdStrike Falcon was recorded as successful (`outcome.result: SUCCESS`), despite being associated with unauthorised activity.

[![Okta SSO log excerpt, part 1](../assets/images/scattered-spider/mandiant-okta-sso-log-part-1.png)](https://cloud.google.com/blog/topics/threat-intelligence/unc3944-targets-saas-applications)

[![Okta SSO log excerpt, part 2](../assets/images/scattered-spider/mandiant-okta-sso-log-part-2.png)](https://cloud.google.com/blog/topics/threat-intelligence/unc3944-targets-saas-applications)

*Source: Mandiant, 13 June 2024, Figure 2: Okta SSO log excerpt from an event in 2023 (two captures of the same excerpt).*

The group also used legitimate data synchronisation tools, such as Airbyte and Fivetran, to transfer sensitive information to external cloud storage. Airbyte logs recovered from a victim environment (Figure 4) show Salesforce account data being uploaded to an S3 bucket, with 3,635,000 records read, amounting to 18 GB.

[![Airbyte logs associated with data theft](../assets/images/scattered-spider/mandiant-airbyte-logs.png)](https://cloud.google.com/blog/topics/threat-intelligence/unc3944-targets-saas-applications)

*Source: Mandiant, 13 June 2024, Figure 4: Excerpt of Airbyte logs associated with data theft activity. The reported volume is data read by the replication job; it does not establish that all 18 GB reached the destination. Figures 2 and 4 are not assumed to belong to the same intrusion.*

These transfers can occur outside the organisation's network, creating a need for visibility into SaaS integrations, application permissions, data exports and their destinations. A successful sign-in or synchronisation job alone does not establish that an action was authorised.

## Virtualisation and Recovery Risks

Mandiant observed UNC3944 exploiting administrative access to VMware vSphere and Azure to create virtual machines from which further malicious activity was conducted.

Operating from within the compromised environment reduced the effectiveness of IP reputation-based detection, as subsequent cloud activity originated from organisational infrastructure. Mandiant also observed attackers resetting local administrator passwords through the virtualisation management layer.

Earlier investigations also documented the deployment of ALPHV ransomware against ESXi hypervisors, resulting in disruption and the destruction of forensic evidence. Mandiant subsequently reported renewed hypervisor-level ransomware activity in its July 2025 research.

These findings highlight the importance of monitoring virtual machine creation, unexpected configuration changes and administrative activity at the virtualisation management layer, rather than relying solely on endpoint monitoring.

Sources: [Mandiant: UNC3944 Targets SaaS Applications](https://cloud.google.com/blog/topics/threat-intelligence/unc3944-targets-saas-applications) · [Mandiant: From Help Desk to Hypervisor](https://cloud.google.com/blog/topics/threat-intelligence/defending-vsphere-from-unc3944)

## MITRE ATT&CK Mappings

The following techniques are particularly relevant to the identity, SaaS and virtualisation compromises examined in this research.

| Technique | Observed behaviour | Telemetry |
|---|---|---|
| [T1656: Impersonation](https://attack.mitre.org/techniques/T1656/) | Impersonating employees or IT support personnel. | Help-desk call recordings and support tickets. |
| [T1556.006: Multi-Factor Authentication](https://attack.mitre.org/techniques/T1556/006/) | Registration of unauthorised authentication devices. | MFA enrolment, removal and reset events. |
| [T1078.004: Cloud Accounts](https://attack.mitre.org/techniques/T1078/004/) | Accessing cloud applications through compromised identities. | SSO, identity and cloud audit logs. |
| [T1098: Account Manipulation](https://attack.mitre.org/techniques/T1098/) | Expanding access through application and permission assignments. | Identity administration and role assignment logs. |
| [T1213.002: SharePoint](https://attack.mitre.org/techniques/T1213/002/) | Searching internal documentation for remote access and authentication procedures. | SharePoint search and file access logs. |
| [T1567.002: Exfiltration to Cloud Storage](https://attack.mitre.org/techniques/T1567/002/) | Transferring organisational data to external cloud storage. | SaaS integration logs, synchronisation records and storage audit logs. |
| [T1578.002: Create Cloud Instance](https://attack.mitre.org/techniques/T1578/002/) | Creating virtual machines within compromised cloud environments. | Cloud resource creation and administrative audit logs. |
| [T1490: Inhibit System Recovery](https://attack.mitre.org/techniques/T1490/) | Disabling services that support system recovery. | Backup, recovery service and endpoint logs. |

[Full MITRE ATT&CK profile: Scattered Spider (G1015)](https://attack.mitre.org/groups/G1015/)

## Detection and Threat Hunting

The use of valid accounts and legitimate administrative tools makes UNC3944 activity difficult to distinguish from normal operations. Correlating identity changes with subsequent application access and data movement could help identify a developing compromise.

| Hunting opportunity | Activity to investigate |
|---|---|
| Account recovery | Password resets (`user.account.reset_password`) followed by MFA registration (`user.mfa.factor.activate`), particularly for privileged accounts. Cross-reference these events with verified support tickets. |
| Application access | Successful SSO events (`user.authentication.sso`) following account recovery. Compare source IP addresses, devices and application access against previous user activity. |
| Permission changes | Multiple application assignments (`application.user_membership.add`) involving the same identity within a short period, without an approved access request. |
| Internal reconnaissance | Unusual access to SharePoint documentation concerning VPN configuration, MFA registration, privileged access and internal infrastructure. |
| SaaS data exfiltration | Newly configured synchronisation jobs, bulk Salesforce data exports and transfers to unapproved cloud storage destinations. Examine job status, record counts and data volumes, as illustrated in Figure 4. |
| Virtualisation abuse | Unexpected virtual machine creation, ISO attachments and administrative changes outside approved maintenance activities. Correlate vCenter events with ESXi host logs. |
| Federated identity abuse | Access to AD FS signing certificates followed by application sign-ins that cannot be reconciled with federation logs. |

These activities should be assessed together with the user's role, historical behaviour and authorised changes to reduce false positives.

The findings inform the [identity reset and SaaS exfiltration detection specification](../detections/identity-reset-to-saas-exfiltration.md).

Supporting resources: [Okta System Log documentation](https://developer.okta.com/docs/reference/system-log-query/) · [Mandiant: UNC3944 hardening recommendations](https://cloud.google.com/blog/topics/threat-intelligence/unc3944-proactive-hardening-recommendations)

## Defensive Measures

The following measures address weaknesses in identity recovery, application access and infrastructure management observed across UNC3944 campaigns.

| Area | Recommended measures |
|---|---|
| Identity recovery | Verify sensitive reset requests through independent callbacks to registered numbers or in-person verification. Require additional approval for privileged account recovery. Avoid relying on personal information as proof of identity. |
| Authentication | Require FIDO2 security keys for privileged accounts. Limit MFA registration to approved devices and locations. |
| Privileged access | Use time-limited administrative privileges and dedicated accounts for critical management systems. |
| SaaS applications | Restrict application assignments and OAuth permissions. Require approval for external data integrations and transfers to new storage destinations. |
| Internal documentation | Limit access to sensitive infrastructure and authentication procedures. Remove credentials stored in shared documents. |
| Virtualisation | Separate hypervisor administration from enterprise SSO. Restrict management interfaces to dedicated administrative networks. |
| Endpoint security | Restrict access to EDR management consoles and require additional authentication for sensitive remote-response operations. |
| Backup and recovery | Use independent administrative credentials and isolated, immutable backups. Regularly test recovery capabilities. |
| Incident response | Revoke active sessions, tokens and access keys alongside password resets. Review newly registered authentication methods and devices. |
| Outsourced IT support | Extend identity verification requirements, incident reporting procedures and security testing to external help-desk providers. |

Supporting guidance: [Mandiant: Defending Against UNC3944](https://cloud.google.com/blog/topics/threat-intelligence/unc3944-proactive-hardening-recommendations) · [Mandiant: From Help Desk to Hypervisor](https://cloud.google.com/blog/topics/threat-intelligence/defending-vsphere-from-unc3944). The measures combine published guidance with recommendations derived from the research.

## Research Limitations

The extent of Scattered Spider's activity cannot be fully established through public reporting, and overlapping actor names make it difficult to determine the group's exact composition.

The use of legitimate administrative tools and valid accounts also means that individual behaviours are not sufficient to attribute an incident to Scattered Spider. Detection requires correlation with surrounding activity and organisational context.

## References

- [MITRE ATT&CK: Scattered Spider (G1015)](https://attack.mitre.org/groups/G1015/)
- [Mandiant: UNC3944 Targets SaaS Applications](https://cloud.google.com/blog/topics/threat-intelligence/unc3944-targets-saas-applications)
- [Mandiant: Defending Against UNC3944](https://cloud.google.com/blog/topics/threat-intelligence/unc3944-proactive-hardening-recommendations)
- [Mandiant: From Help Desk to Hypervisor](https://cloud.google.com/blog/topics/threat-intelligence/defending-vsphere-from-unc3944)
- [FBI and CISA: Scattered Spider Cybersecurity Advisory (AA23-320A)](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-320a)
- [Okta: System Log Documentation](https://developer.okta.com/docs/reference/system-log-query/)
- [U.S. Department of Justice: UK national charged, September 2025](https://www.justice.gov/opa/pr/united-kingdom-national-charged-connection-multiple-cyber-attacks-including-critical)
- [U.S. Department of Justice: Alleged member extradited, July 2026](https://www.justice.gov/opa/pr/alleged-member-criminal-cyber-hacking-group-scattered-spider-arrested-finland-and-extradited)
