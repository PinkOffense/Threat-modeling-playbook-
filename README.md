<p align="center">
  <img src="https://img.shields.io/badge/Threat%20Modeling-STRIDE%20|%20DREAD%20|%20PASTA-blue?style=for-the-badge" alt="Methodologies"/>
  <img src="https://img.shields.io/badge/Microsoft-TMT%207.3-0078D4?style=for-the-badge&logo=microsoft&logoColor=white" alt="Microsoft TMT"/>
  <img src="https://img.shields.io/badge/MITRE-ATT%26CK-red?style=for-the-badge" alt="MITRE"/>
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License"/>
</p>

<h1 align="center">🛡️ Threat Modeling Playbook</h1>
<h3 align="center">A Comprehensive Guide to Building Robust DFDs and Threat Models</h3>

<p align="center">
  <strong>Data Flow Diagrams • STRIDE • DREAD • PASTA • Microsoft TMT • Best Practices</strong>
</p>

<p align="center">
  <a href="#-quick-reference">Quick Reference</a> •
  <a href="#-the-four-questions">Four Questions</a> •
  <a href="#-dfd-construction">DFD Guide</a> •
  <a href="#-stride-methodology">STRIDE</a> •
  <a href="#-microsoft-tmt">TMT Tool</a>
</p>

---

## 📋 Table of Contents

<details>
<summary><strong>Click to expand full contents</strong></summary>

- [Introduction to Threat Modeling](#-introduction-to-threat-modeling)
- [Quick Reference](#-quick-reference)
- [The Four Questions Framework](#-the-four-questions-framework)
- [Data Flow Diagram (DFD) Construction](#-data-flow-diagram-dfd-construction)
  - [DFD Elements](#dfd-elements)
  - [Trust Boundaries](#trust-boundaries)
  - [Step-by-Step DFD Creation](#step-by-step-dfd-creation)
  - [DFD Best Practices](#dfd-best-practices)
  - [DFD Examples](#dfd-examples)
- [STRIDE Methodology](#-stride-methodology)
  - [STRIDE Categories](#stride-categories)
  - [STRIDE per Element](#stride-per-element)
  - [STRIDE Threat Examples](#stride-threat-examples)
  - [STRIDE Mitigations](#stride-mitigations)
- [DREAD Risk Rating](#-dread-risk-rating)
  - [DREAD Categories](#dread-categories)
  - [Scoring Guide](#scoring-guide)
  - [DREAD Examples](#dread-examples)
- [PASTA Methodology](#-pasta-methodology)
  - [Seven Stages](#the-seven-stages-of-pasta)
  - [PASTA vs STRIDE](#pasta-vs-stride-comparison)
- [Microsoft Threat Modeling Tool (TMT)](#-microsoft-threat-modeling-tool-tmt)
  - [Installation & Setup](#installation--setup)
  - [Creating Models](#creating-threat-models)
  - [Templates](#available-templates)
  - [Generating Reports](#generating-reports)
- [Threat Modeling Process](#-threat-modeling-process)
  - [Planning Phase](#phase-1-planning)
  - [Diagramming Phase](#phase-2-diagramming)
  - [Analysis Phase](#phase-3-threat-analysis)
  - [Mitigation Phase](#phase-4-mitigation)
  - [Validation Phase](#phase-5-validation)
- [Threat Libraries](#-threat-libraries)
- [Mitigation Strategies](#-mitigation-strategies)
- [Integration with SDLC](#-integration-with-sdlc)
- [Templates & Checklists](#-templates--checklists)
- [Common Mistakes to Avoid](#-common-mistakes-to-avoid)
- [Tools & Resources](#-tools--resources)

</details>

---

## 🎯 Introduction to Threat Modeling

### What is Threat Modeling?

Threat modeling is a structured approach to identifying, quantifying, and addressing security risks in a system. It answers the fundamental question: **"What can go wrong?"**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     THREAT MODELING CORE CONCEPT                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   "Threat modeling is the process of using hypothetical scenarios,         │
│    system diagrams, and testing to help secure systems and data."          │
│                                                                             │
│                              — Microsoft SDL                                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Why Threat Model?

| Benefit | Description |
|:--------|:------------|
| **Early Detection** | Find security issues during design, not after deployment |
| **Cost Reduction** | Fixing design flaws is 30-100x cheaper than post-production fixes |
| **Prioritization** | Focus resources on the most critical risks |
| **Communication** | Create shared understanding across teams |
| **Compliance** | Meet regulatory requirements (PCI-DSS, HIPAA, SOC2) |
| **Documentation** | Maintain security knowledge as teams change |

### When to Threat Model

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    THREAT MODELING TRIGGERS                              │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ✅ New application or system design                                     │
│  ✅ New feature or significant change                                    │
│  ✅ Architecture modifications                                           │
│  ✅ Integration with third-party systems                                 │
│  ✅ Changes to data flow or storage                                      │
│  ✅ New deployment environment (cloud migration)                         │
│  ✅ After security incidents (lessons learned)                           │
│  ✅ Periodic review (annually or per major release)                      │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 🚀 Quick Reference

### Methodology Comparison

| Aspect | STRIDE | DREAD | PASTA |
|:-------|:-------|:------|:------|
| **Focus** | Threat identification | Risk prioritization | Business risk |
| **Complexity** | Low-Medium | Low | High |
| **Output** | Threat list | Risk scores | Business-aligned risks |
| **Best For** | Development teams | Quick prioritization | Enterprise security |
| **Integration** | Microsoft TMT | With STRIDE | Standalone |

### DFD Elements Quick Reference

| Element | Symbol | Description |
|:--------|:-------|:------------|
| **External Entity** | Rectangle | Person or system outside your control |
| **Process** | Rounded Rectangle/Circle | Application logic that transforms data |
| **Data Store** | Parallel Lines/Cylinder | Database, file, or cache |
| **Data Flow** | Arrow | Data movement between elements |
| **Trust Boundary** | Dashed Line/Box | Separation of trust levels |

### STRIDE Categories

| Letter | Threat | Security Property | Description |
|:-------|:-------|:------------------|:------------|
| **S** | Spoofing | Authentication | Pretending to be someone else |
| **T** | Tampering | Integrity | Unauthorized modification |
| **R** | Repudiation | Non-repudiation | Denying actions performed |
| **I** | Information Disclosure | Confidentiality | Unauthorized data access |
| **D** | Denial of Service | Availability | Making system unavailable |
| **E** | Elevation of Privilege | Authorization | Gaining unauthorized access |

### DREAD Scoring

| Category | Question | Scale |
|:---------|:---------|:------|
| **D**amage | How bad would an attack be? | 0-10 |
| **R**eproducibility | How easy to reproduce? | 0-10 |
| **E**xploitability | How easy to exploit? | 0-10 |
| **A**ffected Users | How many users impacted? | 0-10 |
| **D**iscoverability | How easy to find the flaw? | 0-10 |

**Risk Rating:** `Total Score / 5`
- **Low:** 1-3 | **Medium:** 4-6 | **High:** 7-8 | **Critical:** 9-10

---

## ❓ The Four Questions Framework

The Threat Modeling Manifesto defines four key questions that guide every threat modeling session:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    THE FOUR QUESTIONS OF THREAT MODELING                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │  1. WHAT ARE WE WORKING ON?                                         │  │
│   │     → Create diagrams, understand the system                        │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                              ↓                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │  2. WHAT CAN GO WRONG?                                              │  │
│   │     → Identify threats using STRIDE or other methods                │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                              ↓                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │  3. WHAT ARE WE GOING TO DO ABOUT IT?                               │  │
│   │     → Define mitigations and countermeasures                        │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                              ↓                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │  4. DID WE DO A GOOD JOB?                                           │  │
│   │     → Validate and verify the threat model                          │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Question 1: What Are We Working On?

**Activities:**
- Define system boundaries and scope
- Create Data Flow Diagrams (DFDs)
- Identify assets and their value
- Document trust boundaries
- List external dependencies

**Outputs:**
- System architecture diagram
- Data flow diagrams
- Asset inventory
- Trust boundary documentation

### Question 2: What Can Go Wrong?

**Activities:**
- Apply STRIDE to each DFD element
- Use attack libraries (CAPEC, MITRE ATT&CK)
- Brainstorm with cross-functional teams
- Consider attack trees

**Outputs:**
- Threat list
- Attack scenarios
- Threat-to-element mapping

### Question 3: What Are We Going to Do About It?

**Activities:**
- Prioritize threats (DREAD, CVSS)
- Design countermeasures
- Assign ownership
- Create security requirements

**Outputs:**
- Mitigation strategies
- Security requirements
- Acceptance criteria
- Risk register

### Question 4: Did We Do a Good Job?

**Activities:**
- Review completeness
- Test mitigations
- Update threat model
- Conduct retrospectives

**Outputs:**
- Validation report
- Updated threat model
- Lessons learned

---

## 📊 Data Flow Diagram (DFD) Construction

Data Flow Diagrams are the foundation of threat modeling. They visualize how data moves through your system, making it easier to identify where security controls are needed.

### DFD Elements

#### 1. External Entity (Interactor)

```
┌─────────────────┐
│                 │
│  External       │
│  Entity         │
│                 │
└─────────────────┘
     Rectangle
```

**Definition:** A person, system, or organization outside your control that interacts with your system.

**Examples:**
- End users (customers, employees)
- Third-party APIs
- Partner systems
- Administrators
- Attackers (implicit)

**Properties to document:**
- Name and description
- Trust level
- Authentication method
- Data exchanged

---

#### 2. Process

```
    ╭─────────────────╮
    │                 │
    │    Process      │
    │                 │
    ╰─────────────────╯
    Rounded Rectangle
```

**Definition:** Code or logic that processes, transforms, or routes data.

**Examples:**
- Web server
- API endpoint
- Authentication service
- Business logic layer
- Background jobs

**Properties to document:**
- Name and purpose
- Technology/framework
- Authentication requirements
- Authorization levels
- Input validation

---

#### 3. Data Store

```
    ═══════════════════
           Data
          Store
    ═══════════════════
       Parallel Lines

         ┌─────┐
         │     │
         │ DB  │
         │     │
         └─────┘
         Cylinder
```

**Definition:** Any location where data is persisted.

**Examples:**
- Databases (SQL, NoSQL)
- File systems
- Cache (Redis, Memcached)
- Message queues
- Cloud storage (S3, Blob)
- Log files

**Properties to document:**
- Name and type
- Data classification
- Encryption status
- Access controls
- Backup procedures

---

#### 4. Data Flow

```
    ─────────────────────▶
    
    ◀─────────────────────▶
    
    Arrow (uni/bidirectional)
```

**Definition:** Movement of data between elements.

**Properties to document:**
- Protocol (HTTPS, gRPC, etc.)
- Data type
- Authentication method
- Encryption in transit
- Volume/frequency

---

#### 5. Trust Boundary

```
    ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐
    │                         │
    │    Trusted Zone         │
    │                         │
    └ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘
           Dashed Box
```

**Definition:** A demarcation between areas of different trust levels.

**Examples:**
- Internet ↔ DMZ
- DMZ ↔ Internal network
- User space ↔ Kernel space
- Client ↔ Server
- VPC boundaries
- Container boundaries

---

### Trust Boundaries

Trust boundaries are **critical** for identifying where security controls are needed.

#### Common Trust Boundary Types

| Boundary Type | Description | Security Implications |
|:--------------|:------------|:---------------------|
| **Network** | Internet, DMZ, Internal | Firewall, IDS/IPS |
| **Process** | Different processes | IPC security, sandboxing |
| **Machine** | Physical/virtual servers | Host hardening |
| **User Context** | Different user privileges | Access control |
| **Technology** | Different tech stacks | API security |
| **Organizational** | Internal vs. external | Contract, legal |

#### Trust Boundary Rules

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    TRUST BOUNDARY SECURITY PRINCIPLES                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. DATA CROSSING TRUST BOUNDARIES MUST BE VALIDATED                        │
│     → Never trust input from lower trust zones                              │
│                                                                             │
│  2. AUTHENTICATION IS REQUIRED AT BOUNDARY CROSSINGS                        │
│     → Verify identity before granting access                                │
│                                                                             │
│  3. AUTHORIZATION MUST BE ENFORCED AT EACH BOUNDARY                         │
│     → Check permissions for every request                                   │
│                                                                             │
│  4. SENSITIVE DATA CROSSING BOUNDARIES MUST BE PROTECTED                    │
│     → Encrypt data in transit                                               │
│                                                                             │
│  5. AUDIT LOGGING IS REQUIRED FOR BOUNDARY CROSSINGS                        │
│     → Log all access attempts                                               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

### Step-by-Step DFD Creation

#### Step 1: Define Scope and Boundaries

**Questions to answer:**
- What system/feature are we modeling?
- What is in scope vs. out of scope?
- What are the system's external interfaces?

**Output:** Scope statement and context diagram

---

#### Step 2: Identify External Entities

**Questions to answer:**
- Who/what interacts with the system?
- What are their trust levels?
- How do they authenticate?

**Template:**

| Entity | Type | Trust Level | Auth Method |
|:-------|:-----|:------------|:------------|
| End User | Human | Untrusted | OAuth 2.0 |
| Admin | Human | Privileged | MFA + VPN |
| Payment API | System | Trusted | mTLS |

---

#### Step 3: Identify Processes

**Questions to answer:**
- What code components exist?
- What do they do?
- What technology stack?

**Template:**

| Process | Purpose | Technology | Trust Level |
|:--------|:--------|:-----------|:------------|
| Web Frontend | User interface | React | Semi-trusted |
| API Gateway | Route requests | Kong | Trusted |
| Auth Service | Authentication | Node.js | Trusted |
| Order Service | Business logic | Java | Trusted |

---

#### Step 4: Identify Data Stores

**Questions to answer:**
- Where is data persisted?
- What type of data?
- What are the access controls?

**Template:**

| Data Store | Type | Data Classification | Encryption |
|:-----------|:-----|:--------------------|:-----------|
| User DB | PostgreSQL | PII, Confidential | AES-256 |
| Session Cache | Redis | Session tokens | In-memory |
| File Storage | S3 | Documents | SSE-S3 |
| Audit Logs | Elasticsearch | Security events | At rest |

---

#### Step 5: Define Trust Boundaries

**Questions to answer:**
- Where do trust levels change?
- What separates different security zones?
- Where are privilege transitions?

**Common boundaries to identify:**
```
Internet ──────────────┐
                       │ Trust Boundary 1 (Firewall)
DMZ ──────────────────┤
                       │ Trust Boundary 2 (Internal FW)  
Internal Network ─────┤
                       │ Trust Boundary 3 (App Tier)
Database Tier ─────────┘
```

---

#### Step 6: Draw Data Flows

**Questions to answer:**
- How does data move between elements?
- What protocols are used?
- Is the data encrypted?

**Labeling best practices:**
```
       ┌──────────────────────────────────────────┐
       │  DATA FLOW LABELING FORMAT               │
       ├──────────────────────────────────────────┤
       │                                          │
       │  Protocol: HTTPS/TLS 1.3                 │
       │  Data: User credentials                  │
       │  Auth: Bearer token                      │
       │  Direction: Client → Server              │
       │                                          │
       └──────────────────────────────────────────┘
```

---

### DFD Best Practices

#### DO ✅

```
✅ Keep diagrams simple and focused
✅ Use consistent notation throughout
✅ Label all elements clearly
✅ Show all trust boundaries
✅ Include data classification
✅ Document protocols and encryption
✅ Version control your diagrams
✅ Review with stakeholders
✅ Start at high level, then decompose
✅ Include legend/key for symbols
```

#### DON'T ❌

```
❌ Include too much detail initially
❌ Forget external entities
❌ Ignore trust boundaries
❌ Mix different abstraction levels
❌ Leave elements unlabeled
❌ Forget bidirectional flows
❌ Skip data stores
❌ Ignore error/exception paths
❌ Forget about logging data flows
❌ Assume security controls exist
```

---

### DFD Examples

#### Example 1: Simple Web Application

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        SIMPLE WEB APPLICATION DFD                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────┐                                                            │
│  │             │                                                            │
│  │    User     │                                                            │
│  │  (Browser)  │                                                            │
│  │             │                                                            │
│  └──────┬──────┘                                                            │
│         │                                                                   │
│         │ HTTPS (Login Request)                                             │
│  ┌ ─ ─ ─│─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─  │
│         ▼                                          INTERNET / DMZ          ││
│  │ ╭─────────────────╮                                                     ││
│    │                 │                                                      │
│  │ │   Web Server    │◀───────────────────────────────────────────────────┐││
│    │   (Nginx)       │                                                    │ │
│  │ ╰────────┬────────╯                                                    │││
│             │                                                             │ │
│  └ ─ ─ ─ ─ ─│─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘│
│             │                                                             │ │
│             │ HTTP (Internal)                                             │ │
│  ┌ ─ ─ ─ ─ ─│─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘│
│             ▼                                     INTERNAL NETWORK         ││
│  │ ╭─────────────────╮        ╭─────────────────╮                          │
│    │                 │        │                 │                         ││
│  │ │   App Server    │───────▶│   Auth Service  │                          │
│    │   (Python)      │        │                 │                         ││
│  │ ╰────────┬────────╯        ╰────────┬────────╯                          │
│             │                          │                                  ││
│  └ ─ ─ ─ ─ ─│─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│
│             │                          │                                   │
│             │ SQL (TLS)                │ SQL (TLS)                         │
│  ┌ ─ ─ ─ ─ ─│─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│
│             ▼                          ▼               DATABASE TIER      ││
│  │     ═══════════════            ═══════════════                          │
│              User DB                  Auth DB                             ││
│  │     ═══════════════            ═══════════════                          │
│                                                                           ││
│  └ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

#### Example 2: Microservices Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     MICROSERVICES ARCHITECTURE DFD                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  EXTERNAL ENTITIES                                                          │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐                     │
│  │   Mobile    │    │    Web      │    │  Third-Party│                     │
│  │    App      │    │   Client    │    │     API     │                     │
│  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘                     │
│         │                  │                  │                             │
│  ═══════╪══════════════════╪══════════════════╪═══════════════════════════  │
│         │    TRUST BOUNDARY: PUBLIC INTERNET  │                             │
│  ═══════╪══════════════════╪══════════════════╪═══════════════════════════  │
│         │                  │                  │                             │
│         └──────────────────┼──────────────────┘                             │
│                            ▼                                                │
│                   ╭─────────────────╮                                       │
│                   │   API Gateway   │◀──── Rate Limiting                    │
│                   │    (Kong)       │◀──── Authentication                   │
│                   ╰────────┬────────╯                                       │
│                            │                                                │
│  ═══════════════════════════╪════════════════════════════════════════════   │
│         TRUST BOUNDARY: INTERNAL SERVICES                                   │
│  ════════════════════════════╪═══════════════════════════════════════════   │
│                            │                                                │
│         ┌──────────────────┼──────────────────┐                             │
│         ▼                  ▼                  ▼                             │
│  ╭──────────────╮  ╭──────────────╮  ╭──────────────╮                       │
│  │   User       │  │   Order      │  │  Inventory   │                       │
│  │   Service    │  │   Service    │  │   Service    │                       │
│  ╰──────┬───────╯  ╰──────┬───────╯  ╰──────┬───────╯                       │
│         │                 │                 │                               │
│         │    ╭────────────┴─────────────────┤                               │
│         │    │                              │                               │
│         │    ▼                              ▼                               │
│         │  ╭──────────────╮          ╭──────────────╮                       │
│         │  │   Message    │          │   Message    │                       │
│         │  │    Queue     │          │    Queue     │                       │
│         │  ╰──────────────╯          ╰──────────────╯                       │
│         │                                                                   │
│  ═══════╪═══════════════════════════════════════════════════════════════   │
│         │  TRUST BOUNDARY: DATA TIER                                        │
│  ═══════╪═══════════════════════════════════════════════════════════════   │
│         ▼                                                                   │
│    ═══════════════   ═══════════════   ═══════════════                     │
│       User DB          Order DB        Inventory DB                        │
│    ═══════════════   ═══════════════   ═══════════════                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

#### Example 3: Cloud-Native Application (AWS)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    AWS CLOUD-NATIVE APPLICATION DFD                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────┐                                                               │
│  │  Users   │                                                               │
│  └────┬─────┘                                                               │
│       │ HTTPS                                                               │
│  ═════╪═════════════════════════════════════════════════════════════════   │
│       │              TRUST BOUNDARY: AWS ACCOUNT                            │
│  ═════╪═════════════════════════════════════════════════════════════════   │
│       ▼                                                                     │
│  ╭─────────────╮     ╭─────────────╮                                        │
│  │ CloudFront  │────▶│     WAF     │                                        │
│  │    CDN      │     │             │                                        │
│  ╰──────┬──────╯     ╰─────────────╯                                        │
│         │                                                                   │
│  ═══════╪═══════════════════════════════════════════════════════════════   │
│         │              TRUST BOUNDARY: VPC                                  │
│  ═══════╪═══════════════════════════════════════════════════════════════   │
│         ▼                                                                   │
│  ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐  │
│         PUBLIC SUBNET                                                      ││
│  │ ╭─────────────╮                                                         │
│    │     ALB     │                                                        ││
│  │ ╰──────┬──────╯                                                         │
│           │                                                               ││
│  └ ─ ─ ─ ─│─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘ │
│           │                                                                 │
│  ┌ ─ ─ ─ ─│─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐  │
│           ▼            PRIVATE SUBNET                                      ││
│  │ ╭─────────────╮    ╭─────────────╮    ╭─────────────╮                    │
│    │   ECS/EKS   │───▶│  Lambda     │───▶│    SQS      │                  ││
│  │ │  Containers │    │  Functions  │    │   Queue     │                    │
│    ╰──────┬──────╯    ╰─────────────╯    ╰──────┬──────╯                  ││
│  │        │                                     │                           │
│           │                                     │                          ││
│  └ ─ ─ ─ ─│─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘ │
│           │                                     │                           │
│  ┌ ─ ─ ─ ─│─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐ │
│           ▼            DATA SUBNET              ▼                          ││
│  │ ═══════════════                     ═══════════════                      │
│         RDS                              DynamoDB                          ││
│  │     Aurora                                                               │
│    ═══════════════                     ═══════════════                     ││
│  │                                                                          │
│  └ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘ │
│                                                                             │
│  ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐  │
│         SECURITY & MONITORING                                              ││
│  │ ╭─────────────╮    ╭─────────────╮    ╭─────────────╮                    │
│    │   Secrets   │    │ CloudWatch  │    │  GuardDuty  │                  ││
│  │ │   Manager   │    │    Logs     │    │             │                    │
│    ╰─────────────╯    ╰─────────────╯    ╰─────────────╯                  ││
│  └ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 🎯 STRIDE Methodology

STRIDE is Microsoft's mnemonic for remembering common threat categories. Developed by Loren Kohnfelder and Praerit Garg in 1999, it remains the most widely used threat identification methodology.

### STRIDE Categories

#### Spoofing Identity

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  S - SPOOFING IDENTITY                                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Definition: Pretending to be something or someone other than yourself      │
│                                                                             │
│  Security Property Violated: AUTHENTICATION                                 │
│                                                                             │
│  Examples:                                                                  │
│  • Forging authentication tokens                                            │
│  • Session hijacking                                                        │
│  • Credential theft and reuse                                               │
│  • Man-in-the-middle attacks                                                │
│  • IP address spoofing                                                      │
│  • Email spoofing                                                           │
│                                                                             │
│  Mitigations:                                                               │
│  • Strong authentication (MFA)                                              │
│  • Certificate-based authentication                                         │
│  • Digital signatures                                                       │
│  • Token validation                                                         │
│  • Session management                                                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

#### Tampering with Data

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  T - TAMPERING WITH DATA                                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Definition: Modifying data or code without authorization                   │
│                                                                             │
│  Security Property Violated: INTEGRITY                                      │
│                                                                             │
│  Examples:                                                                  │
│  • Modifying data in transit                                                │
│  • Changing database records                                                │
│  • Altering configuration files                                             │
│  • Code injection (SQL, XSS)                                                │
│  • Binary patching                                                          │
│  • Log manipulation                                                         │
│                                                                             │
│  Mitigations:                                                               │
│  • Encryption in transit (TLS)                                              │
│  • Digital signatures                                                       │
│  • Hashing and checksums                                                    │
│  • Access controls                                                          │
│  • Input validation                                                         │
│  • Integrity monitoring                                                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

#### Repudiation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  R - REPUDIATION                                                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Definition: Denying having performed an action                             │
│                                                                             │
│  Security Property Violated: NON-REPUDIATION                                │
│                                                                             │
│  Examples:                                                                  │
│  • Claiming "I didn't do that"                                              │
│  • Denying a transaction                                                    │
│  • Deleting audit logs                                                      │
│  • No proof of action origin                                                │
│  • Anonymous actions without traceability                                   │
│                                                                             │
│  Mitigations:                                                               │
│  • Comprehensive audit logging                                              │
│  • Digital signatures                                                       │
│  • Timestamps (trusted)                                                     │
│  • Secure log storage                                                       │
│  • Third-party attestation                                                  │
│  • Blockchain/immutable ledgers                                             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

#### Information Disclosure

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  I - INFORMATION DISCLOSURE                                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Definition: Exposing information to unauthorized parties                   │
│                                                                             │
│  Security Property Violated: CONFIDENTIALITY                                │
│                                                                             │
│  Examples:                                                                  │
│  • Data breaches                                                            │
│  • Eavesdropping on network traffic                                         │
│  • Error messages revealing system info                                     │
│  • Directory listing enabled                                                │
│  • Insecure direct object references                                        │
│  • Memory dumps                                                             │
│  • Backup file exposure                                                     │
│                                                                             │
│  Mitigations:                                                               │
│  • Encryption at rest and in transit                                        │
│  • Access control lists                                                     │
│  • Data classification                                                      │
│  • Secure error handling                                                    │
│  • Data masking/tokenization                                                │
│  • DLP solutions                                                            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

#### Denial of Service

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  D - DENIAL OF SERVICE                                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Definition: Making a system unavailable or degraded                        │
│                                                                             │
│  Security Property Violated: AVAILABILITY                                   │
│                                                                             │
│  Examples:                                                                  │
│  • DDoS attacks                                                             │
│  • Resource exhaustion                                                      │
│  • CPU/memory flooding                                                      │
│  • Disk space consumption                                                   │
│  • Network bandwidth saturation                                             │
│  • Application-level DoS                                                    │
│  • Algorithmic complexity attacks                                           │
│                                                                             │
│  Mitigations:                                                               │
│  • Rate limiting                                                            │
│  • Input validation                                                         │
│  • Resource quotas                                                          │
│  • Load balancing                                                           │
│  • CDN/DDoS protection                                                      │
│  • Auto-scaling                                                             │
│  • Graceful degradation                                                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

#### Elevation of Privilege

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  E - ELEVATION OF PRIVILEGE                                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Definition: Gaining capabilities without proper authorization              │
│                                                                             │
│  Security Property Violated: AUTHORIZATION                                  │
│                                                                             │
│  Examples:                                                                  │
│  • Privilege escalation exploits                                            │
│  • Buffer overflows                                                         │
│  • SQL injection for admin access                                           │
│  • Insecure direct object references                                        │
│  • Missing function-level access control                                    │
│  • Role manipulation                                                        │
│  • Container escape                                                         │
│                                                                             │
│  Mitigations:                                                               │
│  • Least privilege principle                                                │
│  • Role-based access control (RBAC)                                         │
│  • Input validation                                                         │
│  • Sandboxing                                                               │
│  • Secure coding practices                                                  │
│  • Regular patching                                                         │
│  • Privilege separation                                                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

### STRIDE per Element

Different DFD elements are susceptible to different STRIDE threats:

| Element | S | T | R | I | D | E |
|:--------|:-:|:-:|:-:|:-:|:-:|:-:|
| **External Entity** | ✅ | | ✅ | | | |
| **Process** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Data Store** | | ✅ | ✅ | ✅ | ✅ | |
| **Data Flow** | | ✅ | | ✅ | ✅ | |

**Legend:**
- ✅ = This threat category applies to this element type

---

### STRIDE Threat Examples

#### For Web Application Login Flow

| Element | Threat | STRIDE | Example Attack |
|:--------|:-------|:-------|:---------------|
| User | Spoofing | S | Attacker creates fake account |
| Login Form | Tampering | T | XSS to steal credentials |
| Auth Service | Spoofing | S | Service impersonation |
| Auth Service | DoS | D | Brute force attack |
| Session Token | Tampering | T | Session fixation |
| Session Token | Info Disclosure | I | Token leaked in URL |
| User DB | Info Disclosure | I | SQL injection data theft |
| User DB | Tampering | T | Unauthorized record modification |
| API Response | Info Disclosure | I | Verbose error messages |

---

### STRIDE Mitigations

#### Mitigation Patterns by Threat

| Threat | Primary Mitigations | Secondary Controls |
|:-------|:--------------------|:-------------------|
| **Spoofing** | Authentication, Certificates | MFA, Device fingerprinting |
| **Tampering** | Integrity checks, Signatures | Input validation, Code signing |
| **Repudiation** | Audit logs, Digital signatures | Timestamps, Third-party witnesses |
| **Info Disclosure** | Encryption, Access control | DLP, Data classification |
| **DoS** | Rate limiting, Quotas | Auto-scaling, CDN |
| **EoP** | Authorization, Least privilege | Sandboxing, Capability dropping |

---

## 📈 DREAD Risk Rating

DREAD provides a quantitative approach to prioritizing threats. While Microsoft deprecated it internally due to subjectivity concerns, it remains useful for consistent risk communication.

### DREAD Categories

#### Damage Potential (D)

**Question:** How much damage can result from exploiting this vulnerability?

| Score | Rating | Description |
|:------|:-------|:------------|
| 0 | None | No damage |
| 1-3 | Low | Minor inconvenience, easily recovered |
| 4-6 | Medium | Data corruption, limited financial loss |
| 7-9 | High | Significant data breach, major financial loss |
| 10 | Critical | Complete system compromise, business failure |

---

#### Reproducibility (R)

**Question:** How easy is it to reproduce the attack?

| Score | Rating | Description |
|:------|:-------|:------------|
| 0 | None | Cannot be reproduced |
| 1-3 | Low | Rarely reproducible, requires specific conditions |
| 4-6 | Medium | Reproducible with some effort |
| 7-9 | High | Easily reproducible by following steps |
| 10 | Critical | Always reproducible, automated tools exist |

---

#### Exploitability (E)

**Question:** How easy is it to exploit this vulnerability?

| Score | Rating | Description |
|:------|:-------|:------------|
| 0 | None | Cannot be exploited |
| 1-3 | Low | Requires advanced skills, custom tools |
| 4-6 | Medium | Requires some technical knowledge |
| 7-9 | High | Exploit kits available, script kiddie level |
| 10 | Critical | No skill required, automated attacks |

---

#### Affected Users (A)

**Question:** How many users would be affected?

| Score | Rating | Description |
|:------|:-------|:------------|
| 0 | None | No users affected |
| 1-3 | Low | < 1% of users, individual impact |
| 4-6 | Medium | 1-50% of users |
| 7-9 | High | 50-90% of users |
| 10 | Critical | All users affected |

---

#### Discoverability (D)

**Question:** How easy is it to discover this vulnerability?

| Score | Rating | Description |
|:------|:-------|:------------|
| 0 | None | Impossible to discover |
| 1-3 | Low | Requires source code access, internal knowledge |
| 4-6 | Medium | Discoverable through testing/fuzzing |
| 7-9 | High | Obvious in logs, easily found |
| 10 | Critical | Publicly known, CVE exists |

> **Note:** Some organizations use "DREAD-D" (DREAD minus Discoverability) to avoid security through obscurity.

---

### Scoring Guide

#### Calculation

```
DREAD Score = (D + R + E + A + D) / 5
```

#### Risk Levels

| Score | Risk Level | Action Required |
|:------|:-----------|:----------------|
| 0.0 - 2.9 | Low | Accept risk, monitor |
| 3.0 - 5.9 | Medium | Plan remediation |
| 6.0 - 8.9 | High | Prioritize remediation |
| 9.0 - 10.0 | Critical | Immediate action required |

---

### DREAD Examples

#### Example 1: SQL Injection in Login Form

| Category | Score | Justification |
|:---------|:------|:--------------|
| **D**amage | 9 | Full database access possible |
| **R**eproducibility | 8 | Consistent with basic input |
| **E**xploitability | 7 | SQLmap automates attack |
| **A**ffected Users | 10 | All users' data at risk |
| **D**iscoverability | 8 | Found by basic security scan |
| **Total** | **42/50** | |
| **Average** | **8.4** | **HIGH RISK** |

---

#### Example 2: Missing HTTPS on Non-Sensitive Page

| Category | Score | Justification |
|:---------|:------|:--------------|
| **D**amage | 2 | No sensitive data exposed |
| **R**eproducibility | 10 | Always accessible |
| **E**xploitability | 4 | Requires network position |
| **A**ffected Users | 5 | Affects users on public WiFi |
| **D**iscoverability | 10 | Visible in browser |
| **Total** | **31/50** | |
| **Average** | **6.2** | **MEDIUM-HIGH RISK** |

---

#### Example 3: Weak Password Policy

| Category | Score | Justification |
|:---------|:------|:--------------|
| **D**amage | 7 | Account takeover possible |
| **R**eproducibility | 6 | Depends on password strength |
| **E**xploitability | 5 | Requires credential stuffing |
| **A**ffected Users | 4 | Users with weak passwords |
| **D**iscoverability | 6 | Policy visible during registration |
| **Total** | **28/50** | |
| **Average** | **5.6** | **MEDIUM RISK** |

---

## 🍝 PASTA Methodology

PASTA (Process for Attack Simulation and Threat Analysis) is a seven-stage, risk-centric threat modeling methodology developed by Tony UcedaVélez and Marco M. Morana.

### The Seven Stages of PASTA

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        PASTA: SEVEN STAGES                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │ STAGE 1: Define Objectives                                            │  │
│  │ • Identify business objectives                                        │  │
│  │ • Define security requirements                                        │  │
│  │ • Establish compliance requirements                                   │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                    ↓                                        │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │ STAGE 2: Define Technical Scope                                       │  │
│  │ • Document application architecture                                   │  │
│  │ • Identify components and dependencies                                │  │
│  │ • Map technology stack                                                │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                    ↓                                        │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │ STAGE 3: Decompose Application                                        │  │
│  │ • Create Data Flow Diagrams                                           │  │
│  │ • Identify trust boundaries                                           │  │
│  │ • Document entry/exit points                                          │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                    ↓                                        │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │ STAGE 4: Threat Analysis                                              │  │
│  │ • Research applicable threats                                         │  │
│  │ • Build custom threat library                                         │  │
│  │ • Create attack trees                                                 │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                    ↓                                        │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │ STAGE 5: Vulnerability Analysis                                       │  │
│  │ • Identify vulnerabilities                                            │  │
│  │ • Correlate with threats                                              │  │
│  │ • Map to attack surface                                               │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                    ↓                                        │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │ STAGE 6: Attack Modeling                                              │  │
│  │ • Simulate attacks                                                    │  │
│  │ • Validate threat viability                                           │  │
│  │ • Determine attack patterns                                           │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                    ↓                                        │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │ STAGE 7: Risk & Impact Analysis                                       │  │
│  │ • Calculate risk scores                                               │  │
│  │ • Prioritize remediation                                              │  │
│  │ • Define countermeasures                                              │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

### PASTA Stage Details

#### Stage 1: Define Business Objectives

**Purpose:** Align security with business goals

**Activities:**
- Interview stakeholders
- Review business requirements
- Identify regulatory requirements (GDPR, PCI-DSS, HIPAA)
- Define risk appetite

**Outputs:**
- Business objective document
- Security requirements matrix
- Compliance checklist

---

#### Stage 2: Define Technical Scope

**Purpose:** Understand the technical landscape

**Activities:**
- Document architecture components
- Identify all technologies used
- Map dependencies (internal and external)
- Define boundaries

**Outputs:**
- Technology inventory
- Architecture documentation
- Dependency map

---

#### Stage 3: Application Decomposition

**Purpose:** Create detailed system view

**Activities:**
- Create Data Flow Diagrams
- Identify trust boundaries
- Document data types and sensitivity
- Map user roles and access levels

**Outputs:**
- Level 0, 1, 2 DFDs
- Trust boundary documentation
- Data classification

---

#### Stage 4: Threat Analysis

**Purpose:** Identify relevant threats

**Activities:**
- Research threat intelligence
- Use threat libraries (CAPEC, MITRE ATT&CK)
- Build custom threat library
- Create attack trees

**Outputs:**
- Threat library
- Attack trees
- Threat-to-asset mapping

---

#### Stage 5: Vulnerability Analysis

**Purpose:** Find weaknesses that could be exploited

**Activities:**
- Review code and configurations
- Conduct security testing
- Map vulnerabilities to threats
- Assess exploitability

**Outputs:**
- Vulnerability inventory
- Vulnerability-threat correlation
- Weakness assessment

---

#### Stage 6: Attack Modeling

**Purpose:** Simulate real attacks

**Activities:**
- Penetration testing
- Attack simulation
- Validate attack viability
- Document attack patterns

**Outputs:**
- Attack scenarios
- Proof of concept exploits
- Attack viability assessment

---

#### Stage 7: Risk & Impact Analysis

**Purpose:** Quantify and prioritize risks

**Activities:**
- Calculate risk scores
- Assess business impact
- Prioritize remediation
- Define countermeasures

**Outputs:**
- Risk register
- Prioritized remediation plan
- Countermeasure recommendations

---

### PASTA vs STRIDE Comparison

| Aspect | PASTA | STRIDE |
|:-------|:------|:-------|
| **Approach** | Risk-centric, business-aligned | Threat-centric, technical |
| **Stages** | 7 structured stages | Per-element analysis |
| **Complexity** | High | Low-Medium |
| **Time Required** | Days to weeks | Hours to days |
| **Team Size** | Cross-functional | Technical team |
| **Output** | Business risk report | Technical threat list |
| **Best For** | Enterprise, compliance | Agile, development |
| **Attack Simulation** | Yes (Stage 6) | No |
| **Business Context** | Built-in (Stage 1) | Optional |

---

## 🛠️ Microsoft Threat Modeling Tool (TMT)

### Overview

The Microsoft Threat Modeling Tool is a free application that makes threat modeling accessible to all developers. It uses DFD-based modeling and auto-generates threats based on STRIDE.

### Installation & Setup

#### System Requirements

- Windows 10/11 or Windows Server 2016+
- .NET Framework 4.7.2+
- Internet connection (for updates)

#### Installation

1. Download from: https://aka.ms/threatmodelingtool
2. Run the installer
3. Launch from Start menu

#### First Launch

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    TMT FIRST LAUNCH CHECKLIST                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ☐ Accept license agreement                                                 │
│  ☐ Choose template (Azure, SDL, Generic)                                    │
│  ☐ Create new model or open existing                                        │
│  ☐ Familiarize with stencil palette                                         │
│  ☐ Review keyboard shortcuts                                                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

### Creating Threat Models

#### Step 1: Create New Model

1. Click "Create A Model"
2. Select template (recommended: Azure Template for cloud apps)
3. Give model a name

#### Step 2: Add Elements

**From Stencil Palette:**
- Drag and drop elements to canvas
- Use element-specific stencils for accuracy

**Common Stencils:**

| Category | Elements |
|:---------|:---------|
| **Generic** | Process, Data Store, External Interactor, Data Flow |
| **Azure** | App Service, SQL Database, Blob Storage, Azure AD |
| **AWS** | EC2, S3, RDS, Lambda |

#### Step 3: Connect Elements

1. Select Data Flow from stencil
2. Click source element
3. Click destination element
4. Configure flow properties

#### Step 4: Define Trust Boundaries

1. Select Trust Boundary from stencil
2. Draw boundary around elements
3. Name the boundary appropriately

#### Step 5: Configure Properties

**For each element, set:**
- Name
- Description
- Technology type
- Authentication method
- Data classification

---

### Available Templates

| Template | Use Case | Threats Generated |
|:---------|:---------|:------------------|
| **SDL TM Knowledge Base** | General applications | Full STRIDE |
| **Azure Template** | Azure cloud apps | Azure-specific + STRIDE |
| **AWS Template** | AWS cloud apps | AWS-specific + STRIDE |
| **Generic Template** | Any application | Basic STRIDE |

---

### Generating Reports

#### Analysis View

1. Click "View" → "Analysis View"
2. Review auto-generated threats
3. For each threat:
   - Set priority (High/Medium/Low)
   - Set status (Not Started/Mitigated/Not Applicable)
   - Add justification
   - Document mitigation

#### Export Options

**HTML Report:**
- File → Generate Full Report
- Includes all threats, mitigations, diagrams

**Threat List Export:**
- Copy/paste to Excel
- Integration with issue trackers

---

### TMT Best Practices

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    TMT BEST PRACTICES                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  DO:                                                                        │
│  ✅ Start with context diagram, then decompose                              │
│  ✅ Use specific stencils (not generic) when available                      │
│  ✅ Set accurate element properties                                         │
│  ✅ Review ALL auto-generated threats                                       │
│  ✅ Save models to source control                                           │
│  ✅ Update models when architecture changes                                 │
│  ✅ Share models with team via OneDrive                                     │
│                                                                             │
│  DON'T:                                                                     │
│  ❌ Ignore auto-generated threats without review                            │
│  ❌ Leave threat status as "Not Started"                                    │
│  ❌ Skip mitigation documentation                                           │
│  ❌ Create overly complex diagrams                                          │
│  ❌ Forget trust boundaries                                                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 🔄 Threat Modeling Process

### Phase 1: Planning

**Duration:** 1-2 days

**Activities:**
- Define scope and boundaries
- Identify stakeholders
- Gather documentation
- Schedule sessions
- Select methodology

**Checklist:**

```
☐ Scope statement defined
☐ Architecture documentation available
☐ Security requirements identified
☐ Stakeholders identified and scheduled
☐ Tools and templates ready
☐ Threat libraries accessible
```

---

### Phase 2: Diagramming

**Duration:** 2-4 hours per subsystem

**Activities:**
- Create DFDs
- Identify trust boundaries
- Document data flows
- Review with architects

**Deliverables:**
- Level 0 (Context) diagram
- Level 1 (System) diagram
- Level 2 (Component) diagrams (as needed)

---

### Phase 3: Threat Analysis

**Duration:** 2-4 hours per session

**Activities:**
- Apply STRIDE to each element
- Use threat libraries
- Brainstorm attack scenarios
- Document threats

**Session Format:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    THREAT MODELING SESSION AGENDA                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  0:00 - 0:15    Introduction and scope review                               │
│  0:15 - 0:45    DFD walkthrough and validation                              │
│  0:45 - 1:30    STRIDE analysis per element                                 │
│  1:30 - 1:45    Break                                                       │
│  1:45 - 2:15    Threat prioritization (DREAD)                               │
│  2:15 - 2:45    Mitigation brainstorming                                    │
│  2:45 - 3:00    Action items and next steps                                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

### Phase 4: Mitigation

**Duration:** Ongoing

**Activities:**
- Design countermeasures
- Create security requirements
- Assign ownership
- Track implementation

**Mitigation Template:**

| Threat ID | Threat Description | Mitigation | Owner | Status | Target Date |
|:----------|:-------------------|:-----------|:------|:-------|:------------|
| T-001 | SQL Injection | Parameterized queries | Dev Team | In Progress | Q1 |
| T-002 | Session Hijacking | Secure cookies + rotation | Security | Complete | Done |
| T-003 | DoS via API | Rate limiting | Platform | Not Started | Q2 |

---

### Phase 5: Validation

**Duration:** 1-2 days

**Activities:**
- Review completeness
- Verify mitigations
- Test controls
- Update threat model
- Sign-off

**Validation Checklist:**

```
☐ All DFD elements have been analyzed
☐ All STRIDE categories considered per element
☐ All identified threats have mitigation plans
☐ Mitigations have been tested
☐ Risk ratings validated
☐ Documentation complete
☐ Stakeholder sign-off obtained
☐ Model stored in version control
☐ Review date scheduled
```

---

## 📚 Threat Libraries

### CAPEC (Common Attack Pattern Enumeration and Classification)

**URL:** https://capec.mitre.org/

**Categories:**
- Supply Chain Attacks
- Social Engineering
- Abuse of Functionality
- Data Leakage
- Resource Manipulation
- Injection Attacks
- Protocol Manipulation

**Example CAPEC IDs:**

| CAPEC ID | Name | Description |
|:---------|:-----|:------------|
| CAPEC-66 | SQL Injection | Insert SQL commands |
| CAPEC-86 | XSS | Inject malicious scripts |
| CAPEC-112 | Brute Force | Guess credentials |
| CAPEC-115 | Authentication Bypass | Circumvent auth |
| CAPEC-122 | Privilege Abuse | Misuse granted permissions |

---

### MITRE ATT&CK

**URL:** https://attack.mitre.org/

**Matrices:**
- Enterprise
- Mobile
- ICS

**Tactics (Enterprise):**
1. Reconnaissance
2. Resource Development
3. Initial Access
4. Execution
5. Persistence
6. Privilege Escalation
7. Defense Evasion
8. Credential Access
9. Discovery
10. Lateral Movement
11. Collection
12. Command and Control
13. Exfiltration
14. Impact

---

### OWASP Top 10

**URL:** https://owasp.org/Top10/

| Rank | Category | Threat Modeling Focus |
|:-----|:---------|:---------------------|
| A01 | Broken Access Control | EoP, Info Disclosure |
| A02 | Cryptographic Failures | Info Disclosure |
| A03 | Injection | Tampering, EoP |
| A04 | Insecure Design | All STRIDE |
| A05 | Security Misconfiguration | All STRIDE |
| A06 | Vulnerable Components | All STRIDE |
| A07 | Auth Failures | Spoofing, EoP |
| A08 | Software/Data Integrity | Tampering |
| A09 | Security Logging Failures | Repudiation |
| A10 | SSRF | Info Disclosure, EoP |

---

## 🛡️ Mitigation Strategies

### Mitigation by STRIDE Category

#### Spoofing Mitigations

| Control | Implementation | Example |
|:--------|:---------------|:--------|
| **Authentication** | MFA, Certificates | Auth0, Okta |
| **Session Management** | Secure cookies, short expiry | HttpOnly, Secure flags |
| **Token Validation** | JWT verification | Signature validation |
| **Device Binding** | Hardware tokens | FIDO2, WebAuthn |

---

#### Tampering Mitigations

| Control | Implementation | Example |
|:--------|:---------------|:--------|
| **Encryption** | TLS for transit | TLS 1.3 |
| **Integrity Checks** | HMAC, Digital signatures | SHA-256 HMAC |
| **Input Validation** | Whitelist validation | Schema validation |
| **Code Signing** | Signed binaries | Sigstore |

---

#### Repudiation Mitigations

| Control | Implementation | Example |
|:--------|:---------------|:--------|
| **Audit Logging** | Comprehensive logs | SIEM integration |
| **Timestamps** | Trusted time source | NTP, RFC 3161 |
| **Digital Signatures** | Non-repudiable actions | PKI signatures |
| **Log Protection** | Immutable logs | Write-once storage |

---

#### Information Disclosure Mitigations

| Control | Implementation | Example |
|:--------|:---------------|:--------|
| **Encryption at Rest** | Database encryption | AES-256, TDE |
| **Data Masking** | PII protection | Tokenization |
| **Access Control** | RBAC, ABAC | IAM policies |
| **Error Handling** | Generic errors | No stack traces |

---

#### Denial of Service Mitigations

| Control | Implementation | Example |
|:--------|:---------------|:--------|
| **Rate Limiting** | Request throttling | Token bucket |
| **Resource Quotas** | CPU/memory limits | Container limits |
| **Load Balancing** | Distribute traffic | ALB, HAProxy |
| **DDoS Protection** | Edge filtering | CloudFlare, AWS Shield |

---

#### Elevation of Privilege Mitigations

| Control | Implementation | Example |
|:--------|:---------------|:--------|
| **Least Privilege** | Minimal permissions | IAM policies |
| **Sandboxing** | Process isolation | Containers, VMs |
| **Input Validation** | Prevent injection | Parameterized queries |
| **Capability Dropping** | Remove privileges | Linux capabilities |

---

## 🔗 Integration with SDLC

### Threat Modeling in Agile

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    THREAT MODELING IN AGILE SPRINTS                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  SPRINT PLANNING                                                            │
│  ├── Review security backlog                                                │
│  ├── Identify features requiring threat modeling                            │
│  └── Estimate threat modeling effort                                        │
│                                                                             │
│  SPRINT EXECUTION                                                           │
│  ├── Threat model new features (before coding)                              │
│  ├── Update existing models (when architecture changes)                     │
│  └── Security review of implementations                                     │
│                                                                             │
│  SPRINT REVIEW                                                              │
│  ├── Demo security controls                                                 │
│  ├── Review threat model updates                                            │
│  └── Assess residual risks                                                  │
│                                                                             │
│  RETROSPECTIVE                                                              │
│  ├── Security lessons learned                                               │
│  ├── Process improvements                                                   │
│  └── Update threat modeling practices                                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Threat Modeling Triggers in CI/CD

```yaml
# Example: Threat Model Review Gate
threat_model_review:
  triggers:
    - architecture_change
    - new_external_integration
    - new_data_type
    - new_authentication_flow
    - annual_review_due
  
  requirements:
    - updated_dfd
    - stride_analysis_complete
    - mitigations_documented
    - security_signoff
```

---

## 📋 Templates & Checklists

### Threat Modeling Session Checklist

```
PRE-SESSION
☐ Architecture documentation collected
☐ Stakeholders identified and invited
☐ Tools and templates ready
☐ Previous threat models reviewed
☐ Threat libraries accessible

DURING SESSION
☐ Scope confirmed with attendees
☐ DFD created/validated
☐ Trust boundaries identified
☐ STRIDE applied to all elements
☐ Threats documented with IDs
☐ Initial risk ratings assigned
☐ Mitigation ideas captured

POST-SESSION
☐ Threat model document completed
☐ Mitigations assigned owners
☐ Tickets created in issue tracker
☐ Model stored in version control
☐ Review date scheduled
```

---

### Threat Documentation Template

```markdown
## Threat: [T-XXX] [Threat Name]

### Description
[Detailed description of the threat]

### STRIDE Category
[S/T/R/I/D/E]

### Affected Component
[DFD element name]

### Attack Scenario
1. [Step 1]
2. [Step 2]
3. [Step 3]

### Prerequisites
- [Prerequisite 1]
- [Prerequisite 2]

### DREAD Score
| D | R | E | A | D | Total | Avg |
|---|---|---|---|---|-------|-----|
| X | X | X | X | X | XX    | X.X |

### Risk Level
[Critical/High/Medium/Low]

### Mitigation
[Recommended countermeasure]

### Status
[Not Started/In Progress/Mitigated/Accepted/Not Applicable]

### Owner
[Team/Individual]

### References
- [CAPEC-XXX]
- [CWE-XXX]
- [MITRE ATT&CK TXX.XXX]
```

---

### DFD Review Checklist

```
COMPLETENESS
☐ All external entities identified
☐ All processes documented
☐ All data stores included
☐ All data flows shown
☐ All trust boundaries drawn

ACCURACY
☐ Data flow directions correct
☐ Trust levels accurate
☐ Element names descriptive
☐ Protocols documented
☐ Authentication methods noted

CLARITY
☐ Diagram readable (not cluttered)
☐ Legend included
☐ Labels visible
☐ Trust boundaries clear
☐ Version number present
```

---

## ⚠️ Common Mistakes to Avoid

### DFD Mistakes

| Mistake | Problem | Solution |
|:--------|:--------|:---------|
| **Too detailed** | Overwhelming, miss forest for trees | Start at Level 0, decompose as needed |
| **Missing trust boundaries** | Threats at boundaries missed | Always identify privilege changes |
| **Unlabeled flows** | Unclear data types | Label all flows with data type |
| **Missing data stores** | Persistence risks ignored | Include all storage locations |
| **Self-referential flows** | Invalid DFD | Processes can't flow to themselves |

---

### Threat Analysis Mistakes

| Mistake | Problem | Solution |
|:--------|:--------|:---------|
| **Only obvious threats** | Subtle risks missed | Use STRIDE systematically |
| **Copying previous models** | Context-specific threats missed | Analyze each system fresh |
| **No prioritization** | All threats treated equally | Use DREAD or similar |
| **Ignoring insider threats** | Over-focus on external | Consider malicious insiders |
| **Static analysis** | Model becomes outdated | Regular reviews and updates |

---

### Mitigation Mistakes

| Mistake | Problem | Solution |
|:--------|:--------|:---------|
| **No owner assigned** | Mitigations not implemented | Assign explicit ownership |
| **Unverified mitigations** | Controls may not work | Test and validate |
| **Over-engineering** | Unnecessary complexity | Risk-based approach |
| **Under-engineering** | Residual risk too high | Meet security requirements |
| **No follow-up** | Status unknown | Track in issue system |

---

## 🔧 Tools & Resources

### Threat Modeling Tools

| Tool | Type | Cost | Best For |
|:-----|:-----|:-----|:---------|
| **Microsoft TMT** | Desktop | Free | General purpose, Azure |
| **OWASP Threat Dragon** | Web | Free | Open source, simple |
| **IriusRisk** | SaaS | Paid | Enterprise, automation |
| **ThreatModeler** | SaaS | Paid | Enterprise, VAST |
| **Threagile** | CLI | Free | DevOps, YAML-based |
| **pytm** | Python | Free | Code-based modeling |

### Diagramming Tools

| Tool | Use Case | Features |
|:-----|:---------|:---------|
| **Draw.io/diagrams.net** | Free diagramming | Stencils, collaboration |
| **Lucidchart** | Professional diagrams | Templates, sharing |
| **Miro** | Collaborative whiteboard | Real-time collaboration |
| **PlantUML** | Diagrams as code | Version control friendly |
| **Mermaid** | Markdown diagrams | GitHub integration |

### Learning Resources

**Microsoft:**
- [SDL Threat Modeling](https://www.microsoft.com/en-us/securityengineering/sdl/threatmodeling)
- [TMT Documentation](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool)
- [Microsoft Learn - Threat Modeling](https://learn.microsoft.com/en-us/training/paths/tm-threat-modeling-fundamentals/)

**OWASP:**
- [Threat Modeling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html)
- [Threat Modeling Process](https://owasp.org/www-community/Threat_Modeling_Process)

**Books:**
- "Threat Modeling: Designing for Security" by Adam Shostack
- "Risk Centric Threat Modeling" by Tony UcedaVélez

**Community:**
- [Threat Modeling Manifesto](https://www.threatmodelingmanifesto.org/)
- [Threat Modeling Connect](https://threatmodelingconnect.com/)

---

## 📄 License

This playbook is licensed under the **MIT License**.

---

<p align="center">
  <strong>⭐ Star this repository if you found it useful!</strong>
</p>

<p align="center">
  <em>Last Updated: December 2025 | Version 1.0</em>
</p>

<p align="center">
  <a href="#️-threat-modeling-playbook">Back to Top ↑</a>
</p>
