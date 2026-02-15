# SwasthiyAI - Technical System Architecture

**Version:** 1.0  
**Date:** February 13, 2026  
**Architecture Type:** Cloud-Native with Offline-First Capabilities  
**Target Scale:** Pilot OPD Deployment, Scalable Post-Validation

---

## QUICK NAVIGATION

**5-Minute Read:**
- Hackathon Architecture (Section 1.2)
- Data Flow Summary (Section 1.3)
- Demo Walkthrough (See requirements.md Section 5.9)

**Technical Deep Dive:**
- AI Service Implementation (Section 2.2.2)
- Database Design (Section 3)
- Security & Compliance (Section 4)

**Business Case:**
- System Overview (Section 1.1)
- Pilot Plan (See requirements.md Section 7.7)

---

## 1. SYSTEM OVERVIEW

### 1.1 Architecture Philosophy

SwasthiyAI is designed as a practical, deployable system with strong offline capabilities to address India's diverse infrastructure landscape. The architecture follows these core principles:

- Simplified Stack: Monolithic for hackathon, microservices-ready for production
- Offline-First Design: Critical functions work without internet connectivity
- API-First Approach: All functionality exposed via RESTful APIs for integration
- Security by Design: End-to-end encryption, RBAC, and audit trails
- Scalability: Designed for pilot deployment with clear migration path
- Resilience: Fault tolerance, graceful degradation, and disaster recovery

> ⚠️ **IMPORTANT:** This is a hackathon MVP architecture. Production deployment will migrate to microservices.

### 1.2 HACKATHON DEPLOYMENT ARCHITECTURE

**Simplified Stack (Buildable in 48 Hours)**

For the hackathon MVP, we use a simplified monolithic architecture that can be deployed quickly while maintaining core functionality. This will be migrated to microservices post-pilot.

**Backend (Single Server):**
- Framework: FastAPI (Python) or Express.js (Node.js)
- All business logic in one codebase
- Modular structure for future separation
- Deployment: Single Docker container on AWS EC2/Heroku

**AI Processing:**
- OpenAI GPT-4 API for summarization
- OpenAI Whisper API for speech-to-text
- Google Cloud Translation API for languages
- Rule-based red flag detection (Python rules engine)

**Database:**
- PostgreSQL (single instance)
- Redis for session management and caching
- Schema designed for future sharding

**Frontend:**
- Doctor Dashboard: React.js (single-page app)
- Patient Kiosk: React.js (touch-optimized)
- Mobile: Progressive Web App (PWA) initially

**Infrastructure:**
- Cloud: AWS (single region) or Heroku
- CDN: CloudFlare for static assets
- Monitoring: Basic CloudWatch/Heroku metrics
- Deployment: GitHub Actions CI/CD

**External Services:**
- Twilio: SMS and voice calls
- WhatsApp Business API: Message delivery
- Razorpay: Payment processing (if needed)


**Migration Path to Production Architecture**

Post-hackathon, the system will be refactored into:
1. Microservices (Patient, Doctor, AI, Analytics, Notification)
2. Event-driven architecture with message queues
3. Multi-region deployment for high availability
4. Advanced monitoring and observability
5. Kubernetes orchestration

> 💡 **KEY INSIGHT:** Monolith-first, microservices later. Faster development, easier debugging, proven pattern.

**Why Start Simple:**
- Faster development and iteration
- Easier debugging and testing
- Lower infrastructure costs during pilot
- Can demonstrate full workflow in demo
- Proven pattern: monolith-first, microservices later

---

### 1.3 DATA FLOW SUMMARY (HACKATHON MVP)

**Patient Registration Flow (30 seconds)**
1. Patient approaches kiosk/mobile app
2. Basic details captured (name, age, phone, returning patient?)
3. If returning: History loaded from database
4. If new: Quick profile creation
5. Patient enters OPD queue

**AI Symptom Collection Flow (2 minutes)**
1. Patient speaks symptoms in preferred language
2. Voice audio sent to Whisper API → Text
3. Translation to English (if needed)
4. GPT-4 extracts:
   - Chief complaint
   - Symptom details (duration, severity, location)
   - Associated symptoms
5. System asks 2-3 clarifying questions
6. Patient confirms summary

**Red Flag Detection Flow (5 seconds)**
1. Symptom data run through rules engine
2. Matching red flag rules triggered
3. Severity score calculated
4. Patient priority assigned:
   - Red: Emergency (see immediately)
   - Yellow: Urgent (see within 30 min)
   - Green: Routine
5. Queue position updated accordingly

**Doctor Dashboard Flow (10 seconds)**
1. Doctor opens dashboard
2. Sees prioritized patient queue
3. Clicks next patient
4. Views AI-generated summary:
   - Chief complaint (highlighted)
   - Symptom details
   - Past medical history
   - Current medications
   - Red flags (if any)
5. Opens patient file

**Consultation Flow (5 minutes)**
1. Doctor examines patient
2. Speaks diagnosis and prescription
3. AI captures and structures:
   - Diagnosis (ICD-10 codes suggested)
   - Medications (name, dose, frequency, duration)
   - Investigations ordered
   - Follow-up instructions
4. Doctor reviews structured prescription
5. Approves with one click

**Prescription Delivery Flow (Instant)**
1. Prescription saved to database
2. PDF generated with hospital letterhead
3. Sent to patient via:
   - WhatsApp (preferred)
   - SMS with download link
   - Email (if provided)
4. Voice explanation generated in patient's language
5. Patient receives 24 hours before follow-up reminder

> 🎯 **KEY DESIGN PRINCIPLE:** Linear, synchronous flows for MVP. Asynchronous processing added in production version.

---

## 2. ARCHITECTURE COMPONENTS

### 2.1 Frontend Layer

#### 2.1.1 Patient Mobile App (React Native)

**Technology Stack:**
- Framework: React Native 0.72+
- State Management: Redux Toolkit
- Navigation: React Navigation
- Offline Storage: SQLite + AsyncStorage
- Biometric Auth: react-native-biometrics
- Voice: react-native-voice
- QR Code: react-native-camera

**Key Features:**
- Health record viewing (prescriptions, lab reports, visit history)
- Appointment booking and management
- Pre-visit symptom submission
- Medication and appointment reminders
- Family member profile management
- ABHA ID integration
- Offline mode for viewing saved records
- Multi-language support (12+ languages)

**Architecture Pattern:**
- Component-based architecture with reusable UI components
- Redux for global state (user profile, health records)
- Local-first architecture with background sync
- Optimistic UI updates for better UX
- Error boundary for graceful error handling

**Performance Optimizations:**
- Lazy loading of screens and components
- Image optimization and caching
- Pagination for large data sets
- Background sync with exponential backoff
- App size <50 MB

---

#### 2.1.2 Doctor Web Dashboard (React.js)

**Technology Stack:**
- Framework: React 18+ with TypeScript
- State Management: Redux Toolkit + RTK Query
- UI Library: Material-UI (MUI)
- Charts: Recharts
- Real-time Updates: WebSocket (Socket.io)
- Voice Input: Web Speech API

**Key Modules:**
- Patient queue dashboard with real-time updates
- Patient summary viewer with timeline visualization
- Voice-to-text note taking interface
- Prescription generation module
- Investigation ordering system
- Referral management
- Performance analytics (personal dashboard)

**Design Patterns:**
- Container/Presentational component pattern
- Custom hooks for business logic reuse
- Context API for theme and localization
- HOC for authentication and authorization
- Memoization for performance optimization

---

#### 2.1.3 Hospital Kiosk Interface (React.js)

**Technology Stack:**
- Framework: React 18+ (optimized for touch)
- Kiosk Mode: Electron for desktop deployment
- Voice: Web Speech API
- Camera: WebRTC for photo capture
- Printer: Node.js printer integration

**Features:**
- Touch-optimized large buttons and text
- Voice-guided registration in local languages
- ABHA ID scanning (QR code)
- Photo capture for patient identification
- Symptom collection with visual aids
- Queue number printing
- Accessibility mode for visually impaired

---

#### 2.1.4 IVR System (Twilio/Exotel)

**Technology Stack:**
- Platform: Twilio Voice API / Exotel
- Backend: Node.js with Express
- Speech: Google Cloud Speech-to-Text / Azure Speech
- TTS: Google Cloud Text-to-Speech (Wavenet voices)
- Call Flow: Twilio Studio / Custom IVR logic

**Call Flow:**
1. Patient calls toll-free number
2. Language selection (12 options)
3. Authentication (phone number / ABHA ID)
4. Menu options (new registration, symptom submission, appointment)
5. Conversational symptom collection
6. Confirmation and appointment details
7. SMS follow-up with summary

---

### 2.2 Backend Services

#### 2.2.1 Patient Service

**Responsibility:** Patient registration, profile management, ABHA integration

**Technology Stack:**
- Language: Node.js with TypeScript / Python (FastAPI)
- Framework: Express.js / FastAPI
- Database: PostgreSQL (primary), Redis (cache)
- ORM: Prisma / SQLAlchemy

**API Endpoints:**

```
POST   /api/v1/patients/register          # New patient registration
GET    /api/v1/patients/{id}              # Get patient profile
PUT    /api/v1/patients/{id}              # Update patient profile
GET    /api/v1/patients/{id}/history      # Complete medical history
POST   /api/v1/patients/{id}/visits       # Create new visit
GET    /api/v1/patients/{id}/visits       # List all visits
POST   /api/v1/patients/search            # Search patients
POST   /api/v1/patients/{id}/abha/link    # Link ABHA ID
GET    /api/v1/patients/{id}/abha/records # Fetch ABHA records
```

**Data Models:**
- Patient (demographics, contact, ABHA ID)
- Visit (timestamp, hospital, doctor, chief complaint)
- MedicalHistory (chronic conditions, surgeries, allergies)
- FamilyHistory (genetic conditions)
- Medication (current and past medications)

**Business Logic:**
- Duplicate patient detection (fuzzy matching on name, phone, DOB)
- ABHA ID creation and linking
- Consent management for data sharing
- Data validation and sanitization
- Audit trail for all changes

---

#### 2.2.2 AI Service (Hackathon Simplified)

**Technology Stack:**
- Language: Python 3.11+
- Framework: FastAPI
- AI APIs: OpenAI (GPT-4, Whisper), Google Cloud Translation
- Rules Engine: Custom Python rule evaluator
- Caching: Redis for API response caching

**Core Modules:**

**1. Speech Processing Module**
```python
# Pseudocode
def process_voice_input(audio_file, language):
    # Step 1: Speech to text
    text = whisper_api.transcribe(audio_file, language=language)
    
    # Step 2: Translate to English if needed
    if language != 'en':
        text_en = translate_api.translate(text, target='en')
    else:
        text_en = text
    
    return text, text_en
```

**2. Symptom Extraction Module**
```python
def extract_symptoms(patient_text, patient_history):
    prompt = f"""
    Extract medical information from patient's statement:
    Patient says: {patient_text}
    Patient history: {patient_history}
    
    Extract:
    - Chief complaint
    - Symptoms with duration
    - Severity (mild/moderate/severe)
    - Associated symptoms
    
    Format as JSON.
    """
    
    response = gpt4_api.complete(prompt)
    return parse_json(response)
```

**3. SOAP Summary Generator**
```python
def generate_soap_summary(symptoms, patient_history):
    prompt = f"""
    Generate medical SOAP note:
    
    Subjective: {symptoms}
    Past history: {patient_history}
    
    Create professional SOAP format for doctor.
    """
    
    soap_note = gpt4_api.complete(prompt)
    return soap_note
```

**4. Red Flag Detection**
```python
# Rule-based system
RED_FLAGS = [
    {
        "condition": ["chest pain", "shortness of breath"],
        "urgency": "EMERGENCY",
        "reason": "Possible MI/PE"
    },
    {
        "condition": ["severe headache", "vomiting", "altered consciousness"],
        "urgency": "EMERGENCY",
        "reason": "Possible stroke/meningitis"
    },
    # ... 50+ rules
]

def detect_red_flags(symptoms):
    detected_flags = []
    for rule in RED_FLAGS:
        if all(symptom in symptoms for symptom in rule["condition"]):
            detected_flags.append(rule)
    return detected_flags
```

**API Endpoints:**
```
POST   /api/v1/ai/process-voice          # Voice to text
POST   /api/v1/ai/extract-symptoms       # Symptom extraction
POST   /api/v1/ai/generate-summary       # SOAP summary
POST   /api/v1/ai/detect-red-flags       # Emergency detection
POST   /api/v1/ai/generate-prescription  # Prescription from doctor voice
POST   /api/v1/ai/translate-message      # Translate to patient language
```

**Performance:**
- Average processing time: <3 seconds per patient
- API call caching for repeat queries
- Fallback to rule-based system if API fails
- Cost per patient: ₹2-3 in API calls

**Limitations (Hackathon Scope):**
- No custom model training (uses pre-trained APIs)
- Limited medical terminology fine-tuning
- English-first processing (translation add-on)
- Cannot diagnose (only summarizes)

**Post-Hackathon Improvements:**
- Fine-tune Whisper on Indian medical conversations
- Train custom NER model on Indian medical corpus
- Build differential diagnosis system
- Reduce API dependency with local models

---

#### 2.2.3 Doctor Service

**Responsibility:** Doctor workflows, prescriptions, referrals, clinical notes

**Technology Stack:**
- Language: Node.js with TypeScript
- Framework: Express.js
- Database: PostgreSQL, Redis
- Real-time: Socket.io for queue updates

**API Endpoints:**

```
GET    /api/v1/doctors/{id}/queue         # Get today's patient queue
GET    /api/v1/doctors/{id}/patient/{pid} # Get patient summary for consultation
POST   /api/v1/doctors/notes              # Save clinical notes (voice/text)
POST   /api/v1/doctors/prescriptions      # Generate prescription
POST   /api/v1/doctors/investigations     # Order investigations
POST   /api/v1/doctors/referrals          # Create referral
PUT    /api/v1/doctors/queue/{visitId}    # Update patient status
GET    /api/v1/doctors/{id}/analytics     # Personal performance dashboard
POST   /api/v1/doctors/templates          # Save prescription templates
```

**Key Features:**
- Real-time patient queue with WebSocket updates
- Voice-to-text integration for clinical notes
- Drug interaction checking (integration with drug database)
- Prescription templates for common conditions
- Digital signature generation
- Referral letter generation with patient context

---

#### 2.2.4 Notification Service

**Responsibility:** Multi-channel notifications (SMS, WhatsApp, email, push, voice)

**Technology Stack:**
- Language: Node.js with TypeScript
- Framework: Express.js
- Queue: RabbitMQ / AWS SQS
- SMS: Twilio, MSG91, AWS SNS
- WhatsApp: Twilio WhatsApp API, 360Dialog
- Email: SendGrid, AWS SES
- Push: Firebase Cloud Messaging (FCM)
- Voice: Twilio Voice API

**API Endpoints:**

```
POST   /api/v1/notifications/send         # Send notification (any channel)
POST   /api/v1/notifications/sms          # Send SMS
POST   /api/v1/notifications/whatsapp     # Send WhatsApp message
POST   /api/v1/notifications/email        # Send email
POST   /api/v1/notifications/push         # Send push notification
POST   /api/v1/notifications/voice        # Make voice call
GET    /api/v1/notifications/{id}/status  # Check delivery status
POST   /api/v1/notifications/schedule     # Schedule future notification
```

**Notification Types:**
- Appointment reminders (7 days, 24 hours, 2 hours before)
- Medication reminders (daily, custom schedules)
- Lab report ready notifications
- Queue position updates
- Prescription delivery
- Health tips and educational content
- Emergency alerts
- System announcements

**Architecture:**
- Asynchronous processing using message queue
- Retry logic with exponential backoff
- Delivery status tracking and webhooks
- Template management for multi-language messages
- Rate limiting to prevent spam
- Cost optimization (SMS vs WhatsApp vs push)
- Fallback channels (WhatsApp → SMS → Voice)

---

## 3. DATABASE DESIGN

### 3.1 Primary Database (PostgreSQL)

**Why PostgreSQL:**
- ACID compliance for critical healthcare data
- Rich data types (JSONB for flexible schemas)
- Full-text search capabilities
- Excellent performance for complex queries
- Strong community and ecosystem
- PostGIS extension for geographic queries

**Database Schema:**

#### Core Tables:

**patients**
```sql
CREATE TABLE patients (
    patient_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    abha_id VARCHAR(14) UNIQUE,
    abha_address VARCHAR(50) UNIQUE,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100),
    date_of_birth DATE NOT NULL,
    gender VARCHAR(20) NOT NULL,
    phone_number VARCHAR(15) NOT NULL,
    email VARCHAR(100),
    address JSONB,
    preferred_language VARCHAR(10) DEFAULT 'en',
    photo_url VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by UUID,
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_patients_phone ON patients(phone_number);
CREATE INDEX idx_patients_abha ON patients(abha_id);
CREATE INDEX idx_patients_name ON patients(first_name, last_name);
```

**visits**
```sql
CREATE TABLE visits (
    visit_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID NOT NULL REFERENCES patients(patient_id),
    hospital_id UUID NOT NULL REFERENCES hospitals(hospital_id),
    doctor_id UUID REFERENCES doctors(doctor_id),
    visit_type VARCHAR(20) NOT NULL, -- OPD, Emergency, IPD
    visit_date TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    chief_complaint TEXT,
    symptoms JSONB, -- Structured symptom data
    ai_summary TEXT,
    clinical_notes TEXT,
    diagnosis JSONB, -- Array of ICD-10 codes with descriptions
    urgency_level VARCHAR(20), -- Emergency, Urgent, Semi-Urgent, Routine
    red_flags JSONB, -- Array of detected red flags
    status VARCHAR(20) DEFAULT 'registered', -- registered, in-progress, completed, cancelled
    queue_number INTEGER,
    registration_time TIMESTAMP,
    consultation_start_time TIMESTAMP,
    consultation_end_time TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_visits_patient ON visits(patient_id);
CREATE INDEX idx_visits_doctor ON visits(doctor_id);
CREATE INDEX idx_visits_date ON visits(visit_date);
CREATE INDEX idx_visits_status ON visits(status);
CREATE INDEX idx_visits_hospital_date ON visits(hospital_id, visit_date);
```

**prescriptions**
```sql
CREATE TABLE prescriptions (
    prescription_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    visit_id UUID NOT NULL REFERENCES visits(visit_id),
    patient_id UUID NOT NULL REFERENCES patients(patient_id),
    doctor_id UUID NOT NULL REFERENCES doctors(doctor_id),
    medications JSONB NOT NULL, -- Array of medication objects
    investigations JSONB, -- Array of ordered tests
    diagnosis_text TEXT,
    follow_up_date DATE,
    follow_up_instructions TEXT,
    dietary_advice TEXT,
    doctor_signature TEXT,
    prescription_pdf_url VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_prescriptions_visit ON prescriptions(visit_id);
CREATE INDEX idx_prescriptions_patient ON prescriptions(patient_id);
CREATE INDEX idx_prescriptions_date ON prescriptions(created_at);
```

**medical_history**
```sql
CREATE TABLE medical_history (
    history_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID NOT NULL REFERENCES patients(patient_id),
    condition_name VARCHAR(255) NOT NULL,
    condition_type VARCHAR(50), -- chronic, acute, surgical
    diagnosed_date DATE,
    status VARCHAR(20) DEFAULT 'active', -- active, resolved, managed
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_medical_history_patient ON medical_history(patient_id);
CREATE INDEX idx_medical_history_status ON medical_history(status);
```

**medications**
```sql
CREATE TABLE medications (
    medication_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID NOT NULL REFERENCES patients(patient_id),
    prescription_id UUID REFERENCES prescriptions(prescription_id),
    medication_name VARCHAR(255) NOT NULL,
    generic_name VARCHAR(255),
    dosage VARCHAR(100),
    frequency VARCHAR(100),
    route VARCHAR(50),
    start_date DATE NOT NULL,
    end_date DATE,
    duration_days INTEGER,
    status VARCHAR(20) DEFAULT 'active', -- active, completed, discontinued
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_medications_patient ON medications(patient_id);
CREATE INDEX idx_medications_status ON medications(status);
CREATE INDEX idx_medications_dates ON medications(start_date, end_date);
```

**allergies**
```sql
CREATE TABLE allergies (
    allergy_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID NOT NULL REFERENCES patients(patient_id),
    allergen VARCHAR(255) NOT NULL,
    allergy_type VARCHAR(50), -- drug, food, environmental
    severity VARCHAR(20), -- mild, moderate, severe
    reaction TEXT,
    verified_by UUID REFERENCES doctors(doctor_id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_allergies_patient ON allergies(patient_id);
CREATE INDEX idx_allergies_type ON allergies(allergy_type);
```

### 3.2 Cache Layer (Redis)

**Use Cases:**
- Session management (JWT tokens, user sessions)
- API response caching (patient summaries, frequently accessed data)
- Rate limiting (API throttling)
- Real-time queue management
- Temporary data storage (voice transcription in progress)

**Key Patterns:**
```
# Session storage
session:{user_id} → {session_data}
TTL: 15 minutes

# Patient summary cache
patient:summary:{patient_id} → {summary_json}
TTL: 1 hour

# Queue management
queue:{hospital_id}:{date} → sorted set of patient_ids by priority
TTL: 24 hours

# Rate limiting
ratelimit:{api_key}:{endpoint} → request count
TTL: 1 minute
```

---

## 4. SECURITY & COMPLIANCE (MVP APPROACH)

### 4.1 Data Protection

**Encryption:**
- Data at rest: PostgreSQL native encryption
- Data in transit: TLS 1.3 for all API calls
- Patient PHI: Encrypted column-level for sensitive fields

**Authentication:**
- Doctors: Username/password + OTP (SMS)
- Patients: Phone number + OTP
- Session management: JWT tokens (15-min expiry)
- No plaintext password storage (bcrypt hashing)

**Authorization:**
- Role-based access control (RBAC)
- Roles: Patient, Doctor, Nurse, Admin
- Doctors can only access their hospital's patients
- Audit log for all PHI access

### 4.2 Compliance (India-Specific)

**Regulations:**
- Information Technology Act, 2000 (Section 43A)
- DISHA (Digital Information Security in Healthcare Act) compliance ready
- NDHM data sharing guidelines
- ABDM (Ayushman Bharat Digital Mission) standards

**Data Residency:**
- All data stored in India (AWS Mumbai region)
- No patient data leaves Indian servers
- ABHA integration follows government protocols

**Consent Management:**
- Explicit patient consent for:
  - AI processing of symptoms
  - Digital prescription delivery
  - Data sharing with ABHA
  - WhatsApp communication
- Consent withdrawal mechanism

**Audit Trail:**
- Who accessed what patient data when
- All prescription edits logged
- System changes tracked
- 7-year retention for compliance

### 4.3 Disaster Recovery (Basic)

**Backup:**
- Database: Daily automated backups
- Retention: 30 days
- Backup location: Separate AWS region

**Recovery:**
- Recovery Time Objective (RTO): 4 hours
- Recovery Point Objective (RPO): 24 hours
- Documented restoration procedure
- Quarterly DR drill

> 💡 **Note:** Production system will have <1 hour RTO and <1 hour RPO with multi-region deployment.

---

## 5. DEPLOYMENT & INFRASTRUCTURE

### 5.1 Hackathon Deployment

**Single Server Setup:**
- AWS EC2 t3.medium instance (2 vCPU, 4GB RAM)
- Docker container with all services
- PostgreSQL on same instance
- Redis on same instance
- Nginx reverse proxy
- SSL certificate (Let's Encrypt)

**Cost Estimate:**
- EC2 instance: $30/month
- Database storage: $10/month
- API calls (OpenAI, Google): $50-100/month for 100 patients/day
- SMS/WhatsApp: $20/month
- Total: ~$120/month for pilot

### 5.2 Production Deployment (Post-Hackathon)

**Microservices Architecture:**
- Kubernetes cluster (EKS)
- Separate services: Patient, Doctor, AI, Analytics, Notification
- Load balancers for each service
- Auto-scaling based on load
- Multi-region deployment

**Database:**
- PostgreSQL cluster with read replicas
- Redis cluster for high availability
- Elasticsearch for search and analytics

**Monitoring:**
- Prometheus + Grafana for metrics
- ELK stack for log aggregation
- Sentry for error tracking
- PagerDuty for alerting

---

## DOCUMENT END

**Note:** This design document focuses on the hackathon MVP architecture with clear migration path to production. The system is designed to be practical, deployable, and scalable after successful pilot testing and validation.
