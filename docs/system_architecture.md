
# FraudGuard AI V5 - System Architecture

## 1. Project Overview

FraudGuard AI is an AI-powered Digital Arrest and UPI
Fraud Detection System that combines machine learning
with contextual cybersecurity rules.

## 2. Problem Statement

Cybercriminals use fake identities, legal threats,
fraudulent payment requests and phishing messages to
manipulate users into transferring money or revealing
confidential information.

## 3. System Objectives

- Identify suspicious messages and written call transcripts.
- Detect potential digital arrest and UPI fraud.
- Provide understandable fraud warnings.
- Improve regional-language accessibility.
- Assist users with cybercrime incident reporting.

## 4. System Architecture

```mermaid
flowchart TD
    A[User Input] --> B[Input Validation]
    B --> C[Text Preprocessing]
    C --> D[Machine Learning]
    C --> E[Cybersecurity Rules]
    D --> F[Unified V4 Decision Engine]
    E --> F
    F --> G[Fraud Risk Assessment]
    G --> H[Safety Recommendations]
    H --> I[Incident Reporting]
```

The above diagram represents the core message
analysis workflow.

## 5. Main Application Modules

- Message and written call analysis
- UPI payment security
- Screenshot text extraction
- Offline regional-language translation
- Website URL analysis
- Email phishing analysis
- Cybercrime incident reporting

URL analysis follows a separate structural assessment
path.

## 6. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| Streamlit | User interface |
| Scikit-learn | Machine learning |
| TF-IDF | Text feature extraction |
| Logistic Regression | Fraud classification |
| Tesseract OCR | Screenshot text extraction |
| ONNX Runtime | Offline translation inference |
| Pytest | Automated software testing |

## 7. Unified V4 Decision Policy

The decision engine combines machine learning
scores with contextual cybersecurity indicators.

The system provides three possible decisions:

- Low Risk
- Manual Review
- Fraud Alert

## 8. System Limitations

- Synthetic dataset requires real-world validation.
- Live call monitoring is not implemented.
- Website ownership cannot be verified.
- UPI account ownership cannot be verified.
- Incident reports are not official police complaints.

## 9. Architecture Review and Verification

Reviewer: SWATHI P R
Assigned role: System Architecture and Integration

### 9.1 Files to Review

- app.py
  Main application entry point and Streamlit integration.

- core/preprocessing.py
  Text preprocessing, normalization and input validation.

- core/unified_detector.py
  Integration of machine learning and cybersecurity rules.

- ml/predict.py
  Fraud classification and model prediction.

- security/scam_patterns.py
  Contextual fraud indicators and security rules.

- security/upi_checker.py
  UPI transaction security assessment.

- security/url_checker.py
  Suspicious URL analysis.

- security/email_checker.py
  Email phishing assessment.

- security/reporting.py
  Cybercrime incident report generation.

- START_FRAUDGUARD.bat
  Application startup and environment configuration.

### 9.2 Architecture Findings to Verify

- The application follows a modular architecture.

- Streamlit provides the user interface.

- Machine learning and cybersecurity rules operate
  together to identify potential fraud.

- The Unified V4 decision engine supports low-risk,
  manual-review and fraud-alert decisions.

- OCR and offline translation extend the existing
  English-language fraud detection pipeline.

- URL analysis uses a separate structural
  assessment module.

- The reporting module generates downloadable
  incident summaries.

- The application can run locally without requiring
  a paid API or cloud infrastructure.

### 9.3 Functional Verification

| Feature | Expected Result | Actual Result |
|---|---|---|
| Application startup | Dashboard loads | Pending |
| Digital arrest detection | Fraud warning | Pending |
| Legitimate message | No explicit fraud alert | Pending |
| UPI fraud detection | Payment warning | Pending |
| Screenshot OCR | Text extraction | Pending |
| Kannada translation | English translation | Pending |
| URL analysis | Security warning | Pending |
| Email analysis | Phishing warning | Pending |
| Incident reporting | Downloadable report | Pending |
| Interface modes | Simple and Technical modes | Pending |

### 9.4 Individual Contribution

Assigned responsibilities:

- Review the system architecture.
- Document the application workflow.
- Examine module integration.
- Perform functional verification.
- Identify architectural limitations.
- Maintain system architecture documentation.

### 9.5 Conclusion

FraudGuard AI V5 uses a modular architecture
that integrates machine learning, cybersecurity,
OCR, offline translation and incident reporting.

The modular design supports maintainability
and future system expansion.
