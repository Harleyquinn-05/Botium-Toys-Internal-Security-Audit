# Compliance Checklist

These are scenario-based checklist assessments, not formal compliance determinations.

## PCI DSS

| Best practice | Yes/No | Rationale |
|---|---|---|
| Only authorized users have access to customers’ credit card information | No | All employees may access internally stored data, including cardholder data. |
| Credit card information is stored, accepted, processed, and transmitted internally in a secure environment | No | Card data is processed and stored locally without encryption. |
| Implement data encryption procedures for credit card transaction touchpoints and data | No | Encryption is not currently used. |
| Adopt secure password management policies | No | Password policy requirements are weak and no centralized password manager exists. |

## GDPR

| Best practice | Yes/No | Rationale |
|---|---|---|
| E.U. customers’ data is kept private/secured | No | Broad employee access and lack of encryption undermine confidentiality. |
| Plan to notify E.U. customers within 72 hours if their data is compromised | Yes | A 72-hour notification plan is reported. |
| Ensure data is properly classified and inventoried | No | Asset management and classification are described as inadequate. |
| Enforce privacy policies, procedures, and processes to document and maintain data | Yes | Policies, procedures, and processes are reported as developed and enforced. |

## SOC 1 / SOC 2 practices

| Best practice | Yes/No | Rationale |
|---|---|---|
| User access policies are established | No | Least privilege/access controls are not implemented, and all employees may access internal data. |
| Sensitive data (PII/SPII) is confidential/private | No | Sensitive data may be accessible to all employees. |
| Data integrity ensures data is consistent, complete, accurate, and validated | Yes | IT reports integrated controls to ensure data integrity. |
| Data is available to individuals authorized to access it | Yes | IT reports controls supporting data availability. |

## Note
The source activity uses SOC type 1/type 2 best-practice checklist language. This portfolio checklist does not claim Botium Toys has a SOC report or certification.
