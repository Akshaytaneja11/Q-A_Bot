# 🤖 Groq-Powered Q&A Chatbot

A lightweight and fast Question & Answer chatbot built using the **Groq API** and **Python**. This application leverages Groq's ultra-fast LLM inference capabilities to provide intelligent, real-time responses to user queries.

---

## 🚀 Features

* ⚡ Ultra-fast AI responses powered by Groq
* 💬 Interactive command-line chat interface
* 🔑 Secure API key management using environment variables
* 🛠️ Simple and beginner-friendly Python implementation
* 🔄 Continuous conversation loop until user exits
* 📦 Lightweight with minimal dependencies

---

## 🏗️ Project Structure

```text
qa-chatbot-groq/
│
├── chatbot.py          # Main chatbot application
├── requirements.txt    # Python dependencies
├── README.md           # Project documentation
└── .env                # Environment variables (not tracked in Git)
```

---

## 📋 Prerequisites

Before running the project, make sure you have:

* Python 3.8+
* A Groq API Key
* pip package manager

---

## 🔑 Getting a Groq API Key

1. Visit the Groq Console.
2. Sign in or create an account.
3. Generate a new API key.
4. Copy the API key securely.

---

## 📦 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/qa-chatbot-groq.git

cd qa-chatbot-groq
```

### 2. Create a Virtual Environment

#### Windows

```bash
python -m venv venv

venv\Scripts\activate
```

#### macOS/Linux

```bash
python3 -m venv venv

source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ⚙️ Environment Setup

Create a `.env` file in the project root directory:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Alternatively, export it directly:

### Windows

```cmd
set GROQ_API_KEY=your_groq_api_key_here
```

### macOS/Linux

```bash
export GROQ_API_KEY=your_groq_api_key_here
```

---

## ▶️ Running the Chatbot

```bash
python chatbot.py
```

Example:

```text
⚡ Initializing Groq Client...

🤖 Q&A Bot Ready!
Type 'exit' to quit.

You: What is Artificial Intelligence?

Bot: Artificial Intelligence (AI) refers to...
```

---

## 💻 Sample Code

```python
from groq import Groq
import os

client = Groq(
    api_key=os.environ.get("GROQ_API_KEY")
)

response = client.chat.completions.create(
    model="llama-3.3-70b-versatile",
    messages=[
        {
            "role": "user",
            "content": "Explain Machine Learning."
        }
    ]
)

print(response.choices[0].message.content)
```

---

## 🧠 Supported Models

Some popular Groq-hosted models include:

* Llama 3.3 70B Versatile
* Llama 3.1 8B Instant
* DeepSeek R1 Distill
* Gemma Models
* Other Groq-supported open-source LLMs

Refer to the Groq documentation for the latest model availability.

---

## 🔒 Security Best Practices

* Never hardcode your API key in source code.
* Use environment variables or a `.env` file.
* Add `.env` to `.gitignore`.
* Rotate API keys periodically.

Example `.gitignore`:

```gitignore
.env
venv/
__pycache__/
```

---

## 📈 Future Enhancements

* Web-based UI using Streamlit or Gradio
* Conversation memory
* Chat history persistence
* Retrieval-Augmented Generation (RAG)
* Voice input and output
* Multi-model support
* PDF and document Q&A

---

## 🤝 Contributing

Contributions, feature requests, and improvements are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a Pull Request

---

## 📜 License

This project is licensed under the MIT License.

---

## 🙌 Acknowledgements

* Groq for providing ultra-fast LLM inference.
* Open-source AI community.
* Python ecosystem contributors.

---

### ⭐ If you found this project useful, consider giving it a star on GitHub!
