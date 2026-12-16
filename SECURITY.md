
# Security Policy

## Project: Phishing URL and Email Detector

## 1. Overview

Security is an important part of the Phishing URL
and Email Detector project.

This project is developed for defensive cybersecurity,
educational purposes, and authorized testing.

We encourage responsible security research.

## 2. Supported Versions

Currently, the project is under active development.

| Version | Security Support |
|---------|------------------|
| Development Version | Best-effort security updates |

Security support for released versions will be
documented when stable releases become available.

## 3. Reporting a Security Vulnerability

If you discover a security vulnerability:

1. Do not publicly share sensitive exploit details.
2. Do not attempt to access another person's private data.
3. Do not damage or disrupt systems.
4. Report the issue privately to the repository owner.

If GitHub Private Vulnerability Reporting is enabled,
use the Security tab in the repository to submit a report.

Otherwise, contact the repository owner privately
through their GitHub profile.

## 4. Information to Include in a Report

A security report should include:

- Vulnerability title.
- Description of the issue.
- Affected file or component.
- Steps to reproduce the issue.
- Potential security impact.
- Suggested mitigation, if known.

Do not include real passwords, private emails,
authentication tokens, or personal information.

## 5. Security Development Guidelines

Contributors must follow these guidelines:

- Validate all user input.
- Use parameterized SQL queries.
- Escape untrusted output.
- Protect secret keys and credentials.
- Avoid storing unnecessary sensitive information.
- Never automatically open submitted URLs.
- Never execute submitted email content.
- Avoid unsafe error messages.
- Keep dependencies updated.
- Write security-focused tests.

## 6. Data Privacy

The application is designed to process submitted
URLs and email content locally.

The initial version must not:

- Collect user passwords.
- Collect OTPs.
- Access private email accounts.
- Automatically send submitted content to external services.
- Store complete email messages unnecessarily.

## 7. Authorized Testing Only

All security testing must be performed on:

- Personally owned systems.
- Local development environments.
- Authorized test environments.
- Sample URLs and email messages.

Testing against third-party systems without
permission is not allowed.

## 8. Security Limitations

The application is an educational phishing
detection tool.

It does not guarantee complete protection against
phishing attacks.

A low-risk result does not guarantee that a URL
or email is safe.

Users should verify suspicious communications
through official channels.

## 9. Responsible Disclosure

We appreciate responsible security researchers
who help improve this project.

Please allow the repository owner reasonable time
to investigate and address reported vulnerabilities
before publicly disclosing technical details.

## 10. Policy Status

**Current Status:** Initial Security Policy

**Project:** Phishing URL and Email Detector

