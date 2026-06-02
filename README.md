# 📝 TextSum AI

A conversational AI text summarizer powered by OpenAI GPT and LangChain, available as both a CLI tool and a Streamlit web app.

---

## ✨ Features

- 📄 Summarizes large blocks of text into 5–10 concise bullet points
- 💬 Maintains conversation memory for follow-up questions
- 🖥️ CLI interface with multi-line input support
- 🌐 Streamlit web app with a chat UI
- 🧹 Clear memory button to reset conversation history

---

## 📁 Project Structure

```
textsum-ai/
├── main.py            # Core summarizer logic + CLI interface
├── streamlit_app.py   # Streamlit web app
├── .env               # Environment variables (not committed)
├── requirements.txt   # Python dependencies
└── README.md
```

---

## ⚙️ Setup

### 1. Clone the repository

```bash
git clone https://github.com/your-username/textsum-ai.git
cd textsum-ai
```

### 2. Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate      # macOS/Linux
venv\Scripts\activate         # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the root directory:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

---

## 🚀 Usage

### CLI

```bash
python main.py
```

- Paste or type your text across multiple lines
- Type `END` on a new line to submit
- Type `exit` to quit

**Example session:**

```
TextSum AI (type 'END' on a new line to submit, 'exit' to quit)

You:
Artificial intelligence is transforming industries worldwide...
END

AI:
- AI is reshaping healthcare, finance, and transportation.
- ...
```

### Streamlit Web App

```bash
streamlit run streamlit_app.py
```

Then open your browser at `http://localhost:8501`.

- Type or paste your text in the chat input
- Press Enter to submit
- Use the **🗑️ Clear Memory** button to reset the conversation

---

## 📦 Requirements

```
openai
langchain
langchain-openai
langchain-core
streamlit
python-dotenv
```

Generate `requirements.txt` with:

```bash
pip freeze > requirements.txt
```

---

## 🧠 How It Works

1. `TextSummarizer` class initializes a `ChatOpenAI` model with a system prompt
2. Each user message is appended to `chat_history` as a `HumanMessage`
3. The full history is sent to the LLM on every call, enabling follow-up questions
4. The AI response is appended as an `AIMessage` to maintain context
5. `clear_memory()` resets history while preserving the system prompt

---

## 📌 Notes

- Default model is `gpt-4o-mini-2024-07-18` — change it in `main.py` if needed
- Conversation history grows per session; use **Clear Memory** for long sessions to avoid hitting token limits
- The Streamlit app imports directly from `main.py` — no duplication of logic

---

## 📄 License

MIT License. Feel free to use and modify.