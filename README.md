
# Sahaay AI – Multi-Agent AI Assistant

**Sahaay AI** is an AI-powered, multi-agent conversational assistant designed to provide intelligent, context-aware support through natural language interactions.

The project explores the integration of **Agentic AI, Retrieval-Augmented Generation (RAG), Large Language Models (LLMs), and voice-based interaction** to build a smarter and more accessible AI assistant.

## 🚀 Project Overview

Sahaay AI uses a multi-agent architecture to handle different tasks through specialized AI agents coordinated by a central orchestrator.

Instead of relying on a single chatbot, the system aims to understand user queries, identify the appropriate task, retrieve relevant information, and generate meaningful responses.

## ✨ Key Features

- **Multi-Agent Architecture:** Specialized agents handle different responsibilities.
- **Agent Orchestration:** LangGraph coordinates communication and execution between agents.
- **Retrieval-Augmented Generation (RAG):** Retrieves relevant information from uploaded documents to generate context-aware responses.
- **AI-Powered Conversations:** Uses Large Language Models to understand and respond to user queries.
- **Voice-Based Interaction:** Designed to support natural voice-based communication.
- **Context-Aware Responses:** Uses relevant context to improve response accuracy.
- **Modular Architecture:** Individual components can be developed and improved independently.

## 🧠 Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Agent Framework | LangGraph |
| AI Model | Google Gemini |
| AI Architecture | Multi-Agent Systems |
| Knowledge Retrieval | RAG |
| Embeddings | Gemini Embeddings |
| Backend | Python |
| Environment Management | Python Virtual Environment |
| Configuration | Environment Variables |

## 🏗️ Project Architecture

The project follows a modular multi-agent architecture.

**Main components:**

1. **Central Orchestrator:** Receives user queries and coordinates the appropriate agents.
2. **Specialized Agents:** Handle specific tasks based on the user's requirements.
3. **RAG Pipeline:** Processes documents, creates embeddings, and retrieves relevant information.
4. **LLM Integration:** Generates intelligent responses using the configured language model.
5. **Application Layer:** Connects the different components and manages user interactions.

## 📁 Project Structure

```text
Sahaay-AI/
│
├── data/                  # Knowledge base and document data
├── venv/                  # Python virtual environment
├── .env                   # Environment variables and API keys
├── .gitignore             # Files excluded from Git
├── agents.py              # Specialized AI agents
├── app.py                 # Main application entry point
├── graph.py               # LangGraph orchestration
├── rag.py                 # Retrieval-Augmented Generation
├── requirements.txt       # Project dependencies
└── README.md              # Project documentation
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/KrupaPatil19/Sahhay-Ai-Chatbot.git
```

### 2. Navigate to the Project Directory

```bash
cd Sahhay-Ai-Chatbot
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure Environment Variables

Create a `.env` file in the root directory and add the required API credentials.

```env
GOOGLE_API_KEY=your_google_api_key
```

Never upload your actual API keys or secrets to GitHub.

### 7. Run the Application

```bash
python app.py
```

## 🔐 Security

- API credentials are managed through environment variables.
- The `.env` file should never be committed to the repository.
- Sensitive configuration files must be excluded using `.gitignore`.

## 🎯 Project Objectives

- Explore practical applications of Agentic AI.
- Implement multi-agent coordination using LangGraph.
- Integrate RAG for knowledge-based question answering.
- Develop context-aware conversational AI.
- Explore voice-enabled human-AI interaction.
- Build a modular and scalable AI application.

## 🔮 Future Scope

- Improve multi-agent collaboration and decision-making.
- Expand multilingual voice interaction.
- Enhance document retrieval and response accuracy.
- Integrate additional AI model providers.
- Develop a user-friendly frontend.
- Implement authentication and session management.
- Explore scalable cloud deployment.

## 👩‍💻 Contributors

Developed as a collaborative AI project.

**GitHub:** [KrupaPatil19](https://github.com/KrupaPatil19)

---

*Building intelligent systems through Agentic AI, RAG, and multi-agent collaboration.*
