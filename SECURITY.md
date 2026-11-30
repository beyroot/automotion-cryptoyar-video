# Security Policy

This policy describes how to report security issues in **beyroot/automotion-cryptoyar-video**.

This repository is public.

## Supported versions

| Version | Supported |
| --- | --- |
| Default branch (`main`) | Yes |
| Older commits, tags, forks, or unmodified third-party copies | No |

Please report issues against the current `main` branch.

## Reporting a vulnerability

Please **do not** open a public GitHub issue, pull request, or discussion for a vulnerability or for any report that may include secrets, credentials, personal data, or exploit details.

**Preferred:** use [GitHub Private Vulnerability Reporting / Security Advisories](https://github.com/beyroot/automotion-cryptoyar-video/security/advisories/new) on this repository so the report stays private until a fix is ready.

**Also:** email `sbatoueii@gmail.com`.

In your report, include:

- The repository and, if possible, the affected file path or component
- A clear description of the issue and its potential impact
- Steps to reproduce, or a proof of concept that does **not** destroy data or affect other users
- Whether you have already tested only against systems you own or that the owner has authorized

## Response timelines

- **Acknowledgement:** within **48 hours** of a valid report reaching GitHub Security Advisories or `sbatoueii@gmail.com`
- **Initial assessment:** within **7 days** (severity, affected component, and whether it is in scope)
- After the initial assessment, we will share a remediation and disclosure plan and keep you informed of material progress

If a report is out of scope or is not a security issue, we will say so in the initial assessment.

## Scope

This policy covers **defensive** security work on systems **owned and operated by Soroush Batouei** (GitHub: [beyroot](https://github.com/beyroot)), including this repository and the personal deployments of this project that he operates.

automotion-cryptoyar-video is a personal CryptoYar pipeline that renders and may publish educational Persian motion-graphics videos. Publishing credentials belong in GitHub Actions secrets, not in the repository.

**Out of scope** (unless the owner gives explicit, written authorization for that specific test):

- Third-party platforms and vendors (including Telegram, exchanges, Cloudflare, Vercel, Google, Meta, GitHub itself, and payment or identity providers)
- Systems that Soroush does not own or operate
- Denial of service, social engineering, physical security, or attacks on other users
- Testing that exfiltrates, alters, or destroys data beyond what is needed to demonstrate a finding on an authorized target

This policy does **not** invite or authorize offensive testing of third-party or production user data.

## Safe harbor

If you make a good-faith effort to follow this policy, stay within the scope above, avoid privacy violations and service degradation, and do not exploit a finding beyond what is needed to demonstrate it, we will not pursue legal action or refer the matter for prosecution related to that research.

Safe harbor does **not** apply to research that is out of scope, that is destructive, that accesses other people's data, or that ignores a request to stop.

## Responsible disclosure

Please allow a reasonable time to investigate and remediate before any public disclosure. Do not share secrets, personal data, or working exploit code in public channels. We are happy to credit reporters who want to be named, after a fix is available.

## Contact

- GitHub Security Advisories: https://github.com/beyroot/automotion-cryptoyar-video/security/advisories/new
- Email: `sbatoueii@gmail.com`
