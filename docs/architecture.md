
# System Architecture
## Project: Phishing URL and Email Detector

## 1. Introduction

This document describes the technical architecture of the
Phishing URL and Email Detector.

It explains how the frontend, backend, detection engine,
and database communicate with each other.

The application follows a simple modular architecture
so that each component can be developed and tested separately.

## 2. System Architecture Overview

The application consists of four main components:

1. Frontend - Accepts user input and displays results.
2. Backend - Processes requests and manages application logic.
3. Detection Engine - Analyzes URLs and email content.
4. Database - Stores scan history.

### Technologies

| Component | Technology |
|-----------|------------|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python Flask |
| URL Detection | Python |
| Email Detection | Python |
| Database | SQLite |
| AI Code Review | IBM Granite 4.2 through Ollama |

## 3. High-Level Architecture Diagram

The following diagram shows how the main components
communicate.

```mermaid
flowchart TD
    A[User] --> B[Web Interface]
    B --> C[Flask Backend]

    C --> D{Select Analysis Type}

    D --> E[URL Detection Module]
    D --> F[Email Detection Module]

    F --> E

    E --> G[Detection Engine]
    G --> H[Risk Scoring]

    H --> I[Result Explanation]
    I --> J[Display Results]

    C --> K[SQLite Database]
    K --> C

    J --> B
```

## 4. URL Detection Architecture

The URL detection module analyzes website addresses
to identify suspicious characteristics.

### Processing Steps

1. Receive URL from the user.
2. Validate the URL format.
3. Extract URL components.
4. Identify suspicious characteristics.
5. Calculate the risk score.
6. Classify the result.
7. Generate an explanation.
8. Return the result to the frontend.

### URL Detection Diagram

```mermaid
flowchart TD
    A[User Enters URL] --> B[URL Validation]
    B --> C{Valid Input?}

    C -->|No| D[Return Safe Error]
    C -->|Yes| E[Extract URL Features]

    E --> F[Analyze Domain]
    E --> G[Check IP Address]
    E --> H[Check Special Characters]
    E --> I[Check URL Length]
    E --> J[Check HTTPS]

    F --> K[Rule-Based Analysis]
    G --> K
    H --> K
    I --> K
    J --> K

    K --> L[Calculate Risk Score]
    L --> M[Classify Risk]
    M --> N[Generate Explanation]
    N --> O[Display Result]
```

### URL Features

The detection engine will examine:

- Total URL length.
- Domain structure.
- Number of subdomains.
- IP address usage.
- Unusual characters.
- Suspicious words in the URL.
- HTTPS usage.

Important: HTTPS alone does not establish whether
a website is legitimate or malicious.

## 5. Email Detection Architecture

The email detection module analyzes the subject
and body of an email.

### Processing Steps

1. Receive email subject and body.
2. Validate input.
3. Analyze suspicious keywords.
4. Identify urgent or threatening language.
5. Detect requests for sensitive information.
6. Extract links from the email.
7. Send extracted links to the URL detection module.
8. Calculate an overall email risk score.
9. Generate explanations.
10. Display the result.

### Email Detection Diagram

```mermaid
flowchart TD
    A[User Pastes Email] --> B[Input Validation]
    B --> C[Extract Subject and Body]

    C --> D[Keyword Analysis]
    C --> E[Urgency Analysis]
    C --> F[Sensitive Information Requests]
    C --> G[Extract Email Links]

    G --> H[URL Detection Module]

    D --> I[Email Risk Analysis]
    E --> I
    F --> I
    H --> I

    I --> J[Calculate Email Risk Score]
    J --> K[Generate Explanation]
    K --> L[Display Results]
```

## 6. Risk Scoring Architecture

The application will use a rule-based scoring system
in its initial version.

Each suspicious characteristic can contribute
to the overall risk score.

### Risk Categories

| Risk Score | Classification |
|------------|----------------|
| 0-30 | Low Risk |
| 31-60 | Medium Risk |
| 61-100 | High Risk |

### Scoring Process

1. Analyze the submitted input.
2. Identify suspicious indicators.
3. Assign weights to indicators.
4. Combine the scores.
5. Limit the final score to 0-100.
6. Assign a risk category.

The exact indicator weights will be defined and tested
during development.

### Important Considerations

- A high score does not prove that a URL is malicious.
- A low score does not guarantee safety.
- Detection rules may produce false positives.
- New phishing techniques may bypass existing rules.

## 7. Database Architecture

The application will use SQLite as its local database.

The database will maintain information about previous scans.

### Database Table: scan_history

| Column | Data Type | Description |
|--------|-----------|-------------|
| id | INTEGER | Primary key |
| scan_type | TEXT | URL or EMAIL |
| input_summary | TEXT | Short input summary |
| risk_score | INTEGER | Score from 0-100 |
| risk_level | TEXT | Low, Medium, High |
| reasons | TEXT | Detection explanations |
| created_at | DATETIME | Scan timestamp |

### Database Design Diagram

```mermaid
erDiagram
    SCAN_HISTORY {
        INTEGER id PK
        TEXT scan_type
        TEXT input_summary
        INTEGER risk_score
        TEXT risk_level
        TEXT reasons
        DATETIME created_at
    }
```

### Database Security

- Use parameterized SQL queries.
- Do not store passwords.
- Avoid storing complete email messages.
- Store only necessary scan information.
- Do not store sensitive authentication information.
- Keep the database file out of the public GitHub repository.

## 8. API Architecture

The Flask backend will provide API endpoints
for communication with the frontend.

### API Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | / | Display dashboard |
| POST | /api/analyze-url | Analyze a URL |
| POST | /api/analyze-email | Analyze an email |
| GET | /api/history | Retrieve scan history |
| DELETE | /api/history | Clear scan history |

### 8.1 URL Analysis API

**Endpoint:**

POST /api/analyze-url

Example request:

```json
{
  "url": "https://example.com/login"
}
```

Expected response structure:

```json
{
  "success": true,
  "risk_score": 15,
  "risk_level": "Low",
  "reasons": [
    "No major suspicious indicators were detected."
  ]
}
```

The above is an illustrative response, not an actual
test result.

### 8.2 Email Analysis API

**Endpoint:**

POST /api/analyze-email

Example request:

```json
{
  "subject": "Account verification required",
  "body": "Please review your account information."
}
```

Expected response structure:

```json
{
  "success": true,
  "risk_score": 45,
  "risk_level": "Medium",
  "reasons": [
    "A suspicious urgency pattern was detected."
  ],
  "extracted_links": []
}
```

The above is an illustrative response, not an actual
test result.

### 8.3 History API

**Endpoint:**

GET /api/history

Purpose:

Retrieve previously saved scan records.

### 8.4 Clear History API

**Endpoint:**

DELETE /api/history

Purpose:

Delete locally stored scan history.

The endpoint must require appropriate request protection
and must not be exposed as an unrestricted public service.

## 9. Proposed Project Module Structure

The application will follow this structure:

```text
Phishing-URL-Email-Detector/
│
├── app.py
├── config.py
├── requirements.txt
├── .gitignore
├── README.md
├── SECURITY.md
│
├── detector/
│   ├── __init__.py
│   ├── url_detector.py
│   ├── email_detector.py
│   └── risk_scorer.py
│
├── templates/
│   └── index.html
│
├── static/
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── script.js
│
├── database/
│   ├── __init__.py
│   └── db.py
│
├── ai/
│   └── granite_review.py
│
├── tests/
│   ├── test_url_detector.py
│   ├── test_email_detector.py
│   └── test_risk_scorer.py
│
├── docs/
│   ├── plan.md
│   ├── requirements.md
│   ├── system-setup.md
│   ├── architecture.md
│   ├── threat-model.md
│   ├── granite-report.md
│   ├── test-report.md
│   └── user-guide.md
│
└── .github/
    └── workflows/
        └── ci.yml
```

This is the proposed structure. Files will be created
gradually during their respective engineering stages.

## 10. AI Code Review Architecture

IBM Granite 4.2 will be used through Ollama.

Its purpose will be:

- Review source code.
- Identify possible coding mistakes.
- Suggest improvements.
- Explain errors.
- Assist with troubleshooting.

### AI Review Diagram

```mermaid
flowchart TD
    A[Developer] --> B[Source Code]
    B --> C[Granite Review Script]
    C --> D[Ollama]
    D --> E[IBM Granite 4.2]
    E --> F[Review Suggestions]
    F --> G[Developer Checks Suggestions]
    G --> H[Manual Code Changes]
    H --> I[Run Tests]
```

Important:

- Granite will not make automatic production changes.
- Developer approval is required for suggestions.
- Do not send secrets, passwords, or private user data
  to the AI model.
- The main detection application must work without Ollama.

## 11. Security Architecture

The application will follow defensive security practices.

### Input Security

- Validate URL formats.
- Limit input length.
- Validate email content.
- Reject unsupported input types.
- Handle malformed input safely.

### URL Security

- Never automatically open submitted URLs.
- Never execute submitted URLs.
- Do not download remote files.
- Do not follow redirects.
- Treat submitted URLs as untrusted data.

### Database Security

- Use parameterized queries.
- Avoid storing sensitive information.
- Protect the database file.
- Restrict access to scan history.

### Application Security

- Protect secret keys.
- Use safe error messages.
- Avoid exposing debug information in production.
- Apply CSRF protection to browser-based state-changing requests.
- Keep dependencies updated.

## 12. Architecture Limitations

- Initial detection is rule-based.
- The application does not guarantee detection of every phishing attack.
- It does not verify the identity of every website owner.
- It does not automatically block malicious websites.
- It does not access users' private email accounts.
- It does not perform live website inspection.
- Granite is optional and separate from detection.

## 13. Future Architecture Improvements

Possible future improvements:

1. Machine learning-based classification.
2. Chrome browser extension.
3. Advanced email header analysis.
4. Threat intelligence integration.
5. More advanced reporting.
6. Additional detection modules.

## 14. Document Status

**Status:** Architecture Designed

**Next Step:** Security Engineer - Threat Modeling and SECURITY.md

