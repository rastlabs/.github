# Rast Labs Security Policy

## 1. Purpose

Rast Labs is committed to protecting its systems, applications, infrastructure, intellectual property and user data.

This document establishes the general security guidelines for all organization repositories.

## 2. Supported Versions

Security updates are prioritized for actively maintained versions of Rast Labs products.

Individual repositories may define their own supported versions and maintenance policies.

## 3. Reporting Vulnerabilities

Security vulnerabilities must be reported privately.

Do not disclose vulnerabilities through:

- Public GitHub issues.
- Public pull requests.
- Public discussion channels.
- Social media.

Use GitHub Private Vulnerability Reporting when available or contact an organization owner privately.

## 4. Vulnerability Reports

Security reports should include:

- Affected product or repository.
- Affected version.
- Description of the vulnerability.
- Potential impact.
- Relevant technical evidence.
- Suggested mitigation, if available.

Do not include unnecessary personal data, credentials or confidential information.

## 5. Vulnerability Management

Reported vulnerabilities should follow this process:

1. Receive and acknowledge the report.
2. Evaluate the reported vulnerability.
3. Determine severity and potential impact.
4. Assign responsibility for remediation.
5. Implement and validate the security fix.
6. Release the necessary updates.
7. Document the incident and lessons learned.

## 6. Severity Classification

| Severity | Description |
|---|---|
| Critical | Severe impact on sensitive data or essential systems |
| High | Significant security impact requiring prioritized remediation |
| Medium | Limited security impact requiring planned remediation |
| Low | Minor security impact or improvement opportunity |

## 7. Secure Development

All contributors must:

- Follow secure coding practices.
- Apply the principle of least privilege.
- Validate untrusted inputs.
- Protect sensitive information.
- Maintain updated dependencies.
- Review security-sensitive changes.
- Use secure communication protocols.
- Avoid exposing unnecessary services and resources.

## 8. Secrets Management

Passwords, API keys, access tokens, private keys and other credentials must never be committed to repositories.

Sensitive configuration must be managed through approved mechanisms, including:

- Environment variables.
- GitHub Actions Secrets.
- Dedicated secret management services.

Exposed credentials must be revoked or rotated immediately.

## 9. Access Control

- Two-factor authentication is required for organization members.
- Repository permissions must follow the principle of least privilege.
- Access permissions should be reviewed periodically.
- Unnecessary access must be removed.
- Personal accounts must not be shared.

## 10. Dependency Security

Project maintainers should:

- Monitor dependency vulnerabilities.
- Apply relevant security updates.
- Avoid unnecessary dependencies.
- Review third-party libraries before adoption.
- Enable automated security alerts when available.

## 11. Incident Response

Security incidents must be communicated privately to the responsible organization members.

Incident documentation should include:

- Incident description.
- Affected systems.
- Potential impact.
- Containment measures.
- Remediation actions.
- Recovery procedures.
- Preventive improvements.

Sensitive incident information must be stored in restricted environments.

## 12. Responsible Disclosure

Rast Labs encourages responsible vulnerability disclosure.

Security research must respect applicable laws, authorization boundaries, user privacy and system availability.

Public disclosure should be coordinated with the responsible maintainers.

## 13. Policy Review

This policy should be reviewed periodically and updated according to organizational growth, technological changes and security requirements.

---

Rast Labs — Security Standards
