# Bybit: Transaction Compromise and Asset Recovery

On 21 February 2025, approximately $1.5 billion in virtual assets was stolen from Bybit. The FBI attributed the theft to North Korean activity tracked as TraderTraitor.

## Transaction Compromise

Sygnia identified modified JavaScript served to Bybit's authorised signers from Safe's cloud infrastructure. Its analysis also cites Mandiant's preliminary findings concerning the compromise of a Safe developer. The compromised interface misrepresented the transaction being approved.

The technical findings and attack flow are documented in the [DPRK Financial-Theft Activity profile](../actor-profiles/dprk-financial-theft.md#bybit-2025).

## Post-Theft Activity

The FBI reported that the attackers converted some stolen assets to other virtual currencies and moved funds across multiple blockchains and thousands of addresses. Its advisory requested cooperation from virtual-asset service providers to disrupt laundering activity.

## Incident Response

| Investigation area | Relevant evidence |
|---|---|
| Initial compromise | Developer endpoint, identity and cloud audit logs. |
| Transaction manipulation | Application integrity, wallet configuration and signing records. |
| Asset movement | Blockchain transactions and associated wallet addresses. |
| Financial crime | Counterparty records, sanctions screening and anti-money-laundering (AML) intelligence. |

Containment does not prevent subsequent movement of stolen assets. Incident response should coordinate cybersecurity, fraud, compliance and external virtual-asset service providers. Establish communication channels with exchanges, bridges and blockchain analytics providers before an incident. Assess liquidity, customer notification and regulatory reporting requirements following theft.

**Related detection specification:** [Developer or Supply-Chain Compromise Leading to Transaction Manipulation](../detections/developer-to-transaction-compromise.md).

## References

- [Sygnia: Investigation into the Bybit Hack](https://www.sygnia.co/blog/sygnia-investigation-bybit-hack/)
- [FBI: North Korea Responsible for $1.5 Billion Bybit Hack](https://www.ic3.gov/PSA/2025/PSA250226)
- [US Treasury: DPRK Cybercrime and Money Laundering](https://home.treasury.gov/news/press-releases/sb0302)
