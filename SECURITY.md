# Security Policy

If you believe you have found a security vulnerability in Rugix, please report
it privately as described below. **Do not report vulnerabilities through public
issues, discussions, pull requests, or other public channels.** Public details
help attackers exploit a vulnerability before users can install a fix.

This policy applies to all repositories of the
[Rugix organization](https://github.com/rugix).

## Reporting a Vulnerability

Rugix is developed by [Silitics](https://silitics.com), whose security team
handles all reports. Email your report to **security@silitics.com**. To keep it
confidential in transit, you can encrypt it with the [PGP key](#pgp-key) below.

Alternatively, if the affected repository offers GitHub's private vulnerability
reporting, you can use **Report a vulnerability** on its security page. If it
does not, use email.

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
[core components](https://rugix.org/support-commitment#tier-core), such as Rugix
Ctrl, Rugix Bakery, and Rugix Admin. Examples, templates, and experiments are
not intended for production use, so we fix vulnerabilities in them on a
best-effort basis.

## Supported Versions

We release security fixes only for the newest minor release line of each core
component. To receive them, upgrade to the latest release.

To learn about vulnerabilities in Rugix's dependencies, add the CycloneDX
software bills of materials (SBOMs) that come with each core component's
release to your vulnerability monitoring.

## PGP Key

```
-----BEGIN PGP PUBLIC KEY BLOCK-----

mDMEaR4VsRYJKwYBBAHaRw8BAQdALx1EaWIe3n4AKaZ5u6atvBjmMjjM1RV0thXy
/sqbJUe0LlNpbGl0aWNzIFNlY3VyaXR5IFRlYW0gPHNlY3VyaXR5QHNpbGl0aWNz
LmNvbT6ImQQTFgoAQRYhBFCEE5HqPt3CIZUDaZl4a0gzQ9lbBQJpHhWxAhsDBQkJ
ZgGABQsJCAcCAiICBhUKCQgLAgQWAgMBAh4HAheAAAoJEJl4a0gzQ9lb96gBAJTK
H21kmqJA+WkNX8OFYWwbIInEhfRtw29zzdjRqrWXAQD70KCHtKV/mUKSBDsaJXQU
5NQEKPS346a5NBtiktq0BLg4BGkeFbESCisGAQQBl1UBBQEBB0CJrcWCzo5V6y97
rjhyXcCu4nxEWCJNRX3idiqD8xRdCwMBCAeIfgQYFgoAJhYhBFCEE5HqPt3CIZUD
aZl4a0gzQ9lbBQJpHhWxAhsMBQkJZgGAAAoJEJl4a0gzQ9lb/IoA/3Rn4QlQeefj
W39VCTdBXsNajoiZLYo72NYAePO2gB9sAP4zd2psZxjySrTMYr9sFj4WmjqnZx31
EiF9t/Qb2fAnBg==
=ILCx
-----END PGP PUBLIC KEY BLOCK-----
```

Fingerprint: `5084 1391 EA3E DDC2 2195 0369 9978 6B48 3343 D95B`
