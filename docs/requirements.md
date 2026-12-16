
# Software Requirements Specification (SRS)

## Project: Phishing URL and Email Detector

## 1. Introduction

### 1.1 Purpose

The purpose of this project is to develop a web-based cybersecurity
application that detects potentially suspicious website URLs and
phishing emails.

The application analyzes user-provided information and displays
risk scores, warnings, and explanations.

### 1.2 Intended Users

- Students learning cybersecurity.
- General internet users.
- Cybersecurity beginners.
- Users who want to examine suspicious URLs and emails.

### 1.3 Project Scope

The application will provide two main detection services:

1. Phishing URL Detection.
2. Phishing Email Detection.

It will also provide risk classification, detection explanations,
and scan history.

## 2. Functional Requirements

Functional requirements describe what the application must do.

### FR-01: URL Input

The system must allow users to enter a website URL.

### FR-02: URL Validation

The system must validate the submitted URL before analysis.

It must handle:
- Empty URLs.
- Invalid URL formats.
- Unsupported URL schemes.
- Excessively long input.

### FR-03: URL Feature Extraction

The system must extract useful characteristics, including:

- URL length.
- Domain name.
- Number of subdomains.
- Presence of an IP address.
- Presence of unusual characters.
- Use of HTTPS.
- Suspicious URL patterns.

### FR-04: URL Risk Analysis

The system must analyze extracted URL characteristics
and identify suspicious indicators.

### FR-05: Email Input

The system must allow users to paste an email subject
and email body for analysis.

### FR-06: Email Content Analysis

The system must identify:

- Suspicious keywords.
- Urgent or threatening language.
- Requests for sensitive information.
- Suspicious links.
- Unusual email content patterns.

### FR-07: Email Link Extraction

The system must extract URLs from submitted email content.

Each extracted URL must be analyzed using the URL detection module.

### FR-08: Risk Scoring

The system must generate a risk score between 0 and 100.

### FR-09: Risk Classification

The system must classify results into three categories:

| Score | Classification |
|-------|----------------|
| 0-30 | Low Risk |
| 31-60 | Medium Risk |
| 61-100 | High Risk |

These thresholds are initial project rules and may be
adjusted after testing.

### FR-10: Detection Explanation

The system must explain why a URL or email received
a particular risk classification.

### FR-11: Security Recommendations

The application must provide safety recommendations.

Examples:
- Do not enter passwords on suspicious websites.
- Avoid clicking unknown links.
- Verify the sender through an official communication channel.
- Do not share OTPs or banking information.

### FR-12: Scan History

The system must store previous scan results locally
using SQLite.

The user must be able to view and clear scan history.

Full email contents should not be stored unnecessarily.

### FR-13: Error Handling

The system must display understandable error messages
without exposing internal application details.

## 3. Non-Functional Requirements

Non-functional requirements describe how the system should work.

### NFR-01: Security

- Validate all user inputs.
- Never execute submitted URLs.
- Never automatically open suspicious links.
- Do not collect user passwords.
- Protect application secrets.
- Use parameterized database queries.
- Apply safe error handling.

### NFR-02: Performance

The application should analyze normal URL and email
inputs within a reasonable time on a typical student computer.

### NFR-03: Usability

The interface should be simple and beginner-friendly.

Users should easily understand:
- Where to enter URLs.
- Where to paste emails.
- How to start analysis.
- How to interpret results.

### NFR-04: Reliability

The application should handle invalid inputs and unexpected
errors without crashing.

### NFR-05: Maintainability

The source code should be divided into separate modules
for easier development and maintenance.

### NFR-06: Portability

The application should run on common operating systems
that support Python.

### NFR-07: Privacy

Email content and scan information should remain local.
The application should not transmit submitted information
to external services in the initial version.

## 4. User Requirements

A user should be able to:

1. Open the application in a web browser.
2. Select URL Detection.
3. Enter a website URL.
4. Click the Analyze button.
5. View the risk score.
6. Understand the reasons behind the result.
7. Select Email Detection.
8. Paste an email subject and body.
9. Analyze the email.
10. View suspicious links and indicators.
11. Access previous scan results.
12. Clear scan history.

## 5. Input Specifications

### 5.1 URL Detection Input

| Field | Type | Description |
|-------|------|-------------|
| URL | String | Website address submitted by user |

Example:

https://example.com/login

### 5.2 Email Detection Input

| Field | Type | Description |
|-------|------|-------------|
| Subject | String | Email subject |
| Body | String | Email message content |

Example subject:

Your account will be suspended!

Example body:

Your account requires immediate verification.
Please review the suspicious link included in this message.

All examples are sample data, not real phishing campaigns.

## 6. Output Specifications

### 6.1 URL Detection Output

The application should display:

- Submitted URL.
- Risk score.
- Risk classification.
- Suspicious indicators.
- Security recommendations.

### 6.2 Email Detection Output

The application should display:

- Email analysis result.
- Risk score.
- Risk classification.
- Suspicious keywords.
- Extracted links.
- Link analysis results.
- Security recommendations.

## 7. Risk Classification

The initial classification rules are:

### Low Risk (0-30)

No strong suspicious indicators were detected.

### Medium Risk (31-60)

Some suspicious characteristics were identified.

### High Risk (61-100)

Multiple or significant suspicious characteristics
were identified.

Important: These scores represent the application's
heuristic assessment, not a guarantee that a website
or email is safe or malicious.

## 8. System Constraints

- Python Flask will be used for the backend.
- HTML, CSS, and JavaScript will be used for the frontend.
- SQLite will store scan history.
- The initial detection engine will use rule-based analysis.
- IBM Granite 4.2 will assist with code review and troubleshooting.
- Ollama must run locally for Granite-assisted tasks.
- The detection engine must work without Ollama.
- No suspicious URL will be automatically visited.

## 9. Acceptance Criteria

The project will be accepted when:

1. A valid URL can be submitted.
2. Invalid URL inputs are rejected safely.
3. URL characteristics are extracted correctly.
4. Suspicious URL patterns are identified.
5. Email subject and body can be submitted.
6. Suspicious email indicators are identified.
7. Links can be extracted from email content.
8. A risk score between 0 and 100 is generated.
9. Risk classifications are displayed correctly.
10. Explanations are provided with results.
11. Scan history works correctly.
12. Automated tests pass.
13. Security controls are implemented.
14. Documentation is available on GitHub.

## 10. Known Limitations

- Rule-based detection cannot identify every phishing attack.
- Legitimate URLs may sometimes be flagged.
- New phishing techniques may not match existing rules.
- HTTPS does not guarantee that a website is legitimate.
- Email content analysis cannot fully verify sender identity.
- Risk scores are estimates, not proof of malicious activity.

## 11. Future Enhancements

- Machine learning classification.
- Browser extension integration.
- Advanced email header analysis.
- Threat intelligence integration.
- Additional phishing detection techniques.

## 12. Document Status

**Status:** Requirements Defined

**Next Step:** System Engineer - System Setup Documentation

