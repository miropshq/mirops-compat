# Security Policy

mirops-compat is a **data-only** repository — the community add-on ↔ Kubernetes compatibility matrix that Mirops upgrade analysis checks add-ons against. It ships no runtime code; we still appreciate responsible disclosure for the build/publish pipeline and the artifact it produces. We take its security seriously and appreciate responsible disclosure.

## Supported versions

The matrix is published as an OCI artifact under CalVer (`vYYYY.MM.DD`) and `latest`, only when its
content changes. Track the latest snapshot; older snapshots are not patched.

## Reporting a vulnerability

**Please do not open a public issue for security vulnerabilities.**

Report privately through either channel:

- **GitHub private vulnerability reporting** — *Security → Report a vulnerability* on the repository.
  This opens a private advisory visible only to the maintainers.
- **Email** — [security@mirops.com](mailto:security@mirops.com).

Please include a description of the issue and its impact, steps to reproduce, and the snapshot (tag) or commit affected.

### What to expect

- **Acknowledgement** within a few business days.
- An assessment and, if confirmed, a fix timeline shared with you.
- Credit in the advisory once a fix is released, unless you prefer to remain anonymous.

## Scope & hardening notes

- **Not** a security issue: inaccurate compatibility data (a wrong version range). That's a normal bug —
  open an issue or PR. Every add-on file is schema-validated in CI, and the operator treats the matrix
  as advice, not a secret.
- **Is** a security issue: a way to poison the published OCI artifact, bypass schema validation, or abuse
  the build/publish workflow (for example, supply-chain or credential exposure in CI).

Thank you for helping keep Mirops and its users safe.
