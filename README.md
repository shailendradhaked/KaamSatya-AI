# KaamSatya AI

**AI-Powered Civic Work Verification & Accountability System**  
A student-developed civic-technology prototype by **UrbanFlow AI, Poornima University, Jaipur**.

[Live prototype](https://kamasatya.site/) · [Private source repository](https://github.com/shailendradhaked/KaamSatya-AI-Source)

## The idea

KaamSatya AI explores how civic-work records, submitted evidence and review decisions can be organized in one traceable workflow. It is designed to support verification of reported civic-work completion—not to replace authorized human reviewers.

## Prototype workflow

1. A work order is created and assigned.
2. Field staff records progress and submits supporting evidence.
3. The system performs available evidence checks and produces review signals.
4. A supervisor or authorized reviewer examines the evidence and records a decision.
5. Cases requiring attention can be routed for follow-up or escalation.

## Main areas

- Role-based interfaces for administration, supervisors, field staff and citizens
- Work-order tracking and evidence submission
- AI-assisted review signals and evidence checks
- Location, timestamp and duplicate-evidence checks where data is available
- Human review, status tracking and escalation workflow
- Audit-oriented activity and review records

## Technology

- **Backend:** PHP
- **Database:** MySQL / MariaDB (PDO)
- **Frontend:** HTML, CSS and JavaScript
- **Hosting:** Apache-compatible environment
- **AI integration:** optional Gemini Vision API configuration

The exact availability of external AI services and individual checks depends on configuration and deployment. This repository page describes the prototype concept; it does not claim independently validated AI accuracy or production readiness.

## Important scope and safeguards

- This is a **student-developed prototype**, not an official government platform.
- No government partnership, endorsement, deployment or adoption is claimed.
- AI-generated flags are review signals, not proof of fraud or misconduct.
- Human assessment is required before consequential decisions.
- No performance metrics or pilot outcomes are claimed here.

## Team

**UrbanFlow AI** · Poornima University, Jaipur

## Links

- Live prototype: https://kamasatya.site/
- Private source code: https://github.com/shailendradhaked/KaamSatya-AI-Source
