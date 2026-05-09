# 🏥 Healthcare Symptom Analyzer - AI-Powered Patient Triage System

An intelligent, automated **AI-driven patient triage and alert system** built with **n8n**. It analyzes patient symptoms, determines severity using rule-based logic + Google Gemini AI, and triggers appropriate real-time actions (Emergency Alerts, SMS, Emails, Logging & Follow-ups).

![Workflow Screenshot](Screenshot%202026-05-09%20221953.png)

## ✨ Features

- **Smart Input Validation** – Ensures required patient data is provided
- **Symptom Processing** – Keyword mapping and urgency scoring with age-based multiplier
- **AI Analysis** – Powered by **Google Gemini 2.5 Flash** for possible conditions, risk assessment & recommendations
- **Intelligent Routing** – Automatically categorizes cases into **Emergency / Critical / Mild / Routine**
- **Multi-Channel Alerts**:
  - Emergency → Hospital webhook + Twilio SMS + Gmail alert
  - Critical → Specialist booking + SMS + Email
  - Mild → Personalized health tips + Patient email report
  - Routine → Summary email + Auto 3-day follow-up scheduling
- **Complete Logging** – All cases logged in Google Sheets with separate sheets per severity
- **End-to-End Automation** – No manual intervention required

## 🛠️ Tech Stack

- **n8n** (Workflow Automation)
- **Google Gemini 2.5 Flash** (AI Analysis)
- **Twilio** (SMS Alerts)
- **Gmail** (Email Notifications)
- **Google Sheets** (Logging & Follow-up Schedule)
- **Webhook** (Patient Data Input)

---

## 🚀 How to Deploy & Use This Workflow

### Prerequisites

- n8n instance (self-hosted or cloud)
- Google Gemini API Key
- Twilio Account SID, Auth Token & Phone Number
- Google Account with Sheets & Gmail access
- (Optional) Hospital/External webhook endpoint

### Setup Steps

#### 1. Clone the Repository

```bash
git clone https://github.com/Tanmay-Dalvi/n8n_healthcare_project.git
cd n8n_healthcare_project
```

#### 2. Import Workflow into n8n

1. Open your n8n instance
2. Go to **Workflows** → Click **Import from File**
3. Upload the file: `healthcare-workflow.json`

#### 3. Configure Credentials

**A. Google Gemini API**
- Open node: `HTTP REQUEST - AI Analysis (Google Gemini)`
- Replace `PASTE_YOUR_GEMINI_API_KEY_HERE` with your actual Gemini API key
- Get key from: https://aistudio.google.com/app/apikey

**B. Twilio**
- Go to **Credentials** in n8n
- Create/Update Twilio credential with your Account SID and Auth Token
- Nodes using it: `TWILIO - Emergency SMS Alert` & `TWILIO - Critical SMS Alert`

**C. Google Services (OAuth2)**
- Set up Google Sheets OAuth2 API credential
- Set up Gmail OAuth2 credential
- Connect them to their respective nodes

#### 4. Update Contact Details (Important)

- Update the phone number in both Twilio nodes (currently set to `+919356943929`)
- Update email addresses in all Gmail nodes (currently set to `tanmaydalvi1223@gmail.com`)

#### 5. Update Webhook URLs (if needed)

- `HTTP REQUEST - Emergency Alert`
- `HTTP REQUEST - Book Specialist`

#### 6. Activate the Workflow

1. Click **Activate** (top right)
2. Copy the Webhook URL from the `WEBHOOK - Patient Input` node

### Testing the Workflow

#### Option 1: Use Test Data
Use the provided pinData (test patient "John Doe" with chest pain)

#### Option 2: Send POST Request

Send a POST request to the webhook URL with the following JSON body:

```json
{
  "patientName": "Rahul Sharma",
  "patientAge": 52,
  "patientGender": "male",
  "symptoms": "chest pain, shortness of breath",
  "symptomDuration": "30 minutes",
  "existingConditions": "hypertension, diabetes",
  "medications": "aspirin, metformin"
}
```

---

## 📁 Project Structure

```
n8n_healthcare_project/
├── README.md
├── healthcare-workflow.json
├── Screenshot 2026-05-09 221953.png
└── (future: docs, improvements)
```

## 🎯 Use Cases

- Clinic / Hospital intake automation
- Telemedicine platforms
- Health tech startups
- Emergency response systems
- Personal health assistant projects

## 🤝 Contributing

Contributions are welcome! Feel free to open issues or submit pull requests to improve this project.

## ⚠️ Disclaimer

This project is for **educational and demonstration purposes only**. It is **not a substitute** for professional medical advice, diagnosis, or treatment. Always consult qualified healthcare professionals for medical decisions.

## 📞 Support & Connect

- If you find this project useful, please give it a ⭐
- Have questions or suggestions? Feel free to open an issue
- Connect on [LinkedIn](https://linkedin.com)

---

Built with ❤️ for better healthcare accessibility