# Build Prompt: Conversational AI Virtual Health Assistant for Patient Triage
**TCS AI Friday Season 3 — Hackathon Problem Statement**
_Source folder for all code: `C:\Users\GenAIKOCVISUSR33\Documents\test_t3`_

---

## 1. Problem Statement (Verbatim from AI Friday Season 3 Problem Sheet)

### Title
**Conversational AI Virtual Health Assistant for Patient Triage**

### Business Situation

A regional healthcare network operates multiple clinics and a telehealth platform serving diverse patient populations. Patients seek symptom assessments via phone or online portals. Nurses and clinicians manage triage but face capacity constraints. The network wants to deploy an AI-powered virtual assistant to handle common queries, provide preliminary guidance, and escalate urgent cases to staff. This improves access, reduces wait times, and ensures appropriate care routing.

### Current Challenges and Business Impact

| Current Challenge | Business / Delivery Impact |
|---|---|
| High volume of patient inquiries with symptom variability | Extended wait times and patient dissatisfaction |
| Limited conversational capabilities in existing symptom checkers | Inaccurate triage and increased clinician workload |
| Lack of integration with patient records and appointment systems | Fragmented patient experience and inefficient scheduling |
| Need to comply with healthcare data privacy regulations | Constraints on data handling and system deployment |

### Constraints (from Problem Statement)

- Must comply with HIPAA and regional healthcare privacy laws
- Must integrate securely with EHR and appointment scheduling APIs
- Must provide audit trails for all interactions
- Must ensure accessibility for diverse patient demographics

### Data Considerations (from Problem Statement)

The following data types are relevant to this problem:

- Symptom and condition taxonomies
- Anonymized historical patient query logs
- EHR metadata
- Appointment scheduling APIs
- Privacy-preserving data handling protocols
- Synthetic patient interaction data for training and testing

> **Important:** Use synthetic or anonymized data only. Ensure data quality and relevance to the problem context. No real patient data may be used.

### Solution Expectations (from Problem Statement)

Build an **interactive web chatbot** that:
1. Engages patients to collect symptom information conversationally
2. Provides AI-driven triage recommendations with explanations
3. Enables appointment booking via integration with scheduling systems
4. Surfaces a **clinician dashboard** that displays escalated cases and interaction summaries

**Deliverables** (as stated in problem sheet):
- Working prototype demonstrating triage accuracy and reduced wait times
- User guide
- Technical documentation

> _"Feel free to explore creative solutions that align with the problem context and objectives."_ — Problem Statement

---

## 2. Hackathon Context and Rules (from TCS AI Fridays Participant Handbook v1.0)

### Event Format
- **Match Time**: 4 hours (2:30 PM – 6:30 PM)
- **Demo**: 30 minutes (6:30 PM – 7:00 PM), exactly **5 minutes per team**
- **Wrap Up**: 7:00 PM – 7:30 PM

### Team Composition
- 5 members per team
- Minimum 2 members must be Grade C1 or below

### Non-Negotiable Development Rules

The following rules are taken directly from the TCS AI Fridays Participant Handbook and are mandatory:

1. **Do NOT use ChatGPT to craft the entire solution.** Use your own development skills.
2. **Do NOT clone or copy entire GitHub repositories** as your solution. Use them only as reference or inspiration.
3. **Do NOT use external APIs or Model-as-a-Service for the primary evaluated solution.** Use only the TCS Gen AI Lab infrastructure and provided models.
4. **Use proper code commenting and modular design.**
5. **Use a popular, scalable framework** to build the solution.
6. **Use a vector database or traditional database** wherever applicable.
7. **Build with an enterprise application development mindset**: focus on scalability, reliability, and maintainability.
8. **Follow responsible AI principles**: fairness, accountability, and transparency.
9. **Use only open-source, provided, or self-created synthetic datasets.** Cite all datasets and pre-trained models used.
10. **Ensure every team member has a role** — evaluation criteria will assess team participation.

---

## 3. Technology Environment (TCS Gen AI Lab — from Handbook Annexure)

The solution must be built using the TCS Gen AI Lab infrastructure provided on the day. Do not assume any other environment.

### Pre-installed Software on Lab Laptops
- Python 3.12.8 (Global)
- Microsoft VS Code
- Ollama
- Tesseract OCR
- Apache Open Office

### LLM API Endpoint (TCS Gen AI Lab)
```
Base URL : https://genailab.tcs.in
API Key  : Will be provided on the day of the hackathon
```

### Available Models — Use Only These

**Cloud-hosted via TCS AI Lab MaaS:**

| Model ID | Type |
|---|---|
| `azure/genailab-maas-gpt-35-turbo` | Chat LLM |
| `azure/genailab-maas-gpt-4o` | Chat LLM (most capable GPT) |
| `azure/genailab-maas-gpt-4o-mini` | Chat LLM (lightweight) |
| `azure/genailab-maas-text-embedding-3-large` | Embedding Model |
| `azure/genailab-maas-whisper` | Speech-to-Text |
| `azure_ai/genailab-maas-DeepSeek-R1` | Reasoning LLM |
| `azure_ai/genailab-maas-DeepSeek-V3-0324` | Chat LLM |
| `azure_ai/genailab-maas-Llama-3.2-90B-Vision-Instruct` | Multimodal LLM |
| `azure_ai/genailab-maas-Llama-3.3-70B-Instruct` | Chat LLM |
| `azure_ai/genailab-maas-Llama-4-Maverick-17B-128E-Instruct-FP8` | Chat LLM |
| `azure_ai/genailab-maas-Phi-3.5-vision-instruct` | Multimodal LLM |
| `azure_ai/genailab-maas-Phi-4-reasoning` | Reasoning LLM |

**Local SLMs (via Ollama — available offline):**

| Model | Type |
|---|---|
| `llama-3.2-3b-it` | Chat SLM |
| `gemma-3-4b-it` | Chat SLM |
| `qwen-2.5.1-coder-it` | Coding SLM |
| `deepseek-r1` | Reasoning SLM |
| `gte-large` | Embedding SLM |

### How to Connect to the LLM (from Handbook Sample Code)
```python
from langchain_openai import ChatOpenAI
import httpx

client = httpx.Client(verify=False)

llm = ChatOpenAI(
    base_url="https://genailab.tcs.in",
    model="azure_ai/genailab-maas-DeepSeek-V3-0324",  # or any model from the list above
    api_key="YOUR_KEY_PROVIDED_ON_THE_DAY",
    http_client=client
)
```

### Embedding Model Connection
```python
from langchain_openai import OpenAIEmbeddings

embedding_model = OpenAIEmbeddings(
    base_url="https://genailab.tcs.in",
    model="azure/genailab-maas-text-embedding-3-large",
    api_key="YOUR_KEY_PROVIDED_ON_THE_DAY",
    http_client=client
)
```

---

## 4. What to Build — Application Specification

### Source Folder
All code must be created in: `C:\Users\GenAIKOCVISUSR33\Documents\test_t3`

### Application Type
A **Python-based web application** with:
- A conversational chatbot front-end (web UI)
- A backend API serving triage logic and AI responses
- A clinician dashboard view
- A local or vector database for session, symptom, and audit data

### Core Features to Implement

#### Feature 1 — Conversational Patient Triage Chatbot
- Collect patient symptoms through multi-turn natural language conversation
- Use an LLM (from the approved model list above) to interpret symptoms
- Apply a RAG pipeline grounded in a symptom taxonomy knowledge base to produce triage recommendations
- Assign triage urgency level: `Emergency`, `Urgent`, `Semi-urgent`, `Non-urgent`
- Provide a plain-language explanation of the recommendation to the patient
- Gracefully handle edge cases: vague symptoms, refusal to answer, language variations

#### Feature 2 — Appointment Booking Integration
- After triage, offer appointment booking if urgency level is `Semi-urgent` or `Non-urgent`
- Simulate appointment scheduling via a mock/synthetic scheduling API or local data store
- Confirm booking with patient in the chat interface

#### Feature 3 — Escalation to Clinician
- If urgency level is `Emergency` or `Urgent`, immediately halt the conversation and escalate
- Create a flagged escalation record in the database
- Notify the clinician dashboard in real time (or on page refresh)

#### Feature 4 — Clinician Dashboard
- Separate view (role-based) showing:
  - All active and escalated patient triage sessions
  - Patient-reported symptoms and AI-generated triage summary for each session
  - Urgency level badge per case
  - Interaction timestamp

#### Feature 5 — Audit Trail
- Every patient interaction, triage decision, escalation, and appointment booking must be logged
- Log must include: session ID, timestamp, action, AI model used, triage output

---

## 5. Suggested Technical Architecture

> This is a suggested approach only. Teams are free to adapt it as long as the development rules (Section 2) are met.

```
┌─────────────────────────────────────────────────────────────┐
│                        Web Application                       │
│  ┌──────────────────────┐   ┌────────────────────────────┐  │
│  │  Patient Chat UI     │   │  Clinician Dashboard UI    │  │
│  └──────────────────────┘   └────────────────────────────┘  │
└─────────────────────────────┬───────────────────────────────┘
                              │
                   ┌──────────▼──────────┐
                   │   Python Backend    │
                   │  (FastAPI/Streamlit/│
                   │   Flask/Gradio)     │
                   └──────────┬──────────┘
          ┌───────────────────┼───────────────────┐
          │                   │                   │
 ┌────────▼───────┐  ┌────────▼────────┐  ┌──────▼───────┐
 │  LLM Service   │  │  RAG Pipeline   │  │  Database    │
 │  (via TCS Lab  │  │  (Symptom KB +  │  │  (SQLite /   │
 │   API above)   │  │   Vector Store) │  │   ChromaDB / │
 └────────────────┘  └─────────────────┘  │   FAISS)     │
                                          └──────────────┘
```

### Recommended Python Stack
- **Web framework**: Streamlit (simplest for hackathon) or FastAPI + a minimal HTML/JS frontend
- **LLM integration**: `langchain-openai` → TCS Gen AI Lab endpoint
- **RAG**: `langchain` with `Chroma` or `FAISS` as vector store
- **Embeddings**: `azure/genailab-maas-text-embedding-3-large` via TCS Lab
- **Database**: SQLite (via Python `sqlite3`) for session and audit data; ChromaDB for vector store
- **PDF/document parsing**: `pdfminer` or `pytesseract` (Tesseract is pre-installed)

---

## 6. Synthetic Data to Create

Since real patient data cannot be used, the solution must generate or include synthetic data. Create the following:

### Symptom Taxonomy Knowledge Base
A set of documents or records covering at minimum:
- 20+ common symptom descriptions (e.g., chest pain, shortness of breath, fever, headache, rash)
- Associated condition possibilities (non-diagnostic, informational only)
- Recommended triage urgency for each symptom cluster
- When to seek emergency care vs. schedule an appointment

### Synthetic Patient Interaction Logs
- 10–15 sample conversation transcripts (Q&A format)
- Cover at least: 1 emergency case, 2 urgent cases, 3 semi-urgent, 3 non-urgent
- Include edge cases: incomplete symptom info, patient refuses to answer, multilingual input

### Mock EHR / Appointment Data
- 5–10 synthetic patient profiles (name, DOB, existing conditions — all fake)
- 3–5 appointment slots per clinic (date, time, clinician name, specialty)

---

## 7. Submission Requirements (from Handbook Section 8.7)

Each team must submit the following by the deadline:

| Deliverable | Required |
|---|---|
| Source code with README | ✅ Mandatory |
| Model notebook(s) or pipeline with explanation | ✅ Mandatory |
| Presentation deck: Problem Statement, Solution Approach, AI/ML Techniques, Challenges Faced | ✅ Mandatory |
| Demo video (max 5 minutes) | Optional |

### README Must Include
- How to run the application locally
- Python version and dependencies (`requirements.txt`)
- How to configure the LLM API key
- Description of each module
- Data sources used (synthetic datasets must be labelled as synthetic)

---

## 8. Evaluation Criteria (from Handbook Section 8.8)

Projects are evaluated on a blend of innovation, impact, and execution:

| Criterion | Description |
|---|---|
| **Participation & Engagement** | Active involvement of all team members during the session |
| **Completion of Hands-on Activities** | Working, runnable application by end of match time |
| **Working Application** | End-to-end prototype demonstrating the triage, escalation, and dashboard features |
| **Creativity & Innovation** | Novel use of AI, unique UX, or creative problem-solving approach |
| **Understanding (Quizzes & Debates)** | Team's ability to explain and defend their solution to the jury |

---

## 9. Demo Structure (from Handbook Section 8.6.1)
**Total time: 5 minutes. All team members must speak.**

| Segment | Duration | Content |
|---|---|---|
| Introduction | 30 sec | Team name, problem statement, objective of your solution |
| Problem Context | 30 sec | What challenge you are solving and why it matters |
| Solution Overview | 1 min | AI model(s) used, approach, tools, innovation introduced |
| Live Demo / Walkthrough | 2 min | Demonstrate working prototype — triage flow, escalation, dashboard |
| Results & Metrics | 30 sec | Accuracy of triage, response quality, audit completeness |
| Conclusion | 30 sec | Key outcomes, limitations, possible future enhancements |

---

## 10. What "Done" Looks Like

The solution is considered complete when all of the following are true:

- [ ] The chatbot launches and accepts a patient symptom query
- [ ] The LLM (via TCS Gen AI Lab endpoint) returns a triage recommendation with explanation
- [ ] Urgency level is correctly assigned (`Emergency`, `Urgent`, `Semi-urgent`, `Non-urgent`)
- [ ] Emergency/Urgent cases are escalated and appear on the clinician dashboard
- [ ] Non-urgent cases are offered an appointment booking flow
- [ ] Appointment booking is confirmed in the chat
- [ ] Every interaction is written to an audit log
- [ ] The clinician dashboard loads and shows all escalated cases with summaries
- [ ] The application runs without crash on Python 3.12.8
- [ ] All LLM calls go through `https://genailab.tcs.in` only — no external APIs
- [ ] README is complete and the app can be launched by another team member following it
- [ ] Synthetic data is labelled as synthetic in code and documentation

---

## 11. Important Reminders (directly from Handbook)

> _"Use only open-source or provided datasets or you can create your own synthetic data."_

> _"Avoid using ChatGPT to craft the entire solution."_

> _"Avoid cloning GitHub repositories for developing the entire solution."_

> _"You should build your solution with an enterprise application development mindset, focusing on scalability, reliability, and maintainability."_

> _"Ensure responsible AI principles are followed: fairness, accountability, and transparency."_

> _"Cite all datasets and pre-trained models used."_

> _"To ensure a level playing field, please use the underlying infrastructure and models provided for the hackathon. This means avoiding external APIs or Model-as-a-Service for your primary solution that will be evaluated."_

---

_This prompt is derived entirely from: (1) TCS AI Friday Season 3 – Problem Statements (12 November 2026) and (2) TCS AI Fridays Participant Handbook Version 1.0 (01 August 2025). No assumptions have been made beyond what is stated in those two documents._
