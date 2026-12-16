# Security Policy

## Security contact information

To report a security vulnerability, please use ether

- an email to [security@codingjoe.dev](mailto:security@codingjoe.dev?subject=security+disclosure) (preferably encrypted),
  ```
  -----BEGIN PGP PUBLIC KEY BLOCK-----

  xjMEaXUi2xYJKwYBBAHaRw8BAQdALsSpTW3Ca2y8DBQQZnDfkM9MqHsSW44c
  tcNjtGrpn/TNLWpvaGFubmVzQG1hcm9uLmZhbWlseSA8am9oYW5uZXNAbWFy
  b24uZmFtaWx5PsLAEQQTFgoAgwWCaXUi2wMLCQcJEGi4fWFj6qTNRRQAAAAA
  ABwAIHNhbHRAbm90YXRpb25zLm9wZW5wZ3Bqcy5vcmfnFZ7S1vJS2auBXGJw
  aff75bbZy374HYQ4HrkAzYfQXgMVCggEFgACAQIZAQKbAwIeARYhBC+cU6JZ
  45GiQmkihGi4fWFj6qTNAADl2AD8DUHprINBF6J+JYE56nfifRoM7vwYAXkg
  dNppJpYoWVsA/RkklQ/hoYgFa+0zui/KuOdFgnE+NF9uqhpKXLapVHQOzjgE
  aXUi2xIKKwYBBAGXVQEFAQEHQD8hgxKDTY6Sac1e5nERNddJaeAqDBaEElgO
  Mh+bfutWAwEIB8K+BBgWCgBwBYJpdSLbCRBouH1hY+qkzUUUAAAAAAAcACBz
  YWx0QG5vdGF0aW9ucy5vcGVucGdwanMub3JnIEreyydzaw0CJssrd7C7gLJS
  aYDOR2vyd9mvY6FYCtwCmwwWIQQvnFOiWeORokJpIoRouH1hY+qkzQAAE0UB
  AJmZoBneKX0vEr8TMNtx3VVTmwr+0xA2odcGXDatndZEAP9dfGZCxY0rgvVF
  gtjn/I1sflR0qlrRPZH/a+hJGGiiAw==
  =7iiC
  -----END PGP PUBLIC KEY BLOCK-----
  ```
- [contact me via Signal](https://signal.me/#eu/Jjz57AkYRM1n1BRSH4jqMSIgSJS3Cy7kkINAXCbB2GX-EjfW_x9Iz4_bo4ivaxc5),
- or use the [Tidelift security contact](https://tidelift.com/security).

## Disclosure

Since open-source software is maintained by a community of volunteers, please allow up to 90 days for a response before making any public disclosure. After 90 days, if no response has been received, you may disclose the vulnerability publicly.

## Safe Harbor Commitment

The maintainers and contributors will not pursue legal action against researchers who act in good faith and comply with this Policy. Unauthorized access to personal data, intellectual property theft, or malicious exploitation is strictly prohibited.

This safe harbor does not cover unsupervised AI use. Automated AI scans, probes or exploitation attempts are prohibited.

## Bug Bounty & Attribution

At this time, we do not offer a bug bounty program. However, we appreciate and recognize the efforts of security researchers who responsibly disclose vulnerabilities to us.

If you would like to be acknowledged for your contribution, please let us know when you report the vulnerability. We will include your name in our list of security researchers who have helped improve the security of our project, unless you prefer to remain anonymous.

## Generative AI

Do not use generative AI to write your report. We want your own analysis in your own words. You may use AI to validate a finding or to build a proof of concept. You must vet any AI assisted work yourself before you submit it.

We do not credit vulnerabilities discovered with AI or automated tools. Credit is only given to human effort.

## Security Updates

We are committed to promptly addressing security vulnerabilities. Once a vulnerability is reported and verified, we will work to release a fix as quickly as possible. Security updates will be communicated through our usual channels, including release notes and announcements on our project page.

## Supported Versions

We support dependencies in their upstream mainline support windows. We do not support versions that receive only extended security support. This applies mostly to Python, Node, and Django.

We test new feature releases only on mainline versions. We backport security fixes to all release lines with dependencies in the extended security window. As a result, users on older release lines can still receive security fixes.

We ship changes to supported dependency versions in a minor release. Patch releases keep the same dependency support range. They can contain bug fixes and security patches.

If a dependency has no release or maintenance schedule, we support only the latest major release. When we deprecate a dependency version, we ship a minor release.

The package metadata always includes the dependency constraints, so package managers can resolve a compatible version.
