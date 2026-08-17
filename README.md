# TypeScript Policy Audit and Evidence Ledger

## The Problem

Compliance teams need a durable way to connect policies, control evidence, remediation work, and audit events without relying on disconnected spreadsheets or informal status updates.

## The Solution

This TypeScript service provides a typed evidence ledger, duplicate protection, control scoring, remediation ready states, and a LAN dashboard foundation for policy operations.

## Live Demo & Tech Stack

| Layer | Technologies |
|---|---|
| Runtime | Node.js 22 and TypeScript 5.6 |
| Ledger | Typed evidence records and duplicate hashes |
| Workflow | Control scoring and remediation states |
| Client | Responsive HTML5 and CSS3 dashboard |
| Quality | Node test runner and GitHub Actions |

## Local Setup & Run Instructions

```bash
npm install
npm test
npm run build
./start-lan.sh
```

The dashboard binds to `0.0.0.0:8450` for LAN access. For commercial deployment, add durable storage, authenticated roles, signed evidence, immutable event persistence, and TLS.

## System Documentation (Mermaid.js)

### System Architecture Diagram
```mermaid
flowchart LR
 Owner[Policy owner] --> API[TypeScript ledger]
 API --> Controls[Control evaluator]
 Controls --> Evidence[(Evidence ledger)]
 Evidence --> Remediation[Remediation queue]
 Evidence --> Dashboard[LAN dashboard]
```

### Entity-Relationship Diagram (ERD)
```mermaid
erDiagram
 POLICY ||--o{ CONTROL : defines
 CONTROL ||--o{ EVIDENCE : receives
 EVIDENCE ||--o{ REMEDIATION : may_create
 POLICY { int id string name }
 CONTROL { int id int policy_id string code string status }
 EVIDENCE { int id int control_id string hash string status }
 REMEDIATION { int id int evidence_id string owner string status }
```

### Data Flow Diagram
```mermaid
flowchart TB
 Policy[Policy] --> Control[Control definition]
 Control --> Submit[Evidence submission]
 Submit --> Validate[Validate hash and status]
 Validate --> Score[Calculate control score]
 Score --> Remedy[Open remediation if needed]
 Remedy --> Report[Publish audit report]
```

### Use Case Diagram
```mermaid
flowchart LR
 Owner((Policy owner)) --> Register[Register policy]
 Contributor((Contributor)) --> Submit[Submit evidence]
 Reviewer((Reviewer)) --> Score[Review control score]
 Auditor((Auditor)) --> Export[Inspect evidence ledger]
 Submit --> Platform[Policy audit ledger]
 Register --> Platform
 Score --> Platform
 Export --> Platform
```

### Sequence Diagram for the Core User Interaction Loop
```mermaid
sequenceDiagram
 participant C as Contributor
 participant L as Ledger
 participant V as Validator
 participant S as Scorer
 participant R as Reviewer
 C->>L: Submit control evidence
 L->>V: Validate hash and status
 V-->>L: Return validation result
 L->>S: Recalculate control score
 S-->>R: Present review state
 R-->>C: Return remediation decision
```

## Owner

Created and maintained by Kholipha Ahmmad Al-Amin.

Software Engineer and AI Specialist.

Founder and CEO of EquiSaaS BD.

Principal Consultant at AR IT Consultancy.

Full Stack Developer and SaaS Product Builder.

### Official links

- Portfolio: https://kholipha-ahmmad-al-amin.equisaas-bd.com/
- GitHub: https://github.com/kholipha-ahmmad-al-amin
- LinkedIn: https://www.linkedin.com/in/kholipha-ahmmad-al-amin
- X: https://x.com/al_amin5519
- Facebook: https://www.facebook.com/kholipha.ahmmad.al.amin
- Instagram: https://www.instagram.com/kholipha-ahmmad-al-amin

## Ownership

This project was created and is maintained by Kholipha Ahmmad Al-Amin.
