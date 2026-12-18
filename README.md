# 🤖 BuddyBot – AI-Powered Conversational Chatbot

BuddyBot is an AI-powered conversational chatbot that leverages Large Language Models (LLMs) to generate intelligent, natural language responses to user queries. Built using Python and Flask, the application integrates Groq and OpenAI APIs to deliver an interactive conversational experience through a web-based interface.

This project represents my first step into Artificial Intelligence and Generative AI application development, focusing on bridging traditional web development with modern AI capabilities.

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=for-the-badge)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-005571?style=for-the-badge)

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Flask | Backend framework and request handling |
| Groq API | LLM inference and response generation |
| OpenAI API | AI-powered conversational responses |
| REST APIs | Communication between application components |
| Web Interface | User interaction and response presentation |

## 🎯 Project Objective

The primary objective of BuddyBot is to understand and implement the integration of Large Language Models into a real-world web application.

The project demonstrates how a backend application can process user queries, communicate with external AI services, retrieve generated responses, and present them through a user-friendly interface.

## ✨ Key Features

- AI-powered natural language conversations.
- Integration with Groq and OpenAI APIs.
- Interactive web-based chatbot interface.
- Flask-based backend architecture.
- REST API-based communication.
- Dynamic response generation using Large Language Models.
- Separation of frontend interaction and backend AI processing.

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[User] --> B[Frontend Interface]
    B -->|User Query| C[Flask Backend]
    C -->|API Request| D[LLM Provider]
    D --> E[Groq API]
    D --> F[OpenAI API]
    E --> G[Generated Response]
    F --> G
    G --> C
    C -->|API Response| B
    B --> A
```


## ⚙️ How It Works

1. The user enters a query through the chatbot interface.
2. The frontend sends the query to the Flask backend.
3. The backend processes the request and communicates with the configured LLM provider.
4. Groq or OpenAI generates a response based on the user query.
5. The generated response is returned to the Flask backend.
6. The backend sends the response to the frontend.
7. The chatbot displays the AI-generated response to the user.

## 🚀 Getting Started

### Prerequisites

- Python 3.x
- pip package manager
- Groq API key or OpenAI API key
- Git

### Installation

**1. Clone the repository**

```bash
git clone <repository-url>
cd <repository-directory>
```

**2. Create a virtual environment**

```bash
python -m venv venv
```

**3. Activate the virtual environment**

Windows:

```bash
venv\Scripts\activate
```

Linux / macOS:

```bash
source venv/bin/activate
```

**4. Install the required dependencies**

```bash
pip install flask groq openai python-dotenv
```

**5. Configure API credentials**

Configure the API keys according to the application's environment settings.

Example `.env` configuration:

```env
GROQ_API_KEY=your_groq_api_key
OPENAI_API_KEY=your_openai_api_key
```

**6. Run the application**

```bash
python app.py
```

**7. Open the application in your browser**

```text
http://127.0.0.1:5000
```

## 🔐 Security Considerations

- Keep API credentials outside the frontend.
- Store sensitive credentials using environment variables.
- Never commit API keys or `.env` files to GitHub.
- Use a `.gitignore` file to exclude sensitive configuration files.

## 📚 Learning Outcomes

Through the development of BuddyBot, I gained practical experience in:

- Understanding Large Language Model fundamentals.
- Integrating third-party AI APIs into web applications.
- Developing backend applications using Flask.
- Understanding REST API request and response lifecycles.
- Handling frontend and backend communication.
- Processing AI-generated responses.
- Understanding the fundamentals of Generative AI application development.

## 🔮 Future Enhancements

- Persistent conversation history.
- Context-aware conversations.
- User authentication and personalized chat sessions.
- Streaming AI responses.
- Multiple LLM model selection.
- Retrieval-Augmented Generation (RAG) integration.
- Improved error handling and response monitoring.
- Cloud deployment.

## 👨‍💻 Author

**Konduru Pavan Sai Varma**

Computer Science Engineering Graduate | Python Developer | Generative AI Enthusiast

Passionate about building intelligent applications, backend systems, and AI-powered solutions.

## ⭐ Support

If you find this project interesting or helpful, consider giving it a star on GitHub.

---

*BuddyBot — The beginning of my journey into Artificial Intelligence and Generative AI development.*
