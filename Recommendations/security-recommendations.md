# Security Recommendations

Recommendations are prioritized based on the scenario's stated risks. These are proposed actions; the scenario does not establish that they have been implemented.

| Priority | Recommendation | Risk addressed |
|---|---|---|
| Critical | Restrict access to sensitive data using role-based access control and least privilege; review access regularly. | Excessive employee access to PII/SPII and cardholder data |
| Critical | Encrypt payment-card data and review payment data handling against applicable PCI DSS requirements. | Exposure of unencrypted card data |
| Critical | Establish and test backups for critical data; develop and test a disaster recovery/business continuity plan. | Data loss and prolonged business interruption |
| High | Implement an IDS and define alert review/escalation procedures. | Lack of network threat detection |
| High | Strengthen password requirements and deploy centralized password management. | Weak passwords and inconsistent password practices |
| High | Implement separation of duties for sensitive operations. | Insider risk and compromised-account abuse |
| High | Create an asset inventory and classify data; determine business impact for critical assets. | Unknown assets and unclear risk prioritization |
| Medium | Schedule legacy-system monitoring and maintenance; document intervention procedures. | Unmanaged vulnerabilities in end-of-life systems |
| Medium | Periodically review privacy practices and test the EU breach-notification process. | Compliance process gaps |

## Suggested follow-up
Assign an owner and target date to each remediation, track evidence of completion, and reassess residual risk after controls are implemented.
