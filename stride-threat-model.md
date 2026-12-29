# STRIDE Threat Model – Cybersecurity Lab

## 1. System Overview
The project uses a local training web application
inside an isolated cybersecurity lab.

## 2. STRIDE Analysis

| Threat | Description | Mitigation |
|---|---|---|
| Spoofing | Fake user identity | Authentication |
| Tampering | Unauthorized data changes | Input validation |
| Repudiation | Actions cannot be traced | Activity logs |
| Information Disclosure | Data exposure | Access control |
| Denial of Service | Service becomes unavailable | Rate limiting |
| Elevation of Privilege | Unauthorized permissions | Least privilege |

## 3. Security Controls
- Use dummy testing data.
- Enable authentication.
- Restrict access.
- Maintain activity logs.
- Test only authorized lab systems.

## 4. Conclusion
The STRIDE model helps identify security
threats and improve application security.