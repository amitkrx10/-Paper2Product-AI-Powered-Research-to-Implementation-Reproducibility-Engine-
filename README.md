# 🚀 Paper2Product AI
### AI-Powered Research-to-Code Reproduction & Verification Platform

**Turning Research Papers into Executable, Testable, and Verifiable Implementations.**

## 📌 Overview

Research papers contain valuable algorithms, methodologies, and experimental results, but reproducing them in working code is often complex, time-consuming, and error-prone.

**Paper2Product AI** is an AI-powered platform designed to bridge the gap between academic research and practical implementation.

It analyzes uploaded research papers, extracts their technical specifications, generates implementation plans, produces executable code, runs experiments, and evaluates whether the obtained results match the findings reported in the original research.

Our goal is to make research reproduction more accessible, automated, transparent, and reliable.

## ✨ Key Features

- **Research Paper Analysis:** Extracts methodologies, datasets, hyperparameters, evaluation metrics, and reported results from PDF documents.
- **AI-Powered Planning:** Converts extracted research information into structured implementation plans.
- **Automated Code Generation:** Generates executable implementation code based on approved specifications.
- **Code Validation & Repair:** Performs static checks, automated testing, and bounded error-repair attempts.
- **Sandbox Execution:** Executes generated implementations in a controlled local subprocess environment.
- **Performance Evaluation:** Calculates actual performance metrics from experiment predictions.
- **Reproducibility Verification:** Compares measured results against reported research findings.
- **Transparent Reporting:** Provides execution logs, code changes, experiment metrics, and downloadable project reports.

## ⚙️ How It Works

1. **Upload Research Paper:** Upload a research paper in PDF format.
2. **Extract Specifications:** The system identifies important research details and supporting evidence.
3. **Approve Research Specification:** Review and correct the extracted information.
4. **Generate Implementation Plan:** Create a structured plan with datasets, methods, and assumptions.
5. **Generate Code:** AI generates the implementation based on the approved plan.
6. **Test & Execute:** Validate and execute the generated code.
7. **Evaluate Results:** Calculate performance metrics and compare them with the original research.
8. **Generate Report:** View reproducibility status and download execution evidence.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, FastAPI |
| AI Integration | Google Gemini API |
| PDF Processing | PyMuPDF, PyPDF |
| Machine Learning | Scikit-learn, NumPy |
| Data Validation | Pydantic |
| Testing | Pytest |
| Execution | Local Sandbox |
| Database | SQLite |

## 🚀 Installation & Setup

### Prerequisites
- Python 3.10 or above
- Git
- Internet connection for dependency installation

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/paper2product-ai.git
```

### 2. Navigate to the Project

```bash
cd paper2product-ai/paper2product
```

### 3. Run the Application (Windows)

Double-click:

`START_WINDOWS.bat`

Alternatively, run:

```bash
python run.py
```

The launcher creates a virtual environment, installs dependencies, and starts the application.

### 4. Open the Application

Visit:

http://127.0.0.1:8000

## 🔑 AI Configuration

The application supports two modes:

**DEMO MODE**
- Works without an API key.
- Uses a bundled synthetic Fisher LDA and Iris dataset demonstration.
- Demonstrates the research-to-code workflow.

**LIVE GEMINI MODE**
- Uses the Google Gemini API.
- Supports AI-assisted research extraction, planning, code generation, and repair.
- Requires a valid Gemini API key.

To enable LIVE mode:

1. Create a Gemini API key through Google AI Studio.
2. Open the `.env` file inside the `paper2product` folder.
3. Add:

```env
GEMINI_API_KEY=your_api_key_here
```

4. Save the file and restart the application.

**Never upload your `.env` file or API keys to GitHub.**

## 🧪 Testing

Run the automated test suite:

```bash
python run.py --test
```

Alternatively, from the backend directory:

```bash
python -m pytest -q
```

## 📊 Reproducibility Results

The platform classifies experiment outcomes into four categories:

- **Reproduced:** Comparable measured metrics meet the configured reproduction threshold.
- **Partially Reproduced:** Some results match, but differences or verification gaps remain.
- **Not Reproduced:** Measured results fall outside the configured tolerance.
- **Unable to Verify:** The experiment cannot be validly evaluated.

Reproduction status is determined from executed code and independently calculated metrics, not simply from AI-generated responses.

## 🔒 Security & Reliability

- API keys are kept outside the source code.
- PDF uploads are subject to size and page limits.
- Generated code undergoes validation before execution.
- Execution uses time and output limits.
- Automated repair attempts are bounded.
- Exported project files are scrubbed of secrets.

**Note:** The local subprocess sandbox has execution limits but is not a complete network or filesystem security boundary. Only run research papers and generated code you trust.

## 🔮 Future Scope

- Support for additional research domains and algorithms.
- Broader dataset integrations.
- Advanced reproducibility benchmarking.
- More evaluation methods for different machine learning tasks.
- Improved automated debugging and code optimization.
- Cloud-based isolated execution.

## 🎯 Hackathon Track

**AI & Developer Tools**

Paper2Product AI aims to transform how researchers and developers turn academic research into practical, executable, and verifiable solutions.

---

**Built with ❤️ for innovation and research reproducibility.**


## Screenshots
<img width="1381" height="828" alt="image" src="https://github.com/user-attachments/assets/bf406cf1-83e5-4537-b926-5ac903ce417d" />
<img width="1375" height="855" alt="image" src="https://github.com/user-attachments/assets/a7a408e3-a02d-46d8-bb7a-a5074e80daf3" />
<img width="1402" height="546" alt="image" src="https://github.com/user-attachments/assets/9ada7396-b2b2-4761-aa02-97b41c9aefa9" />
<img width="1387" height="856" alt="image" src="https://github.com/user-attachments/assets/baf5b73d-adc0-416c-b085-c38ed7551140" />


