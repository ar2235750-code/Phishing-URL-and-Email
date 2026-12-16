
# Threat Model
## Project: Phishing URL and Email Detector

## 1. Introduction

This document identifies possible security threats against the
Phishing URL and Email Detector application.

The purpose is to understand how attackers might misuse the
application and how developers can protect it.

This project is designed strictly for defensive cybersecurity.

## 2. Security Objectives

The application must protect:

1. User-submitted information.
2. Application source code.
3. Database records.
4. Application configuration.
5. Detection engine.
6. System availability.

The application must also provide reliable and safe
analysis results.

## 3. Assets to Protect

| Asset | Description |
|-------|-------------|
| User Input | Submitted URLs and email content |
| Database | Stored scan history |
| Source Code | Application code and detection rules |
| Configuration | Secret keys and settings |
| Detection Results | Risk scores and explanations |
| Local System | Computer running the application |

## 4. Potential Threat Actors

### 4.1 Malicious Users

People who submit specially crafted inputs to exploit
application weaknesses.

### 4.2 Automated Bots

Automated programs that send large numbers of requests
to overload the application.

### 4.3 Unauthorized Users

People who attempt to access stored scan information
or restricted application functions.

### 4.4 Malicious Contributors

People who attempt to introduce insecure code or
dependencies into the project.

## 5. Threat Identification

### Threat 1: SQL Injection

**Description:**

An attacker may submit specially crafted input to
manipulate database queries.

**Possible Impact:**

- Unauthorized database access.
- Modification of scan history.
- Deletion of database records.

**Mitigation:**

- Use parameterized SQL queries.
- Never directly combine user input with SQL statements.
- Validate input.
- Restrict database permissions.

### Threat 2: Cross-Site Scripting (XSS)

**Description:**

An attacker may submit malicious HTML or JavaScript
inside an email or URL field.

If the application displays this content unsafely,
scripts might execute in the user's browser.

**Possible Impact:**

- Unauthorized browser-side actions.
- Manipulation of displayed results.
- Exposure of information available to the page.

**Mitigation:**

- Escape user-submitted content before displaying it.
- Use safe DOM methods.
- Avoid inserting untrusted content using innerHTML.
- Apply Content Security Policy where appropriate.
- Do not render submitted email HTML directly.

### Threat 3: Denial of Service (DoS)

**Description:**

An attacker may submit extremely large inputs or
send too many requests.

**Possible Impact:**

- Slow application performance.
- Excessive memory usage.
- Application unavailability.

**Mitigation:**

- Set maximum input sizes.
- Apply request rate limits.
- Reject unnecessarily large requests.
- Handle errors safely.

### Threat 4: Server-Side Request Forgery (SSRF)

**Description:**

An attacker may submit a URL designed to make
the server access internal or restricted resources.

**Possible Impact:**

- Unauthorized access to internal services.
- Exposure of local network information.
- Access to sensitive server resources.

**Mitigation:**

- Never automatically visit submitted URLs.
- Never fetch remote URL content in the initial version.
- Do not follow redirects.
- Treat all submitted URLs as untrusted data.

### Threat 5: Cross-Site Request Forgery (CSRF)

**Description:**

An attacker may attempt to trick a user's browser
into sending an unwanted request to the application.

**Possible Impact:**

- Unauthorized deletion of scan history.
- Unwanted modification of application data.

**Mitigation:**

- Use CSRF protection for browser-based state-changing requests.
- Validate request origins where appropriate.
- Avoid unnecessary state-changing endpoints.

### Threat 6: Sensitive Information Exposure

**Description:**

Private information may accidentally be stored,
displayed, or uploaded to GitHub.

**Possible Impact:**

- Exposure of private email content.
- Leakage of configuration secrets.
- Unauthorized access to user information.

**Mitigation:**

- Avoid storing complete email messages.
- Never collect passwords or OTPs.
- Keep secret keys outside source code.
- Add local database files to .gitignore.
- Do not upload private test data.

### Threat 7: Insecure Dependencies

**Description:**

The application may use outdated or vulnerable
third-party Python packages.

**Possible Impact:**

- Application vulnerabilities.
- Unexpected application behavior.
- Potential compromise of the environment.

**Mitigation:**

- Use trusted package sources.
- Keep dependencies updated.
- Review dependency changes.
- Use automated dependency checks when appropriate.

### Threat 8: Invalid Input Attacks

**Description:**

Attackers may submit malformed URLs, extremely long
email content, or unexpected input types.

**Possible Impact:**

- Application errors.
- Unexpected program behavior.
- Resource exhaustion.

**Mitigation:**

- Validate input types.
- Set maximum input lengths.
- Reject malformed input.
- Handle exceptions safely.

## 6. STRIDE Threat Classification

STRIDE is a security framework used to classify
different types of security threats.

| STRIDE Category | Meaning | Project Example |
|-----------------|---------|-----------------|
| Spoofing | Pretending to be someone else | Fake sender identity |
| Tampering | Unauthorized modification | Changing scan records |
| Repudiation | Denying an action | Missing activity records |
| Information Disclosure | Exposing private data | Leaking email content |
| Denial of Service | Making a service unavailable | Excessive requests |
| Elevation of Privilege | Gaining unauthorized permissions | Accessing restricted functions |

## 7. Trust Boundaries

The application has the following trust boundaries:

1. User browser to Flask backend.
2. Flask backend to detection modules.
3. Flask backend to SQLite database.
4. Developer environment to Ollama and Granite.

All information received across these boundaries
must be treated carefully.

User-submitted URLs and email content must always
be considered untrusted.

## 8. Security Controls

The following controls will be implemented:

| Security Control | Purpose |
|------------------|---------|
| Input Validation | Reject invalid input |
| Output Encoding | Prevent XSS |
| Parameterized Queries | Prevent SQL injection |
| Input Size Limits | Reduce resource abuse |
| CSRF Protection | Protect state-changing requests |
| Secret Management | Protect configuration values |
| Safe Error Handling | Avoid exposing internal details |
| Dependency Review | Reduce vulnerable packages |
| Local Processing | Protect email privacy |
| No Automatic URL Fetching | Reduce SSRF risk |

## 9. Security Testing

Security testing will include:

- Empty input testing.
- Invalid URL testing.
- Very long input testing.
- HTML and JavaScript payload testing.
- SQL injection input testing.
- Malformed email testing.
- Unexpected data type testing.
- Database access testing.
- Secret exposure checks.

Only local systems and authorized sample data
will be used.

## 10. Residual Risks

Even after security controls are implemented,
some risks may remain.

Examples:

- New vulnerabilities may appear in dependencies.
- Detection rules may miss new phishing techniques.
- Incorrect risk classifications may occur.
- Misconfigured deployment environments may introduce risks.

These limitations must be documented and reviewed.

## 11. Conclusion

The project will follow secure development practices
to reduce the risk of common application vulnerabilities.

Security must be considered throughout development,
testing, and maintenance.

## 12. Document Status

**Status:** Threat Model Defined

**Next Step:** Implement and verify security controls
during application development.

