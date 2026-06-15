# 🌟 GiftedPath AI — Agent for Parents of Gifted Children

> **Agents League Hackathon 2026 — Reasoning Agents Track**
> Built with Microsoft Foundry • Azure OpenAI • gpt-4.1-mini

---

## 🎯 Problem Statement

Parents of gifted and high-potential children face a unique challenge: navigating a complex, scattered landscape of programs, competitions, deadlines, and scholarships — with no centralized guide. Missing a deadline or the wrong competition choice can set a child back by an entire year.

**GiftedPath** is an AI agent that acts as a personal advisor for parents of gifted kids — tracking deadlines, recommending competitions, building personalized learning roadmaps, and surfacing scholarship opportunities.

---

## 💡 Inspiration

This project was inspired by a real family: an 11-year-old Mensa member in Mississauga, Ontario, competing in math and science contests. His parent needed a tool that could answer questions like:

- *"What competitions should my gifted child enter this season?"*
- *"When is the Ontario Gifted Program application deadline?"*
- *"What scholarships exist for high-potential kids in Canada?"*
- *"Can you build a learning roadmap for the next 4 months?"*

---

## 🤖 Agent Architecture

```
Parent (Browser)
      │
      ▼
GiftedPath Dashboard (HTML/JS)
      │
      ▼
Microsoft Foundry Agent (gifted-path)
      │  • Model: gpt-4.1-mini (Global Standard)
      │  • Instructions: domain-specific gifted education prompt
      │  • Version 2 (published)
      ▼
Azure OpenAI Endpoint
(infantafdo-2555-resource.openai.azure.com)
```

The agent is configured in **Microsoft Foundry** with custom instructions covering:
- Gifted program deadlines (Ontario/Canada focus)
- Competition recommendations by age, subject, and level
- Personalized learning roadmap generation
- Scholarship and funding discovery

---

## ✨ Features

| Feature | Description |
|---|---|
| 🤖 **AI Agent Chat** | Live conversation with GiftedPath agent powered by Microsoft Foundry |
| 📅 **Deadline Tracker** | Color-coded urgency (urgent/soon/ok) for upcoming program deadlines |
| 🏆 **Competition Finder** | Curated list of age-appropriate competitions with difficulty levels |
| 📊 **Progress Dashboard** | Power BI-style bar chart showing preparation progress by subject |
| 🗺️ **Learning Roadmap** | Month-by-month personalized learning plan |
| 💰 **Scholarship Finder** | AI-powered scholarship recommendations via agent chat |
| ⚡ **Quick Prompts** | One-click questions for common parent queries |

---

## 🛠️ Tech Stack

- **AI Agent:** Microsoft Foundry (gifted-path agent, Version 2)
- **Model:** gpt-4.1-mini via Azure OpenAI (Global Standard deployment)
- **Frontend:** HTML5, CSS3, JavaScript (vanilla)
- **Charts:** Chart.js
- **Hosting:** Runs locally via Live Server / any static file server

---

## 🚀 How to Run

### Prerequisites
- VS Code with Live Server extension installed
- A browser (Chrome recommended)

### Steps

1. Clone this repository:
```bash
git clone https://github.com/infanta/giftedpath.git
```

2. Open `index.html` in VS Code

3. Right-click → **"Open with Live Server"**

4. App opens at `http://127.0.0.1:5500/index.html`

> **Note:** The app must be served from a local server (not opened as a file://) for the Azure API calls to work correctly.

---

## 🎮 Demo

### Try these prompts in the agent chat:
- *"What competitions suit an 11-year-old Mensa member in Canada?"*
- *"What gifted program deadlines are coming up in Ontario?"*
- *"Create a 3-month learning roadmap for a Grade 6 gifted child"*
- *"What scholarships are available for gifted children in Canada?"*

---

## 📐 Agent Design Decisions

**Why Microsoft Foundry?**
Foundry's agent builder allowed us to configure a domain-specific AI with custom instructions focused on gifted education — without writing boilerplate infrastructure code. The gpt-4.1-mini model provides fast, cost-effective responses ideal for a parent dashboard.

**Why a single-file app?**
For maximum accessibility — any parent can download one file and run it. No npm install, no build step, no deployment required.

**Responsible AI considerations:**
- Agent responses are framed as suggestions, not medical/educational diagnoses
- No personally identifiable information is stored
- All API calls are stateless

---

## 🏆 Hackathon Track

**Track:** Reasoning Agents — Microsoft Foundry
**Category:** Education / Parenting
**Target users:** Parents of gifted and high-potential children (ages 6–18)

---

## 👩💻 Built By

**Infanta Dinesh** — Mississauga, Ontario, Canada
Parent of a gifted 11-year-old Mensa member 🌟

*Built in one day for the Agents League Hackathon 2026 as part of Microsoft AI Skills Fest*

---

## 📄 License

MIT License — feel free to use and adapt for educational purposes.

