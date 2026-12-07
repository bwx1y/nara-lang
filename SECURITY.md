# Security Policy

[![OpenSSF Vulnerability Disclosure](https://img.shields.io/badge/OpenSSF-Vulnerability_Disclosure-green)](https://github.com/ossf/oss-vulnerability-guide/blob/main/finder-guide.md)
[![GitHub Report](https://img.shields.io/badge/GitHub-Security_Advisories-blue)](https://github.com/bwx1y/nara-lang/security/advisories/new)

We take the security of this software seriously and are committed to ensuring
that any vulnerabilities are addressed promptly and effectively.

This repository follows the OpenSSF
[Vulnerability Disclosure guide](https://github.com/ossf/oss-vulnerability-guide/tree/main).
You can learn more about it in the
[Finders Guide](https://github.com/ossf/oss-vulnerability-guide/blob/main/finder-guide.md).

## Reporting Security Issues

If you believe you have found a security vulnerability in this repository,
please report it via
[GitHub Security Vulnerability Reporting](https://github.com/bwx1y/nara-lang/security/advisories/new).

**Please do not report vulnerabilities through public channels** such as GitHub
issues, discussions, or pull requests, to avoid exposing the details of the
issue before it has been properly addressed.

We do not run a bug bounty program or offer bounty rewards, but we will work with
you to ensure that your findings get the appropriate handling.

When reporting a vulnerability, please include as much detail as possible to
help us triage and resolve the issue efficiently. Information that will be
specially helpful includes:

- The type of issue (e.g., path traversal, command injection, cross-site
  scripting, information leak between modules).
- Full paths of source file(s) related to the issue.
- The location of the affected source code (e.g., tag, branch, commit, or
  direct URL).
- Any special configuration required to reproduce the issue.
- Step-by-step instructions to reproduce the issue.
- Proof-of-concept or exploit code (if available).
- The potential impact, including how the issue might be exploited by an
  attacker.

Our vulnerability management team will respond within 3 working days of your
report. If the issue is confirmed as a vulnerability, we will open a Security
Advisory and publish a fix. This project follows a 90-day disclosure timeline.

## Scope

Nara is a compiler that transpiles `.nara` source to Go and then invokes
`go build` on the Go toolchain. The following attack surfaces are in scope:

| Component | Example issues |
| :--- | :--- |
| Lexer / parser / sema | Crashes, infinite loops, or memory exhaustion from crafted `.nara` input |
| Semantic analyzer | Bypass of `pub` / `protected` / `mod` / `priv` visibility rules |
| Code generator | Go code injection via identifiers, string literals, or import names |
| `config.yaml` | Path traversal, command execution, or file writes outside the project root |
| Builder & CLI | `nara run` / `nara build` / `nara add command` writing or deleting files outside the intended directory; argument injection into `go build` |
| Runtime templates | Semantic mismatches that produce unsafe behavior in transpiled programs |

Out of scope: vulnerabilities in the Go toolchain itself (report those to
[go.dev/security](https://go.dev/security)), third-party dependencies (report
upstream), and Nara programs written by users — the compiler does not guarantee
the security of application logic you write.

## Supported Versions

Nara is in early development (`v0.x`). Security fixes are only published for
the latest revision of the `main` branch and the most recent `v0.x` release.
Long-term support for older versions is not offered.

## Disclosure Practices

- Reports are handled privately until a fix is ready.
- A Security Advisory is published alongside the fix release, crediting the
  reporter if desired.
- Reporters are notified before public disclosure; the 90-day timeline may be
  extended by mutual agreement if a fix requires more time.

## Questions

Questions about the reporting process can be sent through
[GitHub Security Advisories](https://github.com/bwx1y/nara-lang/security/advisories/new)
or by contacting the maintainers via the GitHub profile linked from this
repository.
