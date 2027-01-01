## `ghcr.io/pair-ai-platform/python:3.13.18-dev-20270101.791`

Python 3.13.18 (dev). Index digest `sha256:8bc0cea9c3482ffd9b1f874c68ad8b2b90d6a0d09076bdaf656890331003bd12`.
Tags: `3.13.18-dev-20270101.791`, `3.13-dev`, `3.13.18-dev`.

### What changed

| Package | From | To |
| :--- | :--- | :--- |
| `gcc` | 16.2.0-r5 | 16.2.0-r6 |
| `libatomic` | 16.2.0-r5 | 16.2.0-r6 |
| `libgcc` | 16.2.0-r5 | 16.2.0-r6 |
| `libgomp` | 16.2.0-r5 | 16.2.0-r6 |
| `libquadmath` | 16.2.0-r5 | 16.2.0-r6 |
| `libstdc++` | 16.2.0-r5 | 16.2.0-r6 |
| `libstdc++-dev` | 16.2.0-r5 | 16.2.0-r6 |

### SBOM and size

| Architecture | Packages (SBOM) | Compressed | Installed |
| :--- | :--- | :--- | :--- |
| x86_64 | 85 | 239.3 MB | 239.3 MB |
| aarch64 | 85 | 224.4 MB | 686.8 MB |

Main components: `binutils 2.47-r4`, `ca-certificates-bundle 20261118-r0`, `gcc 16.2.0-r6`, `git 2.98.0-r1`, `glibc-2.44 2.44-r43`, `glibc-2.44-dev 2.44-r43`, `glibc-2.44-iconv-common 2.44-r43`, `libffi 3.8.3-r0`, `libffi-dev 3.8.3-r0`, `libstdc++ 16.2.0-r6`, `libstdc++-dev 16.2.0-r6`, `make 4.4.1-r16`, `openssl-4.0-dev 4.0.5_git20261229-r0`, `openssl-4.0-libcrypto 4.0.5_git20261229-r0`, `openssl-4.0-libssl 4.0.5_git20261229-r0`, `py3-pip-wheel 26.3.1-r0`, `python-3.13 3.13.18_git20261228-r0`, `python-3.13-base 3.13.18_git20261228-r0`, `python-3.13-base-dev 3.13.18_git20261228-r0`, `python-3.13-dev 3.13.18_git20261228-r0`, `sqlite-libs 3.55.0-r0`.
The SPDX SBOMs are attached to this release and to each image as signed attestations.

### Scans

| Architecture | Hardening profile, DISA GPOS SRG (applicable rules passed) | Not applicable | Vulnerabilities (C / H / M / L) |
| :--- | :--- | :--- | :--- |
| x86_64 | 85 / 91 (93.4%) | 107 | 0 / 3 / 10 / 2 |
| aarch64 | 85 / 91 (93.4%) | 107 | 0 / 3 / 10 / 2 |

### Vulnerabilities

| ID | Severity | Package | Installed | Comes from | Fixed upstream in | Architectures |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| [CVE-2026-154739](https://nvd.nist.gov/vuln/detail/CVE-2026-154739) | High | `sqlite-libs` | 3.55.0-r0 | `sqlite-libs 3.55.0-r0` | no fix yet | x86_64, aarch64 |
| [CVE-2026-154740](https://nvd.nist.gov/vuln/detail/CVE-2026-154740) | High | `sqlite-libs` | 3.55.0-r0 | `sqlite-libs 3.55.0-r0` | no fix yet | x86_64, aarch64 |
| [CVE-2026-157324](https://nvd.nist.gov/vuln/detail/CVE-2026-157324) | High | `busybox` | 1.38.0-r4 | `busybox 1.38.0-r4` | no fix yet | x86_64, aarch64 |
| [CVE-2025-15367](https://nvd.nist.gov/vuln/detail/CVE-2025-15367) | Medium | `python-3.13` | 3.13.18_git20261228-r0 | `python-3.13 3.13.18_git20261228-r0` | no fix yet | x86_64, aarch64 |
| [CVE-2026-115559](https://nvd.nist.gov/vuln/detail/CVE-2026-115559) | Medium | `python-3.13` | 3.13.18_git20261228-r0 | `python-3.13 3.13.18_git20261228-r0` | no fix yet | x86_64, aarch64 |
| [CVE-2026-115791](https://nvd.nist.gov/vuln/detail/CVE-2026-115791) | Medium | `python-3.13` | 3.13.18_git20261228-r0 | `python-3.13 3.13.18_git20261228-r0` | no fix yet | x86_64, aarch64 |
| [CVE-2026-116566](https://nvd.nist.gov/vuln/detail/CVE-2026-116566) | Medium | `python-3.13` | 3.13.18_git20261228-r0 | `python-3.13 3.13.18_git20261228-r0` | no fix yet | x86_64, aarch64 |
| [CVE-2026-124249](https://nvd.nist.gov/vuln/detail/CVE-2026-124249) | Medium | `python-3.13` | 3.13.18_git20261228-r0 | `python-3.13 3.13.18_git20261228-r0` | no fix yet | x86_64, aarch64 |
| [CVE-2026-147483](https://nvd.nist.gov/vuln/detail/CVE-2026-147483) | Medium | `python-3.13` | 3.13.18_git20261228-r0 | `python-3.13 3.13.18_git20261228-r0` | no fix yet | x86_64, aarch64 |
| [CVE-2026-152923](https://nvd.nist.gov/vuln/detail/CVE-2026-152923) | Medium | `sqlite-libs` | 3.55.0-r0 | `sqlite-libs 3.55.0-r0` | no fix yet | x86_64, aarch64 |
| [CVE-2026-154741](https://nvd.nist.gov/vuln/detail/CVE-2026-154741) | Medium | `sqlite-libs` | 3.55.0-r0 | `sqlite-libs 3.55.0-r0` | no fix yet | x86_64, aarch64 |
| [CVE-2026-154742](https://nvd.nist.gov/vuln/detail/CVE-2026-154742) | Medium | `sqlite-libs` | 3.55.0-r0 | `sqlite-libs 3.55.0-r0` | no fix yet | x86_64, aarch64 |
| [CVE-2026-157325](https://nvd.nist.gov/vuln/detail/CVE-2026-157325) | Medium | `busybox` | 1.38.0-r4 | `busybox 1.38.0-r4` | no fix yet | x86_64, aarch64 |
| [CVE-2026-103995](https://nvd.nist.gov/vuln/detail/CVE-2026-103995) | Low | `python-3.13` | 3.13.18_git20261228-r0 | `python-3.13 3.13.18_git20261228-r0` | no fix yet | x86_64, aarch64 |
| [CVE-2026-16052](https://nvd.nist.gov/vuln/detail/CVE-2026-16052) | Low | `python-3.13` | 3.13.18_git20261228-r0 | `python-3.13 3.13.18_git20261228-r0` | no fix yet | x86_64, aarch64 |
| [CVE-2026-19552](https://nvd.nist.gov/vuln/detail/CVE-2026-19552) | Negligible | `python-3.13` | 3.13.18_git20261228-r0 | `python-3.13 3.13.18_git20261228-r0` | no fix yet | x86_64, aarch64 |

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
cosign verify ghcr.io/pair-ai-platform/python:3.13.18-dev-20270101.791 \
  --certificate-identity-regexp '^https://github.com/Pair-AI-Platform/python/.github/workflows/build.yml@' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
gh attestation verify oci://ghcr.io/pair-ai-platform/python:3.13.18-dev-20270101.791 --repo Pair-AI-Platform/python
```
