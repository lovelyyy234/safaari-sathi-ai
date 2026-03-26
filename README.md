# SafariSathi AI 🌍
### Your Intelligent AI Travel Companion

> Built for **CodeQuest 2026** | Supervity Auto Platform | 48-Hour AI Agent Challenge

---

## 🚀 Problem Statement

Planning a trip wastes hours across 10+ websites — flights, hotels, itineraries, budgets.
**SafariSathi AI** solves this in under 2 minutes with one intelligent agent.

---

## ✅ What It Does

Just enter your **destination, dates, budget & interests** and get:

| Output | Description |
|--------|-------------|
| 📄 **Day-by-Day PDF Itinerary** | Morning, afternoon & evening plans with tips |
| 💰 **Budget Breakdown in INR** | Transport, hotel, food & activities |
| 🖼️ **AI Travel Poster** | Custom AI-generated destination poster |
| 📊 **PowerPoint Presentation** | 6-slide deck to share with companions |
| 🔗 **Direct Download Links** | All files instantly accessible |

---

## 🔧 Integrations Used (6 Total)

| # | Tool | Purpose |
|---|------|---------|
| 1 | **Web Search** | Real-time travel data, hotels & routes |
| 2 | **Image Generation** | AI-generated destination travel poster |
| 3 | **LLM Planning** | Smart itinerary & budget logic |
| 4 | **PDF Generation** | Downloadable trip report |
| 5 | **PPT Generation** | Travel presentation deck |
| 6 | **Output Artifacts** | File delivery & download links |

---

## 🧠 Agent Workflow

```
User Inputs (Destination, Dates, Budget, Travellers, Interests)
        │
        ├──▶ Web Search ──────────────────────────────────────▶ Travel Data
        │
        ├──▶ Image Generation ────────────────────────────────▶ AI Poster
        │
        ▼
   LLM Planning (uses web search results)
        │
        ├──▶ Day-by-Day Itinerary
        └──▶ Budget Breakdown in INR
              │
              ├──▶ PDF Generation ───────────────────────────▶ itinerary.pdf
              ├──▶ PPT Generation ───────────────────────────▶ presentation.pptx
              └──▶ Output Artifacts ──────────────────────────▶ Download Links
```

---

## 📥 Sample Inputs

```
Destination        : Goa, India
Travel Dates       : 10 April to 13 April 2026
Budget (INR)       : ₹25,000
Number of Travellers: 2
Interests          : Beach, Food, Culture, Nightlife
```

---

## 📤 Sample Output

- ✅ 4-day itinerary covering North Goa, Panjim & South Goa
- ✅ Budget optimized for 2 people within ₹25,000
- ✅ AI-generated Goa travel poster
- ✅ 6-slide PowerPoint presentation
- ✅ Downloadable PDF trip report

---

## 🆚 Why Supervity Auto?

| Tool | Limitation |
|------|-----------|
| **Zapier** | Connects apps but has zero AI intelligence |
| **n8n** | Powerful but requires coding knowledge |
| **CrewAI** | Complex Python setup, no built-in doc generation |
| **Supervity Auto** | Built this in 48 hours using only natural language |

---

## 🏗️ Built With

- **Platform** : Supervity Auto (auto.supervity.ai)
- **AI Model** : LLM + Web Search
- **Outputs** : PDF, PPT, AI Image
- **Language** : No-code (Natural Language Prompts)

---

## 📁 Repository Structure

```
safaari-sathi-ai/
├── README.md              # Project documentation
├── workgraph.json         # Agent workflow configuration
├── agent_prompt.txt       # Prompts used to build the agent
└── screenshots/           # Agent output screenshots
```

---

## 👤 Built By

**Gowtham Lovely Kumari**
CodeQuest 2026 — 48 Hour AI Agent Build Challenge
Powered by Supervity Auto & HiDevs

---

## 🏷️ Tags

`#CodeQuest2026` `#SupervityAI` `#AIAgents` `#BuildInPublic` `#TravelTech` `#NoCode`
