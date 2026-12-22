# Security Policy

## Supported Versions

Security fixes go into the next release. There are no backports to earlier versions — with a
single maintainer, a backport branch would be a promise that could not be kept reliably.

| Version | Supported |
| :--- | :--- |
| latest release on [Maven Central](https://mvnrepository.com/artifact/io.github.huber-and.atlassian) | ✅ |
| any earlier version | ❌ upgrade to the latest |

Versions are `0.x`, so breaking changes can occur between minor versions. See the
[release notes](https://github.com/huber-and/atlassian-tools/releases) before upgrading.

## Reporting a Vulnerability

Please report security issues **privately**, not as a public issue:

> **[Report a vulnerability](https://github.com/huber-and/atlassian-tools/security/advisories/new)**

This uses GitHub's private vulnerability reporting. Only the maintainer sees the report, and it
can be turned into a published advisory once a fix is available.

What helps in a report: the affected version, the configuration involved, and what an attacker
would gain. A proof of concept is welcome but not required.

What to expect: an acknowledgement within 14 days at the latest, and an honest assessment of when
a fix can happen. This is a single-maintainer project without a paid support commitment — if something is
urgent for you, say so in the report.

Please do not disclose the issue publicly until a fixed version is released, or until we agree
that no fix is needed.

## Threat Model

This repository ships `wiki-client`, a library that runs inside the JVM of its consumer. There is
no listening socket, no request handling and no multi-tenant state. What matters instead:

**Credentials.** The client sends the credentials its consumer configures to Confluence. Anything in
this library that could expose them — a log line, an exception message — is treated as a security
issue.

**Integrity of the release.** The artifacts on Maven Central are signed and built by GitHub Actions
from a tagged commit. A way to get other code into them is a security issue.

The publisher, the Maven plugin and the CLI moved to docs-publisher; so did their threat model.
Please report issues in them, including in the old versions published from here, under the
[docs-publisher security policy](https://github.com/huber-and/docs-publisher/blob/main/SECURITY.md).

### Out of scope

* Findings that require control over the build configuration, `settings.xml`, or the Maven
  command line — these already grant code execution in any Maven build.
* Vulnerabilities in Confluence itself. Please report those to
  [Atlassian](https://www.atlassian.com/trust/security/report-a-vulnerability).
* Outdated transitive dependencies without a demonstrated impact on this project. Dependency
  updates are handled by Dependabot; a report is welcome if you can show how a known
  vulnerability is actually reachable here.
