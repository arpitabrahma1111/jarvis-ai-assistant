# 🤖 Jarvis — Personal AI Assistant
### A fully local, multi-model AI assistant built from scratch with Python + Streamlit

> **Built and deployed on personal hardware** — AMD Ryzen 3, 8GB RAM, Windows 11.  
> Zero cloud dependency. All data stays local.

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat-square&logo=python)
![Streamlit](https://img.shields.io/badge/Streamlit-UI-red?style=flat-square)
![Claude](https://img.shields.io/badge/Claude-API-orange?style=flat-square)
![Groq](https://img.shields.io/badge/Groq-Free_tier-purple?style=flat-square)
![Gemini](https://img.shields.io/badge/Gemini-Free_tier-blue?style=flat-square)
![n8n](https://img.shields.io/badge/n8n-Automation-green?style=flat-square)

---

## What Is Jarvis?

Jarvis is a personal AI command center — a modular, locally-hosted assistant that combines multiple LLMs, proactive scheduling, business automation, and security monitoring into a single Streamlit dashboard.

Built entirely from scratch as a personal AI engineering project. No templates, no tutorials — designed around real daily workflows.

---

## Architecture — 8 Modules

```
┌─────────────────────────────────────────────────────┐
│                  JARVIS DASHBOARD                   │
│              (Streamlit — localhost:8501)            │
├──────────┬──────────┬──────────┬────────────────────┤
│  Multi   │ Creative │Proactive │  Memory            │
│  Brain   │ Studio   │ Engine   │  Engine            │
├──────────┼──────────┼──────────┼────────────────────┤
│ Business │  Spend   │ Security │  Backup            │
│   God    │ Guardian │ Monitor  │  System            │
└──────────┴──────────┴──────────┴────────────────────┘
         │              │              │
    Claude API      Groq API      Gemini API
    (primary)       (free)        (free)
```

| Module | Purpose |
|---|---|
| `multi_brain` | Routes queries to best model — Claude, Groq, or Gemini based on task type |
| `creative_studio` | AI image generation via Ideogram + fal.ai |
| `proactive_engine` | Scheduled tasks — morning brief, content ideas, evening wrap-up |
| `memory_engine` | Persistent context across sessions |
| `business_god` | Business planning, product launches, revenue tracking |
| `spend_guardian` | Daily API spend tracking with ₹84/day hard cap |
| `security_monitor` | System security dashboard — file integrity, login monitoring |
| `backup_system` | AES-256 encrypted automated backups |

---

## Key Features

### Multi-model routing
Automatically selects the best LLM for each task type — Claude for deep reasoning, Groq for speed, Gemini for multimodal tasks. Single interface, three brains.

### Proactive engine (scheduled tasks)
No manual triggering needed — Jarvis runs on a schedule:

| Time | Task |
|---|---|
| 7:30 AM | Morning brief — weather, tasks, priorities |
| 9:00 AM | Content ideas for the day |
| 6:00 PM | Daily wrap-up and progress summary |
| Monday 9 AM | Weekly security score report |
| Sunday 9 AM | AES-256 encrypted backup |

### Security hardening
Improved personal machine security score from **3/10 → 9.5/10** (45/48 checks passing):
- SHA-256 file integrity monitoring
- Brute force lockout configuration
- SMB port hardening
- Active threat detection monitoring
- Removed conflicting security software

### Spend guardian
Daily API cost hard cap — prevents runaway spending across all three API providers. Real-time spend dashboard with per-module breakdown.

---

## Tech Stack

| Category | Tools |
|---|---|
| Core language | Python 3.10+ |
| UI framework | Streamlit |
| Primary LLM | Claude API (Anthropic) |
| Secondary LLMs | Groq (free tier), Gemini (free tier) |
| Image generation | Ideogram, fal.ai |
| Automation | n8n (self-hosted) |
| Auth | Google OAuth, ngrok (remote access) |
| Backup | AES-256 encryption |
| Security dashboard | localhost:8502 |

---

## Project Structure

```
jarvis/
│
├── app.py                  # Main Streamlit dashboard
├── modules/
│   ├── multi_brain.py      # LLM routing engine
│   ├── creative_studio.py  # Image generation
│   ├── proactive_engine.py # Scheduled task runner
│   ├── memory_engine.py    # Persistent context
│   ├── business_god.py     # Business planning module
│   ├── spend_guardian.py   # API cost tracker
│   ├── security_monitor.py # Security dashboard
│   └── backup_system.py    # Encrypted backup
│
├── security_dashboard/
│   └── app.py              # Security dashboard (port 8502)
│
├── config/                 # Configuration (not included in repo)
├── requirements.txt
└── README.md
```

> **Note:** `config/` directory containing API keys and credentials is excluded from this repository. See setup section below.

---

## What I Built This For

The goal was to build a personal AI infrastructure that:

1. **Costs almost nothing to run** — Groq and Gemini free tiers handle ~80% of queries. Claude API used only for complex reasoning tasks. Daily cap: ₹84.

2. **Runs completely locally** — no SaaS subscriptions, no data sent to third-party apps, no vendor lock-in.

3. **Works around real constraints** — built on a budget laptop (8GB RAM) with unreliable internet. Had to be lightweight, offline-capable, and resilient.

4. **Supports actual daily work** — not a toy demo. Proactive engine has been running daily since March 2026.

---

## Skills Demonstrated

- **Multi-LLM orchestration** — routing logic, fallback handling, cost optimisation across 3 providers
- **Prompt engineering** — module-specific system prompts for different task types
- **Scheduled automation** — APScheduler integration with Streamlit
- **Security hardening** — practical endpoint security applied to personal infrastructure
- **API cost management** — real-time spend tracking with hard limits
- **Local deployment** — running production workloads on consumer hardware

---

## Related Projects

| Project | Description |
|---|---|
| [Security Knowledge RAG](https://github.com/arpitabrahma1111/security-knowledge-rag) | AI-powered Q&A over Microsoft Defender + MITRE ATT&CK docs |
| [Security Incident Copilot](https://github.com/arpitabrahma1111/security-incident-copilot) | Auto-generates 4 incident reports from one security alert |

---

## Author

**Arpita Brahma**  
Senior Technical Advisor | AI Customer Success | Microsoft Security Specialist  
[LinkedIn](https://www.linkedin.com/in/arpita-brahma-1a23681b9) · [GitHub](https://github.com/arpitabrahma1111)

---

*Jarvis started as a productivity tool and became the foundation for everything else I've built. The RAG pipeline and Incident Copilot both run on the same local infrastructure.*
