## `ghcr.io/pair-ai-platform/python:3.10.22-20261217.580`

Python 3.10.22 (runtime). Index digest `sha256:7c6b29d49020a9b2f93bf6a85b4b658a01c14558cefa4bcf56a2a3b4d1d9f9b7`.
Tags: `3.10.22-20261217.580`, `3.10`, `3.10.22`.

### What changed

| Package | From | To |
| :--- | :--- | :--- |
| `openssl-3.6-libcrypto` | 3.6.5-r9 | 3.6.5-r10 |
| `openssl-3.6-libssl` | 3.6.5-r9 | 3.6.5-r10 |
| `openssl-4.0-libcrypto` | 4.0.4-r5 | 4.0.4-r6 |
| `openssl-4.0-libssl` | 4.0.4-r5 | 4.0.4-r6 |

### SBOM and size

| Architecture | Packages (SBOM) | Compressed | Installed |
| :--- | :--- | :--- | :--- |
| x86_64 | 43 | 55.5 MB | 55.5 MB |
| aarch64 | 43 | 52.6 MB | 139.5 MB |

Main components: `ca-certificates-bundle 20261118-r0`, `glibc-2.44 2.44-r35`, `libffi 3.8.3-r0`, `libstdc++ 16.2.0-r5`, `openssl-3.6-libcrypto 3.6.5-r10`, `openssl-3.6-libssl 3.6.5-r10`, `openssl-4.0-libcrypto 4.0.4-r6`, `openssl-4.0-libssl 4.0.4-r6`, `py3-pip-wheel 26.3.1-r0`, `python-3.10-upstream 3.10.22-r0`, `python-3.13-base 3.13.18_git20261215-r0`, `sqlite-libs 3.55.0-r0`.
The SPDX SBOMs are attached to this release and to each image as signed attestations.

### Scans

| Architecture | Hardening profile, DISA GPOS SRG (applicable rules passed) | Not applicable | Vulnerabilities (C / H / M / L) |
| :--- | :--- | :--- | :--- |
| x86_64 | 85 / 91 (93.4%) | 107 | 0 / 3 / 0 / 1 |
| aarch64 | 85 / 91 (93.4%) | 107 | 0 / 3 / 0 / 1 |

### Vulnerabilities

| ID | Severity | Package | Installed | Comes from | Fixed upstream in | Architectures |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| [CVE-2026-136270](https://nvd.nist.gov/vuln/detail/CVE-2026-136270) | High | `glibc-2.44` | 2.44-r35 | `glibc-2.44 2.44-r35` | no fix yet | x86_64, aarch64 |
| [CVE-2026-146837](https://nvd.nist.gov/vuln/detail/CVE-2026-146837) | High | `glibc-2.44` | 2.44-r35 | `glibc-2.44 2.44-r35` | no fix yet | x86_64, aarch64 |
| [CVE-2026-146838](https://nvd.nist.gov/vuln/detail/CVE-2026-146838) | High | `glibc-2.44` | 2.44-r35 | `glibc-2.44 2.44-r35` | no fix yet | x86_64, aarch64 |
| [CVE-2026-145112](https://nvd.nist.gov/vuln/detail/CVE-2026-145112) | Low | `glibc-2.44` | 2.44-r35 | `glibc-2.44 2.44-r35` | no fix yet | x86_64, aarch64 |

*Comes from* is the Wolfi package that brings the affected code into the image; a library bundled inside the toolchain, for example, comes from that package. *Fixed upstream in* is the version of the affected code that fixes it; the image gets the fix when the package it comes from ships that version, and the next build after that publishes it.

Hardening-profile rules not passed (x86_64):

- `SV-203649r971535_rule`: The operating system must use mechanisms meeting the requirements of applicable federal laws, Executive orders, directives, policies, regulations, standards, and guidance for authentication to a cryptographic module.
- `SV-203739r987791_rule`: The operating system must implement NSA-approved cryptography to protect classified information in accordance with applicable federal laws, Executive Orders, directives, policies, regulations, and standards.
- `SV-203750r958912_rule`: The operating system must maintain the confidentiality and integrity of information during preparation for transmission.
- `SV-203751r958914_rule`: The operating system must maintain the confidentiality and integrity of information during reception.
- `SV-203776r959006_rule`: The operating system must implement NIST FIPS-validated cryptography for the following: to provision digital signatures, to generate cryptographic hashes, and to protect unclassified information requiring confidentiality and cryptographic protection in accordance with applicable federal laws, Executive Orders, directives, policies, regulations, and standards.
- `SV-263659r982563_rule`: The operating system must include only approved trust anchors in trust stores or certificate stores managed by the organization.

### Verify

```sh
cosign verify ghcr.io/pair-ai-platform/python:3.10.22-20261217.580 \
  --certificate-identity-regexp '^https://github.com/Pair-AI-Platform/python/.github/workflows/build.yml@' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
gh attestation verify oci://ghcr.io/pair-ai-platform/python:3.10.22-20261217.580 --repo Pair-AI-Platform/python
```
