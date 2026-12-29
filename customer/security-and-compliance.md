# Security & Compliance

Thin Line RMS is built for Texas law enforcement, municipal courts, and public-safety agencies that handle Criminal Justice Information (CJI) and state statutory reporting. This page summarizes how Thin Line Software supports CJIS Security Policy alignment, platform security, and Texas reporting requirements.

For detailed policy-area breakdowns, open **Help → CJIS Compliance** or **Help → NIBRS Information** inside Thin Line RMS (see [Help menu and Document Vault](support/help-menu-and-document-vault.md)).

## CJIS alignment and shared responsibility

- **Azure Government hosting:** Hosted Thin Line RMS runs on **Azure Government**.
- **CJIS Security Addendum:** Thin Line Software LLC executes the **CJIS Security Addendum**, maintains per-person certification artifacts for personnel who may access unencrypted CJI while supporting the hosted service, and provides vendor documentation (architecture descriptions and audit evidence) for agency agreements and audits.
- **Shared responsibility:** Criminal Justice Agencies (CJAs) and Noncriminal Justice Agencies (NCJAs) remain ultimately responsible for CJIS Security Policy compliance—including agency workstations, local networks, physical facilities, TLETS hardware and host agreements, and printed or portable media.
- **Ongoing policy readiness:** Thin Line works collaboratively with agencies on **CJIS Security Policy v5.9.5** and **v6.0 (April 2027)** readiness. Full 5.9.5 and 6.0 policy-area breakdowns are available in-app under **Help → CJIS Compliance**.

## Hosting, encryption, and incident response

- **Encryption:** Production databases and storage use encryption at rest, and browser connections use enforced HTTPS.
- **Incident response:** Thin Line operates incident response procedures for Thin Line RMS and Thin Line-managed Azure Government resources—covering triage, containment, evidence preservation, customer notification, and post-incident review—and coordinates with the agency's Local Agency Security Officer (LASO) whenever tenant CJI may be affected.

## Authentication and session security

- **User sign-in:** Users sign in through Thin Line's identity provider or an approved agency identity provider/federation with MFA or passkeys, password controls, unsuccessful-logon lockout and throttling, and session timeout / re-authentication controls.
- **Privileged support access:** Administrative and support access by Thin Line staff is restricted to authorized personnel, protected by MFA, and logged.

## Role-based access and audit trail

- **Least-privilege access and activity logs:** Thin Line RMS enforces application role-based access control (RBAC) and auditable application activity logging. See [Users, roles, and claims](admin/users-roles-claims.md) and [Audit History and Security Log](admin/audit-security-jobs.md).
- **Security monitoring:** Thin Line monitors and reviews security-relevant cloud and SIEM signals for production CJI tenants. Agency workstation logs, local directory logs, and NCIC/III wire transaction logs remain agency-managed artifacts.

## TLETS controls

Thin Line Software does not hold an ORI and does not operate as a TLETS host. For in-app TLETS device and operator setup, see [TLETS](tlets/README.md).

## Statutory and state reporting

- **NIBRS / IBRS:** Thin Line RMS (**Thin Line Software LLC**) supports **NIBRS Technical Specification Version 2023.0** (originally approved **October 2019**), including Texas state-specific **Segment 8 (Drug Seizures and Family Violence)** and **Segment 9 (Sexual Assault Information)**. These details are also listed in-app under **Help → NIBRS Information**. See [IBRS](import-export/ibrs.md).
- **Texas Racial Profiling:** See [Racial Profiling](import-export/racial-profiling.md).
- **Court statutory reporting:** See [DPS Conviction Report](import-export/dps-conviction-report.md), [OCA Report](import-export/oca-report.md), [State Quarterly Report](import-export/state-quarterly-report.md), and [Seat Belt Fine Report](import-export/seat-belt-fine-report.md).

## Security contact and Texas DPS references

For audit packets, vendor documentation, or security and compliance questions, contact Thin Line Software at [info@thinlinesoftware.com](mailto:info@thinlinesoftware.com).

**Official Texas DPS CJIS resources:**

- [TX DPS Security Office Homepage](https://www.dps.texas.gov/section/crime-records/welcome-tx-cjis-security-office)
- [TX DPS Incident Response Form (DOCX)](https://www.dps.texas.gov/sites/default/files/documents/securityreview/documents/incidentResponseForm.docx)
- [CJIS Security Policy (v5.9.5 PDF)](https://www.dps.texas.gov/sites/default/files/documents/securityreview/documents/cjisSecurityPolicy_v5-9-5.pdf)
- [CJIS Security Addendum — Texas (PDF)](https://www.dps.texas.gov/IOD/doingBusiness/vendorForms/cjisSecAddendumCerts.pdf)
- [Texas Security Policy Supplement (PDF)](https://www.dps.texas.gov/SecurityReview/TexasCJISSecurityPolicy.pdf)
