# 🏥 SmartCare AI
### Agentic AI-Powered Patient Assistance & Hospital Coordination System

![IBM Granite](https://img.shields.io/badge/IBM-Granite-blue)
![IBM Cloud](https://img.shields.io/badge/IBM-Cloud-blue)
![watsonx Orchestrate](https://img.shields.io/badge/IBM-watsonx%20Orchestrate-blue)
![Healthcare](https://img.shields.io/badge/Domain-Healthcare-green)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)

---

## 📖 Project Overview

SmartCare AI is an Agentic AI-powered Patient Assistance and Hospital Coordination System designed to simplify patient interactions and automate routine hospital administrative activities.

The project leverages IBM watsonx Orchestrate, IBM Cloud, and IBM Granite to provide intelligent, personalized, and reliable healthcare assistance.

Unlike traditional chatbots, SmartCare AI is designed to understand patient intent, retrieve verified hospital information, execute authorized actions through connected tools, and escalate unresolved requests to hospital staff.

---

## 🎯 Problem Statement

Patients frequently face difficulties in:

- Booking and managing appointments.
- Finding doctors and hospital departments.
- Understanding hospital procedures.
- Accessing verified medical and hospital information.
- Managing follow-up appointments.
- Remembering prescribed medication schedules.
- Tracking pending service requests.

Hospital staff also experience increased workloads due to repetitive patient enquiries and manual coordination.

SmartCare AI aims to solve these challenges through intelligent automation and agentic workflows.

---

## 🚀 Key Features

### 1. 📅 Appointment Management

- Check available appointment slots.
- Find relevant doctors and departments.
- Submit appointment booking requests.
- Reschedule and cancel appointments.
- Track appointment status.
- Provide booking confirmation and reference IDs when available.

### 2. 🏥 Hospital Information Assistant

- Hospital department information.
- Doctor profiles and specializations.
- Hospital facilities and services.
- Visiting hours and OPD schedules.
- Hospital navigation assistance.
- Administrative procedure guidance.

### 3. 🧠 RAG-Based Patient Query Resolution

- Retrieval-Augmented Generation (RAG).
- Verified hospital document retrieval.
- Frequently asked question resolution.
- Hospital policy and procedure assistance.
- Source-grounded responses.
- Human escalation for unresolved queries.

### 4. 💊 Follow-up & Medication Reminders

- Follow-up appointment reminders.
- Medication reminders based on authorized healthcare instructions.
- Reminder scheduling and management.
- Patient confirmation before scheduling.
- Safe escalation of clinical questions.

### 5. 📊 Patient Coordination Dashboard

- Appointment request tracking.
- Pending query management.
- Follow-up tracking.
- Reminder management.
- Department-wise service coordination.
- Authorized hospital staff access.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| IBM watsonx Orchestrate | AI agent creation and workflow orchestration |
| IBM Granite | Language understanding, reasoning and response generation |
| IBM Cloud | Cloud infrastructure and backend services |
| RAG | Verified knowledge retrieval |
| REST APIs | Hospital service integration |
| Python | Backend development and automation |
| Database | Appointment and request management |
| Dashboard | Hospital staff coordination |

---

## 🤖 Agent Configuration

**Agent Name:** SmartCare AI

**Domain:** Healthcare & Wellness

**Agent Type:** Agentic AI

**Primary Model:** IBM Granite

**Orchestration Platform:** IBM watsonx Orchestrate

**Cloud Platform:** IBM Cloud

---

## 🏗️ System Architecture

```text
        Patient / Hospital Staff
                   |
                   v
        +----------------------+
        | SmartCare AI |
        | watsonx Orchestrate |
        +----------------------+
                   |
                   v
        +----------------------+
        | IBM Granite |
        | Intent & Reasoning |
        +----------------------+
                   |
                   v
        +----------------------+
        | Agentic Workflow |
        | Decision Making |
        +----------------------+
                   |
       +-----------+-----------+
       | | |
       v v v
  Appointment Hospital RAG
  Management Information Engine
       | | |
       +-----------+-----------+
                   |
       +-----------+-----------+
       | |
       v v
  Follow-up & Patient
  Reminders Dashboard
       | |
       +-----------+-----------+
                   |
                   v
        +----------------------+
        | IBM Cloud |
        | APIs & Database |
        +----------------------+
```

---

## ⚙️ Agentic Workflow

1. Patient submits a request.
2. IBM Granite understands the patient's intent.
3. The agent identifies the required service.
4. Relevant tools or knowledge sources are selected.
5. Verified information is retrieved.
6. Missing information is collected.
7. Patient confirmation is requested when required.
8. Authorized actions are executed.
9. The agent verifies the tool response.
10. The patient receives the final status.
11. Unresolved requests are escalated to hospital staff.

---

## 🔍 Retrieval-Augmented Generation (RAG)

The RAG system is designed to provide accurate answers using verified hospital documents instead of relying entirely on the model's internal knowledge.

### Knowledge Base

- Hospital Information
- Department Directory
- Doctor Directory
- OPD Schedules
- Appointment Booking Policies
- Patient Registration Guidelines
- Visiting Hours
- Billing and Insurance Guidelines
- Hospital FAQs
- Follow-up Procedures
- Emergency Escalation Guidelines

### RAG Workflow

```text
Patient Query
      |
      v
Query Understanding
      |
      v
Hospital Document Retrieval
      |
      v
Relevant Information
      |
      v
IBM Granite
      |
      v
Verified Response
```

---

## 🔧 Agent Tools

The following tools are planned for integration with IBM watsonx Orchestrate.

| Tool | Function |
|------|----------|
| `check_appointment_slots` | Check available slots |
| `book_appointment` | Submit booking requests |
| `reschedule_appointment` | Reschedule appointments |
| `cancel_appointment` | Cancel appointments |
| `get_doctor_details` | Retrieve doctor information |
| `get_hospital_information` | Retrieve hospital services |
| `search_hospital_knowledge` | RAG-based query resolution |
| `create_followup_reminder` | Schedule follow-up reminders |
| `create_medication_reminder` | Schedule authorized medication reminders |
| `track_request_status` | Track patient requests |
| `update_coordination_dashboard` | Update coordination records |
| `escalate_to_hospital_staff` | Human assistance |

---

## 💬 Example Conversations

### Appointment Booking

**Patient:** I want to book a cardiology appointment.

**SmartCare AI:** I can help you with that. What date would you prefer?

**Patient:** Tomorrow.

**SmartCare AI:** Let me check the available appointment slots.

### Hospital Information

**Patient:** What are the hospital visiting hours?

**SmartCare AI:** I will retrieve the verified visiting hours from the hospital information database.

### Patient Query Resolution

**Patient:** What documents are required for patient registration?

**SmartCare AI:** I will check the hospital's registration guidelines and provide the verified requirements.

### Medication Reminder

**Patient:** Remind me to take my prescribed medicine at 8 PM.

**SmartCare AI:** I can help organize a reminder based on your healthcare professional's instructions. Please confirm the reminder details.

### Request Tracking

**Patient:** What is the status of my appointment?

**SmartCare AI:** Please complete the required identity verification so I can check your appointment request.

---

## 🛡️ Patient Safety & Privacy

SmartCare AI is designed with responsible AI principles.

- Patient data confidentiality.
- Authorized access to patient records.
- Minimum necessary data collection.
- Patient confirmation before record changes.
- Verified hospital information.
- No autonomous medical diagnosis.
- No independent medication prescriptions.
- No unauthorized dosage modifications.
- Human escalation for clinical concerns.
- Transparent appointment and request statuses.
- Synthetic patient data for demonstration.

**Disclaimer:** SmartCare AI is an administrative healthcare assistance system, not a replacement for qualified medical professionals.

---

## 🌐 Multilingual Support

The agent is designed to support patient-friendly communication in:

- English
- Hindi
- Marathi

---

## 📊 Patient Coordination Dashboard

The proposed dashboard provides authorized hospital staff with:

- Total appointment requests.
- Pending appointment requests.
- Confirmed appointments.
- Cancelled appointments.
- Pending patient queries.
- Scheduled follow-ups.
- Medication reminder statuses.
- Department-wise requests.
- Escalated service requests.

---

## 📁 Proposed Project Structure

```text

---

## 🚀 Implementation Roadmap

- [x] Problem statement analysis
- [x] Agent architecture design
- [x] Agent name and description
- [x] Agent instruction design
- [ ] IBM watsonx Orchestrate agent configuration
- [ ] IBM Granite model integration
- [ ] Hospital knowledge base creation
- [ ] RAG implementation
- [ ] Appointment management APIs
- [ ] Reminder scheduling tools
- [ ] Patient coordination dashboard
- [ ] IBM Cloud deployment
- [ ] End-to-end testing
- [ ] Final project demonstration

---

## 🧪 Testing Scenarios

| Test Scenario | Expected Result |
|---------------|-----------------|
| Appointment booking | Check slots and request confirmation |
| Appointment cancellation | Verify identity and confirm cancellation |
| Doctor search | Retrieve verified doctor details |
| Hospital navigation | Provide department location |
| Visiting hours | Retrieve verified hospital policy |
| Medication reminder | Schedule authorized reminder |
| Follow-up request | Collect and confirm required details |
| Query resolution | Generate source-grounded response |
| Emergency query | Direct patient to immediate emergency assistance |
| Dashboard access | Allow authorized staff only |

---

## 🎯 Expected Outcomes

- Improved patient experience.
- Reduced hospital administrative workload.
- Faster patient query resolution.
- Efficient appointment management.
- Better follow-up coordination.
- Improved access to verified hospital information.
- Reduced repetitive manual activities.
- Centralized hospital service tracking.
- Improved operational efficiency.

---

## 💡 Innovation

SmartCare AI combines Agentic AI, Retrieval-Augmented Generation, intelligent tool calling, cloud infrastructure, and human-in-the-loop coordination within a unified healthcare assistance system.

The agent is designed not only to answer questions but also to understand patient intent, coordinate services, execute authorized actions, verify results, and escalate complex requests.

---

## 🔮 Future Scope

- Voice-enabled patient assistance.
- WhatsApp integration.
- Multilingual voice communication.
- Electronic Health Record (EHR) integration.
- Intelligent hospital queue management.
- Real-time appointment notifications.
- Mobile application integration.
- Advanced hospital analytics.
- Accessibility features for elderly patients.
- Multi-hospital coordination.

---

## 🌟 Why SmartCare AI?

Traditional hospital assistance systems often depend on manual coordination and repetitive enquiries.

SmartCare AI aims to transform these processes into intelligent, automated, and patient-friendly workflows using IBM's Agentic AI ecosystem.

---

## 🏆 Project Goal

To build a secure, scalable, intelligent, and patient-centric healthcare coordination platform using IBM watsonx Orchestrate, IBM Cloud, and IBM Granite.

---

## 👨‍💻 Project Developer

**Haris Raza Sheikh**

B.Tech – Electrical Engineering

K. D. K. College of Engineering, Nagpur

**Areas of Interest:** Artificial Intelligence, Machine Learning, Agentic AI, Automation and Intelligent Systems.

---

## 📚 References

- [IBM watsonx Orchestrate](https://www.ibm.com/products/watsonx-orchestrate)
- [IBM Granite](https://www.ibm.com/granite)
- [IBM Cloud](https://cloud.ibm.com/)
- [IBM Documentation](https://www.ibm.com/docs)

---

## 🤝 Contributions

Contributions, suggestions, and improvements are welcome.

---

## 📄 License

License to be determined.

---

<p align="center">
  <b>SmartCare AI</b><br>
  Intelligent Healthcare Assistance & Hospital Coordination<br>
  Powered by IBM watsonx Orchestrate, IBM Granite & IBM Cloud
</p>
