# Security Policy

## Reporting a vulnerability

**Please do not report security vulnerabilities through public issues, pull
requests, or discussions.**

Report privately using **[GitHub Security Advisories][advisories]** — open the
repository's *Security* tab and choose *Report a vulnerability*. This creates a
private channel visible only to you and the maintainer.

If that isn't available to you, email **arshia@live.co.uk** with `SECURITY` in
the subject line.

[advisories]: https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability

## What to include

The more of this you can provide, the faster a fix lands:

- The type of issue and the affected component
- Version, commit SHA, or release tag
- Step-by-step reproduction, ideally a minimal proof of concept
- The impact — what an attacker gains, and what they need to exploit it
- Any suggested mitigation

## What to expect

| Stage | Target |
| --- | --- |
| Acknowledgement of your report | Within **3 working days** |
| Initial assessment and severity | Within **7 working days** |
| Fix or documented mitigation | Depends on severity and complexity |

I will keep you informed as the fix progresses, and credit you in the advisory
unless you'd rather stay anonymous.

## Disclosure

Please give me a reasonable window to ship a fix before disclosing publicly.
Once a fix is released, the advisory is published with the details.

## Supported versions

Unless a repository states otherwise, only the **latest release** on the default
branch receives security fixes. Several repositories here are reference
implementations and demonstrations rather than production software — check the
repository README, which says plainly what it is.

## Scope

Reports are in scope when they concern code in the repository. Vulnerabilities
in third-party dependencies should be reported upstream; Dependabot alerts and
automated security updates are enabled here, so known advisories are usually
already tracked.
