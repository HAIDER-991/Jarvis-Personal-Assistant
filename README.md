# Jarvis AI Assistant 

An advanced AI-powered personal assistant built using workflow automation, multi-agent orchestration, and voice AI technologies.
This project combines conversational AI, real-time automation, and intelligent task execution into a unified assistant experience inspired by JARVIS.

<img width="1919" height="856" alt="Screenshot 2026-04-19 234051" src="https://github.com/user-attachments/assets/cbf9835b-1ba4-42d7-8ee7-79cce3b7a42e" />

---

#  Features

* Real-time voice interaction
* AI-powered question answering
* Email sending automation
* Calendar scheduling & management
* Instant web search capabilities
* AI content generation
* Contact lookup & messaging
* Custom AI voice responses using ElevenLabs
* Multi-agent orchestration system
* Automated workflows powered by n8n

---

# System Architecture

The assistant is designed as a **multi-agent AI system** where multiple specialized agents communicate through a central controller agent.

## Core Components

### Main Controller Agent (JARVIS)

Responsible for:

* Understanding user intent
* Routing tasks to appropriate agents
* Managing workflow execution
* Coordinating responses

### Specialized Agents

Each agent handles a dedicated capability:

| Agent               | Responsibility                          |
| ------------------- | --------------------------------------- |
| Communication Agent | Email & messaging                       |
| Calendar Agent      | Scheduling & reminders                  |
| Web Search Agent    | Internet search & information retrieval |
| Content Agent       | AI content generation                   |
| Voice Agent         | Speech synthesis & responses            |

---

# Tech Stack

## Automation & Orchestration

* n8n

## AI & Voice

* OpenAI / Gemini
* ElevenLabs

## APIs & Integrations

* Gmail API
* Google Calendar API
* Web Search APIs

## Other Tools

* Webhooks
* HTTP APIs
* Custom AI prompts

---

# Workflow Overview

```text
User Voice Input
        ↓
Speech Processing
        ↓
JARVIS Controller Agent
        ↓
Task Classification
        ↓
Specialized Agent Execution
        ↓
Response Generation
        ↓
ElevenLabs Voice Output
```


If you found this project interesting, consider giving it a star ⭐ on GitHub.
