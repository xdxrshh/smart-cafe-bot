\# Smart Café Management Bot



AI-powered WhatsApp order automation for cafés using n8n + Groq.



\## 🎯 Features

\- 📱 WhatsApp order intake via webhook

\- 🤖 AI-powered order parsing (items, quantities, pickup time)

\- ⚡ 30+ requests/min with free Groq API

\- 💻 Works locally with n8n



\## 🛠️ Tech Stack

\- \*\*n8n\*\* - Workflow automation

\- \*\*Groq API\*\* - Free LLM (mixtral-8x7b)

\- \*\*Webhook\*\* - Message entry point



\## 🚀 Quick Start



\### 1. Install n8n

```bash

npm install -g n8n

n8n start

```



\### 2. Import Workflow

\- Go to http://localhost:5678

\- Import `n8n-workflows/whatsapp-order-intake.json`



\### 3. Add Groq API Key

\- Get free key: https://console.groq.com

\- Add to HTTP Request node



\## 💡 Real-World Use: Chaimos Café

Tested at Chaimos (Greater Noida) - automated order processing.



Built with ❤️ for café owners

