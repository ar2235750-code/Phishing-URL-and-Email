
# System Setup Documentation

## Project: Phishing URL and Email Detector

## 1. Introduction

This document explains the hardware and software requirements
and installation steps needed to run the Phishing URL and
Email Detector application.

The project uses Python Flask for the backend and HTML, CSS,
and JavaScript for the frontend.

## 2. Hardware Requirements

Minimum recommended hardware:

| Component | Requirement |
|-----------|-------------|
| Processor | Intel Core i3 or equivalent |
| RAM | 4 GB minimum |
| Storage | 2 GB free space |
| Internet | Required for initial installation |
| Display | 1366 x 768 or higher |

Recommended hardware:

| Component | Requirement |
|-----------|-------------|
| Processor | Intel Core i5 or equivalent |
| RAM | 8 GB or more |
| Storage | 5 GB free space |

Note: IBM Granite through Ollama may require additional
memory and computing resources depending on the model size.

## 3. Software Requirements

| Software | Purpose |
|----------|---------|
| Windows 10/11, Linux, or macOS | Operating system |
| Python 3.11 or newer | Application development |
| VS Code | Code editor |
| Git | Version control |
| GitHub account | Project hosting |
| Web browser | Application access |
| Ollama | Local AI model runtime |
| IBM Granite 4.2 | AI-assisted code review |
| Flask | Backend framework |
| SQLite | Database |

## 4. Required Python Libraries

The project will use:

- Flask
- tldextract
- beautifulsoup4
- pytest

Additional standard Python libraries may be used:

- urllib
- sqlite3
- email
- re
- ipaddress
- os

Standard libraries do not need separate installation.

## 5. Installation Steps

### Step 1: Install Python

Download Python from:

https://www.python.org/downloads/

During Windows installation, enable:

Add Python to PATH

Verify installation:

```bash
python --version
```

### Step 2: Install VS Code

Download VS Code from:

https://code.visualstudio.com/

Install the Python extension.

### Step 3: Install Git

Download Git from:

https://git-scm.com/downloads

Verify installation:

```bash
git --version
```

### Step 4: Clone the GitHub Repository

Open a terminal and run:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Move into the project directory:

```bash
cd Phishing-URL-Email-Detector
```

Replace the repository URL with your actual GitHub repository URL.

### Step 5: Create a Virtual Environment

Run:

```bash
python -m venv venv
```

Activate it on Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

If activation is blocked, use Command Prompt:

```cmd
venv\Scripts\activate.bat
```

### Step 6: Install Dependencies

Install project dependencies:

```bash
pip install flask tldextract beautifulsoup4 pytest
```

Once requirements.txt is available, use:

```bash
pip install -r requirements.txt
```

### Step 7: Install Ollama

Download Ollama from:

https://ollama.com/download

Verify installation:

```bash
ollama --version
```

### Step 8: Download IBM Granite Model

Use the following command after confirming
the available Granite 4.2 model tag:

```bash
ollama pull YOUR_GRANITE_MODEL_TAG
```

The exact model tag will be documented in the AI
Engineer section after verification.

### Step 9: Run the Application

After the Developer role creates the application:

```bash
python app.py
```

Open the following address in your browser:

```text
http://127.0.0.1:5000
```

## 6. Environment Configuration

Application configuration should be stored separately
from source code.

Sensitive values must never be committed to GitHub.

Example:

```text
SECRET_KEY=your-local-secret
DATABASE_PATH=instance/scans.db
```

Do not use the example secret in a real deployment.

## 7. Database Setup

The project uses SQLite.

The database will store scan history and related
detection information.

The database file will be created locally when
the application initializes.

The database should not be uploaded to GitHub
if it contains user-submitted information.

## 8. Troubleshooting

### Problem: Python is not recognized

Solution:
- Verify Python installation.
- Add Python to PATH.
- Restart the terminal.

### Problem: Flask module not found

Solution:

```bash
pip install flask
```

### Problem: Virtual environment activation fails

Solution:
- Check the environment folder.
- Try Command Prompt activation.
- Verify the Python installation.

### Problem: Ollama command not found

Solution:
- Verify Ollama installation.
- Restart the terminal.
- Check whether Ollama is available in PATH.

### Problem: Port 5000 is already in use

Solution:
- Stop the application using the port.
- Or configure Flask to use another available port.

## 9. Security Recommendations

- Keep Python and dependencies updated.
- Never commit passwords or API keys.
- Do not upload private email samples.
- Use a virtual environment.
- Do not automatically visit submitted URLs.
- Use only authorized test data.
- Do not expose the development server publicly.

## 10. Setup Completion Checklist

- [ ] Python installed.
- [ ] VS Code installed.
- [ ] Git installed.
- [ ] Repository cloned.
- [ ] Virtual environment created.
- [ ] Dependencies installed.
- [ ] Ollama installed.
- [ ] Granite model configured.
- [ ] Application starts successfully.

## 11. Document Status

**Status:** System Requirements and Setup Defined

**Next Step:** Solution Architect - Architecture Documentation

