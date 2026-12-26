# Mukkesh Rao L.N — Security Operations & Detection Engineering Profile

> **Role Focus:** Entry-Level SOC Analyst · Blue Team Operations · Endpoint & Log Analysis  
> **Location:** Salem, Tamil Nadu, India  
> **Education:** B.Sc. Computer Science (2024–2027), KSR College of Arts and Science, Tiruchengode  
> **Portfolio:** [https://soc-portfolio-ten.vercel.app/](https://soc-portfolio-ten.vercel.app/)  
> **LinkedIn:** [https://www.linkedin.com/in/mukkesh-rao-2594a331b/](https://www.linkedin.com/in/mukkesh-rao-2594a331b/)  
> **Contact:** [themuvaren@gmail.com](mailto:themuvaren@gmail.com) · +91 7418051269

---

## Executive Summary

I am a B.Sc. Computer Science student focused on defensive cybersecurity, security operations center (SOC) workflows, log analysis, and practical Python/Linux tooling. Rather than treating alerts as isolated notifications, I approach monitoring around **context correlation, disciplined triage documentation, and repeatable containment steps**.

My background combines hands-on Linux administration, core networking fundamentals, structured event logging, and full-stack engineering exposure—allowing me to understand both how suspicious activity behaves at the host/application layer and how analysts inspect it under time pressure.

---

## Table of Contents

1. [Core SOC & Defensive Capabilities](#core-soc--defensive-capabilities)
2. [Flagship Project: AI-Powered USB Behavioral Threat Intelligence Platform](#flagship-project-ai-powered-usb-behavioral-threat-intelligence-platform)
3. [Additional Technical & Engineering Work](#additional-technical--engineering-work)
4. [Analyst Triage & Investigation Workflow](#analyst-triage--investigation-workflow)
5. [Certifications, Training & Continuous Learning](#certifications-training--continuous-learning)
6. [Operating Environment & Tooling](#operating-environment--tooling)
7. [Repository Structure & How to Explore](#repository-structure--how-to-explore)
8. [Contact & Availability](#contact--availability)

---

## Core SOC & Defensive Capabilities

| Domain | Practical Scope | What I Focus On |
| :--- | :--- | :--- |
| **Alert Triage & Monitoring** | Tier-1 / Tier-2 readiness | Separating true anomalies from routine administrative noise, scoping affected assets, and writing clear escalation handoffs |
| **Log & Telemetry Analysis** | Host, auth, and device events | Tracing timestamps, user sessions, and hardware attach/detach sequences to spot unauthorized or out-of-policy behavior |
| **Incident Response Foundations** | Containment & preservation | Following structured IR stages (Preparation, Detection & Analysis, Containment, Eradication, Recovery, Lessons Learned) |
| **Linux System Administration** | Ubuntu & CLI workflows | Inspecting services, file permissions, processes, and system logs from the command line |
| **Networking Fundamentals** | Traffic & boundary awareness | Understanding TCP/IP, ports, DNS, routing, and common exposure vectors during investigation |
| **Security Automation & Apps** | Python, Flask, SQLite/PostgreSQL | Building lightweight backends, log-backed dashboards, and structured records for auditability |

---

## Flagship Project: AI-Powered USB Behavioral Threat Intelligence Platform

**Context:** Final-year academic project built around endpoint hardware visibility and behavioral anomaly tracking.

### Problem Statement
Unmonitored removable media remains a practical vector for unauthorized data transfer, policy bypasses, and rogue device staging. Basic allow/block lists often miss context—such as *when* a device connects, *which* user session is active, or whether a device exhibits unusual attachment patterns.

### System Architecture & Data Flow

```text
[ USB Hardware Events ]
          │
          ▼
[ Behavioral Monitor & Collector ]
          │
          ├──► Anomaly / Policy Evaluation
          │
          ▼
[ Flask Application Layer ] ──► [ SQLite Event & Forensic Log Store ]
          │
          ▼
[ SOC-Style Triage & Review Interface ]
