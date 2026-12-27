# Internal Security Audit Report — Botium Toys

## Executive summary
This simulated audit reviews the security posture of Botium Toys, a fictional toy retailer, using the course-provided scope, goals, and risk assessment report. The scenario assigns a risk score of **8/10 (fairly high)**. Main concerns include excessive access to sensitive data, lack of encryption for payment card information, no IDS, no critical-data backups, no disaster recovery plan, and weak password practices.

## Scope
The entire security program: IT assets, internal processes, procedures, security controls, and compliance best practices.

## Summary of control assessment
**Reported as present:** password policy (weak), firewall, antivirus, legacy system monitoring/maintenance (process needs clarification), physical locks, CCTV, fire detection/prevention.

**Reported as absent:** least privilege, disaster recovery plan, separation of duties, IDS, critical-data backups, encryption, centralized password management.

## Compliance checklist summary
- **PCI DSS:** all four listed practices assessed No based on broad data access, lack of encryption, and weak password management.
- **GDPR:** customer data security and asset/data classification assessed No; 72-hour notification plan and privacy documentation processes assessed Yes.
- **SOC 1/SOC 2 practices:** user access policies and sensitive-data confidentiality assessed No; data integrity and availability assessed Yes based on the report.

## Priority recommendations
1. Restrict sensitive-data access and implement least privilege.
2. Encrypt payment-card information and review payment-data handling.
3. Establish critical-data backups and a tested disaster recovery plan.
4. Deploy IDS and alert handling procedures.
5. Strengthen password requirements and implement centralized password management.
6. Implement separation of duties.
7. Inventory/classify assets and formalize legacy-system maintenance.

## Limitations
This is a simulated, document-based audit. No interviews, technical testing, evidence sampling, or independent verification were performed. It is not legal advice, a certification, or a formal PCI DSS/GDPR/SOC assessment.

## Source basis
Course-provided Botium Toys Scope, Goals, and Risk Assessment Report; Control Categories; and Controls and Compliance Checklist.
