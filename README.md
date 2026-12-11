# 🧾 AI Invoice Processing & Finance Operations Assistant

An AI-powered invoice processing application built with **Python, Streamlit, Google Gemini, and SQLite**. It extracts structured information from invoices, supports human review and approval workflows, tracks payment status, and provides finance dashboards and exportable reports.

🌐 **Live Demo:** [AI Invoice Processing](https://aiinvoiceprocessing-varshathakur.streamlit.app/)

## 🚀 Features

### 1. AI-Powered Invoice Extraction
- Upload PDF, PNG, and JPEG invoices.
- Extract PDF text and tables locally using `pdfplumber` and `pypdf`.
- Use Google Gemini for structured invoice extraction.
- Process scanned PDFs and invoice images using Gemini vision capabilities.
- Extract vendor details, GSTIN, invoice number, dates, currency, totals, and line items.

### 2. Invoice Review & Validation
- Review and edit extracted invoice information before saving.
- Validate required fields and invoice dates.
- Perform basic GSTIN format checks.
- Check subtotal, tax, and total arithmetic.
- Detect duplicate invoices using file hashes and normalized vendor/invoice identifiers.

### 3. Finance Operations
- Human approval and rejection workflow.
- Track paid and unpaid invoices.
- Maintain invoice activity and audit history.
- Suggest approval lanes based on configurable INR thresholds.

### 4. Finance Dashboard
- View invoice totals grouped by currency.
- Monitor pending approvals.
- Track unpaid balances and overdue invoices.
- View upcoming payment due dates.
- Ask questions about selected invoice records.

### 5. Reports & Export
- Export invoice data to Excel workbooks.
- Export invoice records as CSV files.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| Streamlit | Interactive web application |
| Google Gemini API | AI-based invoice extraction and Q&A |
| pdfplumber | PDF text and table extraction |
| pypdf | PDF validation and fallback extraction |
| SQLite | Local database storage |
| SQLAlchemy | Database models and operations |
| Pandas | Data processing |
| OpenPyXL | Excel report generation |
| Git & GitHub | Version control and project hosting |
| Streamlit Community Cloud | Application deployment |

## 🏗️ Project Structure

```text
AI_Invoice_Processing/
│
├── app.py
├── config.py
├── db.py
├── services.py
├── requirements.txt
├── README.md
│
├── tests/
│   ├── test_config.py
│   ├── test_database.py
│   └── test_services.py
│
├── data/
├── .streamlit/
│
├── PROJECT_SETUP_GUIDE.html
├── PROJECT_ARCHITECTURE_PRESENTATION.html
└── GIT_SETUP_GUIDE.html
```

## ⚙️ Local Installation

### Prerequisites
- Python 3.11 or newer
- Git
- Google Gemini API key

### 1. Clone the repository

```bash
git clone https://github.com/thakurvarsha0109-tech/AI_Invoice_Processing.git
cd AI_Invoice_Processing
```

### 2. Create a virtual environment

**Windows PowerShell:**

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-4-hydrogen
APP_PASSWORD=your_demo_password
APP_TIMEZONE=Asia/Kolkata
APPROVAL_MANAGER_LIMIT_INR=10000
APPROVAL_FINANCE_LIMIT_INR=50000
SQLITE_PATH=./data/invoices.db
```

Never commit `.env` or expose API keys publicly.

### 5. Run the application

```bash
python -m streamlit run app.py
```

Open the local URL provided by Streamlit, usually:

`http://localhost:8501`

Sign in using the configured `APP_PASSWORD`.

## ☁️ Deployment

The application is deployed using **Streamlit Community Cloud**.

- Repository: [GitHub Repository](https://github.com/thakurvarsha0109-tech/AI_Invoice_Processing)
- Branch: `main`
- Entry point: `app.py`
- Live application: [Open AI Invoice Processing](https://aiinvoiceprocessing-varshathakur.streamlit.app/)

Configure the following values under Streamlit Cloud → App Settings → Secrets:

```toml
GEMINI_API_KEY = "your_gemini_api_key"
GEMINI_MODEL = "gemini-4-hydrogen"
APP_PASSWORD = "your_demo_password"
APP_TIMEZONE = "Asia/Kolkata"
APPROVAL_MANAGER_LIMIT_INR = "10000"
APPROVAL_FINANCE_LIMIT_INR = "50000"
SQLITE_PATH = "/tmp/invoices.db"
```

Keep all credentials in Streamlit Secrets, never in GitHub.

## 🧪 Running Tests

Run the unit tests:

```bash
python -m unittest discover -s tests -v
```

Check Python syntax:

```bash
python -m compileall -q app.py config.py db.py services.py tests
```

The tests mock Gemini requests and do not require a live API key.

## 🔐 Security & Limitations

- Use synthetic invoice documents only. Do not upload confidential or real financial documents.
- Invoice content is sent to Google Gemini when AI extraction is requested.
- Original uploaded documents and extracted raw text are not stored by the application.
- SQLite on Streamlit Community Cloud uses temporary storage and may be reset after restarts or rebuilds.
- The application uses a shared demo password, not individual user accounts.
- GSTIN validation checks basic format only; it does not verify GST registration against government portals.
- Approval lanes are demo suggestions, not official financial authorization.
- The application does not initiate payments or provide accounting or tax advice.

This project is intended for educational, demonstration, and portfolio purposes. It is not a production accounting or financial management system.

## 👩‍💻 Author

**Varsha Thakur**

B.Tech Computer Science Engineering — Artificial Intelligence & Machine Learning

- GitHub: [@thakurvarsha0109-tech](https://github.com/thakurvarsha0109-tech)
- Project Repository: [AI Invoice Processing](https://github.com/thakurvarsha0109-tech/AI_Invoice_Processing)
- Live Demo: [Streamlit Application](https://aiinvoiceprocessing-varshathakur.streamlit.app/)

---

⭐ If you find this project interesting, feel free to explore the repository and try the live demo using synthetic invoice data.
