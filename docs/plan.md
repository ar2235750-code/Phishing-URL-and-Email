
# Project Plan: Phishing URL and Email Detector

## 1. Project Overview

**Project Name:** Phishing URL and Email Detector

**Project Type:** Cybersecurity / Web Application

**Project Purpose:**
To develop a web-based cybersecurity application that analyzes
website URLs and email messages to identify suspicious patterns
that may indicate phishing attacks.

The application will help users understand potential phishing
threats by displaying risk scores, warnings, and explanations.

## 2. Problem Statement

Phishing is a common cyberattack in which attackers use fake
websites and emails to trick users into sharing sensitive
information.

Many users cannot easily distinguish between legitimate and
fraudulent websites or emails.

This project aims to provide a simple detection tool that
analyzes URLs and email content and identifies suspicious
characteristics.

## 3. Project Objectives

1. Analyze website URLs for suspicious characteristics.
2. Detect phishing indicators in email messages.
3. Generate a risk score between 0 and 100.
4. Display understandable explanations for detection results.
5. Provide security recommendations to users.
6. Maintain a history of previous scans.
7. Follow secure coding and input validation practices.
8. Create a well-documented GitHub project.

## 4. Project Scope

### 4.1 Included Features

- URL analysis and validation.
- Detection of suspicious domain patterns.
- Detection of IP-based URLs.
- Identification of unusual URL characters.
- Email subject and body analysis.
- Detection of suspicious keywords.
- Identification and analysis of links in emails.
- Risk scoring system.
- Low, Medium, and High risk classification.
- Explanation of suspicious indicators.
- Basic web dashboard.
- Local scan history using SQLite.
- Automated testing.
- AI-assisted code review using IBM Granite 4.2 through Ollama.

### 4.2 Excluded from Initial Version

- Automatic deletion of phishing emails.
- Sending emails or interacting with external mailboxes.
- Automatically opening suspicious websites.
- Collecting user passwords.
- Real-time enterprise threat monitoring.
- Automatic blocking of websites.
- Mandatory Chrome browser extension.

These features may be considered in future versions.

## 5. Technology Stack

| Component | Technology |
|-----------|------------|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python Flask |
| URL Analysis | urllib, tldextract |
| Email Analysis | Python email, BeautifulSoup |
| Database | SQLite |
| AI Code Review | IBM Granite 4.2 |
| Local AI Runtime | Ollama |
| Testing | Pytest |
| Version Control | Git and GitHub |
| CI/CD | GitHub Actions |

## 6. Development Timeline

| Phase | Task | Duration |
|-------|------|----------|
| 1 | Project planning | 1 day |
| 2 | Environment setup | 1 day |
| 3 | URL detection module | 2 days |
| 4 | Email detection module | 2 days |
| 5 | Frontend and backend integration | 2 days |
| 6 | SQLite integration | 1 day |
| 7 | Testing and security review | 2 days |
| 8 | Documentation and GitHub upload | 1 day |

**Estimated Total Duration: 12 Days**

## 7. Team Responsibilities

### Project Manager
- Define project scope.
- Manage development timeline.
- Track project progress.
- Identify project risks.

### Business Analyst
- Define functional requirements.
- Define non-functional requirements.
- Document user expectations.

### System Engineer
- Define hardware and software requirements.
- Prepare installation instructions.

### Solution Architect
- Design application architecture.
- Define data flow and API structure.

### Security Engineer
- Identify security threats.
- Recommend security controls.
- Prepare the threat model.

### Developer
- Implement the frontend.
- Develop the backend.
- Implement URL and email detection.

### AI Engineer
- Integrate IBM Granite 4.2 through Ollama
  for code review and troubleshooting.

### QA Engineer
- Prepare test cases.
- Test detection modules.
- Identify and report bugs.

### DevOps Engineer
- Configure GitHub Actions.
- Manage dependencies.
- Configure CI/CD.

### Technical Writer
- Prepare README and user documentation.
- Document setup and usage instructions.

### Presenter
- Prepare presentation outline.
- Prepare viva questions and answers.

## 8. Project Risks and Mitigation

| Risk | Mitigation |
|------|------------|
| False positives | Explain detection indicators and limitations. |
| False negatives | Use multiple detection rules and test cases. |
| Invalid user input | Implement input validation. |
| Malicious URLs | Never automatically open submitted URLs. |
| Email privacy | Avoid unnecessary storage of email content. |
| Dependency issues | Use a requirements.txt file. |
| Ollama unavailable | Keep detection independent of Granite. |
| Limited training data | Begin with rule-based detection. |
| Application errors | Use safe error handling and automated tests. |

## 9. Security and Ethical Guidelines

- This project is strictly for defensive cybersecurity.
- Test only on owned systems and authorized sample data.
- Do not collect real passwords or authentication tokens.
- Do not execute suspicious URLs.
- Do not download files from submitted URLs.
- Validate and sanitize user input.
- Protect application secrets.
- Do not claim that detection is 100% accurate.
- Clearly communicate the limitations of the application.

## 10. Project Deliverables

1. Working phishing URL detection module.
2. Working phishing email detection module.
3. Web-based user interface.
4. Backend API.
5. SQLite database integration.
6. IBM Granite code review script.
7. Automated test suite.
8. Security documentation.
9. README.md file.
10. MIT License.
11. GitHub repository.
12. Presentation and viva preparation.

## 11. Success Criteria

The project will be considered complete when:

- Users can submit URLs for analysis.
- Users can submit email content for analysis.
- The application generates risk scores.
- Detection results include understandable explanations.
- Invalid inputs are handled safely.
- Automated tests execute successfully.
- Setup instructions are documented.
- The project can be uploaded to GitHub.
- Known limitations are documented honestly.

## 12. Future Scope

Possible future improvements include:

- Machine learning-based phishing classification.
- Chrome browser extension.
- Advanced email header analysis.
- Integration with trusted threat intelligence services.
- More advanced detection reports.
- Support for additional email formats.

## 13. Project Status

**Current Status:** Planning Completed

**Next Step:** Business Analyst - Requirements Documentation

