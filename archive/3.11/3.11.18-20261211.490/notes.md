## `ghcr.io/pair-ai-platform/python:3.11.18-20261211.490`

Python 3.11.18 (runtime). Index digest `sha256:d165f5bca3d5a78dc8796319c244516f23a199e5b4299b8eef72e0292854dea8`.
Tags: `3.11.18-20261211.490`, `3.11`, `3.11.18`.

### What changed

| Package | From | To |
| :--- | :--- | :--- |
| `openssl-3.6-libcrypto` | 3.6.5-r7 | 3.6.5-r8 |
| `openssl-3.6-libssl` | 3.6.5-r7 | 3.6.5-r8 |
| `openssl-4.0-libcrypto` | 4.0.4-r2 | 4.0.4-r4 |
| `openssl-4.0-libssl` | 4.0.4-r2 | 4.0.4-r4 |

### SBOM and size

| Architecture | Packages (SBOM) | Compressed | Installed |
| :--- | :--- | :--- | :--- |
| x86_64 | 39 | 59.0 MB | 59.0 MB |
| aarch64 | 39 | 55.8 MB | 148.8 MB |

Main components: `ca-certificates-bundle 20261118-r0`, `glibc-2.44 2.44-r32`, `libffi 3.8.3-r0`, `libstdc++ 16.2.0-r5`, `openssl-3.6-libcrypto 3.6.5-r8`, `openssl-3.6-libssl 3.6.5-r8`, `openssl-4.0-libcrypto 4.0.4-r4`, `openssl-4.0-libssl 4.0.4-r4`, `py3-pip-wheel 26.3.1-r0`, `python-3.11-upstream 3.11.18-r0`, `python-3.13-base 3.13.18_git20261208-r0`, `sqlite-libs 3.55.0-r0`.
The SPDX SBOMs are attached to this release and to each image as signed attestations.

### Scans

| Architecture | Hardening profile, DISA GPOS SRG (applicable rules passed) | Not applicable | Vulnerabilities (C / H / M / L) |
| :--- | :--- | :--- | :--- |
| x86_64 | 85 / 91 (93.4%) | 107 | 0 / 0 / 0 / 0 |
| aarch64 | 85 / 91 (93.4%) | 107 | 0 / 0 / 0 / 0 |

### Vulnerabilities

None found.

Hardening-profile rules not passed (x86_64):

- `SV-203649r971535_rule`: The operating system must use mechanisms meeting the requirements of applicable federal laws, Executive orders, directives, policies, regulations, standards, and guidance for authentication to a cryptographic module.
- `SV-203739r987791_rule`: The operating system must implement NSA-approved cryptography to protect classified information in accordance with applicable federal laws, Executive Orders, directives, policies, regulations, and standards.
- `SV-203750r958912_rule`: The operating system must maintain the confidentiality and integrity of information during preparation for transmission.
- `SV-203751r958914_rule`: The operating system must maintain the confidentiality and integrity of information during reception.
- `SV-203776r959006_rule`: The operating system must implement NIST FIPS-validated cryptography for the following: to provision digital signatures, to generate cryptographic hashes, and to protect unclassified information requiring confidentiality and cryptographic protection in accordance with applicable federal laws, Executive Orders, directives, policies, regulations, and standards.
- `SV-263659r982563_rule`: The operating system must include only approved trust anchors in trust stores or certificate stores managed by the organization.

### Verify

```sh
cosign verify ghcr.io/pair-ai-platform/python:3.11.18-20261211.490 \
  --certificate-identity-regexp '^https://github.com/Pair-AI-Platform/python/.github/workflows/build.yml@' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
gh attestation verify oci://ghcr.io/pair-ai-platform/python:3.11.18-20261211.490 --repo Pair-AI-Platform/python
```
