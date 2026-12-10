# Sahhay-Ai-Chatbot
Sahaay AI is a multilingual, voice-enabled, multi-agent AI assistant that helps users understand government schemes, check eligibility, discover benefits, and access application guidance using RAG and AI-powered research.
# 🇮🇳 Sahaay AI – Multilingual Government Scheme Assistant

**Sahaay AI** is an AI-powered, multilingual social support assistant designed to help people discover government welfare schemes, understand eligibility criteria, explore benefits, and navigate application procedures.

Built using **Streamlit, LangGraph, LangChain, and Google Gemini**, Sahaay AI combines multiple specialized AI agents, Retrieval-Augmented Generation (RAG), voice interaction, and web research to provide accessible and informative assistance.

## ✨ Features

- **Multi-Agent AI Architecture:** Specialized agents for conversation, knowledge retrieval, eligibility assessment, recommendations, web research, and verification.
- **Multilingual Support:** Supports English, Hindi, Marathi, Bengali, Tamil, Telugu, Gujarati, Kannada, Malayalam, Punjabi, Odia, and Urdu.
- **Voice Interaction:** Ask questions using voice input and listen to AI-generated answers.
- **RAG-Based Knowledge Retrieval:** Upload PDF and TXT documents to build a searchable knowledge base.
- **Government Scheme Guidance:** Explore information about schemes such as PM-KISAN, Ayushman Bharat, PMAY, Mudra, MGNREGA, Ujjwala, PM Vishwakarma, and MahaDBT.
- **Eligibility Assessment:** Get informational guidance about potential scheme eligibility.
- **Application Assistance:** Access official application links, required documents, helplines, and step-by-step instructions for supported schemes.
- **Web Research:** Retrieve additional information using Tavily.
- **AI Provider Failover:** Supports Gemini, Groq, xAI Grok, and Sarvam AI with automatic provider fallback.
- **Agent Execution Transparency:** Inspect agent routing and execution details.

## 🏗️ Architecture

```text
             User
               |
               v
        Streamlit Interface
               |
               v
       LangGraph Orchestrator
               |
      +--------+---------+
      |        |         |
      v        v         v
 Conversation  RAG    Eligibility
    Agent     Agent     Agent
      |        |         |
      +--------+---------+
               |
       +-------+--------+
       |                |
       v                v
 Recommendation     Web Research
     Agent              Agent
       |                |
       +-------+--------+
               |
               v
        Verification Agent
               |
               v
       Final AI Response
```

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive web interface |
| LangGraph | Multi-agent orchestration |
| LangChain | LLM and RAG integration |
| Google Gemini | AI responses and embeddings |
| FAISS | Vector similarity search |
| Tavily | Web research |
| Groq | Alternative LLM and speech transcription |
| Sarvam AI | Indian language speech transcription |
| xAI Grok | Alternative AI provider |
| PyPDF | PDF text extraction |

## 📂 Project Structure

```text
sahaay-ai/
│
├── app.py              # Main Streamlit application
├── agents.py           # Specialized AI agents
├── graph.py            # LangGraph workflow
├── rag.py              # Document processing and retrieval
├── schemes.py          # Government scheme information
├── providers.py        # AI provider configuration and failover
├── voice.py            # Voice transcription functionality
├── i18n.py             # Multilingual support
│
├── data/
│   └── README.txt
│
├── .streamlit/
│   └── config.toml
│
├── .env.example        # Environment variable template
├── .gitignore
├── requirements.txt
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/sahaay-ai.git
cd sahaay-ai
```

### 2. Create a virtual environment

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create your `.env` file using the provided example.

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Add your API keys to `.env`.

| Provider | Environment Variable |
|---|---|
| Google Gemini | `GOOGLE_API_KEY` |
| Groq | `GROQ_API_KEY` |
| xAI Grok | `XAI_API_KEY` |
| Sarvam AI | `SARVAM_API_KEY` |
| Tavily | `TAVILY_API_KEY` |

Google Gemini is required for document embeddings and the RAG knowledge base.

Tavily is optional and enables web research. Other AI providers can be configured for automatic fallback.

**Important:** Never commit your `.env` file or expose API keys publicly.

### 5. Run the application

```bash
streamlit run app.py
```

Open the local URL displayed in your terminal.

## 📚 Using the Knowledge Base

1. Launch the application.
2. Upload text-based PDF or TXT documents through the sidebar.
3. Select **Build Knowledge Base**.
4. Ask questions related to the uploaded documents.
5. Explore retrieved information and agent execution details.

## 🔑 AI Provider Configuration

Sahaay AI supports multiple AI providers:

- Google Gemini
- Groq
- xAI Grok
- Sarvam AI

The application attempts configured providers in the order specified by `LLM_PROVIDER_ORDER`. If a provider encounters certain quota, rate-limit, or availability errors, another configured provider can be tried.

## ⚠️ Limitations

- This project is a prototype and not an official government platform.
- Eligibility assessments are informational and do not represent official government decisions.
- Government scheme rules and application procedures may change.
- Always verify scheme information through official government websites.
- Uploaded document knowledge is maintained in application memory and needs to be rebuilt after restarting the application.
- Tavily web research requires an API key.

## 🚀 Future Enhancements

- Expanded government scheme coverage.
- More regional language support.
- Improved document processing and knowledge retrieval.
- Personalized scheme recommendations.
- Enhanced accessibility and user experience.
- Deployment for wider public access.

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Submit a pull request.

## 📄 License

A license has not yet been specified. Add a LICENSE file before distributing the project under a particular open-source license.

---

**Sahaay AI – Making Government Support More Accessible Through AI.** 🇮🇳
