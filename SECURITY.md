# Security Policy

If you believe you have found a security vulnerability in Rugix, please report
it privately as described below. **Do not report vulnerabilities through public
issues, discussions, pull requests, or other public channels.** Public details
help attackers exploit a vulnerability before users can install a fix.

This policy applies to all repositories of the
[Rugix organization](https://github.com/rugix).

## Reporting a Vulnerability

Report the vulnerability through GitHub's private vulnerability reporting, which
is enabled for all public repositories of the Rugix organization: open the
affected repository's security page and select **Report a vulnerability**. Only
you and the maintainers can see the report, and we coordinate the fix and the
advisory with you in the same place.

If you cannot use GitHub, email your report to **security@silitics.com**, the
security contact of [Silitics](https://silitics.com), which develops Rugix.

Before you report, check the security model of the affected product, if it has
one, in the `SECURITY-MODEL.md` file at the root of its repository. The model
states which threats the product addresses and which assumptions it makes about
its environment, for example, that the key used to sign updates stays secret.
The most useful reports show how an attacker can break a guarantee that the
model makes. Issues that rely on an assumption the model rules out, such as an
attacker who already holds the signing key, are usually outside Rugix's scope.
If a product has no security model yet, or if you are unsure, report the issue
anyway.

To help us assess your report quickly, include:

- the affected repository, component, and versions,
- a description of the vulnerability and its impact,
- the steps to reproduce it, ideally with a proof of concept, and
- any configuration that the vulnerability requires.

If the vulnerability is in third-party software that Rugix uses, please also
report it privately to the maintainers of that software.

For bugs, feature requests, and questions, see the
[support policy](https://github.com/rugix/.github/blob/main/SUPPORT.md)
instead.

## What to Expect

For every report, we confirm receipt within three business days and send you an
initial assessment within seven business days.

If we confirm the vulnerability, we keep you informed about our progress and
agree with you on a disclosure date. Please keep the details private until
then. Once a fix is released, we publish a GitHub security advisory in the
affected repository on the agreed date. It describes the vulnerability, the
affected and fixed versions, and available mitigations. We credit you in the
advisory unless you prefer to stay anonymous.

We prioritize fixes for the
[core components](https://github.com/rugix/.github/blob/main/SUPPORT.md#support-tiers),
such as Rugix Ctrl, Rugix Bakery, and Rugix Admin. Examples, templates, and
experiments are not intended for production use, so we fix vulnerabilities in
them on a best-effort basis.

## Supported Versions

We release security fixes only for the newest minor release line of each core
component. To receive them, upgrade to the latest release.

To learn about vulnerabilities in Rugix's dependencies, add the CycloneDX
software bills of materials (SBOMs) that come with each core component's
release to your vulnerability monitoring.
