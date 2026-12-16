# Security Policy

Security researchers and community members play a vital role in keeping open-source software safe. Full details are published at [boxode.org/security](https://boxode.org/security).

## Reporting a Vulnerability

If you discover a security vulnerability in **boxode.org**, **DuneUI**, **DuneUI Icons**, **ClearCut Studio**, or **Looma One**, please report it **privately**—never open a public GitHub issue or publish exploit details before a fix is available.

1. Navigate to the affected repository under [github.com/Boxode](https://github.com/Boxode) or [github.com/FabianHermar](https://github.com/FabianHermar).
2. Open the **Security** tab.
3. Click **Report a vulnerability** to open a private GitHub Security Advisory.

Please include the affected repository and version/commit hash, step-by-step reproduction instructions, a minimal proof-of-concept (PoC), and your assessment of potential impact.

## Severity Triage & Response Targets

| Severity | Examples | Initial Acknowledgement | Target Patch Window |
| :--- | :--- | :--- | :--- |
| **Critical** | Remote code execution, BYOK key exfiltration, supply-chain compromise | Within 24 hours | 24 – 72 hours |
| **High** | Stored/Reflected XSS, CSP bypass, WASM sandbox escape | Within 48 hours | 3 – 7 days |
| **Medium** | Clickjacking, insecure redirect, parser denial-of-service | Within 72 hours | 7 – 14 days |
| **Low** | Minor header hardening, non-exploitable info disclosure | Within 5 business days | Next scheduled release |

## Safe Harbor

We will not pursue legal action against researchers who conduct good-faith testing within scope, avoid accessing or modifying other users' data, and allow reasonable time to patch prior to public disclosure. With your permission, we publicly credit reporters in the GitHub Security Advisory and release changelog once resolved.
