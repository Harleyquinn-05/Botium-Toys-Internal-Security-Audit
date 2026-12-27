# Botium Toys – Internal Security Audit

## Project overview
Botium Toys is a small U.S. business that develops and sells toys. The business has a single physical location, which serves as their main office, a storefront, and warehouse for their products. However, Botium Toy’s online presence has grown, attracting customers in the U.S. and abroad. As a result, their information technology (IT) department is under increasing pressure to support their online market worldwide. 

The manager of the IT department has decided that an internal IT audit needs to be conducted. She's worried about maintaining compliance and business operations as the company grows without a clear plan. She believes an internal audit can help better secure the company’s infrastructure and help them identify and mitigate potential risks, threats, or vulnerabilities to critical assets. The manager is also interested in ensuring that they comply with regulations related to internally processing and accepting online payments and conducting business in the European Union (E.U.).   

The IT manager starts by implementing the National Institute of Standards and Technology Cybersecurity Framework (NIST CSF), establishing an audit scope and goals, listing assets currently managed by the IT department, and completing a risk assessment. The goal of the audit is to provide an overview of the risks and/or fines that the company might experience due to the current state of their security posture.

## Objectives
- Review the audit scope, assets, and risk assessment.
- Assess whether specified controls are currently in place.
- Identify gaps relating to PCI DSS, GDPR, and SOC 1/SOC 2 best practices.
- Recommend practical actions to improve security and reduce risk.

## Scope
The scenario's scope covers the entire security program, including IT assets, internal processes, procedures, and implementation of controls and compliance best practices.

## Method
The checklist decisions are based on the scenario's Scope, Goals, and Risk Assessment Report. This is a classroom simulation—not a real audit, certification, or attestation.

## Key findings
- Risk score in the scenario: **8/10 (fairly high)**.
- Least privilege and separation of duties are not implemented.
- Credit card data is not encrypted.
- No IDS, critical-data backups, or disaster recovery plan are reported.
- Password requirements are weak and there is no centralized password manager.
- Physical locks, CCTV, fire detection/prevention, firewall, antivirus, data integrity, availability controls, and an EU breach-notification plan are reported as present.

## Project contents
- `Audit-Scope/audit-scope.md` — scope and objectives
- `Risk-Assessment/risk-assessment.md` — scenario risks and assets
- `Controls-Assessment/controls-checklist.md` — control decisions
- `Compliance-Assessment/compliance-checklist.md` — compliance practice decisions
- `Recommendations/security-recommendations.md` — remediation recommendations
- `Final-Audit-Report/internal-audit-report.md` — concise summary report

## Disclaimer
Botium Toys is fictional. Findings reflect the supplied scenario and are not evidence of an actual company's security posture. The compliance checklist is an educational assessment, not legal advice or a formal compliance determination.
